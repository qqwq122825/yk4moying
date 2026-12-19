# 设备管理协议 · 统一版（Unified Device Protocol）

> **目标：一套协议、一套实现、旧路径全部做别名。**
> 现状是三套并存（见 §0），本文给出唯一的目标形态；实现方按此落代码，
> 并把客户端的旧路径/旧字段映射过来（不做第二套逻辑，别名转发到同一函数）。

---

## 0. 为什么要统一（现状事实）

| 来源 | 端点 | 字段风格 | 状态 |
|---|---|---|---|
| A. 客户端 HTTP | `/api/client/register`、`/api/client/online`、`/api/device/screenshot`、`/api/device/screenshot-session`、`/api/device/debug-report` | 驼峰 `deviceId / apkId / buildId` | 在用 |
| B. 客户端 WS 1 | `wss://host/io/?EIO=3&transport=websocket&apkid=&device=&ver=`（engine.io v3 + socket.io） | socket.io 事件名 `deviceOnline` 等 | 在用 |
| C. 客户端 WS 2 | `wss://host/ws/device`（command/1）、`wss://host/ws/binary-device?deviceId=` | `device_heartbeat`、`command` | 在用 |
| D. 新后端 | `/api/v1/client/register·online·state·config·event` | 蛇形 `device_uid` | 已实现，真机不走 |
| E. 需求最小协议 | `/api/v1/device/register·heartbeat·screenshot` | 蛇形 | 文档 |

**问题**：同一件事有四套写法，服务端要写四遍，客户端切不过去。

---

## 1. 目标形态（唯一协议）

```
Base                https://<host>/api/v1
HTTP（一次性）       register · heartbeat · state · event · config · screenshot · screenshot-session
WS（实时）           wss://<host>/api/v1/device/ws
鉴权                 X-Device-Id + X-Device-Token （WS 用同样的头或 ?device=&token=）
返回                 成功 2xx + {"ok":true, ...}；失败 4xx/5xx + {"ok":false,"error":{"code","message"}}
时间                 UTC ISO-8601
```

**字段命名**：JSON 用 snake_case；客户端旧的 camelCase 由别名层转换（见 §6）。

---

## 2. HTTP 接口

### 2.1 注册（幂等）

```
POST /api/v1/device/register
X-Enrollment-Token: <入网批准码>          # 首次必须；已注册设备重试可不带
{
  "device_uid": "9f2c1e7ab34d5c60",        # 客户端生成，8~64 位 [A-Za-z0-9_-]
  "brand": "samsung", "model": "SM-G981V",
  "os_version": "13", "app_version": "4.9",
  "app_name": "love", "apk_id": 2, "batch": "", "build_id": "5412ce7f",
  "package_name": "com.lite.cloudfinder"
}
200 { "ok": true, "device_id": "<uuid>", "device_token": "<64hex>", "heartbeat_sec": 60 }
```

规则：

```
· 同 device_uid 重复 register → 同一 device_id（token 不重复下发）
· apk_id 必须是 users.apk_id 中存在的值，否则 403 unknown_apk_id
· device_token 只返回一次，服务端只存摘要
· 未在台账/黑名单 → 403 not_allowed
```

### 2.2 心跳（含无障碍状态）

```
POST /api/v1/device/heartbeat
X-Device-Id / X-Device-Token
{
  "a11y": true,                          # ★ 无障碍服务开关（必填）
  "a11y_at": "2026-11-20T05:30:58Z",     # 该状态最后变化时间（可选）
  "battery": 87, "charging": true, "network": "wifi", "screen_on": false,
  "app_version": "4.9", "ts": "2026-11-20T05:31:00Z"
}
→ 204
```

规则：

```
· 心跳只更新在线态（Redis TTL = 3×心跳）；不逐条落库
· a11y 由 true↔false 翻转 → 记一条事件 kind=a11y_changed
· 3 个周期无心跳 = 离线
```

### 2.3 状态（可选，变化才报）

```
POST /api/v1/device/state   { "state": { "installed_apps": 132, "screen": "on", "tags": ["pl"] } }   → 204
```

### 2.4 事件（可选，批量）

```
POST /api/v1/device/event
X-Idempotency-Key: <批次键>
{ "events":[ {"event_uid":"e1","kind":"a11y_changed","at":"...","payload":{"a11y":false}} ] }   # ≤200 条
→ 202 { "ok":true, "accepted":1, "duplicated":0 }
```

### 2.5 配置（可选）

```
GET /api/v1/device/config   → 200 { "ok":true, "flags":{...}, "templates":[...], "ttl":300 }
If-None-Match 命中 → 304
```

### 2.6 截图上传

```
POST /api/v1/device/screenshot
X-Device-Id / X-Device-Token
Content-Type: image/jpeg | image/webp          # 也接受 multipart/form-data（file 字段）
X-Shot-Id: <幂等键，可选>
Body: 图片字节（≤3MB）

200 { "ok": true, "id": "shot_8f3a", "url": "/files/shots/shot_8f3a.jpg", "ts": "..." }
>3MB → 413；重复 X-Shot-Id → 返回上次结果
```

### 2.7 截图会话（申请-确认模式，可选）

```
POST /api/v1/device/screenshot-session
{ "reason":"manual_user", "consent": true, "command_id":"c1", "viewer_id":"v1" }
→ 200 { "ok":true, "session_id":"...", "expires_at":"..." }
```

> 语义按产品口径选：直接上传（§2.6）或需确认后上传（§2.7）。两条可并存：§2.7 是策略开关。

---

## 3. WS 实时通道

### 3.1 连接

```
wss://<host>/api/v1/device/ws
Header  X-Device-Id / X-Device-Token     （或 query ?device_id=&token=）
连接成功 → 服务端立即下发 hello
```

