# Mini LLM Inference Gateway

> 第二个作品集项目｜统一大模型接入与推理服务网关  
> 技术主线：Go · MySQL · Redis · SSE · Docker Compose · Kubernetes（进阶）  
> 文档定位：可直接用于立项、开发拆分、仓库 README 扩展和面试复盘的工程设计说明。

---

## 1. 项目摘要

**Mini LLM Inference Gateway** 是一个面向应用开发者的轻量级大模型 API 网关。客户端只调用一套稳定的统一接口；网关负责鉴权、模型路由、供应商协议适配、限流、并发控制、调用计量、流式转发与可观测性。它不训练模型、不实现 GPU 推理引擎，也不试图复刻完整的云平台。

一句话目标：**把不同模型供应商的差异隔离在网关内部，让上游应用以一致、可控、可观测的方式调用模型能力。**

典型请求如下：

```http
POST /v1/chat/completions
Authorization: Bearer gw_xxx
Content-Type: application/json

{
  "model": "primary-chat",
  "messages": [{"role": "user", "content": "解释 Redis 的令牌桶限流"}],
  "stream": true,
  "temperature": 0.4
}
```

调用方不需要知道 `primary-chat` 实际映射到哪家供应商、该供应商的模型 ID、认证方式或返回字段；这些由网关中的模型注册表和 Provider Adapter 处理。

### 1.1 要解决的问题

- 不同供应商的 URL、鉴权方式、参数、错误码、同步/流式格式不同，应用端维护成本高。
- 用户 API Key、模型访问权限、配额、调用量和费用归属需要统一管理。
- 高频鉴权、限流与正在进行的请求需要低延迟控制，不能把所有请求压力放到关系型数据库。
- LLM 请求时长较长，且常有逐 token 输出需求；普通“一次请求、一次完整响应”的 API 模式不够用。
- 运营者需要知道请求量、错误率、首 token 延迟、总延迟、活跃请求数和供应商健康情况。

### 1.2 项目边界（刻意不做）

- 不训练、微调、量化或部署模型权重；不管理 GPU、vLLM、TensorRT-LLM 等底层推理集群。
- 不在 MVP 阶段做复杂网页管理后台、计费结算、组织层级、工作流/Agent 平台或十余家供应商。
- 不承诺“自动选择最优模型”。初期路由以确定性映射为主，智能路由是后续实验项。
- 不把第三方供应商的凭据暴露给终端用户，也不把供应商特定字段泄漏为统一 API 的强依赖。

这套边界很重要：项目展示的是 **AI 服务后端与 OpenAPI 平台工程能力**，不是声称掌握大规模分布式推理或模型算法。

---

## 2. 成功标准与分层范围

| 层级 | 目标 | 必须交付 | 暂不强求 |
| --- | --- | --- | --- |
| **MVP / Level 1** | 一条真实、可用的统一调用链路 | Go 网关、一个真实 Provider、一个 Mock Provider、MySQL API Key、Redis 限流、同步 + SSE、Docker Compose、测试与 README | Kubernetes、多区域、复杂计费 |
| **工程强化 / Level 2** | 体现服务治理与可维护性 | 两个 Adapter、权限/配额、并发上限、重试策略、用量异步落库、指标、结构化日志、压测报告 | 多集群调度 |
| **基础设施进阶 / Level 3** | 展示云原生与可观测性意识 | Kubernetes、滚动发布、HPA、Prometheus/Grafana、OpenTelemetry Trace、故障演练 | 生产级 SLA 承诺 |

**建议完成门槛：** Level 1 必须可运行、可演示、可解释；Level 2 是最能拉开工程差距的部分；Level 3 仅在核心功能稳定后投入。

---

## 3. 总体架构

```text
                         ┌──────────────────────────────────────────┐
                         │            Client / Application          │
                         └──────────────────┬───────────────────────┘
                                            │ Unified HTTP API
                                            ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         Go API Gateway                                           │
│  middleware: request-id · auth · validation · rate limit · concurrency · audit  │
│                                                                                 │
│  Chat Handler ──> Model Router ──> Provider Adapter Interface                   │
│       │                    │              ├─ SenseNova Adapter*                 │
│       │                    │              ├─ OpenAI-compatible Adapter          │
│       │                    │              └─ Mock Adapter (local development)   │
│       │                    ▼                                                     │
│       ├─ SSE bridge / client cancellation / timeout / error normalization        │
│       └─ usage event publisher                                                   │
└──────────────┬──────────────────────┬──────────────────┬────────────────────────┘
               │                      │                  │
               ▼                      ▼                  ▼
          MySQL                    Redis          Metrics / Logs / Traces
  users, api_keys, providers,  cache, rate      Prometheus · Grafana · OTel
  models, permissions, usage   limit, locks
               │
               ▼
     External model-provider APIs
  (capabilities governed by each official document)
```

`*` SenseNova（日日新）只作为可插拔 Provider。实际可调用模型、认证流程、请求字段、流式协议、配额与用量字段，必须以届时可访问的**官方开发者文档、账号权限和测试结果**为准；本项目不预设或宣称其具体 API 能力。

### 3.1 一次请求的主流程

