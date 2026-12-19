# 架构师任务：底层架构 + 可挂载的扩展面

> 只讲架构、性能、本地可复现环境与**扩展契约**；业务不在本文范围。
> 但扩展契约必须**足够**：业务方拿到骨架后，只写 Module 就能把功能接上，不需要回头改框架。

## 1. 工程骨架

```
cmd/api  cmd/ws  cmd/worker  cmd/sim
internal/platform    配置 / 结构化日志 / 指标 / 健康检查 / 迁移运行器 / 优雅退出
internal/conn        WS 连接层（读/写模型、心跳、背压、超时、连接计数）
internal/store       PG 连接池 + Redis 客户端封装
internal/queue       任务调度 + worker 池（超时 / 重试 / 取消 / 并发上限）
internal/module      扩展口（见 §2）
internal/app         装配与生命周期
pkg/wire             帧工具（仅框架自用）
```

## 2. 扩展契约（最核心的一节）

业务方只实现 `Module`，一行注册即挂载：

```go
type Module interface {
    Name() string
    Init(deps Deps) error                  // 注入依赖：PG/Redis/配置/日志/指标
    Routes(r Router)                       // HTTP：任意 method+path，含中间件
    Workers() []Worker                     // 后台：循环任务 / 队列消费者
    Migrations() []Migration               // 模块自己的迁移（可重入，按 Name 命名空间）
}
```

### 2.1 Router（HTTP 侧要够用）

```go
type Router interface {
    HandleFunc(pattern string, h http.HandlerFunc)     // 支持 "POST /a/{id}" 形式的模式
    Use(mw func(http.Handler) http.Handler)            // 模块级中间件（鉴权头解析等）
    Group(prefix string) Router
}
```

要求：不强制统一的请求/响应信封（模块自己决定 body）；能拿到 `*http.Request` 原始上下文。

### 2.2 WS 侧（必须允许**模块自定义协议**）

关键：框架的 WS 层**不能锁死**成某一种帧格式（现有 `pkg/wire` 是二进制 `name\npayload` 且 ≤4096，**这只当框架自用，不要限制模块**）。模块需要：

```go
type WS interface {
    // 在指定路径上接管升级（模块自己决定 URL 参数怎么取、怎么鉴权）
    Upgrade(pattern string, cfg WSConfig, h WSHooks)
}

type WSConfig struct {
    MaxFrameBytes int64        // 模块可设，例如 64KB / 1MB（大帧走独立路径）
    TextFrames    bool         // 是否允许文本帧（engine.io 这类协议需要）
    ReadTimeout   time.Duration
    Heartbeat     time.Duration
}

type WSHooks struct {
    OnConnect func(c Conn)                 // 连接建立（此时给模块一个可写句柄）
    OnText    func(c Conn, data []byte)    // 文本帧（零拷贝，回调内有效）
    OnBinary  func(c Conn, data []byte)    // 二进制帧
    OnClose   func(c Conn, err error)
}

type Conn interface {
    ID() string
    SendText(data []byte) error      // 写文本帧（有界队列，满时丢旧）
    SendBinary(data []byte) error
    Close(code int, reason string) error
    RemoteAddr() string
    Context() context.Context        // 连接存活期 ctx（取消即断开）
}
```

要求：
```
· 一个模块可以同时挂多个 WS 路径，各自 WSConfig（帧类型/上限/心跳独立）
· 回调不得阻塞；回调里能拿到的 Conn 可以存起来（模块自己维护 per-conn 状态）
· 连接断开要回调 OnClose（模块清理状态）
· 模块可以从 WSConfig 之外自己读 query/header（Upgrade 给 *http.Request）
```

### 2.3 Deps（模块拿得到东西）

```go
type Deps struct {
    Config  func(module, key string) string       // 读模块自己的配置段
    PG      *pgxpool.Pool                          // 直接可用（模块自己写 SQL）
    Redis   *redis.Client
    Logger  *slog.Logger
    Metrics func(name string) Counter             // 模块自注册指标
}
```

要求：`PG/Redis` 直接给到（不要包一层只能调业务方不认识的方法）；连接池参数由 framework 配置、模块共享。

### 2.4 Workers（后台任务）

```go
type Worker interface {
    Name() string
    Every() time.Duration          // 固定周期；0 表示常驻消费者
    Timeout() time.Duration        // 单次超时
    Run(ctx context.Context) error // 受 ctx 取消；返回 error 按策略退避重试
}
```

要求：框架负责调度、并发上限、重试退避、panic 捕获、优雅排空；模块只写 `Run`。

### 2.5 Migrations

```
每个模块一个迁移列表，按 module 名做命名空间（如 schema_migrations 里带 module 名）；
可重入、失败回滚、与框架自身迁移统一执行顺序（框架先、模块后）
```

## 3. 本地虚拟环境

```
· 只监听 127.0.0.1（或 Unix socket）；不依赖外网、不依赖真实终端
· 自带 PG + Redis 启动脚本：私有目录、独立端口/schema、随机口令
  （口令不落仓库、不进命令行参数、只从受保护 stdin 读）
· 迁移可重入；重复执行不覆盖既有账号
· 一条命令起三进程；Ctrl+C 优雅排空
· 自带压测模拟器 cmd/sim（并发连接数、消息速率、时长可配）
· 基准脚本 + 原始序列 + 硬件说明入库（verification/）
```

## 4. 性能指标（验收线）

| 项 | 目标 |
|---|---|
| 并发连接（单机 4 核） | ≥ 20,000 |
| 小消息吞吐（批量模式） | ≥ 100,000 msg/s |
| 尾延迟 P99 | ≤ 50 ms |
| 每连接内存增量 | ≤ 20 KB |
| 心跳超时 | pong 超时即断，不积压 |
| 优雅退出 | SIGTERM → 停新连接 → 排空 → 退出 |

连接层要素：

```
每连接一个常驻 goroutine；单写者；写路径有界 channel 满时丢旧帧；
读缓冲 + sync.Pool 复用；心跳与业务分离；全局锁只在建连/断连；
指标：连接数 / 消息速率 / 丢弃 / 排队深度 / 延迟分位
```

## 5. 后续要留的接口（先定接口，实现可后补）

```
多实例：连接归属一致性哈希 + 跨实例转发（Pub/Sub）—— 接口先定
持久任务队列：与内存实现同接口，后端可换（表 / Redis / 外部队列）
对象存储：本地目录 / S3 可换
限流：内存 / 共享存储两种实现
```

## 6. 验收（模块能挂上，且挂得动）

```
[ ] 三个二进制独立起停，优雅退出；/healthz /readyz /metrics 可抓
[ ] demo 模块跑通全部 6 个挂载点：
      HTTP 路由 + 模块中间件 + 自定义 WS 路径（文本帧 + 大帧）+ 每连接状态 +
      后台 Worker（周期任务）+ 模块迁移 + 模块指标
[ ] 框架代码里无业务名词；模块之间零 import（import 检查脚本）
[ ] 基准：2 万连接 / 10 万 msg/s / P99 ≤50ms / ≤20KB per conn
[ ] 本地虚拟环境一条命令起，无需外网、无需真实终端
[ ] 模块自定义 WS 协议不被框架帧格式限制（文本帧、>4KB 帧都能收发）
```

## 7. 不在本文范围

```
业务语义、业务接口、业务数据模型、业务页面 —— 由实现方在 Module 里完成
```
