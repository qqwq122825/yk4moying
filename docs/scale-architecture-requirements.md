# 设备管理平台 · 大规模架构需求分析（1 万 ~ 10 万台）

> 适用范围：企业自有/已授权终端（Android）的统一管理平台：
> 设备台账（库存）→ 接入鉴权 → 心跳/状态 → 事件采集 → 远程协助 → 模板与版本分发 → 审计合规。
> 全部设备均属企业资产，由企业 IT 统一登记、授权后上线；本文只谈技术需求与容量设计。

---

## 0. 结论先行

| 规模 | 单机能不能扛 | 需要什么 |
|---|---|---|
| ≤ 3,000 台 | 能（1 台 8C16G 足够） | PostgreSQL + Redis，单实例 |
| 1 万台 | 能（2~3 台） | API×2 + WS×1 + PG 主从 + Redis + 对象存储 |
| 10 万台 | 要分层（6~8 台） | API×3 + WS 网关×2~4 + PG 主从 + 分区/归档 + 队列 + 对象存储 + 只读副本 |
| 100 万台 | 要分区治理 | 上表 + 分库/分片（按租户或 device_id 哈希）+ 流式接入（Kafka/Redpanda） |

**瓶颈排序（从先到后）**：① 心跳写入 DB ② 事件表膨胀 ③ WS 连接数 ④ 构建队列 ⑤ 管理端查询。

---

## 1. 业务需求（做什么）

### 1.1 角色

| 角色 | 能做什么 |
|---|---|
| 超级管理员（superadmin） | 全部租户、账号管理、计费/配额、全局审计 |
| 管理员（admin，企业 IT） | 本企业设备台账、分组、策略、模板、构建、审计 |
| 运维（operator，可选） | 仅设备查看与远程协助，不能改策略 |
| 只读（viewer） | 仅看报表与导出（导出留审计） |

### 1.2 功能域

```
A 设备台账（库存）     入库/批次/状态/归属/分组/位置/保修期/IMEI-SN 备查
B 接入与鉴权           设备注册、凭证轮换、白名单/黑名单、准入策略
C 心跳与状态           在线态、电量/网络/版本/权限状态，均带时间戳
D 事件采集             应用前后台、权限变更、异常事件；批量上报 + 幂等
E 远程协助             画面帧、触控指令、ACK、单控制权、会话留痕
F 模板与分发           页面/配置版本管理、灰度、ETag 拉取
G 构建中心             模板化打包任务、队列、产物与校验和
H 审计                 谁在什么时候对哪台设备做了什么（不可篡改）
I 报表                 在线率、版本分布、事件趋势、异常设备榜
```

### 1.3 合规要求（企业自有设备场景）

```
· 设备在入库时登记 owner、责任人、用途；未登记不得接入（默认拒绝）
· 所有远程协助/数据采集需在设备端有可见提示并可被管理员关闭（策略下发）
· 数据最小化：只采集运维必需字段；不存密码/令牌/通信内容
· 审计日志只追加（append-only），保留 ≥180 天，支持按人/按设备导出
· 数据分级：设备标识、位置、事件三类，分别加密与限权
· 留存与删除：设备退库后 30 天内归档；到期自动 purge（带审计）
```

---

## 2. 规模假设与容量测算

### 2.1 基线假设（10 万台）

| 指标 | 假设值 | 说明 |
|---|---|---|
| 在线率峰值 | 70% | 上班时段 |
| 心跳间隔 | 60 s | 可服务端配置 30~300s |
| 状态变更 | 每台每 10 分钟 1 次 | 电量/网络变化才报 |
| 事件量 | 每台每天 50 条 | 应用前后台、权限变更等 |
| 远程协助并发 | 峰值 100 会话 | 每会话 3 fps，仅推流不落盘 |
| 每日远程快照 | 每会话 5 张 | 落对象存储 |
| 模板拉取 | 每台每天 1 次 | + 灰度/变更时加量 |
| 构建任务 | 每天 50~200 | 每个 1~5 分钟 |

### 2.2 请求量 / 存储量估算（10 万台）