1. 客户端携带网关 API Key 调用统一 `/v1/chat/completions`。
2. 中间件生成或接收 `request_id`，校验 JSON、请求大小、必填字段与超时上限。
3. 网关从 Redis 读取 API Key 的鉴权缓存；未命中时查询 MySQL 的不可逆摘要并回填缓存。
4. 按 API Key 的用户、状态、到期时间、模型权限检查访问资格。
5. Redis 原子执行频率限流与并发名额申请；失败时返回统一的 `429`，并附带可重试信息。
6. Router 查询模型注册信息，将公开模型别名映射到某个启用的 Provider 与供应商模型标识。
7. Adapter 将统一请求转换为供应商请求，注入供应商侧凭据，设置带 deadline 的 `context.Context`。
8. 非流式请求：Adapter 收到完成响应后转换成统一响应。流式请求：Adapter 的事件流被安全地转发为 SSE。
9. 无论成功、取消或失败，网关都释放并发名额，记录结构化日志、指标和调用用量事件。
10. 用量消费者异步写入 MySQL；必要时将未完成的计量状态标记为 `pending` 或 `unknown`，避免伪造 token 数。

### 3.2 关键设计原则

- **核心路径短：** 同步链路只做必须的鉴权、策略、路由与转发；用量汇总、告警等重操作异步化。
- **供应商隔离：** Handler 和业务层只理解统一结构，供应商差异留在 Adapter 内。
- **显式超时与取消：** 所有下游调用跟随请求 `context`；客户端断开后停止继续读取/转发。
- **可降级：** Redis、用量写入、供应商不可用时有明确策略和可观测状态，而不是默默忽略。
- **配置与密钥分离：** URL、模型映射、阈值走配置；密码和第三方密钥走 Secret/密钥管理，不写入代码或镜像。

---

## 4. API 设计与统一抽象

### 4.1 初版接口

| 方法与路径 | 用途 | MVP |
| --- | --- | --- |
| `POST /v1/chat/completions` | 统一聊天/文本生成入口，支持同步与流式 | 是 |
| `GET /v1/models` | 返回当前 API Key 可访问的公开模型别名 | 是 |
| `GET /healthz` | 进程存活检查，不检查外部依赖 | 是 |
| `GET /readyz` | 就绪检查，按策略检查关键依赖 | 是 |
| `GET /metrics` | Prometheus 指标端点，受网络策略保护 | Level 2 |
| `POST /v1/admin/...` | 供应商、模型、密钥管理 | 后续；可先用迁移和内部脚本 |

### 4.2 统一请求模型

初版只做聊天文本；多模态、工具调用、JSON Schema 输出等以“可选能力”方式扩展，不能假定每个 Provider 都支持。

```go
type ChatMessage struct {
    Role    string `json:"role"`    // system | user | assistant
    Content string `json:"content"` // MVP: plain text
}

type ChatRequest struct {
    Model       string        `json:"model"`
    Messages    []ChatMessage `json:"messages"`
    Stream      bool          `json:"stream"`
    Temperature *float32      `json:"temperature,omitempty"`
    MaxTokens   *int          `json:"max_tokens,omitempty"`
    RequestID   string        `json:"-"` // generated by gateway, never trusted from body
}
```

统一成功响应应至少包含：网关生成的请求 ID、公开模型名、输出内容或流事件、结束原因（若供应商可提供）以及已知用量。不要为了“接口看起来统一”而虚构供应商没有返回的 token 数。

```json
{
  "id": "chatcmpl_gw_01J...",
  "object": "chat.completion",
  "created": 1730000000,
  "model": "primary-chat",
  "choices": [{
    "index": 0,
    "message": {"role": "assistant", "content": "令牌桶会按固定速率补充令牌。"},
    "finish_reason": "stop"
  }],
  "usage": {"prompt_tokens": 12, "completion_tokens": 18, "total_tokens": 30}
}
```

若 `usage` 无法确认，推荐返回 `null` 或省略相应字段，并在内部 usage record 中标记来源与状态，不应估算后当成实际账单数据。

### 4.3 统一错误契约

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Request rate limit exceeded.",
    "type": "gateway_error",
    "request_id": "req_01J...",
    "retryable": true
  }
}
```

建议错误分类如下：

| HTTP | `code` 示例 | 含义 | 是否建议重试 |
| --- | --- | --- | --- |
| 400 | `invalid_request` | 参数、大小或组合不合法 | 否 |
| 401 | `invalid_api_key` | Key 不存在、格式错误或验签失败 | 否 |
| 403 | `model_not_allowed` | Key 无模型权限或已禁用 | 否 |
| 404 | `model_not_found` | 公开模型别名不存在/未启用 | 否 |
| 408 / 504 | `upstream_timeout` | 下游超时 | 视请求幂等性谨慎重试 |
| 429 | `rate_limit_exceeded` / `concurrency_exceeded` | 配额或并发名额不足 | 是，遵从 `Retry-After` |
| 502 | `provider_bad_response` | 下游协议/响应不可解析 | 通常可重试 |
| 503 | `provider_unavailable` | Provider 熔断或不可用 | 是，退避重试 |

错误原文可能包含供应商内部细节或凭据线索，客户端只拿到已脱敏的统一错误；完整原因写入受控日志并以 `request_id` 关联。

---

## 5. Go 服务拆分与 Provider Adapter

推荐以单个可部署 Go 服务起步，在代码内按职责分包，而不是过早拆成微服务。

```text
cmd/gateway/                 # main、配置加载、依赖装配
internal/httpapi/            # router、handler、middleware、SSE writer
internal/auth/               # API Key 解析、鉴权与权限
internal/catalog/            # model/provider 查询与缓存
internal/router/             # 模型选择、健康与 fallback 策略
internal/provider/           # Adapter interface + concrete adapters
internal/policy/             # 限流、并发、超时、重试、熔断
internal/usage/              # 用量事件、异步持久化
internal/store/              # MySQL repository、Redis client
internal/observability/      # logs、metrics、tracing
migrations/                  # 可版本化 SQL migration
deploy/                      # compose、Kubernetes manifests
```

### 5.1 Adapter 接口

接口不应直接暴露某个供应商 SDK 的类型。流式与非流式可以使用同一个抽象，也可以在第一版拆成两条明确的方法。

```go
type Provider interface {
    Name() string
    Chat(ctx context.Context, req UnifiedChatRequest) (*UnifiedChatResponse, error)
    StreamChat(ctx context.Context, req UnifiedChatRequest) (<-chan StreamEvent, <-chan error)
}