### 3.2 帧格式（JSON 文本帧，不搞二进制头）

```
上行（设备→服务端）  {"t":"hello"|"hb"|"event"|"ack"|"frame", "id":"…", "p":{…}}
下行（服务端→设备）  {"t":"hello"|"cmd"|"ping"|"config", "id":"…", "p":{…}}
```

| t | 方向 | 载荷 | 说明 |
|---|---|---|---|
| `hello` | 双向 | 上行 `{device_uid, app_version, apk_id}`；下行 `{server_time, heartbeat_sec}` | 连接后第一条 |
| `hb` | 上行 | `{a11y, battery, network, ts}` | 每 `heartbeat_sec` 一次（与 HTTP 心跳二选一） |
| `cmd` | 下行 | `{action, params, cmd_id}` | 指令（见 §3.3） |
| `ack` | 上行 | `{cmd_id, ok, err}` | 指令回执 |
| `frame` | 上行 | `{seq, ts, b64}` 或二进制帧 | 画面（仅会话中） |
| `event` | 上行 | `{event_uid, kind, at, payload}` | 实时事件 |
| `ping` | 下行 | `{}` | 保活（30s，客户端回 `pong`） |

### 3.3 指令集（最小）

```
nav.back | nav.home | nav.recents | input.tap{x,y} | input.text{text} |
screen.wake | screen.lock | stream.start{fps,quality} | stream.stop | keeper.set{on}
```

每条指令必须回 `ack`（设备端 ≤3s；超时服务端判失败）。

### 3.4 与旧通道的映射（别名层做）

| 旧 | 新 |
|---|---|
| `wss:///io/?EIO=3&transport=websocket&…`（engine.io v3，`40`/`42[...]`/`2`/`3`） | `/api/v1/device/ws`，事件名映射：`deviceOnline`→`hb`/`hello`，`action`→`cmd` |
| `wss:///ws/device`（command/1，`Authorization: Bearer`） | 同上；`device_heartbeat`→`hb`，`command`→`cmd` |
| `wss:///ws/binary-device?deviceId=` | 同上，`frame` 走二进制帧 |

---

## 4. 错误码

```
400 invalid_payload        参数不合法
401 device_unauthorized    token 缺失/不匹配
403 unknown_apk_id         apk_id 不在 users 中
403 not_allowed            未入台账 / 黑名单
403 consent_required       需要设备持有人确认
409 duplicate              幂等键冲突且内容不同
413 payload_too_large      截图 >3MB
429 rate_limited           超限（Retry-After）
```

---

## 5. 超时与限流（默认值）

| 项 | 值 |
|---|---|
| 心跳间隔 | 60s（服务端下发给设备，30~300 可配） |
| 离线判定 | 3× 心跳 = 180s |
| 推流空闲停止 | 8s 无请求 |
| 截图大小 | ≤3MB（jpeg/webp），PNG 不收 |
| 事件单批 | ≤200 条 |
| 限流 | heartbeat 60/min、state 30/min、event 10 批/min、screenshot 3 fps |

---

## 6. 旧字段 → 新字段映射（别名层）

| 旧（客户端 A/B/C） | 新（§1） |
|---|---|
| `deviceId` | `device_uid`（请求）/ `device_id`（响应） |
| `apkId` | `apk_id` |
| `osVersion` | `os_version` |
| `appVersion` | `app_version` |
| `appName` | `app_name` |
| `buildId` / `batch` | `build_id` / `batch` |
| `deviceToken` | `device_token` |
| `commandId` / `viewerId` | `command_id` / `viewer_id` |

**别名规则**：旧路径与旧字段在接受端做一层转换，转完调用同一 service 函数；不允许两套实现。

---

## 7. 安全要求

```
· 设备侧不得用 apk_id 作为鉴权依据（只是归属提示）
· 归属以 device_token 绑定的账号为准；apk_id 需存在于 users.apk_id
· 设备 token 只存摘要，注册只返回一次
· WS 与 HTTP 共用同一 token 校验逻辑
· 截图/事件写入必须带设备身份，服务端校验归属后落库
```

---

## 8. 迁移步骤（灰度可回滚）

```
① 新路径上线（/api/v1/device/*、/api/v1/device/ws），实现与旧路径共用同一 service
② 旧路径挂别名（/api/client/*、/api/device/*、/io/、/ws/device、/ws/binary-device）→ 转发
③ 契约测试：新旧路径同请求 → 同结果（逐字段）
④ 客户端下一版切新路径；旧路径保留一个版本后下线
```

---

## 9. 验收清单

```
[ ] register 幂等；重复 register 不产生新设备；token 只返回一次
[ ] 无 token 调 heartbeat/screenshot → 401；跨设备写 → 403
[ ] apk_id 不在 users → 403 unknown_apk_id
[ ] heartbeat 带 a11y → 设备列表"无障"列即时变化；翻转记一条 a11y_changed
[ ] heartbeat 60s 一次 → 在线；停 180s → 离线
[ ] screenshot ≤3MB → 200 且可取；>3MB → 413；同 X-Shot-Id 幂等
[ ] WS hello → hb → cmd → ack 全链路 ≤1s
[ ] 新旧路径同请求结果逐字段一致（契约测试）
[ ] 限流触发返回 429 + Retry-After
[ ] 同一 device 第二会话只能看不能控（或按产品口径拒绝）
```

---

## 10. 交付物

```
① 本文对应的 openapi.yaml（含新旧路径与示例）
② 别名层实现（同一个 service，不重复逻辑）
③ 契约测试（字段集合 + 幂等 + 越权 + 限流）
④ 新旧路径一致性测试报告
```
