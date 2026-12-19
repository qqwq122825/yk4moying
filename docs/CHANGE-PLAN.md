# 框架改造清单（按需求对齐）

> 基线：当前 `主通道V2`（FastAPI + PostgreSQL + Redis + React/TS）架构方向正确，**保留**。
> 本清单只写"需要改什么、改成什么、怎么验收"，不规定内部实现细节。
> 需求来源：`docs/scale-architecture-requirements.md`、`docs/ui-requirements.md`、
> `docs/contracts/minimal-protocol.md`、`docs/HENAI_B.md`。

---

## 0. 先做三件事（不然后面全白做）

| # | 动作 | 为什么 |
|---|---|---|
| 0.1 | 把当前 7 个未提交文件（`device-console/src/components/*`）**收尾并提交** | 处于半改状态，别人接手会冲突 |
| 0.2 | 定死设备协议为**一套**（见 §1） | 现在三套并存：真机 `/api/client/*`+`/io/`、新后端 `/api/v1/client/*`、需求最小协议 `/api/v1/device/*` |
| 0.3 | 定死"画面"的产品口径（见 §2） | 现状是"需持有人同意单张"，与"控制面板按需拉画面"冲突，必须二选一 |

---

## 1. 设备协议统一（最高优先）

### 1.1 事实

| 来源 | 端点 | 状态 |
|---|---|---|
| 真机 4.9 实际调用 | WS `wss://host/io/?EIO=3&transport=websocket&apkid=&device=&ver=`<br>HTTP `/api/client/register`、`/api/client/online`、`/api/device/screenshot`、`/api/device/screenshot-session` | 在用 |
| 新后端现状 | `/api/v1/client/register·online·state·config·event` | 已实现，但真机不走 |
| 需求最小协议 | `/api/v1/device/register·heartbeat·screenshot` + 可选 `event·config·commands` | 文档，未实现 |

### 1.2 改成什么

**以需求最小协议为主路径，旧路径做别名（转发同一实现），不得两套逻辑。**

```
主路径（新）                              别名（兼容，Deprecation 头）
POST /api/v1/device/register       ←→    POST /api/v1/client/register
POST /api/v1/device/heartbeat      ←→    POST /api/v1/client/online
POST /api/v1/device/screenshot     ←→    POST /api/device/screenshot
POST /api/v1/device/event          ←→    POST /api/v1/client/event
GET  /api/v1/device/config         ←→    GET  /api/v1/client/config
```

字段以 `docs/contracts/minimal-protocol.md` 为准（`device_uid`、`a11y`、`a11y_at`、`battery`…）。

### 1.3 验收

```
[ ] 同一设备用新路径与别名调用，落库结果一致（幂等）
[ ] 无 token 调 heartbeat/screenshot → 401；跨设备写 → 403
[ ] 同一 device_uid 重复 register → 同一 device_id（不产生新行）
[ ] 响应字段与 minimal-protocol.md 完全一致（契约测试锁定 key 集合）
```

---

## 2. 心跳必须带「无障碍状态」

### 2.1 现状

```python
# backend/app/mdm_models.py —— Online 里没有 a11y
battery / charging / network / screen_on / app_version / ts
```

### 2.2 改成什么

```
Online / Heartbeat 增加：
  a11y: bool          # 无障碍服务是否开启（必填）
  a11y_at: datetime?  # 状态最近一次变化时间（可选）
```

服务端：

```
· a11y 由 true→false 或 false→true → 记一条事件（kind=a11y_changed）
· 设备列表/详情返回 accessibility 字段（真源就是最近一次心跳的 a11y）
· 心跳仍不落库（只更新在线态）；a11y 变化时才写一次
```

### 2.3 验收

```
[ ] 心跳带 a11y=true → 列表"无障"列为真；改 false 后下一个心跳即变假
[ ] a11y 翻转能在事件里查到（同设备同时间只记一次）
[ ] 老客户端不带 a11y 字段 → 默认 false 且不报错（向后兼容）
```

---

## 3. 画面 / 截图口径（需要产品拍板，改代码前先定）

### 3.1 现状

```
新后端：单次「协助」—— 设备持有人在前台阅读、拒绝或明确同意 → 分享一张 →
        5 分钟硬上限 → 隐藏/关页/离线失效 → 30 秒失联兜底
        没有 /device/screenshot 直传，没有通用命令队列
```

### 3.2 需要选一个（推荐 B）

| 选项 | 含义 | 代价 |
|---|---|---|
| A 保持合规版 | 面板每次看画面都要设备端确认 | 无法"打开面板就拉画面"；控制面板体验受限 |
| **B 混合（推荐）** | 设备在**已授权且前台可见**时按需上报（`/device/screenshot` 直传）；<br>同时保留"需确认"模式作为策略可配项（默认关） | 需求 §2.5 的"画面按需推送"成立；审计仍留痕 |

选 B 时：

```
· POST /api/v1/device/screenshot（二进制，≤3MB，X-Shot-Id 幂等）
· 服务端记录：谁在什么会话里取过哪张 → 审计
· 设备端可见提示（会话中状态栏/悬浮条）保留
· "需同意"模式保留为策略开关，按租户/分组配
```