type StreamEvent struct {
    Type       string // delta | completed | error | heartbeat
    Delta      string
    FinishReason *string
    Usage      *Usage
}
```

职责分工：

- **Handler：** 解析 HTTP 与写回 HTTP，不认识某厂商字段。
- **Router：** 根据公开模型名、可用状态和策略选择注册项；初期不做“猜测式智能路由”。
- **Adapter：** 请求转换、供应商鉴权、响应解析、供应商错误映射和流事件解析。
- **Policy：** 超时、重试、熔断、限流的统一决策；避免每个 Adapter 各自实现一套不一致的策略。
- **Mock Adapter：** 本地与 CI 的确定性替身，能模拟同步结果、延迟、流式分片、429、5xx 与格式损坏。

### 5.2 供应商重试与回退

- 仅对连接失败、短暂 5xx、明确可重试的错误做有限次数重试；使用指数退避与随机抖动。
- 含副作用的接口、无法确认是否已被下游接收的请求，不能盲目重发。聊天生成通常无业务副作用，但会重复计费或产生重复输出，仍需策略约束。
- 流式已经向客户端写出内容后，不应静默切换模型并拼接输出；应发送可识别的流错误并结束。
- Fallback 只有在模型语义、权限、成本和用户预期可接受时启用；记录 `requested_model` 与 `served_model`，且默认关闭跨模型回退。

---

## 6. MySQL 数据模型

MySQL 保存持久、可审计的数据；Redis 只保存可重建的热数据与短期计数。表名和字段可随 ORM/迁移工具调整，以下是推荐的逻辑模型。

### 6.1 实体关系

```text
users 1 ─── N api_keys
users 1 ─── N usage_records
providers 1 ─── N models
api_keys N ─── N models  (通过 api_key_model_permissions；MVP 可先按用户默认策略)
models 1 ─── N usage_records
providers 1 ─── N usage_records
```

### 6.2 核心表设计

| 表 | 核心字段 | 目的与约束 |
| --- | --- | --- |
| `users` | `id`, `email`, `status`, `plan`, `created_at` | 用户主体。`status` 至少有 active/disabled。邮箱唯一。 |
| `api_keys` | `id`, `user_id`, `key_prefix`, `secret_hash`, `status`, `expires_at`, `last_used_at` | 只存前缀与不可逆摘要，绝不存完整明文 Key。`key_prefix` 便于定位与审计。 |
| `providers` | `id`, `name`, `base_url`, `status`, `credential_ref`, `timeout_ms` | Provider 元数据。`credential_ref` 指向 Secret/密钥系统，不是密文本身。 |
| `models` | `id`, `public_name`, `provider_id`, `provider_model_id`, `capabilities`, `status` | 公开别名和供应商实际模型 ID 分离。`public_name` 唯一。 |
| `api_key_model_permissions` | `api_key_id`, `model_id`, `allowed` | 将“可调用哪些模型”显式化；MVP 可按 plan 自动生成授权。 |
| `usage_records` | `request_id`, `user_id`, `api_key_id`, `provider_id`, `model_id`, `status`, `latency_ms`, `prompt_tokens`, `completion_tokens`, `started_at` | 一次调用一条审计/用量记录。`request_id` 唯一，支持幂等写入。 |
| `audit_logs`（可选） | `actor_type`, `actor_id`, `action`, `target`, `metadata` | 记录发 Key、禁用 Key、修改模型映射等管理操作。 |

建议索引：

- `api_keys(key_prefix)` 用于先定位候选 Key；验证仍需对 hash 做常量时间比较。
- `models(public_name, status)`，`providers(status)` 用于热点路由查询。
- `usage_records(user_id, started_at)`、`usage_records(model_id, started_at)` 用于查询与聚合。
- `usage_records(request_id)` 唯一索引，防止消息重试造成重复计量。

### 6.3 API Key 生命周期

1. 仅在创建瞬间生成并显示完整 Key，例如 `gw_live_...`；用户应自行保存。
2. 数据库写入 `key_prefix`、算法版本和 `secret_hash`（Argon2id、bcrypt 等经审慎选定的慢哈希）。
3. 请求时以 prefix 缩小候选集合，再验证完整 Key 的摘要；成功结果短时间缓存。
4. 支持 `active`、`revoked`、`expired` 状态与轮换。撤销时主动删除对应 Redis 缓存。
5. 日志、指标、trace 和错误信息只记录 Key ID 或脱敏 prefix，绝不记录完整 Key 或 `Authorization` 头。

Provider 凭据与用户 API Key 是两类资产：前者属于平台基础设施，后者属于调用身份；二者不得混用、不得在同一接口返回。

---

## 7. Redis：缓存、限流与并发控制

Redis 是性能和服务治理组件，不是持久事实来源。连接失败时必须有清晰策略：MVP 可采用“关键鉴权回源 MySQL + 保守拒绝受限流保护的请求”，并以配置决定 fail-open 或 fail-closed；生产倾向对保护性策略采用 fail-closed。

### 7.1 推荐 Key 设计

| Key | TTL | 内容 | 失效方式 |
| --- | --- | --- | --- |
| `auth:key:{key_id}` | 5–15 分钟 | 用户状态、Key 状态、plan、权限版本 | Key 变更时主动删；TTL 兜底 |
| `catalog:model:{public_name}` | 1–5 分钟 | 启用 Provider、供应商模型 ID、能力声明 | 模型配置变更时删 |
| `rl:minute:{key_id}:{window}` | 约 1–2 分钟 | 固定窗口计数（仅入门方案） | Redis TTL |
| `tb:{key_id}` | 依算法 | 令牌桶余额与更新时间 | Redis TTL |
| `conc:{key_id}` | 短 TTL / 计数 | 正在执行的请求数或租约 | 正常释放 + 过期保护 |
| `idem:{key_id}:{idempotency_key}` | 视 API | 仅适用于明确可幂等的操作 | Redis TTL |

Key 中不要放完整 API Key、原始用户输入、供应商密钥或可识别的 prompt。必要的用户标识建议用内部 ID 或已规范化的 hash。

### 7.2 限流策略

MVP 可以先实现 **固定窗口计数器**：对每个 Key 每分钟 `INCR`，首次写入时设置 `EXPIRE`。它易理解，但边界时刻可出现突发。

Level 2 推荐使用 **令牌桶** 或滑动窗口：

- 每个 API Key 有容量 `capacity` 和补充速率 `refill_per_second`。
- 每次请求原子检查是否至少有一个令牌；有则扣减并放行，无则 `429`。
- 用 Redis Lua 脚本把“读取余额、按时间补充、扣减、设置 TTL”做成单次原子操作。
- 在响应中提供 `Retry-After`（基于下一个令牌可用时刻）以及可选的额度响应头。

按层级施加规则：全局保护阈值 → 用户/计划配额 → API Key 限流 → 模型专属保护。不要只用 IP 限流；NAT、代理和多人共享网络会使其不可靠。IP 可以作为防滥用的补充信号。

### 7.3 并发控制

流式请求持续时间长，只按每分钟请求数限流不足以保护上游。每个 API Key 可配置最大 in-flight 请求数，例如免费计划 2、测试计划 5。

- 开始下游调用前原子申请名额；超过上限立即返回 `concurrency_exceeded`。
- `defer` 释放名额，确保成功、失败、超时、客户端取消都能归还。
- 给计数或租约设置安全 TTL，防止进程崩溃后永久占用；TTL 要长于最大请求超时，并依据心跳或状态谨慎续租。
- 不能用“只加不减”的普通计数器代替租约设计，否则异常路径会逐渐误伤所有用户。

---

## 8. SSE 流式响应

流式体验是 LLM API 的核心差异之一。网关要负责“供应商事件流 → 统一 SSE 事件”的桥接，而不是把未经验证的下游字节直接透传给客户端。

### 8.1 协议约定

当 `stream: true` 时：

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no
```