```
心跳      100,000 × 70% ÷ 60s            ≈ 1,167 req/s（峰值 ×2 ≈ 2,300）
状态      100,000 ÷ 600s                 ≈   167 write/s
事件      100,000 × 50 ÷ 86400           ≈    58 msg/s（批量 20 条约 3 req/s）
事件日增  5,000,000 行/day × 0.5 KB      ≈   2.5 GB/day → 按月分区 75 GB/月
心跳不落库（写 Redis）；状态落库 167/s × 86400 ≈ 1,440 万行/day（建议只存最新 + 变更历史） 
设备表    100,000 行 × 1 KB              ≈   100 MB（常驻内存）
审计      500 writes/day × 1 KB          ≈   0.5 MB/day
帧数据    按需会话 100 × 3 fps × 40 KB   ≈  12 MB/s 峰值带宽（不落地）
快照      100 × 5 × 200 KB              ≈  100 MB/day
```

### 2.3 100 万台（下一档）

```
心跳 ≈ 11,700 req/s → 必须 Kafka/Redpanda 接入 + 无状态消费
事件 ≈ 580 msg/s（日 20 GB） → 分区 + 冷归档（Parquet on S3/MinIO）
设备表 ≈ 1 GB（仍可单机 PG），事件表必须按天分区 + 自动 detach
```

---

## 3. 架构设计

### 3.1 分层

```
                    ┌───────────── 管理端（浏览器） ─────────────┐
                    │   React + TS + Vite + Ant Design           │
                    └───────────────┬───────────────────────────┘
                                    │ HTTPS / WSS
                    ┌───────────────▼───────────────┐
     设备端 ───────▶│  Edge: Nginx / LB（TLS 终止） │◀─── 管理端
                    └───────┬───────────────┬───────┘
                            │               │
              ┌─────────────▼────┐   ┌──────▼──────────────┐
              │ API 服务（无状态）│   │ WS 网关（有状态）    │
              │ FastAPI ×3~4     │   │ ×2~4，按 device 分片 │
              └─────┬───────┬────┘   └──────┬──────────────┘
                    │       │               │
        ┌───────────▼──┐ ┌──▼───────┐ ┌─────▼──────────┐
        │ PostgreSQL   │ │ Redis    │ │ 对象存储 MinIO  │
        │ 主 + 只读副本│ │ 在线态   │ │ 帧/快照/产物    │
        │ 分区表       │ │ 锁/发布订阅│ │               │
        └───────┬──────┘ └────┬─────┘ └────────────────┘
                │             │
        ┌───────▼─────────────▼──────┐
        │ 队列（Arq / Kafka）+ Worker │  构建任务、归档、报表聚合
        └────────────────────────────┘
```

### 3.2 接入链路（设备端）

```
设备启动 → POST /api/v1/client/register（device_uid + 型号/版本）
        → 返回 device_id + device_token（只返回一次，服务端存哈希）
上线    → POST /api/v1/client/online（60s 一次，携带 seq 号）
        → Redis: SET online:{device_id} 1 EX 180（TTL = 3×心跳）
        → 不写数据库！（只更新内存态 + 每 5 分钟批量刷 last_seen）
状态    → POST /api/v1/client/state（变化才报；写 devices.state + state_history 按需）
事件    → POST /api/v1/client/event（批量 ≤200；event_uid 幂等；写 events 分区表）
配置    → GET  /api/v1/client/config（ETag，未变 304）
```

**抗连接风暴**（断网恢复/重启后 10 万设备同时上线）：

```
· 设备端指数退避 + 抖动（随机 0~60s 平移，避免整点齐发）
· 网关限流：单 IP 100 req/s，单设备 5 req/s；超限 429 + Retry-After
· online 接口纯内存（Redis pipeline 批量），不碰 DB
· 事件批量入队而不是直写 DB
```

### 3.3 实时通道（WS 网关）

```
WSS /ws?ticket=...    （ticket 一次性，60s 有效，由 /devices/{id}/session 换取）

· 一致性哈希：device_id → gateway 实例（Redis 记录 device→gateway 映射，TTL 30s）
· 管理端连任意网关，网关之间用 Redis Pub/Sub 转发到持有点的网关
· 单设备同时只允许一个操作者（Redis SET NX + 30s 续期）
· 背压：每个会话最多缓存 6 帧，超出丢最旧（保最新）
· 帧按需推：无人看就不推（设备端仅心跳，省电省流量）
```

### 3.4 数据流（大数据的处理）

```
事件：设备 → API(批量) → 队列 → 消费者批量写 events(分区表)
事件表按天分区，保留 90 天热数据；每天由 Worker 把前一天的聚合成 hourly_rollup（10 倍压缩）
查询：近 7 天走热表；7~90 天走天分区；>90 天走归档（Parquet 在对象存储，按需导入 DuckDB/Athena 查询）
```

**关键原则**：**永远不直接扫描原始事件表**。管理端的列表/趋势全走聚合表（小时/天粒度），原始表只做明细下钻。