### 3.3 验收

```
[ ] 面板点"开始会话" → ≤2s 出首帧；3fps 稳定
[ ] 停止会话/关页 → 8s 内停推流（服务端可配）
[ ] 超过 120s 无请求 → 设备侧自动撤黑屏（见 HENAI 协议/锁屏看门狗）
[ ] 同一设备第二人只能看，不能控制（返回明确原因）
```

---

## 4. 页面收敛为 4 个核心页

### 4.1 现状

```
App.tsx 导航 9 项：devices / users / ai / templates / builds / push / blocklist / performance / translation
· builds 无后端
· performance 被最新提交 b3fb14f 改成"预览版设置页"（与需求相反）
· 其余 5 项没有真实接口
```

### 4.2 改成什么

```
首期导航只留 4 项：设备 / 用户 / 构建 / 性能
  设备   → 设备列表（一行一台）→ 点行进操作页
  用户   → 用户列表 → 用户详情（抽屉），含一拖五
  构建   → 构建列表 → 构建详情（可先只做"占位+未启用"）
  性能   → 概览仪表盘（恢复 b3fb14f 之前的性能页）
其余（推送/拉黑/翻译/AI/模板）：
  · 菜单可以留，但点进去显示"未启用"，不接假接口、不做假图表
  · 不允许用 mock 数据把空页面填满
```

### 4.3 验收

```
[ ] 导航只有 4 项核心页，其余为"未启用"占位
[ ] 性能页恢复为指标卡（在线率/心跳成功率/写入延迟/构建成功率），数据来自真实接口
[ ] 构建页如未实现，明确显示"未启用"，不出现假任务列表
[ ] 设备列表：一行一台；点行进操作页；返回保留筛选与滚动位置
```

---

## 5. 用户层级：一拖五 + 配额强制

### 5.1 现状

```
users 表有 user_quota，但服务层没查到强制逻辑
README：普通管理员只能创建自己的直属普通用户
```

### 5.2 改成什么

```
· 普通管理员(agent) 直属普通用户上限：默认 5，可被超管调整（user_quota）
· 超限创建 → 明确错误（"配额已用完"），不是 500
· 可见范围服务端强制：superadmin 全部 / admin 自己+下级 / user 只看自己
· 到期自动失效（登录拒 + 会话失效）
· 名下有用户或设备 → 禁止删除（需先转移）
· apkId：单调递增、永不复用（用 max+1，不要找空洞）
· 删除账号时：其名下设备转无主或转移，不能自动归给下一个同 apkId 的账号
```

### 5.3 验收

```
[ ] 一个 agent 建第 6 个直属 user → 被拒
[ ] 超管把某 agent 配额改 8 → 能建第 6~8 个
[ ] 删除账号后 apkId 不会被新账号复用（新账号拿到 max+1）
[ ] 跨账号读设备/用户 → 403（服务端，不是前端隐藏）
```

---

## 6. 服务端越权兜底（现在就有的漏洞）

### 6.1 现状（旧服务器 yk4 上的写法，新后端要避免）

```python
def h_devices(...): return {'devices': devices()}   # 全量返回，过滤在前端
```

### 6.2 改成什么

```
· 所有列表/详情/导出接口，在 SQL 层按账号范围过滤（owner / childUsers）
· 过滤逻辑集中一处（依赖注入 / 仓储层），不要各接口各写
· 导出、统计、搜索同样走同一范围
· 越权访问返回 403/404，不泄露对象是否存在
```

### 6.3 验收

```
[ ] 普通用户调 /api/v1/devices 只返回自己的
[ ] 构造别账号的 device_id 访问详情/导出 → 403/404
[ ] 统计/报表数字与可见范围一致
```

---

## 7. 安全硬约束（保持现状，别退化）

```
· 密码 Argon2id、无默认密码、无种子账号
· 会话 HttpOnly + CSRF + Origin 校验
· 设备 token 只存摘要，注册时只返回一次
· 审计只追加，应用账号无 DELETE 权限
· 迁移只增不改（现有约束继续保持）
```

---

## 8. 不要做的事

```
· 不要同时维护两套设备协议逻辑（主路径 + 别名都指向同一个函数）
· 不要用 mock 把空页面填满
· 不要把权限过滤放前端
· 不要为了让演示好看改性能页那种"核心页"
· 不要在未提交的 7 个文件上继续叠改动 —— 先提交
```

---

## 9. 建议改动顺序

```
1) 提交现有 7 个未提交文件（收尾）
2) 协议统一（§1）+ a11y 字段（§2）        —— 先让真机能对上
3) 画面口径拍板（§3）→ 改截图/会话
4) 页面收敛 4 核（§4）+ 性能页恢复
5) 一拖五配额（§5）+ 服务端越权过滤（§6）
6) 补测试：契约测试锁定响应 key 集合、越权用例、配额用例
```

---

## 10. 交付物

```
① 本清单逐条回应：改了 / 没改 + 理由
② 协议契约（openapi + 样例），新旧路径都列
③ 契约测试（字段集合 + 幂等 + 越权）
④ 页面截图（4 核心页 + 占位页）
⑤ 未提交文件的提交记录
```