示例事件：

```text
event: message.delta
data: {"id":"chatcmpl_gw_01J...","index":0,"delta":{"content":"令牌桶"}}

event: message.delta
data: {"id":"chatcmpl_gw_01J...","index":0,"delta":{"content":"按速率补充令牌。"}}

event: message.completed
data: {"id":"chatcmpl_gw_01J...","finish_reason":"stop","usage":{"total_tokens":30}}

event: done
data: [DONE]
```

事件名称与 JSON 格式由网关定义并稳定维护；也可以选择兼容某一生态的 `data:` 约定，但应在 API 文档中明确版本与兼容范围。完成用量只有在 Adapter 能可靠取得时才发送。

### 8.2 实现要点

- 每个事件写入后检查并调用 `http.Flusher.Flush()`；反向代理也需要关闭响应缓冲或做对应配置。
- 下游调用使用 `r.Context()` 派生的 context；浏览器关闭、客户端取消或网关超时后，立即取消下游请求并释放并发名额。
- 设定连接生命周期上限、首字节/首 token 超时和空闲超时。心跳（SSE comment 或明确事件）可帮助穿透空闲连接回收，但不能掩盖上游卡死。
- 一旦 HTTP 头和任意 body 已写出，不能再换成普通 JSON 错误响应；应发送统一的 SSE error event（若连接仍可写）然后结束。
- 流中持续累计已转发的分片、首 token 时间和完成状态；避免把完整 prompt/响应内容写进普通日志。
- 代理层（Nginx/Ingress）与 Go 服务的读取/写入超时必须兼容长连接。MVP 的演示环境中，应把这一配置写进 Compose/Ingress 注释与 README。

---

## 9. SenseNova（日日新）接入计划

SenseNova 适合作为与目标岗位生态相关的一个 Provider，但其集成必须是**文档驱动、账号权限驱动、可替换**的，不能根据宣传材料推断 API 行为。

### 9.1 接入前核对清单

在编码具体 Adapter 前，逐项从当期官方开发者文档和测试账号确认：

