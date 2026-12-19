# 架构师任务：底层架构 + 扩展口（不谈业务）

## 定位

```
架构师：只做底层架构与性能——干净的工程骨架、并发模型、连接层、存储访问层、
       任务调度、可观测、扩展点。视角只有"快 / 稳 / 干净 / 可扩展"。
业务：  不写。留一个模块口子，后面由实现方按模块挂进来。
```

## 要交付的

### 1. Go 工程骨架

```
cmd/api  cmd/ws  cmd/worker       三个二进制，独立启动
internal/
  platform/   配置、日志、指标、健康检查、迁移运行器
  conn/       WS 连接层（帧读写、心跳、背压、超时、连接池/复用）
  store/      pgx 连接池 + Redis 客户端封装（只给接口，不实现业务 SQL）
  queue/      任务队列 + worker 池（超时 / 重试 / 取消 / 并发上限）
  module/     业务模块注册口（见 §3）
  app/        装配层（依赖注入、生命周期、优雅退出）
pkg/          对外可复用的小工具
```

要求：`platform` 不依赖业务；`module` 只定接口；不留 TODO 式的空函数。

### 2. 连接层（性能核心）

```
· 每连接一个 goroutine 的读写模型（不要每连接两线程/每帧锁）
· 写路径：带缓冲 channel + 单写者，队列满时按策略丢帧（保最新）
· 读路径：固定读缓冲 + 复用（sync.Pool），零拷贝能做的做掉
· 心跳：连接级 ping/pong 与业务心跳分离；超时踢连接
· 优雅关闭：先停止接新连接 → 排空 → 退出；conn 计数指标
· 基准：单机 4 核 ≥ 2 万并发连接、10 万 QPS 小消息，内存/连接 ≤ 20KB
```

### 3. 扩展点（给业务留的口子）

```go
// internal/module/module.go
type Module interface {
    Name() string
    Routes(r Router)              // 挂 HTTP 路由（api 二进制用）
    OnWSConnect(c Conn)           // 连接建立回调（ws 二进制用）
    OnWSMessage(c Conn, m Frame)  // 上行帧分发
    Commands() []string           // 该模块关心的指令名（ws 下行路由）
    Jobs() []JobSpec              // 该模块注册的后台任务
}

// 注册即生效：main 里 import 模块 → 自动挂载
func Register(m Module)
```

要求：

```
· 新增一个业务模块 = 新建 internal/module/<name>/ 实现 Module + 一行 Register
· 模块之间不互相 import；共享能力通过 platform/ 提供
· 框架不认识"设备/用户/指令"等词——这些是模块自己的事
· 给 1 个 demo 模块（如 echo / ping）演示如何挂载，并带测试
```

### 4. 横切能力

```
config    环境变量 + 文件，热加载可选
logging   结构化（slog/zap），带 request_id / conn_id
metrics   Prometheus 文本：连接数、消息速率、队列深度、延迟分位
health    /healthz（进程） /readyz（依赖可用）
migrate   启动参数或子命令，可重复执行
shutdown  SIGTERM 优雅退出（先摘流量再排空）
```

### 5. 压测与基准（交付物之一）

```
· 设备模拟器（可配置连接数 / 消息速率），独立小工具
· 基准报告：并发连接、消息吞吐、P50/P95/P99、内存、CPU 占用
· 给出门槛：单机 4 核 2 万连接 / 10 万 QPS / P99 < 50ms（可按实测调整并说明）
```

## 不需要做的（留给实现方）

```
业务语义（设备/用户/页面/权限模型/配额…）
协议字段的业务含义（框架只需能按指令名路由到模块）
前端页面、UI、测试数据
```

## 验收

```
[ ] 三个二进制能独立起，能优雅退出
[ ] demo 模块挂载成功：HTTP 一条路由 + WS 一条指令 + 一个 Job
[ ] 连接层基准跑够：2 万并发连接 / 10 万 QPS / P99 达标
[ ] 指标与健康检查可被 Prometheus 抓到
[ ] 模块之间零耦合（import 检查）
```