---

## 4. 数据库设计（PostgreSQL）

### 4.1 表清单与量级（10 万台）

| 表 | 行数级 | 分区 | 保留 |
|---|---|---|---|
| users | 千 | 不分区 | 永久 |
| devices | 10 万 | 不分区（可 hash 分片） | 永久 |
| device_state_history | 1,440 万/月 | 按天 | 30 天（只留最新在 devices） |
| events | 1.5 亿/月 | 按天 range | 热 90 天 |
| commands | 500 万/月 | 按天 | 60 天 |
| sessions | 500 万/月 | 按天 | 180 天 |
| audit | 百万 | 按天 | 365 天（只追加） |
| templates | 千 | 不分区 | 永久（版本保留 5 个） |
| builds | 万 | 不分区 | 永久（产物在对象存储） |
| device_groups | 千 | 不分区 | 永久 |
| inventory_batches | 千 | 不分区 | 永久（入库批次） |

### 4.2 核心 DDL 要点

```sql
-- 设备：热字段在列上，冷字段进 jsonb
CREATE TABLE devices (
  id uuid PRIMARY KEY,
  device_uid text UNIQUE NOT NULL,
  owner_id uuid NOT NULL REFERENCES users(id),
  group_id uuid REFERENCES device_groups(id),
  state text NOT NULL DEFAULT 'in_stock',   -- in_stock/assigned/active/retired
  model text, os_version text, app_version text,
  online boolean NOT NULL DEFAULT false,
  last_seen_at timestamptz,
  attrs jsonb NOT NULL DEFAULT '{}',        -- 电池/网络/权限/标签等易变数据
  created_at timestamptz DEFAULT now()
);
CREATE INDEX ON devices (owner_id, online, last_seen_at DESC);
CREATE INDEX ON devices (group_id);
CREATE INDEX ON devices USING gin (attrs);

-- 事件：按天分区（pg_partman 或自研 worker 每天建明天分区）
CREATE TABLE events (
  id bigserial,
  device_id uuid NOT NULL,
  event_uid text NOT NULL,
  kind text NOT NULL,
  at timestamptz NOT NULL,
  payload jsonb NOT NULL DEFAULT '{}'
) PARTITION BY RANGE (at);
CREATE UNIQUE INDEX ON events (device_id, event_uid, at);  -- 幂等（含分区键）

-- 聚合表：查询压力全在这
CREATE TABLE events_hourly (
  bucket timestamptz NOT NULL,   -- date_trunc('hour', at)
  device_id uuid NOT NULL,
  kind text NOT NULL,
  count bigint NOT NULL,
  PRIMARY KEY (bucket, device_id, kind)
);
```

### 4.3 写入策略

```
· 心跳：不落库（Redis TTL）；每 5 分钟由 Worker 批量 UPDATE devices SET last_seen_at（每批 5000 行，COPY 到临时表再 join）
· 状态：只在"变化"时写；同类变化 60s 内合并
· 事件：队列批量写（单批 500~1000 行）；分区表不建外键、不建过多索引
· 设备表热更新用 UPDATE ... WHERE id = ANY($1) 批处理，避免逐条
· 所有批量写开启 synchronous_commit=off（可容忍秒级丢失），审计表保持同步
```

### 4.4 连接与参数

```
pgbouncer 事务池；应用侧连接上限 30/实例
shared_buffers = 25% 内存；work_mem 16MB；wal 归档开启
autovacuum 针对 events 分区单独调：每分区 vacuum_cost_limit 提高，避免大表膨胀
只读副本：报表/导出/审计查询走副本，主库只做写
```

### 4.5 扩容路线

```
10 万：单主（16C64G）+ 1 只读副本
30 万：主 + 2 只读；events 归档更激进
100 万：devices 按 owner_id 哈希分 8 库（或 Citus），events 直接进 Kafka→列存
```

---

## 5. 设备台账 / 库存（inventory）

### 5.1 状态机

```
入库(in_stock) ──分配(assigned)──▶ 激活(active) ── 退库(retired)
     │                                   │
     └──── 报废(scrapped) ◀──────────────┘
```

### 5.2 需要的数据

```
批次 batch_no / 采购单号 / 供应商 / 入库时间 / 保修到期
设备 SN、IMEI（可选加密）、资产编号 asset_no、型号、固件版本
责任人 owner_id、部门 dept、位置 site、用途 purpose
当前状态 + 状态变更历史（谁在何时改的 → 审计）
```

### 5.3 库存对账（每日跑）