- 可用的 API 域名、环境、区域与模型标识；
- 认证方法、签名/Token 刷新机制、密钥存放规则；
- 聊天/生成类请求的必填字段、可选字段、大小限制与超时；
- 是否提供流式输出；若提供，事件格式、结束信号、错误事件和断线行为；
- 返回中的 request ID、错误码、用量/token 字段是否存在及其语义；
- 模型能力边界（文本、多模态、工具调用等），以及账号是否获授权；
- 限流、配额、计费与重试建议；
- 数据保留、内容安全、地域与合规要求。

若官方文档不支持某项能力，Adapter 必须明确返回“当前模型/Provider 不支持”，而不是伪装为成功。

### 9.2 Adapter 落地步骤

1. 新建 `provider/sensenova`，只依赖统一的 `Provider` 接口。
2. 将 Base URL、凭据引用、超时、公开模型到供应商模型 ID 的映射放入环境变量、Secret 或数据库配置，不写死在 Handler。
3. 对照官方样例编写请求转换和响应解析；保留供应商 request ID 用于受控日志关联。
4. 用 mock HTTP server 做单元/契约测试，覆盖成功、参数错误、认证失败、限流、超时、5xx、非预期 body 以及流结束。
5. 在已授权的测试环境做最小真实调用；记录实际支持项、已验证版本和已知限制。
6. 只有验证过流式事件格式后，才打开该模型的 `streaming` capability；否则安全地拒绝流式请求或选择明确支持的模型。

### 9.3 能力声明而非能力假设

可在 `models.capabilities` 使用受控字段，例如 `chat_text`、`streaming`、`vision_input`。只有官方文档与实际测试均确认的能力才标记为 `true`。统一 API 对不支持的字段返回清晰错误，例如：

```json
{
  "error": {
    "code": "capability_not_supported",
    "message": "Model primary-chat does not support streaming in the current configuration.",
    "type": "gateway_error",
    "request_id": "req_01J...",
    "retryable": false
  }
}
```

这样可避免项目文档或简历中对日日新的具体模型/API 做未经核验的承诺。

---

## 10. 容器化与本地开发

### 10.1 Docker Compose（MVP 必做）

本地开发环境建议包含：

```text
gateway       Go 服务，挂载开发配置或构建镜像
mysql         持久化卷 + 初始化 migration
redis         缓存、限流、并发控制
prometheus    Level 2 可选
grafana       Level 2 可选
```

最低交付要求：

- 多阶段 `Dockerfile` 构建静态或轻量 Go 二进制；运行镜像使用非 root 用户。
- `compose.yaml` 定义服务网络、健康检查、依赖关系、命名卷与端口。
- `.env.example` 只包含键名与安全说明，永不提交真实 Provider 密钥。
- migration 在受控启动步骤执行，不让多个 gateway 副本并发抢跑迁移。
- 一个命令即可启动演示环境；README 提供验证命令与关闭、清理数据的说明。

### 10.2 配置分层

| 类别 | 示例 | 存放位置 |
| --- | --- | --- |
| 非敏感运行参数 | 监听端口、日志级别、默认超时、限流阈值 | 环境变量 / ConfigMap |
| 基础连接信息 | MySQL DSN、Redis 地址 | Secret 或受保护环境变量 |
| 高敏感凭据 | Provider Key、签名私钥、加密主密钥 | Secret / 密钥管理服务 |
| 业务可变配置 | 模型别名、启用状态、权限策略 | MySQL + 缓存失效机制 |

配置加载时需校验必填项；启动日志只能显示脱敏后的连接目标或配置摘要。

---

## 11. Kubernetes（Level 3）

Kubernetes 的目标不是“把 YAML 写得越多越好”，而是验证网关在多个副本、滚动更新和依赖故障下的行为。

| 资源 | 用途 | 关键点 |
| --- | --- | --- |
| `Deployment` | 管理 gateway 副本与滚动更新 | `readinessProbe`、`livenessProbe`、资源 requests/limits、优雅终止 |
| `Service` | 稳定地暴露内部 gateway | 多 Pod 负载分发；长 SSE 连接自然占用一个后端连接 |
| `Ingress` / Gateway | 外部 HTTPS 入口 | TLS、请求体大小、SSE 缓冲/超时、必要的限流策略 |
| `ConfigMap` | 非敏感配置 | 配置变更的发布/重载策略明确化 |
| `Secret` | DB/Redis/Provider 凭据 | 不入 Git；最小权限；轮换流程 |
| `HPA` | 横向扩缩容 | CPU/内存只是起点，可结合 in-flight 请求等业务指标 |
| `ServiceMonitor`（可选） | 指标抓取 | 根据 Prometheus Operator 生态选择 |

注意事项：

- 在 SIGTERM 后停止接收新请求、从就绪端点摘除，并给现有流式请求有限的优雅退出窗口；超时后再终止。
- 不将 API Key 鉴权状态仅放在单个 Pod 内存；多副本共享 MySQL/Redis 状态。
- 不把 MySQL/Redis 的生产高可用问题包装成“网关已高可用”。本项目可先依赖托管服务或单节点开发部署，并诚实说明边界。
- 先用 kind、minikube 或本地集群完成部署演示即可；真实公网部署需要额外的网络、Secret、合规与费用决策。

---

## 12. 可观测性：指标、日志与链路

### 12.1 Prometheus 指标

优先暴露少量能驱动排障和容量判断的指标：

