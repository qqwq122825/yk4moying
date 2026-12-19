# 设备侧最小协议（上线 / 无障碍状态 / 截图）

> 目标：**尽量简单**。5 个接口、2 个请求头、1 种返回格式。
> 不上长连接、不做分片、不做加密信封；能一个 POST 说完的绝不用两个。

---

## 0. 约定（所有接口通用）

```
Base            https://<host>/api/v1
Content-Type    application/json（截图除外）
鉴权            注册时拿到的两个值，之后每个请求都带：
                  X-Device-Id:     <uuid>
                  X-Device-Token:  <64位hex>        （只在此处明文出现一次）
返回            成功：HTTP 2xx + {"ok":true, ...}
                失败：HTTP 4xx/5xx + {"ok":false,"error":{"code":"...","message":"..."}}
时间            一律 UTC，ISO-8601 字符串（"2026-11-20T05:31:00Z"）
幂等            带 X-Idempotency-Key（可选，24 小时内重复视为同一次）
```

**只有 2 个标识**：`device_uid`（设备自己生成的稳定串）与 `device_id`（服务端发的 uuid）。
不要再引入 session、channel、ticket 这些中间概念 —— 首期用不到。

---

## 1. 设备上线（注册，幂等）

```
POST /api/v1/device/register
Content-Type: application/json

{
  "device_uid": "9f2c1e7ab34d5c60",     // 客户端生成，8~64 位 [A-Za-z0-9_-]
  "model": "SM-G981V",
  "os": "Android 13",
  "app_version": "4.9"
}
```

```json
200 {
  "ok": true,
  "device_id": "0b7f1a1c-9d2e-4c11-8f77-2f3a9d1e6b21",
  "device_token": "dt_3f9c...（64 hex）",
  "heartbeat_sec": 60
}
```

规则：

```
· 同一 device_uid 重复调用 → 返回同一个 device_id（token 不重复下发，可用「重置凭证」接口）
· 设备未在台账登记 / 在黑名单 → 403  {"code":"not_allowed"}
· 服务端只存 token 的不可逆摘要
```

---

## 2. 心跳 + 无障碍状态（一个接口搞定）

```
POST /api/v1/device/heartbeat          默认 60s 一次（服务端用 heartbeat_sec 下发给设备）
X-Device-Id / X-Device-Token
Content-Type: application/json

{
  "a11y": true,                          // ★ 无障碍服务是否开启（true/false）
  "a11y_at": "2026-11-20T05:30:58Z",     // 该状态最后一次变化的时间（可选）
  "battery": 87,
  "charging": true,
  "network": "wifi",                     // wifi|mobile|none
  "screen_on": false,
  "app_version": "4.9",
  "ts": "2026-11-20T05:31:00Z"
}
```

```
204 No Content
```

**这就是"上传无障碍状态"的全部**：不再单独开接口，也不做上报队列。
服务端规则：

```
· 收到心跳 → 在线（3 个周期无心跳判离线，默认 180s）
· a11y 由 true→false 或 false→true → 记一条事件（便于面板看"谁关了无障碍"）
· 心跳本身不落库（只更新在线态）；每 5 分钟批量刷一次 last_seen 即可
```

---

## 3. 截图上传

**方式 A（推荐）：二进制直传，一次一个请求**

```
POST /api/v1/device/screenshot?session=<可选会话id>&viewer=<可选观察者>
X-Device-Id / X-Device-Token
Content-Type: image/jpeg        （也接受 image/webp / image/png）
X-Shot-Id: <可选，幂等键>
Body: 图片二进制（≤ 3 MB）

200 { "ok": true, "id": "shot_8f3a", "url": "/files/shots/shot_8f3a.jpg", "ts": "..." }
```

**方式 B（批量，可选）**：`POST /api/v1/device/screenshot/batch`，`multipart/form-data`，每部分等价一张。
首期只做 A 即可。

规则：