```
· 台账有、平台未注册的设备    → 待激活清单，通知管理员
· 平台有、台账无的设备        → 异常接入（安全告警）
· 状态不一致（台账 active、平台 30 天无心跳） → 待核查
· 输出 CSV + 面板告警，不自动改状态（人工确认）
```

---

## 6. 安全与合规设计

```
鉴权     设备 token（注册发放，服务端只存 hash）+ 管理端 JWT/HttpOnly Cookie
传输      全链路 TLS；证书 pinning 可选
加密      静态加密：设备标识/位置列级加密（pgcrypto 或应用层 AES-GCM）
最小化    事件字段白名单；禁止上传通信内容、密码、令牌
审计      所有写操作落 audit（append-only，单独 schema，应用账号无 DELETE 权限）
隔离      多租户按 owner_id 强制过滤（server 端注解/依赖注入统一注入，不靠前端）
退场      设备退库 → 30 天后 purge 事件；审计留档
```

---

## 7. 可用性与运维

```
SLO：API P99 < 300ms；心跳成功 99.9%；WS 断线重连 < 5s；构建成功率 > 95%
部署：Docker Compose（单机起步）→ K8s（>5 万）
滚动升级：先升从库 → 切换 → 升主库；API 无状态可任意重启
备份：pg_dump 每日 + WAL 归档（PITR）；对象存储版本化
监控：RED 指标 + 在线设备数、心跳丢失率、事件积压、队列长度、DB 慢查询 Top10
告警：在线率跌 >10%、事件写入延迟 >60s、DB 连接池耗尽、磁盘 >80%
```

---

## 8. 当前系统（单体）到目标的迁移

```
P0 冻结契约（设备 6 接口 + WS 帧格式）              —— 不做这个后面全白干
P1 新 API 骨架 + PG 分区（devices/events/audit）     —— 真实设备可接入
P2 Redis 在线态 + 队列（心跳不落库）                 —— 扛住 1 万台
P3 WS 网关 + 会话/指令                              —— 远程协助可用
P4 库存台账 + 对账                                  —— 资产闭环
P5 模板/构建（独立 Worker + 对象存储）              —— 出包闭环
P6 聚合表 + 报表 + 归档                            —— 10 万台查询不卡
P7 压测验收（见第 9 节）                            —— 上线
```

每期可独立上线；旧系统按路径灰度切流，出问题切回。

---

## 9. 验收与压测口径

| 场景 | 目标 | 方法 |
|---|---|---|
| 心跳洪峰 | 10 万设备 3,000 QPS 持续 10 分钟 | k6 / 自写压测，设备模拟器（无状态 HTTP） |
| 上线风暴 | 10 万设备在 5 分钟内全部上线 | 带抖动重连，看 P99 与错误率 |
| 事件吞吐 | 5,000 万行/天写入 | 批量写压测，观察分区自动创建 |
| 查询 | 面板设备列表 P99 < 300ms（10 万行） | 走索引/游标分页，禁止 offset 深翻 |
| 报表 | 30 天趋势查询 < 1s | 只读副本 + 聚合表 |
| WS | 2,000 并发连接 + 100 路帧推流 | 压测客户端 + 观察内存/带宽 |
| 故障 | 主库宕机 30s 自动切换 | Patroni/云 RDS 演练 |
| 归档 | 90 天分区 detach + 压缩上传 | Worker 任务，耗时 < 30 分钟 |

---

## 10. 给接手方的输入清单

```
① 本文（容量与架构）
② 设备接入协议 OpenAPI + 真实抓包样例（docs/contracts/）
③ 压测脚本与设备模拟器（k6 + 10 万虚拟设备）
④ 现有库的脱敏样本（每表 ≤200 行）+ DDL
⑤ 构建 Worker 镜像（JDK + apktool + gradle 版本锁定）
⑥ 验收脚本：压测 → 报告 → 阈值判定
```

---

## 11. 一页速查

```
接入    心跳进 Redis（TTL×3），不写库；事件批量进队列；状态变了才写
存储    events/audit 按天分区；聚合表承载所有列表与趋势；原文只做下钻
查询    全部游标分页 + 只读副本；禁用 SELECT *
通道    WS 按 device_id 一致性哈希；Redis Pub/Sub 跨实例；帧背压保最新
库存    台账状态机 + 每日对账；异常接入（台账无记录）即告警
合规    设备授权登记、数据最小化、审计只追加、退库归档
扩容    3 千 → 1 万 → 10 万 → 100 万，每档的瓶颈与手段见第 2、4 节
```