| 指标 | 标签示例 | 用途 |
| --- | --- | --- |
| `gateway_requests_total` | `route`, `model`, `provider`, `status` | 吞吐、成功率、错误分布 |
| `gateway_request_duration_seconds`（Histogram） | `model`, `provider`, `stream` | P50/P95/P99 总延迟 |
| `gateway_time_to_first_token_seconds`（Histogram） | `model`, `provider` | 流式首 token 体验 |
| `gateway_inflight_requests`（Gauge） | `model`, `provider` | 活跃请求、并发压力 |
| `gateway_provider_errors_total` | `provider`, `category` | 下游故障趋势 |
| `gateway_rate_limit_rejections_total` | `scope`, `reason` | 配额是否合理 |
| `gateway_usage_tokens_total` | `model`, `type` | 已确认的 token 用量 |

不要用 `user_id`、`api_key_id`、`request_id`、完整 URL 参数作为 Prometheus label；它们会导致高基数，最终损坏监控系统。

### 12.2 Grafana 看板与告警

最小看板：请求速率、成功率、P95 总延迟、P95 首 token 延迟、in-flight、429 数、Provider 错误率。  
最小告警：5xx 比例持续升高、某 Provider 连续不可用、P95 延迟显著劣化、Redis/MySQL 连接错误、429 异常飙升。

### 12.3 结构化日志与 OpenTelemetry

每行 JSON 日志至少包括：`timestamp`、`level`、`request_id`、`trace_id`、`route`、`model`、`provider`、`status`、`latency_ms`、`stream`、`error_code`。不记录 API Key、Authorization、完整 prompt 或完整模型回答。

OpenTelemetry 作为 Level 3：从入站 HTTP span 延续到 Router、Redis、MySQL 与 Provider HTTP 调用。Trace 属性应使用低敏感、低基数字段；保留采样率和脱敏策略。它用于回答“慢在哪里、失败发生在哪一层”，不是为了堆砌技术名词。

---

## 13. 测试与负载测试

### 13.1 测试金字塔

| 类型 | 覆盖重点 | 工具/方式示例 |
| --- | --- | --- |
| 单元测试 | 请求校验、错误映射、Router、令牌桶计算、Adapter 转换 | Go `testing`、table-driven tests、fake clock |
| 集成测试 | MySQL migration、Redis Lua、鉴权缓存失效、真实 HTTP handler | Docker Compose/Testcontainers 或专用测试环境 |
| 契约测试 | Adapter 与供应商文档确认的请求/响应样本 | `httptest` mock server + 版本化 fixture |
| 端到端测试 | API Key → 路由 → Mock Provider → 同步/SSE 响应 → usage | compose 环境 |
| 故障测试 | Redis 暂时不可达、Provider 超时/429/5xx、客户端中断流 | fault injection / mock 行为 |
| 安全测试 | 未授权、越权模型、过大 body、非法 SSE、密钥泄漏扫描 | 自动化 API cases + secret scan |

### 13.2 SSE 专项用例

- 首个 event 后是否立即 flush，而不是累积到请求完成；
- 客户端主动关闭后，下游 `context` 是否及时取消、并发计数是否归还；
- 上游在首个分片前失败、分片中失败、完成事件缺失时，客户端能否得到一致行为；
- 慢客户端是否无限制占用内存；
- 代理和应用超时是否导致意外截断。

### 13.3 压测方法与报告

可用 k6、vegeta 或 hey 对 **Mock Provider** 做可重复基准，再对获授权的真实 Provider 做低风险验证。不要对第三方生产 API 做无授权的高压测试。

报告至少写明：

- 环境：CPU/内存、容器限制、数据库/Redis 版本、Provider 类型（Mock 或受控真实调用）；
- 场景：同步短请求、SSE 请求、每 Key 限流、并发上限、Provider 慢响应；
- 负载：并发数、到达速率、持续时间、warm-up；
- 结果：吞吐、成功率、P50/P95/P99、首 token 延迟、错误分类、资源使用；
- 结论与瓶颈：例如连接池、Redis 脚本、HTTP transport、客户端读速率或下游服务，而不是只给一个漂亮 QPS。

压测通过不等于“高并发生产可用”；应明确测试条件与系统边界。

---

## 14. 安全与可靠性基线

### 14.1 安全清单

- 全链路 HTTPS；内部服务网络隔离，数据库/Redis 不直接暴露公网。
- API Key 仅显示一次，数据库只存不可逆摘要；日志、trace、指标均脱敏。
- Provider 密钥使用 Secret/密钥管理；最小权限、轮换、撤销与泄露响应流程明确。
- 认证之后仍做模型授权与配额校验，避免“持有任何 Key 就可调用所有模型”。
- 限制 request body、消息数量、单条长度和最大输出上限，防止资源耗尽。
- SQL 参数化、输入校验、依赖漏洞扫描、镜像扫描与非 root 容器运行。
- 管理接口与普通推理接口隔离，必要时以网络策略、额外认证和审计日志保护。
- 不将 prompt/回答默认落盘；若业务需要记录，先定义用户同意、脱敏、保留期和访问控制。

### 14.2 可靠性策略

- 每个下游调用有连接、首字节、总时长三类适当超时；默认值经压测后配置化。
- 重试有预算；避免在 Provider 故障时把流量放大成雪崩。
- 可在 Level 2 为 Provider 添加熔断：失败率/连续失败到阈值后短暂打开，探测恢复后半开。
- 用量写入使用 request ID 幂等；异步消费者失败可重试，并对积压告警。
- 服务启动时验证配置与依赖连通性；但 `/healthz` 与 `/readyz` 语义分离，避免短暂外部波动导致无意义重启。

---

## 15. 分阶段实施路线

### 阶段 0：准备（1–3 天）