```
· 服务端先查 Content-Length，> 3MB 直接 413
· 落对象存储，库里只存 id/路径/时间/设备；同 X-Shot-Id 重复上传返回上次结果
· 截图请求可带 session 时，服务端把它挂到该次远程会话上（用于会话回放/留痕）
· 无人观看时不传（客户端只在被要求或会话中才截图）
```

---

## 4. 事件（可选，先留接口）

```
POST /api/v1/device/event
X-Device-Id / X-Device-Token
X-Idempotency-Key: <批次幂等键>
{ "events": [ { "event_uid": "e1", "kind": "a11y_changed",
                "at": "2026-11-20T05:31:00Z", "payload": {"a11y": false} } ] }   // 单批 ≤ 200

202 { "ok": true, "accepted": 1, "duplicated": 0 }
```

---

## 5. 配置 / 指令（可选）

```
GET  /api/v1/device/config     → 200 { "ok":true, "flags":{...}, "ttl":300 }   （支持 If-None-Match → 304）
GET  /api/v1/device/commands   → 200 { "ok":true, "cmds":[ {"id":"c1","action":"nav.home","params":{}} ] }
POST /api/v1/device/commands/ack { "id":"c1", "ok":true }
```

> 首期如果不需要远程指令，这三个可以先不做；**设备上线 + 心跳(含无障碍) + 截图** 三条必须做。

---

## 6. 一张表看完

| 接口 | 方法 | 干什么 | 必做 |
|---|---|---|---|
| `/device/register` | POST | 设备上线，拿 device_id + token | ✅ |
| `/device/heartbeat` | POST | 心跳 + 无障碍状态（`a11y`） | ✅ |
| `/device/screenshot` | POST | 传一张截图（二进制） | ✅ |
| `/device/event` | POST | 批量事件 | 可选 |
| `/device/config` | GET | 拉配置（ETag） | 可选 |
| `/device/commands` | GET/POST | 取指令 / 回执 | 可选 |

---

## 7. 服务端最小落库（够用就行）

```
devices(id uuid pk, device_uid text unique, token_hash text,
        model text, os text, app_version text,
        online bool, a11y bool, a11y_at timestamptz,
        battery int, network text, last_seen_at timestamptz,
        created_at timestamptz)
shots(id text pk, device_id uuid, session text, path text, ts timestamptz, bytes int)
events(id bigserial, device_id uuid, event_uid text, kind text, at timestamptz, payload jsonb,
       unique(device_id, event_uid))
```

在线态也可以只放内存/缓存（`online:{device_id}` TTL=180s），`online` 列只是给查询用的冗余。

---

## 8. 客户端侧最简实现（伪代码）

```kotlin
// 上线
val reg = post("/device/register", mapOf("device_uid" to uid, "model" to MODEL, "os" to OS, "app_version" to VER))
save(reg.device_id, reg.device_token, reg.heartbeat_sec)

// 心跳（含无障碍）
every(heartbeatSec * 1000) {
    if (!authorized) return           // 用户没同意授权就不上报
    post("/device/heartbeat", headers(did, tok), mapOf(
        "a11y" to a11yEnabled(), "battery" to battery(), "charging" to charging(),
        "network" to network(), "screen_on" to screenOn(), "app_version" to VER, "ts" to nowIso()))
}

// 截图（被要求时）
fun shot(bytes: ByteArray) {
    postRaw("/device/screenshot", headers(did, tok), "image/jpeg", bytes)
}
```

---

## 9. 验收（三条线）

```
[ ] register 幂等：同 device_uid 两次 → 同一 device_id
[ ] 无 token 调 heartbeat / screenshot → 401；跨设备写 → 403
[ ] heartbeat 60s 一次 → 面板 30s 内看到在线；停 180s → 变离线
[ ] 关掉无障碍后下一个心跳 a11y=false，面板状态跟着变（并记一条事件）
[ ] 截图上传 ≤3MB 成功并能在面板取到；>3MB 返回 413
```
