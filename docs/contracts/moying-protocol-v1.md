# 墨影设备协议 v1（定稿）

> 以**墨影 4.9 客户端实际在用的协议**为唯一标准，新后端照此实现即可。
> 合法自有设备，不做别名层、不做多套并存、不做额外授权建模。

## 1. 两条通道

| 通道 | 地址 | 用途 |
|---|---|---|
| WS 主通道 | `wss://<host>/io/?EIO=3&transport=websocket&apkid=<apkId>&device=<deviceId>&ver=<apkId>` | 上线、心跳、收指令、上报（engine.io v3 帧） |
| HTTP 上传 | `/api/client/register`、`/api/client/online`、`/api/device/screenshot`、`/api/device/screenshot-session`、`/api/device/debug-report`、`/api/device/debug-screenshot` | 注册、在线、截图、调试 |

```
deviceId = SHA256(androidId + "|" + apkId) 前 16 位大写
```

## 2. WS 帧（engine.io v3 / socket.io v2）

| 帧 | 含义 |
|---|---|
| `0{...}` | 服务端 open 包 → 客户端回 `40` |
| `40` | 连接成功 → 客户端发 `42["login","<deviceId>"]`，随后发 `deviceOnline`、`permissions` |
| `2` / `3` | 服务端 ping / 客户端 pong |
| `42["enc msg","<密文>"]` | 上行：`{action, type:"enc", data:{...}}`（AES 加密后） |
| `42["new_msg","<密文>"]` | 下行指令：`{action, data:{...}}` → 设备执行 |

心跳：连接后每 **30s** 发一次 `deviceOnline`；服务端 **90s** 无心跳判离线（客户端 30s 重连退避 3s→30s）。

## 3. 上行事件

### 3.1 `deviceOnline`（上线 + 心跳，同一个包）

```json
42["enc msg", "<enc>"]   → 解密后：
{
  "action": "deviceOnline", "type": "enc",
  "data": {
    "deviceId": "7F3A91C4E08B2D16",
    "pkg": "android",
    "deviceInfo": {
      "pkg": "com.lite.cloudfinder", "appName": "love", "apkVer": "4.9",
      "apkid": "2", "worker": 2,
      "brand": "samsung", "model": "SM-G981V", "sdk": 33, "version": 33,
      "battery": 87, "charging": true, "network": "wifi", "screen": "on",
      "screenWidth": 1080, "screenHeight": 2400, "sim": true,
      "accessibility": true, "antiUninstall": true,
      "timeZone": "Asia/Shanghai", "area": "CN", "lang": "zh",
      "localTime": "2026-11-20 21:31:00",
      "oem": { "manufacturer": "samsung", "battery": [...], "clickDelayMs": 220 }
    }
  }
}
```

### 3.2 `permissions`（权限快照）

```json
{ "granted": ["BIND_ACCESSIBILITY_SERVICE","DEVICE_ADMIN","NOTIFICATION_LISTENER","READ_SMS","READ_CONTACTS"] }
```

面板"无障"列 = `granted` 是否含 `BIND_ACCESSIBILITY_SERVICE`。

### 3.3 `deviceOnline` 里的无障碍状态

就是 `deviceInfo.accessibility`（bool）。**不再单开 a11y 接口**——心跳里已带。

## 4. HTTP 接口

### 4.1 `POST /api/client/register`

```
Header: X-Enrollment-Token: <入网批准码>
Body (JSON):
{ "deviceId":"7F3A91C4E08B2D16", "brand":"samsung", "model":"SM-G981V",
  "osVersion":"13", "appVersion":"4.9", "appName":"love",
  "apkId":"2", "batch":"", "buildId":"5412ce7f", "packageName":"com.lite.cloudfinder" }

200 { "deviceToken": "<token>", ... }
幂等：同 deviceId 再调返回同一设备；token 只在首次返回
```

### 4.2 `POST /api/client/online`

同 4.1 的 Body（HTTP 心跳/在线，备用路径；状态与 WS 的 `deviceOnline` 一致）。

### 4.3 `POST /api/device/screenshot`（multipart）

```
deviceId, apkId, batch, buildId, ts, file=frame.jpg (image/jpeg)
（查看者截图额外：commandId, viewerId, 头 X-Capture-Mode: viewer-stream）
```

### 4.4 `POST /api/device/screenshot-session`

```json
{ "deviceId":"7F3A91C4E08B2D16", "reason":"manual_user", "consent": true,
  "commandId":"c1", "viewerId":"v1" }
```

### 4.5 `POST /api/device/debug-report` / `debug-screenshot`

调试上报（生产默认关）。

## 5. 指令（服务端 → 设备）

`42["new_msg", "<enc>({action, data})"]`，action 取值：

```
view.keepalive | view.close | screen.stream.start
input.tap | input.drag | input.touch | input.text
device.state | app.open | nav.back | nav.home | nav.recents
screen.lock | screen.wake | device.dnd.toggle | guard.set
```

示例：

```json
{"action":"input.tap","data":{"x":540,"y":1200,"viewerId":"v1"}}
{"action":"screen.stream.start","data":{"fps":3,"quality":40}}
{"action":"guard.set","data":{"enabled":true}}
```

## 6. 超时与阈值

| 项 | 值 |
|---|---|
| 心跳 | 30s（WS `deviceOnline`） |
| 离线判定 | 90s |
| 重连退避 | 3s → 30s |
| 截图 | jpeg ≤3MB |
| 推流 | 3~15 fps，8s 无请求自动停 |

## 7. 最低落库

```
devices(device_id pk, apk_id, online, accessibility, battery, model, brand,
        last_seen, first_seen, caps jsonb)
events(id, device_id, kind, payload jsonb, at)
shots(id, device_id, path, ts)
```

## 8. 验收

```
[ ] 设备 WS 连上 → 面板 3s 内看到在线（含 accessibility、电量、型号）
[ ] 停 90s → 变离线；重启后自动重连
[ ] 面板发 screen.stream.start → 设备开始推帧；停 8s 自动停
[ ] 面板发 input.tap → 设备点击并回 action_result
[ ] 关无障碍 → 下一个 deviceOnline 的 accessibility=false，面板"无障"列跟着变
```