- 初始化 Go module、代码规范、Makefile/任务脚本、CI、基础目录。
- 设计最小请求/响应与错误协议；写下不做什么。
- 起 Docker Compose 的 MySQL、Redis 与 Mock Provider；加入 migration 工具。
- 验收：新机器按 README 能启动依赖，`/healthz` 返回成功。

### 阶段 1：最小真实调用链路（3–7 天）

- 实现 `/v1/chat/completions` 的 JSON 校验、超时、统一响应。
- 实现 Provider 接口与 Mock Adapter；接入一个经授权、文档已核验的真实 Provider。
- 实现 `GET /v1/models` 和模型注册配置。
- 验收：使用 curl 调用统一地址得到真实结果；切换公开模型不改调用方请求格式。

### 阶段 2：MySQL 身份与模型目录（3–6 天）

- 建立 users、api_keys、providers、models、permissions、usage_records migration。
- 实现 API Key 创建（仅一次显示）、哈希验证、撤销、过期、模型授权。
- 先用内部脚本/种子数据维护管理对象，不急于写后台。
- 验收：两个 Key 有不同模型权限；撤销 Key 后立即/短时间内失效。

### 阶段 3：Redis 治理与 SSE（4–8 天）

- 加入鉴权/目录缓存与显式失效。
- 实现令牌桶限流、每 Key 并发上限以及 429 规范。
- 完成 SSE bridge、flush、取消、超时和异常流处理。
- 验收：流式内容可逐步显示；超过速率或并发上限被拒绝；取消请求不遗留名额。

### 阶段 4：工程强化（4–8 天）

- 引入第二个 Adapter（可先是 OpenAI-compatible 或第二个 Mock 协议）。
- 异步记录 usage、结构化日志、Prometheus 指标、最小 Grafana 看板。
- 编写契约测试、端到端测试与负载脚本；完成一份压测报告。
- 验收：能从 request ID 定位一次失败；看板能说明延迟/错误；报告说明测试边界。

### 阶段 5：云原生进阶（按余力）

- 编写 Kubernetes manifests，完成 Deployment/Service/Ingress/Secret/ConfigMap。
- 验证滚动发布、就绪摘流、Pod 故障恢复和基础 HPA。
- 接入 OpenTelemetry 并演示一次链路排障。
- 验收：多副本可用，滚动更新不无故中断新请求；已知对长 SSE 的限制写入文档。

每个阶段都应产生可提交的代码、测试和 README 证据；不要等“全部完成”才第一次运行。

---

## 16. 学习前置与推荐顺序

| 学习主题 | 在项目中的落点 | 开始项目所需程度 |
| --- | --- | --- |
| Go 基础 | error、interface、context、goroutine、HTTP client/server | 必需 |
| HTTP 与网络 | header、状态码、keep-alive、timeout、代理 | 必需 |
| SQL/MySQL | schema、索引、事务、migration、连接池 | 阶段 2 前 |
| Redis | TTL、原子操作、Lua、缓存失效 | 阶段 3 前 |
| Docker/Compose | Dockerfile、网络、卷、healthcheck、环境变量 | MVP 交付前 |
| 测试 | Go 单测、HTTP mock、集成测试、基准/压测 | 从阶段 1 开始 |
| 可观测性 | metrics、日志、trace、长尾延迟 | 阶段 4 |
| Kubernetes | Pod、Deployment、Service、Ingress、Secret、HPA | 核心完成后 |

推荐顺序是：**Go HTTP + context → 一个 Adapter → MySQL/API Key → Redis/SSE → Docker/测试/指标 → Kubernetes**。不要反过来从 Kubernetes 或复杂后台开始。

---

## 17. 最终交付物清单

- [ ] 可运行的 Go 源码与清晰包结构；
- [ ] `README.md`：架构图、快速启动、配置、curl/SSE 示例、已知限制；
- [ ] 版本化数据库 migration 与开发种子数据；
- [ ] `Dockerfile`、`compose.yaml`、`.env.example`；
- [ ] 至少一个真实、已验证的 Provider Adapter 与一个 Mock Adapter；
- [ ] 统一 API、错误码和 SSE 协议文档；
- [ ] 单元、集成、端到端/契约测试；
- [ ] 压测脚本与一份写明条件的报告；
- [ ] 日志/指标说明与最小 Grafana 看板（Level 2）；
- [ ] Kubernetes manifests、部署与回滚说明（Level 3）；
- [ ] `docs/decisions/` 中的关键设计记录，例如“为何使用令牌桶”“为何不透传供应商响应”。

### 演示脚本（5 分钟）

1. `docker compose up` 启动网关、MySQL、Redis 和 Mock Provider。
2. 使用一个有效 Key 调用 `GET /v1/models`，展示权限后的模型目录。
3. 发起一次同步生成，再发起一次 SSE 流式生成，展示逐步输出。
4. 连续请求触发限流，展示统一 `429`、`request_id` 与 `Retry-After`。
5. 模拟 Provider 超时/5xx，展示统一错误、日志关联和指标变化。
6. （Level 2）打开 Grafana，看 P95 延迟、首 token 延迟、错误率与活跃请求。

---

## 18. 简历与面试价值

### 18.1 可以证明什么

- 能用 Go 设计并实现 API 网关的完整关键链路，而非只调用 SDK。
- 理解 MySQL 与 Redis 的职责边界：持久化/审计与热路径/原子治理。
- 能解释 API Key 安全存储、模型权限、限流、并发控制与供应商异常处理。
- 能处理 LLM 常见的 SSE 长连接、首 token 延迟、客户端取消和流中错误。
- 能用 Docker 交付可复现开发环境，并在进阶阶段展示 Kubernetes 与可观测性。
- 能把供应商 API 接入做成 Adapter，而不是把某一家接口写死在业务 Handler 中。

