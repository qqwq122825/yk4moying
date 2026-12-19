# 一句话需求：后端 Go 重写

用 Go（单栈：HTTP API + WS 网关 + Worker 三个二进制）把当前设备管理平台后端重写一遍，接口路径、请求/响应字段、状态码、WS 帧（engine.io v3 `/io/`）、AES/ECB/PKCS5 加密与 key 全部照 `docs/contracts/moying-protocol-v1.md` 一字不改，数据模型与页面范围（设备 / 用户（一拖五，配額默认5）/ 构建 / 性能）按现有仓库现状保持，SQL 用 sqlc + pgx 并全部在 SQL 层按账号范围过滤，心跳/在线态走 Redis TTL 不落库，验收以「旧 Python 服务回放对比（归一化后的业务结果一致）+ 10 万设备 / 1 万在线压测 + 契约/越权/配额测试通过」为准。