### 18.2 不应夸大的能力

- 不声称优化了底层 GPU 推理、训练了模型、实现了生产级多地域高可用，除非确实做过并有数据。
- 不声称 SenseNova 支持某个具体能力，除非能出示当时的官方文档与测试证据。
- 不把实验环境的压测 QPS 表述为生产 SLA；说明硬件、Provider 类型和测试条件。

### 18.3 简历表述示例（完成后按真实结果替换）

> **Mini LLM Inference Gateway｜Go、MySQL、Redis、Docker、SSE**  
> 设计并实现统一大模型调用网关：通过 Provider Adapter 隔离多供应商请求/响应差异，提供 API Key 鉴权、模型授权、Redis 令牌桶限流与每 Key 并发控制；实现基于 `context` 取消传播的 SSE 流式转发和统一错误协议。以 Docker Compose 交付本地环境，补充 Prometheus 指标、契约测试与受控压测报告。

不要照抄未完成的技术项、数字或 Provider 名称。最好在面试前准备 3 个真实故事：一次 SSE 取消泄漏的修复、一次缓存/限流边界问题、一次下游超时或错误映射的排障。

### 18.4 高频追问与应答方向

| 问题 | 回答应落到的证据 |
| --- | --- |
| 为什么需要 Redis，MySQL 不够吗？ | 热点鉴权缓存、原子限流/并发；MySQL 保持事实来源与审计。 |
| 如何避免 API Key 泄露？ | 只展示一次、不可逆 hash、脱敏日志、Secret、轮换/撤销。 |
| 流式请求断开怎么处理？ | `r.Context()` 取消下游，停止读写，`defer` 释放并发名额，记录状态。 |
| 为什么不直接透传供应商 API？ | 统一契约、权限/用量治理、供应商替换、错误与观测一致性。 |
| 限流与并发控制有什么区别？ | 前者约束一段时间的到达速率，后者约束同时占用资源的请求数；SSE 特别需要后者。 |
| 如何知道系统慢在哪里？ | 总延迟 + 首 token 指标、Provider 标签、结构化日志、OTel trace。 |

---

## 19. 风险与取舍记录

| 风险 | 影响 | 处理方式 |
| --- | --- | --- |
| 供应商文档/权限变化 | Adapter 无法按预期调用 | 先用 Mock Adapter；具体集成以官方文档和授权环境验证，能力显式声明。 |
| 将范围铺得过大 | 项目长期没有可演示版本 | 坚守 MVP：一个真实 Adapter + 一个 Mock + API Key + 限流 + SSE + Compose。 |
| SSE 被代理缓冲或超时截断 | 演示和体验失败 | 编写端到端用例，记录代理超时/缓冲配置，先在 Compose 验证。 |
| Redis 计数泄漏 | 用户被错误限流/并发拒绝 | 原子操作、`defer` 释放、TTL 安全网和异常路径测试。 |
| 用量数据不准确 | 审计/计费不可用 | 区分 confirmed/unknown/pending；不伪造 token；request ID 幂等写入。 |
| 日志携带敏感输入 | 数据泄露 | 默认元数据日志、显式脱敏、保留期和访问控制。 |

---

## 20. 开工检查表

- [ ] 已写下 MVP 的唯一真实 Provider 与本地 Mock Provider。
- [ ] 已定义统一请求、响应、错误和 SSE 事件的 v1 契约。
- [ ] 已决定 Provider 凭据的本地与部署环境存储方式，且不提交密钥。
- [ ] 已为 API Key 定义生成、一次显示、hash、缓存、撤销和权限流程。
- [ ] 已列出 Redis Key、TTL、限流算法、并发租约和 Redis 故障策略。
- [ ] 已选定 migration、测试、压测与 CI 的最小工具组合。
- [ ] 已为 SenseNova 或其他真实 Provider 建立“官方文档核对 + 测试证据”记录。
- [ ] 已能用一句话解释本项目：**统一模型访问、隔离供应商差异、治理调用流量，并让每次请求可追踪。**

---

## 附录：建议的 MVP 验收用例

1. 有效 Key 可调用允许的公开模型，拿到同步响应。
2. 无效、撤销、过期 Key 均被拒绝，日志不出现完整 Key。
3. 无模型权限的 Key 收到 `403 model_not_allowed`。
4. `stream: true` 返回标准 SSE，客户端能在完成前收到至少一个分片。
5. 客户端在流中断开后，网关在限定时间内取消下游请求并释放并发名额。
6. 同一 Key 超过速率配额返回 `429`；超并发上限也返回可区分的 `429`。
7. Provider 返回超时、限流、5xx、非预期 JSON 时，网关返回不泄露内部细节的统一错误。
8. Provider 未报告 token 时，响应与 usage record 不伪造 token 数。
9. `docker compose up` 后，新的开发者按 README 在本地通过 Mock Provider 完成以上演示。
10. 项目仓库能从一次请求的 `request_id` 查到日志、指标（Level 2）及 trace（Level 3）的关联证据。

这十项通过后，项目已经是一个完整、有边界、可演示且经得起基础追问的后端作品；后续再将 Kubernetes、更多模型能力和高级路由作为增量，而不是阻塞项目完成的前提。
