# SEP-3415：事件扩展

- **Status**: Final
- **Type**: Extensions Track
- **Created**: 2026-10-05
- **Author(s)**: Peter Alexander (@poita)
- **Sponsor**: Peter Alexander (@poita)
- **Extension Identifier**: `io.modelcontextprotocol/events`
- **PR**: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3415

## 摘要

<a id="abstract"></a>


本 SEP 定义事件扩展，使 MCP 客户端可订阅上游系统中的事件，例如 Slack 消息、GitHub 推送或 PagerDuty 事故。事件发生时，智能体可以在用户不在场的情况下作出响应。

服务器用 `events/list` 列出事件类型。每种类型都有名称、订阅参数的 `inputSchema`、`payloadSchema`，以及它支持的投递模式。客户端用 `(name, arguments)` 订阅，并接收形式为 `{eventId, name, timestamp, data, cursor}` 的事件实例。

共有三种投递模式，由各事件类型声明，均非强制。轮询（`events/poll`）采用请求与响应形式。推送（`events/stream`）通过长时间保持的请求将事件作为通知投递。Webhook（`events/subscribe`）注册 `https` 回调 URL，服务器在客户端可续期的 TTL 内向回调地址 POST 已签名的事件。服务器定义的不透明游标可让客户端在断开连接后恢复。每种事件类型可以选择是否支持重放，`truncated: true` 表明有事件被跳过。

客户端维护权威订阅列表。授权使用与工具相同的 MCP 主体，同工具结果一样，事件载荷是不可信数据。

<a id="motivation"></a>

## 动机

MCP 由请求驱动，由用户或模型提问，服务器作答。智能体越来越需要在无人提问时对事件作出响应，例如收到新消息、仓库有推送或生产环境发生事故。目前客户端只有轮询或保持连接打开才能得知服务端发生的变化。服务器尚无标准方式声明可以监视哪些内容、使用哪些参数，以及会投递哪些数据。

MCP 当前提供的通知无法涵盖这种情况。

- **按内容寻址且不携带参数。**`notifications/resources/updated` 表示某个 URI 发生变化，`list_changed` 系列通知表示列表发生变化。由于没有订阅参数、载荷模式或载荷，它们无法表达“服务 X 新建了一个 P1 事故”。
- **要求连接处于活动状态。**通知仅在已打开的 `subscriptions/listen` 流上传递。未连接的客户端不会收到任何信息，也无法向不能维持流打开的客户端投递。
- **无法恢复。**没有游标，所以断开连接期间的事件会丢失，客户端也无法知道自己漏收了什么。

需要事件的部署场景也各不相同。无状态服务器或无服务器架构的服务器无法为每个订阅者维持一条连接。处于 NAT 后的客户端没有公共端点接收回调。受电池或成本限制的客户端不适合轮询。单一投递机制至少会漏掉其中一种场景，因此本扩展定义了三种机制（参阅[设计理由](#rationale)）。

[SEP-1686](./1686-tasks.md) 曾将 Webhook 形式的完成通知列为任务扩展未来可考虑的功能。原触发器与事件工作组（现为[任务与事件工作组](https://modelcontextprotocol.io/community/working-groups/tasks-events)）受命定义通用机制，说明服务器如何通知客户端发生了某件事，并定义跨传输方式适用的订阅生命周期、投递语义和顺序保证。本 SEP 即为该机制的定义。

<a id="specification"></a>

## 规范

本扩展针对协议修订版本 `2026-07-28` 及以后版本，依赖早期修订版不具备的逐请求客户端能力、`server/discover` 和 `subscriptions/listen`。

以下两条约定适用于本提案：

- 本扩展定义的每个结果都是标准 `Result`，并携带 `resultType: "complete"`。
- 文中按名称引用错误代码。[错误处理](#error-handling)列出了对应数字。

<a id="extension-identifier"></a>

### 扩展标识符

本扩展的标识符为 `io.modelcontextprotocol/events`。

<a id="working-group-and-extension-maintainers"></a>

### 工作组与扩展维护者

本扩展由[任务与事件工作组](https://modelcontextprotocol.io/community/working-groups/tasks-events)负责。扩展维护者为工作组负责人，目前由 Clare Liguori (@clareliguori)、Peter Alexander (@poita)、Luca Chang (@LucaButBoring) 和 Caitie McCaffrey (@CaitieM20) 担任。

扩展在 [`experimental-ext-triggers-events`](https://github.com/modelcontextprotocol/experimental-ext-triggers-events) 中孵化。按 [SEP-2133](https://github.com/modelcontextprotocol/ext-events) 和 [SEP-3392](./2133-extensions.md) 所述，规范发布在官方扩展仓库 [`ext-events`](./3392-extension-lifecycle.md) 的 `specification/beta/events/` 下。

<a id="capability-negotiation"></a>

### 能力协商

事件通过[扩展协商](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning#extension-negotiation)声明。扩展标识符是能力的 `extensions` 字段中的一个键，其值为扩展的设置对象。

服务器在 `server/discover` 返回的能力中公布对事件的支持：

```jsonc
{
  "result": {
    // Other response fields...
    "capabilities": {
      "extensions": {
        "io.modelcontextprotocol/events": {
          "listChanged": true,
        },
      },
    },
  },
}
```

服务器的设置对象包含字段 `listChanged`（布尔值、可选，默认为 `false`），用于表示服务器是否发送 `notifications/events/list_changed`（参阅[动态事件类型](#dynamic-event-types)）。空设置对象表示支持事件，但不发送列表变化通知。

客户端可以在逐请求的能力中用相同标识符声明一个空设置对象，以表示能够理解该扩展：

```jsonc
{
  // Other request fields...
  "params": {
    "_meta": {
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": {
          "io.modelcontextprotocol/events": {},
        },
      },
    },
  },
}
```

**回退**。所有 `events/*` 请求均由客户端发起。客户端不得向未声明扩展的服务器发送这些请求。未提供扩展的服务器对于任何 `events/*` 请求都应返回 `-32601`（Method not found）。扩展在 `events/*` 请求之外唯一新增的消息是 `notifications/events/list_changed`。只有在 `subscriptions/listen` 流中明确启用的客户端才会收到它。任一方不支持事件时，另一方的核心协议行为保持原样。

<a id="delivery-modes"></a>

### 投递模式

三种投递模式使用不同的订阅机制。事件类型可声明它们的任意非空子集。

- **轮询**。客户端以事件名称、参数和游标调用 `events/poll`。无需单独的订阅步骤，首次使用 `null` 游标轮询时即启动订阅。服务器不保留协议要求的状态。
- **推送**。客户端为每份订阅打开一个长期保持的 `events/stream` 请求。服务器在请求的响应流上投递事件（Streamable HTTP），或通过 stdout 发送通知（stdio）。关闭或取消请求即结束订阅。服务器状态的生命周期限于该请求。
- **Webhook**。客户端调用 `events/subscribe` 注册回调 URL，服务器在事件发生时向该 URL POST 事件。订阅有一个在订阅时协商的 TTL，由客户端建议时长，服务器授予时长，也可以授予永不过期的订阅（见[订阅 TTL](#subscription-ttl)）。除非获准永不过期，客户端应在 TTL 结束前再次调用 `events/subscribe` 续期。若停止续期，订阅会到期，服务器会回收资源。Webhook 适用于不便长期保持连接的远程服务器。

客户端 SDK 选择模式并执行循环，模型只看到收到的事件。

<a id="listing-available-events"></a>

### 列出可用事件

<a id="request-events/list"></a>

<a id="request-eventslist"></a>

#### 请求 `events/list`

```jsonc
// params (optional)
{ "cursor": "..." } // pagination
```

<a id="response"></a>

#### 响应

```jsonc
{
  "resultType": "complete",
  "events": [
    {
      "name": "email.received",
      "description": "Fires when a new email arrives in the inbox",
      "delivery": ["poll"],
      "inputSchema": {
        "type": "object",
        "properties": {
          "from": {
            "type": "string",
            "description": "Glob pattern for sender address",
          },
          "subject_contains": { "type": "string" },
          "redact_pii": {
            "type": "boolean",
            "default": false,
            "description": "Strip PII from event payloads",
          },
          "include_body_preview": {
            "type": "boolean",
            "default": true,
            "description": "Include a snippet of the email body",
          },
        },
      },
      "payloadSchema": {
        "type": "object",
        "properties": {
          "messageId": { "type": "string" },
          "from": { "type": "string" },
          "subject": { "type": "string" },
          "receivedAt": { "type": "string", "format": "date-time" },
        },
      },
    },
    {
      "name": "incident.created",
      "description": "Fires when a new PagerDuty incident is created",
      "delivery": ["webhook", "push", "poll"],
      "inputSchema": {
        "type": "object",
        "properties": {
          "severity": { "type": "string", "enum": ["P1", "P2", "P3", "P4"] },
          "service": { "type": "string" },
          "deduplicate_window_seconds": {
            "type": "integer",
            "default": 0,
            "description": "Suppress duplicate alerts within this window",
          },
        },
      },
      "payloadSchema": { "...": "..." },
      "_meta": { "...": "..." }, // optional; same semantics as on Tool/Resource/Prompt
    },
  ],
  "nextCursor": "...", // present when more pages are available; same semantics as tools/list
}
```

- `delivery` 列出事件类型支持的投递模式，可以是 `"poll"`、`"push"` 与 `"webhook"` 的任意非空子集。没有强制模式。如果客户端无法使用列出的任何模式，就无法订阅该类型。
- `inputSchema` 是用于有效订阅参数的 JSON Schema。参数可以是过滤器（缩小事件流）、转换器（改变载荷）或服务器定义的其他配置。这与工具中的 `inputSchema` / `arguments` 配对一致。与工具相同，属性可以携带 `x-mcp-header` 注解，把相应参数映射到 HTTP 请求头（参阅[来自订阅参数的自定义请求头](#custom-headers-from-subscription-arguments)）。
- `payloadSchema` 是投递事件中 `data` 的 JSON Schema。

**模式演进**。订阅可能在创建它所依据的 `events/list` 响应失效后继续运行。因此，在事件类型使用同一 `name` 的期间，服务器应通过新增内容演进 `inputSchema` 与 `payloadSchema`：

- 可以添加新的可选字段。
- 已有字段不应删除、重命名或更改类型。
- 不应缩小枚举取值范围。
- `inputSchema` 不应收紧到使先前接受的 `arguments` 变成无效。刷新 Webhook 订阅会再次发送这些参数，导致 `InvalidParams`。

对于破坏性变更，应使用新的事件名称发布，并在迁移期间与原名称并行提供服务，期满后再移除旧名称（参阅[移除事件类型和破坏性变更](#event-type-removal-and-breaking-changes)）。

<a id="dynamic-event-types"></a>

#### 动态事件类型

如果可用事件类型的集合在运行时变化，或者某种事件的描述信息（`description`、`delivery`、`inputSchema`、`payloadSchema`）变化，声明了 `listChanged: true` 的服务器便会发送 `notifications/events/list_changed`。例如，加载插件、连接数据源或为模式增加字段。客户端应再次调用 `events/list`，刷新自己的事件类型注册表。这与 `notifications/tools/list_changed` 及 `notifications/resources/list_changed` 的行为一致。

与核心协议的 `list_changed` 通知一样，它仅在 `subscriptions/listen` 流上投递，并且要求客户端明确启用。本扩展在 `subscriptions/listen` 的 `notifications` 过滤器中添加一个字段：

```typescript
export interface SubscriptionFilter {
  // Other existing fields...
  /**
   * If true, receive notifications/events/list_changed.
   */
  eventsListChanged?: boolean;
}
```

如果服务器同意应用过滤器，就在 `notifications/subscriptions/acknowledged` 中回显 `eventsListChanged`。未声明 `listChanged: true` 的服务器会在确认的过滤器中省略此字段。

<a id="event-type-removal-and-breaking-changes"></a>

#### 移除事件类型和破坏性变更

服务器停止提供某种事件类型，或在原事件上不兼容地更改 `inputSchema` 或 `payloadSchema`（与上文的_模式演进_相悖）时，该名称的现有订阅便不再具有有效的契约。服务器应按各投递模式的终止信号结束订阅（参阅[订阅终止](#subscription-termination)）：推送流发送 `notifications/events/terminated`，Webhook 订阅发送 `terminated` 封装。

`error` 的取值如下：

- 类型被移除时，返回 `NotFound` 并携带 `data: {"kind": "event"}`。
- 类型就地修改时，返回 `Unsupported` 并携带 `data: {"feature": "payloadSchema" | "inputSchema", "reason": "schema_changed"}`。

主体的访问权限未变，因此并非 `Forbidden`。客户端 SDK 会重新获取 `events/list`，再按当前描述信息进行订阅，无需将终止视为授权失败。纯增量变更不得终止订阅。

轮询没有需终止的服务器端订阅。轮询已移除的名称时，已经会返回 `NotFound`。事件类型就地更改后，如服务器希望强制客户端重新发现，可以签发编码了模式周期的游标，并对过期游标返回相同的 `Unsupported` 错误。否则，轮询客户端会在下次调用 `events/list` 时发现变化。

<a id="event-occurrences"></a>

### 事件实例

轮询结果的 `events[]` 中的每项、`notifications/events/event` 的参数，以及 Webhook 事件投递的正文，都是 `EventOccurrence`。推送通知还会在 `_meta` 中携带该流的订阅 ID（参阅[基于推送的投递](#push-based-delivery)）。Webhook 投递也会发送不属于事件的控制消息体（参阅[非事件 Webhook 消息体](#non-event-webhook-bodies)）。

| 字段 | 类型 | 必需 | 说明 |
| ----------- | ----------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `eventId` | 字符串 | 是 | 上游事件的稳定标识符，用于订阅内去重。 |
| `name` | 字符串 | 是 | 事件类型名称。 |
| `timestamp` | 字符串（ISO 8601） | 是 | 事件发生的时间。 |
| `data` | 对象 | 是 | 符合该事件类型 `payloadSchema` 的载荷。 |
| `cursor` | 字符串 \| null | 否 | 此事件后的订阅位置。仅用于推送与 Webhook。轮询在响应顶层携带游标。事件类型不支持重放时为 `null`（参阅[游标生命周期](#cursor-lifecycle)）。 |
| `_meta` | 对象 | 否 | 为协议及扩展元数据保留，与其他 MCP 类型上的 `_meta` 一致。不受 `payloadSchema` 约束。 |

`eventId` 标识上游事件，让客户端在同一订阅中去重，例如客户端崩溃重启后的跨轮询去重。它由服务器分配。如果上游提供稳定的事件标识符（例如 Stripe 的 `evt_*`、GitHub 投递 GUID、Kafka 偏移量或 Gmail 消息 ID），服务器应将该值用作 `eventId`。这样，通过多个路径出现的同一上游事件，例如通过 Webhook 推送和轮询补发，会携带相同的 `eventId`，可以去重。去重范围是订阅（即其 `name` 与 `arguments`），与投递方式无关。一个上游事件可以匹配多条订阅，例如“该频道中的消息”及“来自此人的消息”，并在各订阅中携带同一 `eventId`。各订阅都会收到该事件，同一个 `eventId` 在两个不同的订阅中并非重复。只有作者未提供 `eventId` 时，服务器 SDK 才会生成该标识符。

<a id="poll-based-delivery"></a>

### 基于轮询的投递

客户端 SDK 按服务器推荐的间隔调用 `events/poll`。这是协议级操作，并非 LLM 工具调用。

```mermaid
sequenceDiagram
    autonumber
    participant SDK as Client SDK
    participant Server as MCP Server

    loop every nextPollMs
        SDK->>Server: events/poll {name, arguments, cursor}
        Server-->>SDK: {events[], cursor, truncated, hasMore, nextPollMs}
    end
    Note over SDK: LLM invoked only when<br/>events[] is non-empty
```

<a id="request-events/poll"></a>

<a id="request-eventspoll"></a>

#### 请求 `events/poll`

每个 `events/poll` 请求携带一份订阅。客户端有多份订阅时，为每份订阅运行一个轮询循环。

```jsonc
{
  "name": "email.received",
  "arguments": {
    "from": "*@anthropic.com",
    "redact_pii": true,
  },
  "cursor": null, // null = start from now
  "maxAgeMs": 300000, // optional; do not replay events older than this many milliseconds (see Cursor Lifecycle)
  "maxEvents": 50, // optional; cap events returned
}
```

<a id="response-2"></a>

<a id="response-1"></a>

#### 响应

```jsonc
{
  "resultType": "complete",
  "events": [
    {
      "eventId": "evt_001",
      "name": "email.received",
      "timestamp": "2026-02-19T15:30:00Z",
      "data": {
        "messageId": "msg_xyz",
        "from": "dsp@anthropic.com",
        "subject": "MCP spec review",
        "receivedAt": "2026-02-19T15:29:58Z",
      },
    },
  ],
  "cursor": "historyId_99842",
  "truncated": false,
  "hasMore": false,
  "nextPollMs": 30000,
}
```

- `cursor` 对客户端是不透明的。客户端保存，并在下次轮询时传回。在请求中，`null` 意味着“从现在开始”。服务器不返回事件，只返回可供后续轮询的新游标。如果事件类型不支持重放，服务器在响应中可以返回 `cursor: null`。客户端无需持久化游标，始终用 `null` 轮询（见[游标生命周期](#cursor-lifecycle)）。
- `maxEvents` 是可选的返回事件数上限。可用事件数超过上限时，服务器返回部分批次和一个中间游标，并设置 `hasMore: true`。若省略此项，服务器使用自身的默认值。
- `hasMore` 表示返回批次之后是否还有更多事件。为 `true` 时，客户端应忽略 `nextPollMs`，立即用更新后的游标再次轮询，以拉取积压的事件。为 `false` 时，客户端等待 `nextPollMs` 后再次轮询。
- `nextPollMs` 让服务器可以调整轮询频率，例如上游限流时降低频率，观察到活动时加速。`hasMore` 为 `true` 时忽略此项。这是建议值，客户端可以降低轮询频率，例如受自身调度限制时。轮询不保存服务端状态，因此轮询较慢的唯一风险是游标落在上游保留窗口之外，服务器会用 `truncated: true` 报告这一情况。客户端应采用可配置的最小间隔（默认 1000 毫秒），避免行为异常的服务器诱发密集循环。
- 空 `events` 数组表示没有事件发生。这是常见情况，处理开销应该很小。
- 服务器不为客户端保留协议要求的状态。每次轮询请求都是自包含的。客户端提供事件名称、参数和游标，服务器无需记住先前的轮询信息。服务器 SDK 可以保存临时的派生状态，例如用于触发生命周期钩子的轮询租期表，或针对仅主动发出事件的事件类型保存近期事件的环形缓冲区。两者均非响应轮询所必需，可重新构建，也并不专属于某个客户端（见[附录 A](#appendix-a-sdk-guidance-non-normative)）。
- 错误（`NotFound`、`Forbidden`、`InvalidParams`、`Unsupported`）作为标准 JSON-RPC 错误响应返回。由于每个请求只携带一份订阅，因此没有部分成功的模式。

<a id="push-based-delivery"></a>

### 基于推送的投递

推送投递使用长时间保持的 `events/stream` 请求，每份订阅一个请求。客户端为每份订阅打开一条流，服务器在事件发生时投递。请求是带 `id` 的标准 JSON-RPC 请求。`id` 支持用 `notifications/cancelled` 取消请求，且会在此流的每条 `_meta` 消息的 `notifications/events/*` 中回显，使客户端可在 stdio 解复用并发流。

流遵循核心 `subscriptions/listen` 流的相同约定：先发确认通知，随后在每条通知的 `_meta` 中携带订阅 ID，最后以空结果正常关闭流。具体机制因传输方式而异：

- **Streamable HTTP**。`events/stream` 请求通过 POST 发送，并返回 SSE 响应流。客户端通过中止请求流来取消，在 HTTP/1.1 上关闭 TCP，在 HTTP/2 上发送 `RST_STREAM`，无需显式发送取消消息。
- **stdio**。`events/stream` 请求被写入 stdin，服务器在 stdout 上以 JSON-RPC 通知投递事件。客户端发送带请求 `id` 的 `notifications/cancelled` 来取消，因为没有可关闭的连接。

流是逻辑上的，即带此订阅 ID 标记的一系列消息。在 stdio 中，它与所有其他服务器消息共用 stdout。流只携带该订阅的 `notifications/events/*` 消息，不是用于服务器向客户端发消息的通用信道。其他通知（`notifications/tools/list_changed`、`notifications/resources/updated`、进度、日志记录）继续使用核心协议的机制，无需通过此扩展处理。

```mermaid
sequenceDiagram
    autonumber
    participant SDK as Client SDK
    participant Server as MCP Server

    SDK->>Server: events/stream {name, arguments, cursor}
    activate Server
    Server-->>SDK: notifications/events/active {cursor, truncated, heartbeatMs, _meta.subscriptionId}
    loop as events occur
        Server-->>SDK: notifications/events/event {eventId, name, timestamp, data, cursor, _meta.subscriptionId}
    end
    SDK->>Server: notifications/cancelled {requestId} (stdio)<br/>or connection close (Streamable HTTP)
    Server-->>SDK: StreamEventsResult (final frame)
    deactivate Server
```

<a id="request-events/stream"></a>

<a id="request-eventsstream"></a>

#### 请求 `events/stream`

```jsonc
// Streamable HTTP: POST to the MCP endpoint
// stdio: written to stdin
{
  "jsonrpc": "2.0",
  "method": "events/stream",
  "id": 1,
  "params": {
    "name": "email.received",
    "arguments": { "from": "*@anthropic.com", "redact_pii": true },
    "cursor": null,
    "maxAgeMs": 300000,
    "heartbeatMs": 15000, // optional; suggested heartbeat interval (see Lifecycle)
  },
}
```

<a id="event-delivery"></a>

#### 事件投递

如果订阅无效（`NotFound`、`Forbidden`、`InvalidParams`、`Unsupported`），服务器立即返回 JSON-RPC 错误，不会打开流。否则，服务器用 `notifications/events/active` 确认订阅，在其中附上授予的心跳间隔，随后以通知的方式投递事件。

每条 `notifications/events/*` 消息都在 `params._meta["io.modelcontextprotocol/subscriptionId"]` 中携带父级 `events/stream` 请求的 JSON-RPC `id`。该字段是核心协议为订阅流定义的关联键。客户端存在多条并发流时，会用该键将通知路由到对应的流，尤其是所有流共享一个 stdout 的 stdio 场景。

```jsonc
// Confirmation
{"jsonrpc":"2.0","method":"notifications/events/active","params":{"cursor":"historyId_99840","truncated":false,"heartbeatMs":15000,"_meta":{"io.modelcontextprotocol/subscriptionId":1}}}

// Events as they occur
{"jsonrpc":"2.0","method":"notifications/events/event","params":{"eventId":"evt_001","name":"email.received","timestamp":"2026-02-19T15:30:00Z","data":{"messageId":"msg_xyz","from":"dsp@anthropic.com","subject":"MCP spec review"},"cursor":"historyId_99842","_meta":{"io.modelcontextprotocol/subscriptionId":1}}}

// Transient per-occurrence error (stream stays open)
{"jsonrpc":"2.0","method":"notifications/events/error","params":{"error":{"code":-32603,"message":"UpstreamError","data":{"reason":"Gmail API 503"}},"_meta":{"io.modelcontextprotocol/subscriptionId":1}}}

// Final frame when the server closes the stream (StreamEventsResult)
{"jsonrpc":"2.0","id":1,"result":{"resultType":"complete","_meta":{"io.modelcontextprotocol/subscriptionId":1}}}
```

`notifications/events/error` 报告可恢复的失败，例如获取单条上游数据失败。订阅仍保持活动，服务器会重试并恢复。只有 `notifications/events/terminated` 才会结束订阅（参阅[订阅终止](#subscription-termination)）。

缺口（例如游标超出上游的保留窗口）不属于错误。服务器会发送新的 `notifications/events/active`，其中包含 `truncated: true` 及新游标，并继续投递（参阅[游标生命周期](#cursor-lifecycle)）。

在 Streamable HTTP 上，通知是 SSE `data:` 帧。服务器结束流时会把 `StreamEventsResult` 作为最后一条 `data:` 帧发送。如果客户端通过中止请求流来结束，服务器无法发送结果。在 stdio 上，通知是 stdout 中由换行分隔的 JSON 消息。

<a id="lifecycle"></a>

#### 生命周期

- **流终止**。`StreamEventsResult` 是空结果，只携带 `resultType` 和 `_meta` 中的订阅 ID，和 `SubscriptionsListenResult` 一样，并不携带其他信息。它满足 JSON-RPC 中每个请求都有响应的要求。所有有意义的内容都位于之前的通知中。服务器可以写入最后一帧时会发送它。Streamable HTTP 下仅在服务器主动关闭时发送，stdio 下由服务器决定。客户端不得依赖收到此结果。
- **心跳**。服务器必须周期性地在推送流上发送保活消息，让客户端区分没有数据可发与连接失效。心跳格式为 `{"jsonrpc":"2.0","method":"notifications/events/heartbeat","params":{"cursor":"historyId_99850","_meta":{"io.modelcontextprotocol/subscriptionId":1}}}`。`cursor` 表示服务器已检查到的位置，因此即使没有匹配的事件，客户端保存的游标也会推进（参阅[游标生命周期](#cursor-lifecycle)）。事件类型不支持重放时，它为 `null`。在 Streamable HTTP 上，心跳是 SSE `data:` 帧。SSE 注释形式（`: keepalive`）不能携带游标状态，因此不使用。对失效连接的写入会失败，借此服务器还可以发现已经离开的客户端，释放订阅及其相关的上游资源。
- **心跳间隔**。客户端可以在 `events/stream` 参数中通过 `heartbeatMs` 建议一个以毫秒计的间隔。服务器在每个 `notifications/events/active` 的 `heartbeatMs` 中授予间隔，以该值为准。如果建议值符合服务器限制（例如为空闲流预留的 CPU 预算或负载均衡器的空闲超时），便采用建议值，否则会将其限制在可接受范围内。未提供建议时由服务器选择，建议默认为 30 秒。双方应使间隔短于已知中介的空闲超时，例如服务器的负载均衡器或客户端的出口代理，这些设备通常在连接空闲 60 到 100 秒后关闭连接。如果流上经过 `heartbeatMs` 仍没有其他消息，服务器就发出心跳。客户端不应对 `events/stream` 应用默认请求超时，以心跳作为活动信号。如果客户端自 `notifications/events/active` 起经过授予 `heartbeatMs` 值的三倍时间仍没有收到流上的任何消息，应将流视为失效，并使用游标重新连接。在 stdio 上，客户端通过 stdout 的文件结尾检测服务器是否停止，因此心跳只负责推进游标，服务器可以授予较长的间隔。
- **取消**。在 Streamable HTTP 上，客户端中止请求流。在 stdio 上，客户端发送携带 `events/stream` 请求 `requestId` 的 `notifications/cancelled`。无论哪种方式，服务器都必须停止投递事件并释放相关资源。stdio 上，服务器此时可以发送 `StreamEventsResult`。核心协议规定服务器不应响应被取消的请求，因此预期会省略此结果。在 Streamable HTTP 上，请求中止就是终止信号，不发送结果。
- **并发流**。客户端可以同时保持多个 `events/stream` 请求，每份订阅使用一个请求。新增订阅时打开一条新流，移除订阅时只取消对应的流。HTTP/1.1 上每条流占用一条 TCP 连接，因此有大量订阅的客户端实际上依赖 HTTP/2 多路复用。在 stdio 上，并发流共享 stdout，按 `_meta["io.modelcontextprotocol/subscriptionId"]` 进行解复用。服务器 SDK 必须让 `events/stream` 不受并发请求的一般上限限制，因为各推送订阅都是长时间保持的请求，直到取消才结束。
- **失败后重新连接**。如果连接断开（HTTP）或服务器停止发送（stdio），客户端会针对同一订阅，用最后已知的游标发送新的 `events/stream`。客户端应在重新连接前随机延迟一段时间，避免服务器重启后所有客户端同时回来。

<a id="cursor-advancement"></a>

#### 游标推进

推送流上的每条事件通知都包含 `cursor` 字段，表示该事件之后订阅的位置。客户端跟踪每份订阅的最新游标，以便重新连接时使用。对不支持重放的事件类型，服务器可以发送 `cursor: null`（参阅[游标生命周期](#cursor-lifecycle)）。

<a id="webhook-based-delivery"></a>

### 基于 Webhook 的投递

Webhook 投递适用于不便长时间保持连接（推送）或频繁轮询的远程 MCP 服务器。服务器向客户端提供的回调 URL POST 事件。Webhook 订阅受 TTL 约束。客户端建议时长，服务器授予时长。如果客户端在授予的到期时间前停止续期，订阅就会到期。TTL 是服务器控制资源的手段。短期授权可使订阅仅成为可在到期时清理的内存软状态。长期或永不过期的授权则由服务器承担持久化和清理责任（参阅[订阅 TTL](#subscription-ttl)）。

回调 URL 无需指向客户端本身。常见的部署方式是由转发代理接收 Webhook，再通过轮询或推送向客户端提供事件：

```
Upstream → MCP Server → webhook POST → Forward Proxy ← Client (poll or push)
```

```mermaid
sequenceDiagram
    autonumber
    participant SDK as Client SDK
    participant Server as MCP Server
    participant Hook as Webhook Endpoint

    SDK->>Server: events/subscribe {name, arguments, delivery: {url, secret}, cursor, ttlMs}
    Server-->>SDK: {id, refreshBefore, cursor, truncated}
    loop as events occur
        Server->>Hook: POST {eventId, name, timestamp, data, cursor} + Standard Webhooks signature
        Hook-->>Server: 200 OK
        Hook--)SDK: deliver event (implementation-defined,<br/>e.g. forward proxy → poll/push)
    end
    loop before each refreshBefore
        SDK->>Server: events/subscribe (same key, refreshes TTL)
        Server-->>SDK: {refreshBefore', cursor, deliveryStatus}
    end
    opt explicit teardown (else: stop refreshing → TTL expiry)
        SDK->>Server: events/unsubscribe {name, arguments, delivery: {url}}
        Server-->>SDK: (ack)
    end
```

<a id="subscribing-events/subscribe"></a>

<a id="subscribing-eventssubscribe"></a>

#### 订阅 `events/subscribe`

Webhook 投递需要显式的订阅步骤，让服务器知道应向哪里 POST 事件。`events/subscribe` 是幂等的。再次使用同一订阅键（参阅[订阅标识](#subscription-identity)）调用它，会续期 TTL 并更新可变字段。客户端据此保持订阅有效。

```jsonc
{
  "jsonrpc": "2.0",
  "method": "events/subscribe",
  "id": 2,
  "params": {
    "name": "incident.created",
    "arguments": { "severity": "P1" },
    "delivery": {
      "mode": "webhook",
      "url": "https://proxy.example.com/hooks/client123",
      "secret": "whsec_<base64-of-24-to-64-random-bytes>",
    },
    "cursor": null,
    "maxAgeMs": 300000,
    "ttlMs": 3600000, // suggested TTL; omit = server default, null = request no expiry (see Subscription TTL)
  },
}
```

```jsonc
// Response
{
  "resultType": "complete",
  "id": "sub_a3f1c8e2b0d49f7e", // server-derived; stable for this (principal, url, name, arguments)
  "refreshBefore": "2026-02-19T16:30:00Z", // authoritative grant; SHOULD be ≤ the suggested ttlMs; null = no expiry
  "cursor": "cursor_start_001", // safe-to-persist watermark; advances the client's cursor even if no events arrive before the next refresh
  "truncated": false, // true if delivery started later than the supplied cursor
}
```

- `events/subscribe` 仅供 Webhook 投递使用。轮询和推送不需要此方法。
- `delivery.secret` 为必填项。HMAC 签名密钥由客户端提供，服务器不会自行生成。该值必须是 Standard Webhooks 对称密钥，即以 `whsec_` 为字面前缀，后接 24 到 64 个随机字节的 base64 编码。服务器必须以 `InvalidParams` 拒绝其他值。客户端 SDK 应为应用生成密钥，不应提供鼓励手动指定密钥值的接口。
- `id`（仅响应）是服务器根据 `(principal, delivery.url, name, arguments)` 确定性派生的订阅句柄。服务器返回它，以便接收方可以路由投递。每个 POST 都通过 `X-MCP-Subscription-Id` 头发送该值。它在续期和服务器重启后保持稳定。客户端不生成或发送此句柄。
- `cursor`（请求）告知服务器从何处开始投递。`null` 表示“从现在开始”。非空值请求从该位置重放。若该事件类型的上游持久保留事件，服务器就会遵循这一要求。客户端持有游标。服务器不会跨重启为各订阅持久化游标位置。服务器会计算可安全持久化的水位，将其写入每个投递载荷（参阅 [Webhook 事件投递](#webhook-event-delivery)），并在每次订阅或续期响应中返回同一水位，以使客户端在无事件时仍能推进游标。两个来源的语义一致，客户端保存最近收到的值，并在每次续期时提供。订阅仍有效且传入游标位于服务器的在途位置或其之前时，服务器不会作出变更，投递会照常继续。如果订阅已到期或服务器已重启，游标就成为重放起点。因此，客户端始终遵循一条规则，即传递最近持久化的游标。服务器按这条规则幂等处理。
- `cursor`（响应）与服务器写入投递载荷的水位相同，皆可安全持久化。该位置及之前的事件都已被端点确认，或由服务器放弃。在此处返回它，可让客户端在没有事件 POST 的期间推进游标。否则长期没有事件时，客户端保留的游标可能早于上游保留窗口。仍有投递尚未完成时，响应游标位于上游队首或其之前，不会越过未确认事件，所以保存该值不会跳过任何未确认事件。事件类型不支持重放时，其值为 `null`。
- `ttlMs`（可选请求字段）是客户端建议的时长。`refreshBefore`（始终存在且可为 null 的响应字段）是服务器授予的权威值，采用代表订阅到期时间的 ISO 8601 时间戳，或用 `null` 表示永不过期。除非获准永不过期，客户端必须在 `refreshBefore` 之前用相同订阅键再次调用 `events/subscribe`，以保持订阅有效。服务器会在每次续期时重新授予 TTL。参阅[订阅 TTL](#subscription-ttl)。
- `events/subscribe` 在调用方的订阅范围内是幂等的。如果存在相同范围内的同键订阅，服务器会重设 TTL 并就地更新可变字段。如果订阅已经到期，或服务器重启后丢失了该订阅，服务器会使用提供的游标建立新的订阅。
- 服务器按订阅保存带 TTL 的订阅状态，包括事件名称、参数、回调 URL、密钥及派生的 `id`。服务器可自主决定持久化程度，但须与所授予的 TTL 配合。授予短 TTL 的服务器可以将所有状态保存在内存中。如果服务器重启，客户端会在下个续期周期重新订阅。对于由持久化上游支持的事件类型，客户端持久化的游标可恢复缺口期间发生的事件。仅支持发出、不支持重放的事件类型会丢失这些事件（参阅[附录 A](#appendix-a-sdk-guidance-non-normative)）。授予长期或永不过期 TTL 的服务器必须在授予的期限内保留订阅，包括服务器重启后。

<a id="subscription-ttl"></a>

#### 订阅 TTL

每份 Webhook 订阅都有一个在订阅时协商的有效期。客户端提出建议，服务器作出决定，以服务器的响应为准。

- `ttlMs`（请求字段，可选，可为 null 的整数）是客户端建议的有效期，以毫秒计。客户端最清楚自己预计会存续多久。短会话应建议几分钟。持有大量订阅的长期租户可建议数天或更久，无需受服务器任意制定的续期节奏限制。省略此字段表示“使用服务器默认值”。显式提供 `ttlMs: null` 表示请求**永不过期**的订阅。
- `refreshBefore`（响应）是授予时间，应小于或等于建议时长。客户端按其能承诺续期的时间提出建议。如果授予时间更长，服务器可能在客户端预期的生命周期已结束后仍向端点投递。允许的例外是服务端的下限，服务器可将不切实际的短期建议提高到自己的最低 TTL，以避免续期请求激增。无论向哪个方向限制，授予值本身都会体现。客户端读取授予的 `refreshBefore` 并据此安排续期，所以限制授予值不属于错误。协议也没有因 TTL 值拒绝请求的流程。
- `refreshBefore: null` 授予**永不过期**的订阅。订阅一直存在，直到 `events/unsubscribe` 或由服务器终止。除非客户端建议了 `ttlMs: null`，否则服务器不得返回 `null`，因为永不过期超过任何有限建议值。不愿授予无限期的服务器会返回有限的 `refreshBefore`，客户端按一般授予情况处理。

**推荐的授予期限**。对于有限 TTL，多数部署授予几分钟到一天左右即可。两端的成本并不对称。短 TTL 的成本是续期流量，以 O(1/TTL) 增长，只要取值合理便可忽略。上述最低 TTL 就是为了排除过于短的值。长 TTL 的成本在于存放订阅，以及推迟回收废弃订阅，以 O(TTL) 增长。每天续期一次不会对客户端造成显著负担。超过一天后，续期流量的进一步节省几乎为零，而保留成本仍不断增加。如果订阅需要存续更久，适合通过显式请求永不过期（`ttlMs: null`，须符合下文的要求）来表达，而非给定非常长的有限 TTL。这些是制定合理默认值的建议，不是上限。客户端仍可建议更长时长，服务器也可同意。若服务器预期订阅者都是短期的，例如只关注单次 CI 的编程智能体，可合理地把授予上限设为几分钟到一小时。

**TTL 是服务器控制资源的手段**。服务器如需按续期周期清理并使用内存软状态，可授予较短的 TTL。授予较长的 TTL 意味着服务器要将订阅状态保存相应的时间，并具备足够的持久性以兑现承诺。不存在需要坚持的硬性分界。一年的 TTL 实际上接近无限期，从协议中排除 `null` 只会让人申请“999 年”。显式授予永不过期，规范才可以明确对应的义务。授予永不过期的服务器接受以下条件：

- 客户端在任何时候都无须续期或取消订阅。服务器负责保持订阅有效。
- 无法通过续期在重启后恢复。服务器必须跨重启持久保留永不过期的订阅，因为始终不续期的客户端不会检测到无声丢弃的订阅，更无法修复。
- TTL 到期机制不再清理孤立订阅或失效端点。如果在服务器定义的时间窗口内持续投递失败，服务器可以丢弃永不过期的订阅，并应尝试发送 `terminated` 封装。

即使永不过期，客户端仍应偶尔调用 `events/subscribe` 和 `events/list`。续期响应可在事件稀少时推进游标，通过 `deliveryStatus` 反馈投递问题，并重新启用暂停的投递（参阅 [Webhook 事件投递](#webhook-event-delivery)）。定期调用 `events/list` 可缩短无长期连接的客户端发现描述信息变化所需的最长时间。区别在于，这些调用不再是保证正确性的前提。

<a id="subscription-identity"></a>

#### 订阅标识

Webhook 订阅使用复合**订阅键**，用于判断哪些 `events/subscribe` 调用指向同一逻辑订阅。服务器通过该键在订阅时幂等地插入或更新、在取消订阅时查找，并隔离不同租户。

**必须进行身份验证**。调用 `events/subscribe` 和 `events/unsubscribe` 时，必须使用已验证身份的主体。服务器须用 `Forbidden` 拒绝没有授权主体的调用。如果键中不含主体，`(delivery.url, name, arguments)` 元组可被猜出，调用方就可能取消其他租户的订阅或轮换其密钥。未验证身份的 MCP 服务器可以提供轮询和推送，不能提供 Webhook。

**键的组成**。订阅键为 `(principal, delivery.url, name, arguments)`。`principal` 是服务器用于标识已验证身份的主体的统一标识，例如 OAuth `sub`、API 密钥 ID 或服务账户名称。`arguments` 按规范化 JSON 判等。没有由客户端生成的 `id`。订阅由所监听的内容、投递位置及发起人共同确定。

四个组成部分在订阅的生命周期内均不可变。订阅调用任一部分的值不同，就会指向另一份订阅。要更改所监听的内容或投递位置，客户端对旧订阅调用 `events/unsubscribe`，并用 `events/subscribe` 新建订阅。这样可以避免 `name` 或 `arguments` 就地更改之后，服务器配置的上游监听器仍然绑定到旧值。

**派生的 `id`**。服务器根据订阅键确定性地计算 `id`，例如对键的规范化序列化结果计算截断的 SHA-256，并在订阅响应中返回。这是一个路由句柄，不是能力凭据。每次投递都会在 `X-MCP-Subscription-Id` 中携带它，可将其写入日志。知道句柄不会授予任何访问权限。

对现有键执行幂等订阅时，服务器按以下方式更新其余字段：

| 字段 | 现有订阅上的行为 |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `delivery.secret` | 替换。要轮换密钥，客户端在续期时提供新值。服务器应在短暂的宽限期内使用新旧密钥进行双重签名（Standard Webhooks 多签名），使在途投递可用其中任一密钥验证。 |
| `cursor` | 服务器将传入值视为客户端最近持久化的位置。如果订阅仍在运行且游标位于当前在途位置或其之前，便无需处理。如果订阅已到期或服务器已重启，就从该位置启动或恢复投递。服务器仅在启动投递时使用该值，无需继续保存。 |
| TTL | 重新授予。续期携带可更改的 `ttlMs` 建议值，服务器按初次订阅的规则返回新的 `refreshBefore`。因此，客户端可延长或缩短续期周期，也可通过建议有限的 `ttlMs`，将永不过期订阅变成有限期订阅。 |
| `active` | 设置为 `true`。成功续期是客户端的活动信号。如果投递因屡次失败而暂停（`deliveryStatus` 中的 `active: false`），服务器会恢复对待处理事件的重试。 |

**跨租户隔离**。由于键包含 `principal` 和 `delivery.url`，订阅相同 `(name, arguments)` 的两个租户会获得不同的订阅。即使调用方知道另一租户派生的 `id` 也不会获得访问权限，因为所有方法都不接受 `id` 作为输入。

<a id="webhook-event-delivery"></a>

#### Webhook 事件投递

事件发生时，服务器向回调 URL POST 事件：

```
POST https://proxy.example.com/hooks/client123
Content-Type: application/json
webhook-id: msg_2KWPBgLlAfxdpx2AI54pPJ85f4W
webhook-timestamp: 1739980800
webhook-signature: v1,<base64 HMAC-SHA256(secret, "msg_2KWPBgLlAfxdpx2AI54pPJ85f4W.1739980800." + body)>
X-MCP-Subscription-Id: sub_a3f1c8e2b0d49f7e

{
  "eventId": "evt_789",
  "name": "incident.created",
  "timestamp": "2026-02-19T16:00:00Z",
  "data": {
    "incidentId": "INC-1234",
    "title": "Database connection pool exhausted",
    "severity": "P1"
  },
  "cursor": "cursor_xyz"
}
```

- **请求头**。投递采用 [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) 的签名方案（参阅[签名方案](#webhook-security)）。`X-MCP-Subscription-Id` 是携带订阅 `id` 的 MCP 专用请求头，使接收方能够在解析消息体前选择正确的密钥。接收方必须在处理前验证签名，应拒绝 `webhook-timestamp` 早于当前时间五分钟以上的投递，并应根据 `webhook-id` 去重。该键标识投递消息，与事件本身的标识不同。每次重试保留 `webhook-id`，重新生成时间戳及签名。
- 消息体中的 **`eventId`** 标识上游事件。按此字段去重的接收方必须以订阅（`X-MCP-Subscription-Id`）为范围。如果同一个 `eventId` 在两份订阅中分别投递，则视为两次投递，两者都应处理。
- 消息体中的 **`cursor`** 是**可安全持久化的水位**。在该位置及之前，每个事件都已由端点确认或由服务器放弃。服务器根据内存中的重试队列计算该值。在位置 N 之前的事件全部被确认或放弃前，事件 N 的载荷不会包含 `cursor_N`。计算水位要求服务器为每个活动订阅保留在途事件的上游位置和确认状态。这些是仅在内存中存放、受 TTL 约束的状态，重启会丢失，并由客户端续期时重建。不过，服务器 SDK 仍须按订阅维护这些记录。客户端持久化收到的各个游标，在续期时提供最近收到的值始终是安全的。事件类型不支持重放时，服务器可以发送 `cursor: null`，此时没有可持久化的恢复点。端点必须通过所用的事件转发渠道，将 `cursor` 和 `eventId` 提供给消费事件的客户端，因为基于游标的重新订阅恢复依赖客户端先收到并持久化该值。
- **投递模型**。如果响应不是 `2xx`，服务器会对各事件独立执行指数退避重试。Stripe、GitHub、Shopify 以及 Standard Webhooks 规范都采用这一常见 Webhook 约定。因此并发投递与重试可能会乱序到达。接收方用 `webhook-id` 丢弃重试造成的重复投递，并按需使用 `timestamp` 排序。由于载荷中的 `cursor` 是水位，而非事件本身的位置，乱序到达不会使客户端保存不安全的游标。重试应有界。服务器应限制尝试次数及重试时间窗口，例如在不超过 10 到 15 分钟内尝试 3 到 5 次，并且不应无限重试。投递暂停期间（见下文）不计入时间窗口。事件耗尽重试次数后，在计算水位时视为已放弃；如果上游持久保留事件，仍可通过游标重放恢复。如果接收方有意拒收且不希望重试，例如它认出事件已过期或早已处理，可以返回 `410 Gone`。服务器必须将 `410` 视为该次投递不可重试的失败（与 `413` 一样，参阅[投递规范](#webhook-security)），不影响订阅本身。
- **确认语义**。Webhook 端点的 `2xx` 响应表示事件已获接受，服务器无需重试。端点在事件被持久保存或转发之前不应返回 `2xx`。端点确认事件后又丢失事件，能否恢复会取决于客户端最后持久化的游标，那个游标可能早于已丢失的事件。Webhook 模式的至少一次投递只约束服务器和端点之间的行为。能否端到端投递给智能体，要看端点是否遵守此约定。服务器等待响应到何时认定失败（`lastError: "timeout"`）并重试，属于服务器实现细节。常见的超时约为 5 秒。端点因此应及时保存事件或让它进入持久队列，再快速返回 `2xx`，并异步处理耗时操作。
- **订阅与投递的竞态**。因为密钥由客户端提供，接收方在首次投递时即可验证签名，不会出现先收到投递、后获知密钥的窗口。接收方如果收到尚未获得路由指示的 `id`（例如订阅响应尚未传至网关），应返回可重试的状态（`503` 或 `425 Too Early`）。待接收方就绪后，服务器将按退避策略重新投递。根据 `webhook-id` 去重并结合游标重放即可安全处理。这一指引适用于事件投递以及 `gap` 和 `terminated` 封装。它不适用于 `verification` 封装，因为首次订阅时，该消息一定会在接收方收到 `id` 之前抵达（参阅[端点验证](#webhook-security)）。
- **暂停投递**。连续投递失败达到服务器定义的阈值后，服务器可以暂停投递（`deliveryStatus.active: false`）。作为实现建议，最好基于足够样本量中持续的失败率来暂停。例如，在滚动的 60 分钟窗口内至少尝试投递 100 次，且失败率高于 95%。这样，端点短暂波动不会让健康的订阅暂停，而低流量的订阅也不会因几次失败就被暂停。之后续期成功会重新激活订阅（设置 `active: true`），服务器恢复对待处理事件的重试。如果客户端从不续期，订阅会在 TTL 到期时终止。永不过期的订阅没有这一保障。服务器可在持续投递失败后将其丢弃，并且此时应尝试发送 `terminated` 封装（参阅[订阅 TTL](#subscription-ttl)）。

<a id="non-event-webhook-bodies"></a>

#### 非事件类 Webhook 消息体

除 `EventOccurrence` 消息体外，服务器也用 POST 将控制信封发送到回调 URL。顶层含 `type` 字段的是控制信封，其余是 `EventOccurrence`。控制信封也要签名，并使用与事件投递相同的标头（Standard Webhooks 标头和 `X-MCP-Subscription-Id`）。消息体通过 `type` 区分类型，代替事件消息里的 `eventId` 和 `data`。控制信封的 `webhook-id` 是形如 `msg_<type>_<random>` 的消息级标识符，接收端可据此对重试去重。端点必须通过转发事件的同一通道向客户端转发 `gap` 和 `terminated` 信封。`verification` 信封由端点自行处理，在 HTTP 响应中回答，无需转发。客户端可从 `events/subscribe` 的结果得知验证是否成功。

| `type` | 消息体 | 发送时机 |
| -------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `gap` | `{"type":"gap","cursor":"<fresh>"}` | 在两次刷新间检测到缺口时发送，参见[游标生命周期](#cursor-lifecycle)。客户端持久化 `cursor`，并按 `truncated: true` 处理。 |
| `terminated` | `{"type":"terminated","error":{"code":...,"message":...,"data":...}}` | 订阅已结束，例如授权被撤销。服务端已无此订阅。 |
| `verification` | `{"type":"verification","challenge":"<nonce>"}` | 服务器向未经验证的 `(principal, url)` 启用投递前发送，参见[端点验证](#webhook-security)。端点在 `2xx` 响应中原样返回 `challenge` 以确认接收意愿。只有常量时间比较通过后，服务器才启用投递。 |

<a id="webhook-delivery-status"></a>

#### Webhook 投递状态

刷新现有订阅时，`events/subscribe` 响应可以包含 `deliveryStatus` 对象，便于客户端发现投递问题。

```jsonc
// Healthy subscription refresh
{
  "resultType": "complete",
  "id": "sub_a3f1c8e2b0d49f7e",
  "refreshBefore": "2026-02-19T17:00:00Z",
  "cursor": "cursor_xyz",
  "truncated": false,
  "deliveryStatus": {
    "active": true,
    "lastDeliveryAt": "2026-02-19T16:28:00Z",
    "lastError": null,
  },
}
```

```jsonc
// Subscription with delivery failures
{
  "resultType": "complete",
  "id": "sub_a3f1c8e2b0d49f7e",
  "refreshBefore": "2026-02-19T17:00:00Z",
  "cursor": "cursor_xyz",
  "truncated": false,
  "deliveryStatus": {
    "active": false,
    "lastDeliveryAt": "2026-02-19T15:45:00Z",
    "lastError": "http_4xx",
    "failedSince": "2026-02-19T15:50:00Z",
  },
}
```

```jsonc
// Subscription being actively rate-limited (deliveries delayed, not failing)
{
  "resultType": "complete",
  "id": "sub_a3f1c8e2b0d49f7e",
  "refreshBefore": "2026-02-19T17:00:00Z",
  "cursor": "cursor_xyz",
  "truncated": false,
  "deliveryStatus": {
    "active": true,
    "lastDeliveryAt": "2026-02-19T16:28:00Z",
    "lastError": null,
    "throttled": true,
    "retryAfterMs": 60000,
  },
}
```

`deliveryStatus` 是可选项，服务器可以省略。返回时包含以下信息：

- `active` 表示服务器当前是否在投递事件。`false` 表示服务器曾因反复失败而暂停重试，返回此状态的刷新请求已重新激活投递。
- `lastError` 必须是服务器生成的分类字符串，取值为 `connection_refused`、`timeout`、`tls_error`、`http_4xx`、`http_5xx` 或 `challenge_failed`。服务器必须省略端点的原始响应体、标头和状态行，防止通过错误信息泄露回调端点的响应。客户端可以用该字段诊断 Webhook 端点的连接和身份验证问题。`events/subscribe` 同步返回 `CallbackEndpointError` 时，其 `data.reason` 使用相同的分类。
- `throttled`（可选布尔值）用于区分限流和失败引起的暂停。`true` 表示服务器正在限制此订阅的出站投递速率。投递仍会继续，流量减少仅代表投递有延迟。
- `retryAfterMs`（可选整数）随 `throttled` 提供，提示客户端还需等待多久才能恢复正常速率。

`throttled` 和 `retryAfterMs` 仅供参考。服务器未对出站投递限流时不会返回。保护措施如果直接跳过事件，则以 `gap` 信封或 `truncated: true` 报告缺口。

<a id="webhook-security"></a>

#### Webhook 安全

**防范 SSRF。** 服务器必须验证回调 URL。除非服务器显式配置为允许，否则应根据 [IANA IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/) 和 [IPv6](https://www.iana.org/assignments/iana-ipv6-special-registry/) 特殊用途地址注册表拒绝解析为不可全局路由 IP 的 URL。例如 `127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`169.254.0.0/16`、`::1`、`fc00::/7` 和 `fe80::/10`。为防范 DNS 重绑定，每次投递时都必须重新验证地址。服务器先解析主机名并根据拒绝列表检查 IP，再直接连接已经过验证的 IP，同时在 `Host` 标头和 TLS SNI 中使用原主机名，保证校验和连接使用同一地址。订阅成功后，DNS 解析结果仍可能变化。投递请求不得跟随 HTTP 重定向，以免跳转到内部地址。服务器还可以配置允许的回调 URL 模式。

**端点验证（防止流量泛洪）。** 客户端提供的 HMAC 密钥让接收端能 _识别_ 验签失败的伪造投递。为 _防止_ 未经同意的端点收到大量请求，服务器必须通过以下 **任一方式** 确认接收意愿，然后才能开始向回调 URL 投递：

1. **验证握手**。激活前，服务器通过 POST 发送 `verification` 控制信封，其中包含短期有效、只能使用一次的 `challenge` 随机值，签名和标头与普通投递相同。端点在 `2xx` 响应体（`{"challenge":"<nonce>"}`）中原样返回随机值以确认接收意愿，服务器以常量时间比较验证。
2. URL 与服务器配置的 **允许列表** 匹配。
3. 服务器通过自身机制对该 URL 完成过 **带外验证**，例如在服务器控制台注册并确认。
4. **接收端发布公认位置上的文档**。在回调 URL 的 `https` 源站上通过 `/.well-known/mcp-webhook-receiver.json` 提供文档，声明愿意接受 MCP Webhook 投递的路径前缀（例如 `{"receivers": ["/hooks/"]}`）。回调 URL 在声明覆盖范围内即通过验证，对源站的控制权表明接收意愿。服务器沿用投递时防范 SSRF 的网络路径获取文档，可以按源站限时缓存，并遵守 HTTP 缓存标头。验证结果同样按 `(principal, url)` 记录。源站已经公开声明其接收意愿，无需发送验证 POST 请求。能够发布同源静态内容的接收端可自行长期维护这个允许列表，例如为大量订阅提供入口的网关或集成平台。无法在投递源站发布文档的接收端可使用方式 1 至 3。

端点可访问但未原样返回随机值时，返回 `CallbackEndpointError`，并设置 `data.reason: "challenge_failed"`。无法连接则返回相同错误，并附上相应连接故障类别（`connection_refused`、`timeout` 或 `tls_error`）。

首次订阅时，服务器在处理 `events/subscribe` 期间就会发送验证请求，因此 `X-MCP-Subscription-Id` 标头中携带的 `id` 尚未告知接收端。此时接收端无法通过 `id` 查找密钥，应使用已登记、尚未关联任何 `id` 的密钥验签。和普通投递一样，接收端必须先验证签名，有密钥验证通过才回显随机值。此时可将标头中的 `id` 关联到该密钥，无需等待订阅响应。[Webhook 事件投递](#webhook-event-delivery)中关于可重试状态的规定不适用于验证。验证在 `events/subscribe` 调用期间完成。若响应不在 `2xx` 范围，则调用以 `CallbackEndpointError` 失败。

验证结果按 `(principal, url)` 缓存。同一授权主体对相同 URL 的订阅在握手通过、命中允许列表或匹配公认位置文档后，后续刷新及其他 `arguments` 组合可复用该结果。改变 `arguments` 无需再次发送验证 POST，各授权主体的验证结果独立。缓存和订阅一样是内存中的软状态，有 TTL。服务器重启后，在收到下一次订阅请求时重新验证。若服务器跨重启持久化永不过期的订阅，则必须一并持久化其验证状态。这些订阅重启后可直接恢复投递，无需重新订阅，因此存储的验证结果是恢复投递的依据。验证 POST 必须采用与投递一样的 SSRF 防护（连接前验证 IP，禁止重定向），并应对每个目标主机限流。验证失败只通过 `lastError` 中的 `challenge_failed` 分类报告，禁止暴露端点原始响应。

**服务器身份（可选）。** 服务器也可以用非对称密钥（Standard Webhooks 的 `v1a,` Ed25519）为投递和验证 POST 请求签名，将其附在 `v1,` HMAC 签名之后。网关可校验 _具体_ 发送服务器、应用已知服务器允许列表，并在 HMAC 密钥泄露时继续验证。验签公钥必须从客户端已验证身份的源站发现，不能从验证请求或投递消息体获取，否则会退化为首次使用时信任。公钥发布在服务器的 Server Card 上，具体位于 `remotes[].extensionsInfo["io.modelcontextprotocol/events"].webhooks` 对应 MCP 端点条目中的 `signingKeys` 成员，是一套 Ed25519 密钥的 JWK 集（`kty: "OKP"`、`crv: "Ed25519"`）。网关从连接 MCP 时使用的同一源站获取卡片。按 Server Card 对安全相关扩展信息的规定，网关不得使用其他源站上的卡片公钥，也不得使用通过跨源重定向获取的卡片公钥。该位置依赖 [ext-server-card#55](https://github.com/modelcontextprotocol/ext-server-card/pull/55) 为 Server Card 的远程入口加入 `extensionsInfo` 映射。OAuth 的 `jwks_uri`（[RFC 8414](https://www.rfc-editor.org/rfc/rfc8414)）提供授权服务器的令牌签名密钥，Webhook 签名密钥另行发布。密钥有 `kid`，轮换时同时公布新旧密钥。无需验证服务器身份的端点会忽略 `v1a,`。

**TLS 要求。** 回调 URL 必须使用 `https://`。若 `delivery.url` 不使用 `https`，服务器必须拒绝 `events/subscribe` 并返回 `InvalidParams`，防止事件载荷和请求中的 `delivery.secret` 以明文传输。

**签名方案（Standard Webhooks 配置）。** MCP Webhook 投递遵循 [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) 的特定配置。

- 每次投递必须包含 `webhook-id`、`webhook-timestamp` 和 `webhook-signature`。`webhook-id` 标识投递的消息。服务器生成的值必须具有高熵，每条消息（一次订阅的单个事件或一个控制信封）使用唯一标识符，重试时复用相同的值。标识符仅由 ASCII 字母、数字、`_` 和 `-` 组成。禁止从 `eventId` 派生，因为这是上游分配的，可能不能用在标头里，而且与该事件匹配的所有订阅会共用它。控制信封使用 `msg_<type>_<random>` 格式。`webhook-timestamp` 为请求的 Unix 时间戳，单位为秒。
- 签名计算方式为 `HMAC-SHA256(secret, webhook-id + "." + webhook-timestamp + "." + body)`，经 Base64 编码后添加 `v1,` 前缀。`body` 为收到的原始 HTTP 请求体字节，未经过解析或重新序列化。`webhook-id + "." + webhook-timestamp + "."` 前缀使用 UTF-8。`secret` 的值是将 `whsec_` 前缀后的内容以 Base64 解码得到的字节。
- 接收端必须对原始消息体计算 HMAC。
- 轮换时，标头可以包含多个用空格分隔的签名（`v1,<sigA> v1,<sigB>`）。任一签名通过验证，接收端即可接受投递。
- 每次重试都必须重新生成时间戳和签名，确保仍在接收端接受的时限内。接收端应拒绝 `webhook-timestamp` 距当前超过 5 分钟的请求。
- 投递也必须包含 `X-MCP-Subscription-Id`（即订阅的 `id`），以便接收端无需解析消息体即可选择密钥。这是唯一的 MCP 专用标头。其他字段均遵循 Standard Webhooks，可直接使用现有的 Standard Webhooks 验签器。

**密钥生成。** 客户端必须在 `delivery.secret` 中提供签名密钥。服务器不会生成。这样，负责验签的网关或接收端能够从首次投递起完成验签，订阅之后无需再协商密钥。回调端点如果没有对应密钥，验签便无法通过。服务器必须拒绝未采用 `whsec_` 前缀或 Base64 解码后长度不在 24 至 64 字节之间的 `delivery.secret`。客户端 SDK 默认应使用 CSPRNG 生成密钥。

**密钥轮换。** 客户端通过刷新调用提供新的 `delivery.secret`，服务端以幂等更新替换旧值。服务器应在短暂的过渡期内同时用新旧密钥签名，使在途消息可用任一密钥通过验证。轮换由客户端发起。

**回调端点的身份验证。** 本扩展只为 MCP 服务器到回调端点之间定义 HMAC 身份验证。这沿用 Stripe、GitHub、Slack 和 Twilio 等产品 Webhook 的主流做法，并将每个订阅所需的服务端凭据减少到一个密钥。

HMAC 由应用代码在请求完成路由后验证。若基础设施要求路由前就完成身份验证，例如 API 网关要求 `Authorization: Bearer`、云端点要求平台颁发的身份令牌，或网络只接受 mTLS，可将回调指向租户控制的转发代理。代理为 MCP 服务器提供公开端点并校验 HMAC，再按内部网络的要求对下游服务做身份验证。本扩展暂未定义代租户转发 Bearer 令牌、执行 OAuth 客户端凭据授权或附加 OIDC 身份令牌的方式。未来版本可能视实际部署需求纳入。

**投递约定（适用于 WAF 和私有云）。** 网关通常由 WAF、API 网关或 Ingress 控制器提供入口，这些设施需要静态规则来放行合法请求，可依据以下固定属性配置：

- **方法。** 仅使用 HTTP `POST` 投递。
- **Content-Type。** `application/json`。
- **必需的标头。** 每次投递均包含 `webhook-id`、`webhook-timestamp`、`webhook-signature` 和 `X-MCP-Subscription-Id`。WAF 可以在预筛选时丢弃缺少任一标头的请求。真正的安全边界由 HMAC 提供。
- **消息体大小。** 依据[载荷最小化](#payload-minimality)，服务器应将投递消息体控制在 256 KiB 以内。接收端和中间设施可以用 `413 Payload Too Large` 拒绝更大的请求体。服务器必须将 `413` 视为该事件不可重试的失败。
- **TLS。** `https` 必须用于 `delivery.url`。中间设施可以终止 TLS。HMAC 覆盖原始消息体和时间戳，验签可独立于端到端 TLS 进行。
- **User-Agent。** 本扩展未指定。[SEP-1336](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1336) 正在讨论标准 MCP User-Agent 格式。若获采纳，Webhook 投递将沿用。WAF 规则不应凭 User-Agent 决定安全策略。
- **源 IP 允许列表。** 这是纵深防御措施。服务器可以在 Server Card 的 `remotes[].extensionsInfo["io.modelcontextprotocol/events"].webhooks` 中，以 `egressIpRanges` 成员发布由 CIDR 字符串组成的出站 IP 范围数组。该位置依赖 [ext-server-card#55](https://github.com/modelcontextprotocol/ext-server-card/pull/55)。不发布 Server Card 的服务器应在其他渠道公布出站范围。无服务器环境或动态 NAT 中，若网关无法取得固定的 IP 范围，仅验证 HMAC 即可。

<a id="unsubscribing-events/unsubscribe"></a>

<a id="unsubscribing-eventsunsubscribe"></a>

#### 取消订阅：`events/unsubscribe`

`events/unsubscribe` 用于主动清理订阅，调用后会立即释放服务器资源并停止投递 Webhook。通常也可通过停止刷新，等待订阅自然过期。对于永不过期的订阅，`events/unsubscribe` 是唯一可由客户端触发的清理方式。授予永不过期订阅的服务器必须能在收不到该调用时完成清理，参见[订阅 TTL](#subscription-ttl)。

```jsonc
{
  "jsonrpc": "2.0",
  "method": "events/unsubscribe",
  "id": 3,
  "params": {
    "name": "incident.created",
    "arguments": { "severity": "P1" },
    "delivery": { "url": "https://proxy.example.com/hooks/client123" },
  },
}
```

`events/unsubscribe` 用与 `events/subscribe` 相同的键 `(principal, delivery.url, name, arguments)` 查找订阅。客户端提供 `name`、`arguments` 和 `delivery.url`，`principal` 由授权层确定。该方法不接受派生得到的 `id` 作为输入，返回空的 `Result`。

`events/unsubscribe` 只用于 Webhook 投递。轮询订阅是隐式的，客户端只需停止轮询。推送订阅的生命周期跟随 `events/stream` 请求，客户端关闭或取消请求即可退订。

<a id="cursor-lifecycle"></a>

### 游标生命周期

游标由服务器管理，是表示事件流位置的不透明字符串。

**重放由各事件类型选择支持。** 当事件类型不支持重放时，服务器可以在任何投递（轮询结果、推送 `notifications/events/event`、推送 `notifications/events/active` 或 Webhook 载荷）中返回 `cursor: null`。这通常意味着上游只支持推送，没有可按位置访问的历史。客户端收到 `cursor: null` 时不得持久化它或尝试通过它重放。重连或重新订阅时发送 `cursor: null`（从现在开始），接受中断期间的事件无法恢复。服务端应保持一致。同一事件类型如果能返回非空游标，则应始终返回非空游标。如果会返回 `null`，则应始终返回 `null`。这样客户端只需在订阅时判断一次。

**初始游标。** 在任何模式中，传入 `cursor: null` 都表示从现在开始。服务器返回当前位置的新游标。事件类型不支持重放时返回 `null`，且不会重放历史事件。

**省略时视为 `null`。** 请求、响应和投递的载荷中的 `cursor` 都是可空的可选字段。省略 `cursor` 必须与显式传入 `cursor: null` 等同对待。发送方可以省略它来表示 `null`，接收方不得因字段缺失而失败。双方均适用。只有实时事件且不保留历史的服务器可以始终省略，尚无游标的客户端也可在订阅或轮询时省略。

**无事件时推进游标。** 即便没有事件，客户端持久化的游标也需要更新，以免落在上游保留窗口之外。轮询天然支持，因为即使 `events` 为空，每次响应也带 `cursor`。推送通过心跳携带 `cursor`，Webhook 通过每次 `events/subscribe` 刷新的响应携带 `cursor`。三种模式均可安全持久化该值。Webhook 刷新携带的值与投递载荷一样是安全水位，不会越过尚未确认的事件。客户端像保存事件中的游标一样保存它。

**用 `maxAgeMs` 限定重放范围。** 三种模式均可在 `cursor` 旁传入可选的 `maxAgeMs`（整数，单位为毫秒）。有该值时，服务器从传入的 `cursor` 和 `now − maxAgeMs` 中 _较晚_ 的位置开始重放。这样，客户端可用旧游标重新订阅，避免收到大量积压。例如客户端离线了一周，在传入先前的游标时设置 `maxAgeMs: 300000`，最多只会补发最近五分钟的事件。

- 若最早允许重放的位置晚于游标，服务器应在首次响应中（轮询结果、`notifications/events/active` 或 Webhook 订阅响应）设置 `truncated: true`，告知客户端有较早的事件被跳过。
- 上游支持按时间定位（Gmail 的 `after:`、Slack 的 `oldest=` 或 Kafka 的 `offsetsForTimes`）时，服务器应直接定位到该时间。其他服务器可通过重放 `cursor` 后的事件并忽略 `timestamp` 早于下限的事件来满足 `maxAgeMs`。如果开销过高，例如对一周前的游标使用 `maxAgeMs: 300000`，则可改为从当前时刻开始并返回 `truncated: true`，取得同样的客户端行为并避免无谓扫描。
- 服务器也可在 `maxAgeMs` 之外独立限制重放起点，此时必须以 `truncated: true` 报告截断。
- 当 `cursor` 为 `null` 时忽略 `maxAgeMs`，因为 `null` 已表示从现在开始，不涉及订阅开始之前的重放。也会对不支持重放的事件类型忽略该选项。

**缺口和 `truncated`。** `truncated: true` 统一表示服务器从客户端提供的游标之后的位置开始投递，期间有事件被跳过。协议上不区分原因，可能是游标超出上游保留窗口、`maxAgeMs` 所设下限晚于游标，也可能是服务器应用了自身的重放限制。服务器会重新定位到可投递的位置，将该位置作为新的 `cursor` 随 `truncated: true` 返回，并继续投递。客户端无需因此重连或重新订阅。收到 `truncated: true` 代表可能存在缺口。客户端应按缺口处理，例如在需要时通过工具重新读取权威状态，并持久化新游标。

| 模式 | `truncated` 出现的位置 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 轮询 | 结果体中的 `{events:[], cursor:<fresh>, truncated:true, hasMore, nextPollMs}`，不会以 JSON-RPC 错误返回。 |
| 推送 | 在开始时发送一条 `notifications/events/active {cursor:<fresh>, truncated:true, _meta.subscriptionId}`，流中如出现缺口再发送。后续仍通过同一事件流投递。 |
| Webhook | 订阅或刷新响应中的 `{id, refreshBefore, cursor:<fresh>, truncated:true, ...}`。如果在两次刷新之间检测到缺口，服务器通过 POST 发送 `{"type":"gap","cursor":"<fresh>"}` 控制信封，客户端可立即得知。 |

对于不支持重放的事件类型，`cursor` 始终为 `null`，`truncated` 应为 `false`，客户端应忽略后一个字段。

<a id="subscription-termination"></a>

### 终止订阅

授权主体的访问权限被撤销（参见[授权](#authorization)），或事件类型被移除或发生不兼容变更（参见[移除事件类型和破坏性变更](#event-type-removal-and-breaking-changes)）时，服务器会终止订阅。各模式使用相同的嵌套 `error` 结构发送终止信号：

| 模式 | 传输方式 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 推送 | 在事件流中发送 `notifications/events/terminated`。 |
| 轮询 | 下次调用 `events/poll` 时返回 JSON-RPC 错误。 |
| Webhook | 将签名的 `{"type":"terminated",...}` 信封以 POST 发到回调 URL。原订阅已结束，后续刷新视作新订阅。如果终止原因仍存在，则返回 `Forbidden`。 |

```jsonc
// Push
{"jsonrpc":"2.0","method":"notifications/events/terminated","params":{"error":{"code":-32024,"message":"Forbidden","data":{"reason":"Access revoked"}},"_meta":{"io.modelcontextprotocol/subscriptionId":1}}}

// Webhook (POST body)
{"type":"terminated","error":{"code":-32024,"message":"Forbidden","data":{"reason":"Access revoked"}}}
```

`notifications/events/terminated` 的结构为 `{error: {code: integer, message: string, data?: object}, _meta: {"io.modelcontextprotocol/subscriptionId": string | integer}}`，与 `notifications/events/error` 一致，用于报告终止整个订阅。客户端 SDK 应移除订阅，并通知应用。

<a id="ordering-and-delivery-guarantees"></a>

### 顺序与投递保证

扩展协议不提供全局的事件顺序、恰好一次投递或事务一致性保证，也没有跨订阅的逻辑时钟、序列号或顺序约束。提供的能力包括：

- **游标**让客户端可在断线或崩溃后接续读取。
- **`eventId`** 用于客户端在单个订阅内去重，可识别并丢弃重连期间产生的重复事件。
- **单个订阅的顺序。** 对轮询和推送，同一订阅中的事件按服务器产生顺序投递。Webhook 只尽力保持顺序，每个事件独立重试，并发请求和重试都可能使事件乱序到达。每次投递载荷中的安全水位游标始终可以持久化。需要排序的客户端可使用 `timestamp` 字段。所有模式均不保证跨订阅的顺序。
- 三种模式都可实现 **至少一次投递**，前提是游标由持久化上游支撑，且客户端在重连或重启时从最后记录的游标重放。只发出实时事件的类型在服务器重启后只能保证至多一次投递，因为内存缓冲区和游标无法保留。恰好一次投递需要应用层通过 `eventId` 去重。

服务器可以利用游标的不透明性，在其中编码所需信息来实现更强的保证，参见[设计依据](#rationale)。应将客户端和代理设计为能处理乱序和重复事件。需要更强保证的代理应使用工具读取权威状态。

<a id="client-owned-subscription-state"></a>

### 客户端管理订阅状态

三种投递方式的订阅状态均由客户端管理。协议不提供从服务器列出订阅的方法。客户端维护自己的订阅记录，可随时通过幂等的 `events/subscribe`（Webhook）或已存的游标恢复轮询或推送，据此重建服务端状态。

Webhook 中，因客户端崩溃等原因遗留的订阅会在 TTL 到期时被清理。授予永不过期订阅的服务器需要自行清理这些订阅，依据投递失败回收，参见[Webhook 事件投递](#webhook-event-delivery)。

<a id="streamable-http-routing-headers"></a>

### Streamable HTTP 路由标头

客户端经 Streamable HTTP 发送 `events/poll`、`events/stream`、`events/subscribe` 或 `events/unsubscribe` 时，必须将 [SEP-2243](./2243-http-standardization.md) 定义的 `Mcp-Name` 标头设置为 `params.name` 的值，即事件名称。核心协议的 `tools/call` 和 `prompts/get` 也使用相同的源字段。传输中间设施和负载均衡器可以直接按事件类型路由和限流，无需解析请求体。

Streamable HTTP 的编码和验证规则照常适用：

- 若事件名称无法安全表示为普通 ASCII 标头值，则必须使用带哨兵标记的 Base64 格式。
- 服务器按传输层的验证规则检查标头。缺少 `Mcp-Name` 或它与 `params.name` 不匹配时，以 HTTP `400 Bad Request` 和 `HeaderMismatch`（`-32020`）拒绝请求。

`events/list` 没有 `params.name`，也不带 `Mcp-Name`。与其他请求一样，`Mcp-Method` 标头设为 JSON-RPC 方法名。

<a id="custom-headers-from-subscription-arguments"></a>

#### 从订阅参数生成自定义标头

服务器可以对事件类型的 `inputSchema` 属性使用 Streamable HTTP 为工具参数定义的 `x-mcp-header` 注解（[从工具参数生成自定义标头](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#custom-headers-from-tool-parameters)）。这样，中间设施无需解析请求体，即可用订阅参数（例如区域或租户）路由与应用策略。

```jsonc
// In the event type's descriptor
"inputSchema": {
  "type": "object",
  "properties": {
    "region": { "type": "string", "x-mcp-header": "Region" },
    "severity": { "type": "string" }
  }
}
```

```http
POST /mcp HTTP/1.1
Mcp-Method: events/poll
Mcp-Name: incident.created
Mcp-Param-Region: us-west1
```

对工具的传输规则照常适用，使用事件类型替换工具定义，使用 `events/list` 替换 `tools/list`，使用下列请求替换 `tools/call`：

- 使用 Streamable HTTP 的客户端必须支持该注解。客户端经该传输方式发送 `events/poll`、`events/stream`、`events/subscribe`（含每次刷新）或 `events/unsubscribe` 时，必须为 `params.arguments` 中每一个带值且有注解的属性设置 `Mcp-Param-{Name}` 标头，编码遵守传输规范。
- `x-mcp-header` 值遵循传输规范规定的限制。如果事件类型的注解违反限制，客户端必须将该事件类型从 `events/list` 结果中排除，并应记录警告。
- 服务器按传输规范将标头与请求体比对，不匹配时以 HTTP `400 Bad Request` 和 `HeaderMismatch`（`-32020`）拒绝请求。客户端收到错误后应再次调用 `events/list`，并用当前 `inputSchema` 要求的标头重试。
- 使用其他传输方式的客户端可以忽略该注解。

Webhook 投递不属于 MCP 请求，不带 `Mcp-Param-*` 标头。网络中间设施可以看到标头值，因此服务器不应在发件人地址筛选等可能包含敏感数据的参数上加注解。

<a id="error-handling"></a>

### 错误处理

| 名称 | 代码 | 含义 |
| ----------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `InvalidParams` | `-32602` | 请求按静态检查无效。参数不符合事件的 `inputSchema`，回调 `delivery.url` 格式不正确或不是 `https`，或 `delivery.secret` 不是有效的 `whsec_` 值。此为标准 JSON-RPC 错误码。 |
| `NotFound` | `-32023` | 引用的实体不存在，例如未知事件名称，或者没有匹配 `events/unsubscribe` 键的订阅。可根据方法判断，或用 `data.kind`（`"event"` \| `"subscription"`）区分。 |
| `Forbidden` | `-32024` | 已认证的授权主体无权访问该事件和参数组合，或者访问已被撤销。 |
| `ResourceExhausted` | `-32025` | 超出服务端配置的限制或配额。`data.limit` 指出具体限制（如 `"subscriptions"`），`data.max` 可以给出上限。 |
| `Unsupported` | `-32026` | 请求格式正确，但请求的功能或选项无法使用，例如该事件类型不支持请求的投递方式。`data` 指明具体选项（例如 `{ "feature": "deliveryMode", "value": "push" }`）。 |
| `CallbackEndpointError` | `-32027` | 客户端提供的回调端点验证失败或无法访问（仅 Webhook 模式）。`data.reason` 为 `lastError` 中的一种类别（`connection_refused`、`timeout`、`tls_error`、`http_4xx`、`http_5xx`、`challenge_failed`）。 |

五个新增错误码都是 **通用的**，命名也考虑了其他 MCP 场景复用。和 `data` 一样，每个错误通过有类型的 `UnsupportedProtocolVersionError.data` 载荷提供详细信息。这样单个错误码可覆盖一组情况，客户端也可按错误码、方法或带类型的 `data` 字段区分。

**错误码分配。** 核心规范将 JSON-RPC 供实现定义的范围划分为两段。`-32000` 至 `-32019` 保留给实现，规范不作定义。规范按顺序分配 `-32020` 至 `-32099`。本 SEP 申请从分配范围内取得接下来的五个错误码。上表假定采纳本 SEP 时只分配了 `-32020` 至 `-32022`，在获采纳前这些编号均为暂定。新错误码会和已有错误码一起记录在核心架构定义中，未来的 SEP 应复用并避免引入语义重叠的错误码。

<a id="reservations"></a>

### 保留名称

- 方法前缀 `events/` 和通知前缀 `notifications/events/` 保留给本扩展。
- 标签 `io.modelcontextprotocol/events` 保留给本扩展。
- `subscriptions/listen` 通知筛选器的 `eventsListChanged` 字段保留给本扩展。
- HTTP 标头 `X-MCP-Subscription-Id` 及公认位置路径 `/.well-known/mcp-webhook-receiver.json` 保留给本扩展。

<a id="rationale"></a>

## 设计依据

本节记录存在其他合理选项时的设计取舍，方便审阅者检视取舍依据。

<a id="choice-of-delivery-modes"></a>

### 投递模式的选择

**三种投递方式：轮询、推送和 Webhook。** MCP 通常只为一项能力提供一种实现方式，而三种方式让规范和 SDK 的接口规模约为原来的三倍，还引入两种游标放置方式和两种订阅生命周期。需要支持的部署拓扑差异很大，缺少任一方式都会让一部分部署无法接收事件。

- **轮询**是覆盖面最广的方案。它适用于无法发起出站 HTTP 请求、无法维持长连接的无状态或无服务器部署，也适用于位于 NAT 后方且没有公共端点的客户端。延迟受轮询间隔限制。
- **推送**可为 stdio 服务器、本地代理和能保持事件流连接的 HTTP 客户端提供低延迟。每个订阅要求服务器保持一个连接，因此不适用于缩容到零或并发连接数受限的部署。
- **Webhook**无需维持连接即可提供低延迟。要求服务器能发起出站 HTTP 请求，也要求客户端或其代理暴露可访问的端点。

三种方式各有适用场景。无服务器部署无法维持推送，NAT 后方的客户端无法接收 Webhook，重视续航或成本的客户端不适合轮询。若只定义一种方式并用代理提供其余方式，多数部署就需要常驻且受信任的中间设施来保管游标和 Webhook 密钥，因此未采用这一设计。如果实际部署逐渐集中在某些方式上，可重新评估这个决定。

**不强制实现任一种投递方式。** 轮询需要历史记录或缓冲区，推送需要保持连接，Webhook 需要出站 HTTP 和 SSRF 防护。规定任何一种方式为必选都会给部分实现者带来过高负担。扩展本身也由实现主动选择。如果实际部署采用的方式趋于一致，可重新评估。

**每个 `events/poll` 或 `events/stream` 请求对应一个订阅。** 批处理由传输层负责，HTTP/2 复用让每个订阅使用独立请求的成本很低。这样可以避免协议层批处理引入的复杂性，例如合并不同的 `nextPollMs`、表示部分失败、为每项错误分流以及处理重复 ID。HTTP/1.1 客户端持有大量订阅时，应在传输层考虑合并连接。

**使用独立的 `events/stream` 请求。** Tasks 扩展通过在 `subscriptions/listen` 筛选器中添加 `taskIds` 字段投递 `notifications/tasks`，事件推送原本也可以使用 `subscriptions/listen` 筛选器。单个推送订阅有各自的参数、游标、`maxAgeMs`、确认信号、缺口信号、心跳游标和终止错误。将多个订阅合并到共享流会重新面临逐项错误路由和部分失败。单独请求将每个订阅的状态限定于单个 JSON-RPC 请求，也允许客户端增删订阅而不重新打开携带其他通知的流。事件流沿用 `subscriptions/listen` 的约定：先发送确认，每条通知带 `io.modelcontextprotocol/subscriptionId`，正常关闭时返回空结果。SDK 可以复用这套机制。只有不含订阅独立状态的 `notifications/events/list_changed` 会通过 `subscriptions/listen` 传递。

**多媒体流和高吞吐量流不在范围内。** 流式媒体具有截然不同的传输、分帧和背压需求。本提案面向人员和自动化工作流通常产生的事件速率，以控制 SDK 接口的规模。媒体原语需另行提案。

**新增 `events/*` 原语。** 资源通过内容寻址，即 URI 映射到某种表示，且没有参数或游标。在资源订阅上加入筛选参数、重放和三种投递方式，会大幅改变原有模型。是否今后将资源订阅并入事件，见[待定问题](#open-questions)。

<a id="cursors-replay-and-reliability"></a>

### 游标、重放与可靠性

**可靠有序投递是可选能力。** 部分应用对此有需求。游标抽象使可持久化的上游能够实现可重放的至少一次投递。很多上游只能推送，无法提供历史。服务器可返回 `cursor: null` 以表明不支持重放。

协议连接 Gmail、Slack、PagerDuty 等众多上游，各有自身的一致性模型。为所有 MCP 后端统一一致性模型时，要求过低则无法满足需求，过高则无法普遍实现。需要更强保证的服务器可自行提供。例如，Kafka 主题的 MCP 封装可用分区偏移量作为游标，并在单个分区内实现恰好一次投递。数据库的变更数据捕获服务器可用 LSN 作为游标并保证因果顺序。游标不透明，服务器可以编码序号、时间戳或复合位置。对响应新邮件、分拣告警、回复消息等多数代理场景，可去重的最终一致性已足够。

**只用起始时间（`maxAgeMs`）限定重放范围。** 可重放的系统普遍支持按时间定位，例如 Kinesis 的 `AT_TIMESTAMP`、JetStream 的 `by_start_time`、Kafka 的 `offsetsForTimes`，以及 RabbitMQ、Pulsar 和 Pub/Sub 的按时间查找。按数量订阅（例如最近 N 条）常要求上游向后查找，许多系统无法高效执行，而且从哪一端计数也有歧义。

**游标在没有事件时也会推进。** 推送由心跳携带游标，Webhook 由刷新响应携带，轮询本来就会在空结果中返回。长时间无事发生也可能让旧游标超出上游保留窗口，反而收到误导性的 `truncated: true`。本设计利用已有的周期消息更新游标，无需添加流量。

**客户端建议心跳间隔，服务器批准最终值。** 双方各自了解自身的限制。网络不稳定的客户端想更快发现断开，移动端希望减少唤醒，服务器需要控制空闲流所占资源，双方也都可能经过会关闭空闲连接的中间设施。固定间隔难以普遍适用。沿用 Webhook TTL 的建议和批准模式，让双方都能表达限制，并由服务器决定。心跳既用于探测连接存活，也用于推进游标。扩展特有的需求是推进游标，存活探测未来可能纳入核心协议，参见[待定问题](#open-questions)。

**`eventId` 由服务器分配，应使用上游的稳定标识符。** 同一上游事件经不同路径投递（如 Webhook 实时发送和轮询补发）时，客户端需要能将其去重。只有服务器开发者未提供标识符时，服务器 SDK 才生成。

**`webhook-id` 与 `eventId` 分开。** `webhook-id` 在传输层标识单条投递消息，供接收端按 Standard Webhooks 约定去除重试。`eventId` 在应用层标识上游事件。一个上游事件可能匹配多个订阅，再投递到同一接收端。如果 `webhook-id` 使用 `eventId`，接收端按 `webhook-id` 去重时就会只接收第一条投递，并悄悄丢弃其他投递。服务器生成的 `webhook-id` 适用于标头且不含 `.`，不会让待签名字符串产生歧义，而上游控制的 `eventId` 可能含有分隔符。Svix 等 Webhook 基础设施也会自行生成 `webhook-id`，因此这一拆分兼容现有发送端。

**协议层不提供流量控制。** 此版本未引入信用额度或令牌式背压。MCP 事件流水线的主要瓶颈是模型推理。单个事件可能需要数秒乃至数分钟，相比之下，上游投递所需时间很短。当前由消费者处理速度决定吞吐量，以下措施已足够：

- **传输层背压。** 客户端停止读取连接时，TCP 流量控制会限制服务器发送。stdio 的操作系统管道缓冲区也有同样效果。
- **服务端控制频率。** 推送时，服务器控制检查上游和投递事件的频率。轮询时，服务器通过 `nextPollMs` 明确限制客户端请求速率。
- **Webhook 限流状态。** 服务器可在下一次刷新时通过 `deliveryStatus.throttled` 和 `retryAfterMs` 报告出站 Webhook 投递的限流状态，供客户端观察。
- **客户端设置优先级。** LLM 忙碌时如果到达多个事件，客户端 SDK 可以按类型、严重程度或新旧排序。若某个耗时事件阻塞后续事件，SDK 可为每个订阅维护一个队列，让代理框架并发处理，或按优先级处理。

当前已知的缺口是 **推送重连后的重放**。客户端持旧游标重连时，可能在事件流上突发收到大量积压，协议层没有轮询中 `maxEvents` 和 `hasMore` 一样的限制。目前依靠 TCP 背压及服务器控制速率。若未来有高吞吐量事件流，需要生产端背压或重放上限，可以在保持兼容的前提下增加基于信用额度的流量控制扩展。

<a id="webhook-design"></a>

### Webhook 设计

**采用 Standard Webhooks 配置**（`webhook-id`、`webhook-timestamp`、`webhook-signature`、`v1,` HMAC、`whsec_` 密钥，以及多签名轮换）。大多数语言都有现成的验签库，并可沿用定义好的非对称签名方式 `v1a,`。代价是依赖外部社区规范，所选规范范围小、稳定，可固定版本，未来也可替换。

**每个订阅的 Webhook 密钥必须由客户端提供。** 这样既没有服务器生成每订阅密钥时回写发生的竞态，也无需为每个回调端点另行登记密钥。通过 HMAC，可以确认投递属于 _该端点_ 发起的订阅，以抵御第三方 _欺骗_。强制验证端点另可防止第三方 _流量泛洪_。

**激活投递前必须验证端点。** HMAC 用于防止伪造。借鉴 WebSub、SNS 和 Event Grid 的同意握手机制，可将未经同意时的验证流量限制为每个 `(principal, victim-url)` 一次 POST。缓存以 `(principal, url)` 为键，各授权主体独立验证。允许列表、带外验证及公认位置文档适用于不便实时握手的接收端，例如在控制台注册的应用和能证明其源站控制权的网关。

**通过可选的非对称签名向端点证明服务器身份。** HMAC 密钥与端点共享，所以要求证明 _哪一台_ 服务器发送投递的网关需要非对称签名来实施服务器允许列表。非对称签名为可选功能，减少简单服务器和无服务器部署管理密钥的成本。公钥必须来自已验证身份的源站，防止服务器允许列表退化为首次使用时信任。

**Webhook 订阅由 `(principal, delivery.url, name, arguments)` 标识，必须进行身份验证，服务器派生的 `id` 仅用于路由。** 元组包含订阅的全部语义属性，因此可实现幂等订阅，客户端无需另行生成或持久化一个订阅标识。派生的 `id` 不能用于授权。Webhook 要求经认证的授权主体，以防不同租户取消他人的订阅或替换他人的密钥。也考虑过由服务器或客户端生成 `id`，但元组避免了维护额外状态或生成高熵值的要求。

**服务器通过批准的 TTL 控制服务端订阅的持久性。** 推送订阅的作用域是连接，轮询的作用域是请求，Webhook 订阅耐久性则由服务器批准的 TTL 决定。客户端维护权威订阅列表，重新订阅即可重建服务端状态。使用内存软状态的服务器可批准短 TTL，崩溃后客户端可自行恢复，客户端消失后服务器资源不会一直占用。批准长期订阅或永不过期订阅的服务器，则负责在授予期限内持久保存。服务器若要列出全部订阅，需要逐个授权主体枚举。

**Webhook TTL 由客户端建议，以服务器批准的值为准。** 除非需要满足服务端下限，批准值通常不应超过建议值。也可批准 `ttlMs: null` 以表示永不过期。客户端了解自身的生命周期。持有大量订阅的长期租户可按自身需要设置刷新频率，类似 SIP 的 `Expires` 和 WebSub 的 `lease_seconds`。最长不超过建议值，可防止投递超过客户端预期的存续时长。允许设下限，可防止刷新请求过于频繁。提供不设过期时间的选项，比事实上已近乎无限的年级 TTL 更明确，也让规范能规定批准方的实际义务，包括持久存储、基于失败回收，以及无法依赖退订请求。

**Webhook 回调必须使用 `https`。** 以明文传输会暴露事件载荷和订阅请求内的 `delivery.secret`。2026 年的正规远程服务器部署均应配置 TLS。

<a id="error-codes"></a>

### 错误码

**除基本的 `InvalidParams` 外，用五个通用错误码及带类型的 `data` 表达细节。** 早期草案定义了七个事件专用代码，含 `EventNotFound`、`TooManySubscriptions`、`EndpointVerificationFailed`、`InvalidCallbackUrl`、`SubscriptionNotFound`、`DeliveryModeUnsupported`。用一个通用错误码和带类型的 `data` 区分同类错误，可节省公共错误码范围，供未来 SEP 复用。客户端仍可通过错误码、方法或 `data` 区分需处理的不同情况。静态请求错误归入 `InvalidParams`。是否应分配新错误码，或像核心协议处理资源不存在那样归入 `InvalidParams`，仍是[待定问题](#open-questions)。

<a id="relationship-to-existing-primitives"></a>

### 与现有原语的关系

- **资源。** `notifications/resources/updated` 保持原样。事件是独立原语，适用于无法映射到特定资源的领域相关变化。服务器可借助事件实现资源监视。两种机制独立。
- **工具。** 事件和工具在应用层组合。事件到达后，代理分析该事件，并可调用工具作出响应。具体的事件到工具的绑定由应用决定。
- **提示。** 将来可以增加与事件绑定的提示，即在特定事件触发时实例化的提示模板。本扩展未涵盖。
- **采样。** 事件可以触发 LLM 推理。是否针对某一事件调用模型由客户端决定。

<a id="related-work"></a>

### 相关工作

[SEP-2495](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2495)（事件驱动的工具调用）解决服务器推送事件如何重新进入 LLM 的问题。这是本扩展交由客户端处理的应用层步骤，参见[将事件交给模型](#delivering-events-to-the-model)。两项提案彼此互补。

<a id="out-of-scope-for-this-revision"></a>

### 本版本未涵盖的能力

- **能重放订阅前历史的持久订阅。** 目前可从当前时间点开始建立订阅和游标。不提供重放早于订阅建立时间的事件的机制。
- **消息队列绑定。** 本扩展不定义适用于 SQS、MQTT、Kafka、Pub/Sub 等消息队列的专用绑定。若要通过消息队列高可用地投递，可部署 MCP 代理，以轮询、推送或 Webhook 接收事件，再写入组织内的消息队列。客户端使用队列的原生客户端读取。这样协议仍与传输方式无关，也能对接任意中间件。
- **复杂的参数查询语言。** 参数是简单的键值对，未引入 CEL、JSONPath 或复杂谓词语言。服务器通过 `inputSchema` 定义其参数语义。
- **跨服务器的事件路由。** 本扩展未定义用一台服务器的事件触发另一台服务器工具的方法。由应用和编排层负责。
- **绑定事件的提示。** 留待后续版本。
- **保证投递。** 参见[顺序与投递保证](#ordering-and-delivery-guarantees)。
- **事件架构版本管理。** 事件类型和事件实例没有 `schemaVersion` 字段，订阅时无需协商版本。此版本允许以向后兼容方式扩展架构，移除或发生破坏性变更时由服务器终止订阅。将来可考虑在协议内加入架构指纹，比如在描述符的 `_meta` 中提供 `payloadSchema` 的哈希，并在每个 `EventOccurrence` 中返回，帮助客户端精确检测漂移。可等核心协议确定工具命名和版本管理方案后再考虑。

<a id="backward-compatibility"></a>

## 向后兼容性

本扩展以新增项实现，定义了 `events/` 下的新方法、`notifications/events/` 下的通知、`subscriptions/listen` 筛选器上的一个新可选字段，以及五个新错误码。保留原有消息，包括 `notifications/resources/updated` 和 `list_changed` 通知。

- 不提供扩展的服务器收到 `events/*` 时返回 `-32601`（找不到方法），没有实现扩展的客户端不会发送这些方法。
- 协议版本 `2025-11-25` 及更早版本没有定义本扩展。
- 本 SEP 之前的设计原型曾声明顶层 `events` 能力，至少有一个已部署客户端读取它。本扩展要求针对原型编写的实现迁移到[能力协商](#capability-negotiation)描述的 `extensions` 条目。其他方法和载荷保持与原型一致，除了错误码的数值，以及 `2026-07-28` 版要求结果包含的 `resultType` 字段。

<a id="security-implications"></a>

## 安全影响

<a id="threat-model"></a>

### 威胁模型

下表列出本扩展防范的威胁及对应机制。关于载荷和授权的威胁涉及所有模式。其余威胁涉及需要向客户端提供的 URL 发送出站请求的 Webhook 模式。

| 威胁 | 防范机制 |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 通过事件载荷实施提示注入 | 将载荷视为不受信任的数据。与工具结果一样，客户端在交给 LLM 前先清理或进行沙箱隔离。服务器最小化载荷以缩小注入面。参见[不受信任的载荷](#event-payloads-are-untrusted-data)和[载荷最小化](#payload-minimality)。 |
| 事件基础设施（日志、队列、缓冲区）泄露个人身份信息或敏感数据 | 最小化载荷，仅投递初步处理所需字段，例如发件人、主题和 ID，并按需通过工具获取全部内容。参见[载荷最小化](#payload-minimality)。 |
| 未经授权订阅，或权限撤销后继续投递 | 订阅时检查权限，拒绝时返回 `Forbidden`。投递期间定期重新验证，权限丢失时以 `terminated` 信号结束订阅。参见[授权](#authorization)。 |
| 将收到事件误当作有权执行操作 | 操作发生时授权。代理响应事件时按正常 MCP 流程授权，收到事件不赋予权限。参见[授权](#authorization)。 |
| SSRF 和 DNS 重绑定（服务器向内部主机发送意外请求） | 投递时根据 IANA 特殊用途地址注册表验证 IP，直接连接已验证的 IP，保留原来的 Host 与 SNI，禁止重定向。可额外配置回调 URL 允许列表。参见[防范 SSRF](#webhook-security)。 |
| 反射和放大型 DDoS | 投递激活前必须验证端点，按 `(principal, url)` 缓存结果，并对订阅和各投递目的地实施限流。参见[端点验证](#webhook-security)。 |
| 伪造投递（端点处理虚假事件） | 采用每订阅独享的 HMAC（Standard Webhooks `v1,`），接收端先验签再处理。参见[签名方案](#webhook-security)。 |
| 冒用服务器身份 | 可选的非对称签名（`v1a,`），公钥只从可信服务器源站获取，便于网关使用已知服务器允许列表。参见[服务器身份](#webhook-security)。 |
| 重放截获的投递消息 | 根据 `webhook-timestamp` 控制有效时间，超过 5 分钟即拒绝。以 `webhook-id` 去重，并采用短期、一次性验证随机值。参见[签名方案、端点验证](#webhook-security)。 |
| 签名密钥泄露 | 每个订阅使用独立密钥，限制影响范围。由客户端发起轮换，过渡期内双重签名。可选用非对称签名作纵深防御。参见[密钥轮换、服务器身份](#webhook-security)。 |
| 在传输途中窃听载荷和 `delivery.secret` | 强制 TLS。回调 URL 只接受 `https`，含非 `https` URL 的订阅请求会被拒绝。参见[TLS 要求](#webhook-security)。 |
| 跨租户篡改订阅（退订或轮换另一租户的密钥） | Webhook 要求认证授权主体，订阅标识包含 `principal`。派生的 `id` 只用于路由。参见[订阅标识](#subscription-identity)。 |
| 错误详情泄露回调响应或内部服务信息 | `deliveryStatus.lastError` 只返回固定分类字符串，禁止返回端点的原始响应体、标头或状态行。参见[Webhook 投递状态](#webhook-delivery-status)。 |
| 服务器资源耗尽（订阅请求过多） | 使用 `ResourceExhausted` 限制。若客户端不刷新，Webhook 订阅在服务器授予的 TTL 到期后失效。授予长期或永不过期的 TTL 代表服务器接受相应存储负担。参见[错误处理](#error-handling)和[订阅 TTL](#subscription-ttl)。 |

<a id="event-payloads-are-untrusted-data"></a>

### 事件载荷是不受信任的数据

必须像处理工具结果一样审慎处理事件载荷。它们来自外部系统，可能包含：

- 试图劫持模型行为的提示注入文本，例如嵌在电子邮件主题中的假指令。
- 畸形或恶意的数据。
- 不应转发或记录的个人身份信息。

客户端将事件载荷交给 LLM 前，应遵循规范为工具结果制定的安全模型，先清理载荷或将其隔离在沙箱中。

<a id="payload-minimality"></a>

### 载荷最小化

服务器应将事件载荷限制在识别和初步处理事件所需的范围内。例如，电子邮件事件只需带发件人、主题和邮件 ID。客户端可在需要时通过工具获取正文。这能减少个人身份信息在日志、队列、缓冲区等基础设施中的暴露，并缩小注入面。

<a id="authorization"></a>

### 授权

**订阅时。** 调用方已通过身份验证时，服务器必须检查授权主体是否有权使用给定参数订阅请求的事件类型。例如 Slack 服务器要检查用户是否有权访问指定频道。未开启身份验证的服务器只可提供轮询和推送，可以采用自身的服务端策略，也可以接受所有订阅。

**投递时。** 服务器应定期重新验证权限。若用户权限被撤销，例如被移出 Slack 频道，则服务器通过各投递方式对应的信号终止订阅，参见[终止订阅](#subscription-termination)。

**操作时。** 接收事件不授予执行操作的权力。代理响应事件的操作（例如调用工具）仍须走正常 MCP 授权流程。

<a id="governance"></a>

### 治理

本扩展为以下治理能力提供支持，具体机制由实现决定。

- **审计。** 客户端持有所有订阅状态。企业代理运行时可以查看客户端 SDK 的订阅记录并记录所有由事件触发的操作。
- **策略。** 客户端应支持在收到事件之后、执行操作之前评估策略。策略语言由应用决定。
- **紧急停用。** 轮询可停止发起请求。推送可中止请求流（HTTP）或发送 `notifications/cancelled`（stdio）。Webhook 可调用 `events/unsubscribe` 立即终止，也可停止刷新，等待 TTL 过期。永不过期的订阅须显式退订。
- **限流。** `nextPollMs` 让服务器能够动态控制轮询频率，客户端应遵守。企业部署可另外实施速率限制。

<a id="reference-implementation"></a>

## 参考实现

SEP-2133 要求扩展类 SEP 在审查前，先在官方 SDK 中有一份参考实现。目前有：

- **官方 TypeScript SDK 中的服务端和客户端。** [typescript-sdk#3209](https://github.com/modelcontextprotocol/typescript-sdk/pull/3209) 在双方实现了扩展的三种投递方式（轮询、推送和 Webhook），由实验性的 `ext/events` 子路径公开，正在接受审查。
- **官方 Python SDK 上的服务端。** [`mcp-webhook-events`](https://github.com/s1980amber-commits/mcp-webhook-events) 在 Python SDK 上直接加入 `events/list`、`events/subscribe` 和签名的 Webhook 投递。[实际测试报告](https://github.com/modelcontextprotocol/experimental-ext-triggers-events/issues/8)记录了它与已部署第三方客户端的 Webhook 端到端互操作情况，涵盖验证握手。
- **一致性测试。** 本 SEP 的测试套件已提交审查。[conformance#521](https://github.com/modelcontextprotocol/conformance/pull/521) 包含五个服务端场景（发现、轮询、推送、Webhook 订阅和 Webhook 投递）。基于 #521 的 [conformance#541](https://github.com/modelcontextprotocol/conformance/pull/541) 包含四个客户端场景。每项检查都引用了所测试的 SEP 要求。
- **实际测试报告。** stdio 重启恢复的报告已发布在工作组仓库（[#6](https://github.com/modelcontextprotocol/experimental-ext-triggers-events/issues/6)）。

<a id="open-questions"></a>

## 待定问题

1. **客户端 SDK 应如何向代理框架公开事件？** 可以把事件注入上下文、作为一种特殊消息类型，或通过类似工具调用的回调传递。属于 SDK 设计范畴，协议可给出指导。

2. **是否需要将资源订阅和 `list_changed` 通知改用事件表示？** 现有的 `resourceSubscriptions` 筛选器、`notifications/resources/updated` 流程和 `notifications/{tools,resources,prompts}/list_changed` 通知实际上组成了仅支持推送的专用事件通道。将它们并入事件原语后，可支持游标、轮询、Webhook 和重放，也可减少规范中并行的机制。例如，可保留 `mcp.resource.updated` 事件类型（参数为 `{uri}`）以及 `mcp.{tools,resources,prompts}.list_changed` 事件类型。代价是要为现有客户端提供迁移路径，还需决定协议是否为事件名保留 `mcp.*` 前缀。

3. **一个订阅能否覆盖多个事件名称并共享一个游标？** _（采纳会使线协议不兼容。）_ 一些上游通过一条有序变更流输出多种事件。监视 Kubernetes 命名空间会产生 Pod、Deployment 和 Event 对象，一个 Kafka 主题可有多种消息类型，Slack Socket Mode 连接会传递消息和反应。当前客户端若同时需要 `k8s.pod_phase_changed` 和 `k8s.oom_killed`，要建立两份有各自游标的订阅，服务器也要对同一 API 服务器发起两项并行监视。可选方案有：（a）按事件名订阅，服务端 SDK 内部合并上游连接，避免修改协议，但增加 SDK 复杂度；（b）允许订阅的 `name` 为数组，让一个游标涵盖一组事件类型，需要改变协议，可简化服务端，但客户端需分流；（c）在注册时引入事件组。TypeScript SDK 对 Slack 和 Kubernetes 做压力测试时都遇到过此问题。

4. **MCP 任务状态变更是否应作为事件提供？** 目前客户端可以轮询 `tasks/get`，或从活跃的 `subscriptions/listen` 流中收到 `notifications/tasks` 来了解任务状态变化。可保留 `mcp.task.updated` 事件类型（参数 `{taskId}`，载荷 `{status, progress?, result?}`），让启动任务后已断开的客户端通过轮询或 Webhook 获知结束状态。例如启动长任务后合上电脑，之后仍收到完成通知。与问题 2 类似，需要考虑保留 `mcp.*` 前缀、迁移方式，以及合并机制是否值得引入耦合。[experimental-ext-triggers-events#2](https://github.com/modelcontextprotocol/experimental-ext-triggers-events/pull/2) 有一份草案。

5. **应该分配新错误码，还是使用 `InvalidParams` 和带类型的 `data`？** 本 SEP 申请五个通用错误码。核心协议在资源不存在的场景已将 `-32002` 替换为 `-32602`，Tasks 扩展对未知任务 ID 也使用 `-32602`。此扩展的错误码还随 `terminated` 信号传送，客户端据此作出决定：`NotFound` 和 `Unsupported` 表示重新发现和订阅，`Forbidden` 表示停止。保留不同的错误码更便于实现这种区分。

6. **是否应该将事件流存活检测移入核心协议？** 区分空闲和已断开的流是 `subscriptions/listen` 和其他长时请求共同面对的传输层问题。如果核心协议提供可协商间隔的保活机制，本扩展便可用核心协议检测存活，`notifications/events/heartbeat` 仅用于在没有事件时推进游标，发送频率也可降低。

<a id="appendix-a-sdk-guidance-non-normative"></a>

## 附录 A：SDK 实现指南（非规范性）

<a id="server-sdk-guidance"></a>

### 服务端 SDK 指南

服务端 SDK 应让实现事件和实现工具一样简单。服务器开发者编写一个检查游标之后有何变化的函数，由 SDK 根据客户端请求处理三种投递方式。各种方式共用同一个检查函数。

默认情况下，服务器开发者无需声明每种事件类型支持的投递方式。SDK 根据服务器配置和传输方式推断：

- 提供检查函数时，**轮询**由它驱动，否则由 SDK 使用接收已发出事件的环形缓冲区提供支持，见下文 _仅发送的事件类型_。SDK 默认应启用轮询，开发者可显式关闭。
- 支持流式传输（Streamable HTTP 或 stdio）时，可用 **推送**。
- 服务器配置了 `webhook_ttl` 时，可用 **Webhook**。

SDK 以以上规则计算 `events/list` 响应中的 `delivery` 数组，并去除开发者显式关闭的方式。服务器对某种事件调用 `server.emit()` 时，还可让推送和 Webhook 实时投递，无需 SDK 内部轮询。

```python
@server.event(
    name="email.received",
    description="New email arrives",
    input_schema={ ... },
    payload_schema={ ... },
)
async def check_email(context, arguments, cursor):
    """Called by the SDK for all delivery modes."""
    if cursor is None:
        # Bootstrap: return current position, no events
        current = await gmail.history().get_current_id()
        return EventResult(events=[], cursor=current)

    history = await gmail.history().list(startHistoryId=cursor)
    events = []
    for msg in history.messages:
        if matches_arguments(arguments, msg):
            data = {"messageId": msg.id, "from": msg.sender, ...}
            if arguments.get("redact_pii"):
                data = redact(data)
            events.append(Event(name="email.received", eventId=msg.id, data=data))
    return EventResult(events=events, cursor=history.historyId)
```

SDK 会根据投递方式在不同情形调用该函数，服务器开发者可以编写通用的实现。

**轮询模式。** SDK 收到 `events/poll` 请求时调用检查函数并返回结果，服务器不维护状态。

**推送模式。** SDK 支持两种模式：

- **轮询驱动的推送（默认）。** SDK 为每个推送订阅维护内部轮询循环，定期调用检查函数并向流写入事件。这是封装仅能轮询的 API（例如 Gmail 历史端点）最简单的方式。
- **直接发出。** 真正支持推送的上游（Webhook、WebSocket 监听器、变更流等）可通过 `server.emit()` 直接发出事件。SDK 将事件路由到所有订阅与之匹配的活动推送流。

推送状态随 `events/stream` 请求而存在。关闭请求时，SDK 停止所有循环和侦听工作。

**Webhook 模式。** SDK 仍使用轮询驱动或直接发出两种模式，将带 HMAC 签名的事件 POST 到订阅者的回调 URL。SDK 在服务器配置的上限内授予每个 Webhook 订阅的 TTL。批准的 TTL 较短时，保存在内存即可。如果服务器重启，所有 Webhook 订阅都会丢失，客户端在下次刷新时使用上次持久化的游标重新订阅。由持久上游支撑的事件类型可无缝续传。只支持实时事件的类型会丢失停机期间的事件。此做法以短 TTL 加刷新来省去持久化订阅的开销。服务器若允许长期或永不过期的 TTL，则必须在授予的期限内持久化订阅。若开发者未配置持久化存储，SDK 应拒绝将 TTL 上限设为永不过期。

```python
# Short granted TTLs let the SDK keep subscription state in memory.
# Clients refresh before expiry, so nothing needs to survive a restart.
server = MCPServer(
    webhook_ttl=timedelta(minutes=30),  # cap on granted TTL; client suggestions are clamped to at most this
)
```

**直接发出适用于所有模式。** 调用 `server.emit()` 时，SDK 将事件路由到事件名匹配的所有活跃订阅。SDK 支持两种发出模式：

- **广播发出。** 服务器不指定订阅，直接发出事件。SDK 使用开发者提供的两个钩子函数，分发给该事件类型的各个活跃订阅：
  - `match(ctx, event, arguments) -> bool` 决定订阅是否接收事件。如果未提供该函数，则匹配事件名的所有订阅都会接收。
  - `transform(ctx, event, arguments) -> event` 为各订阅构造载荷，例如调用 `redact_pii`，或按订阅者的 `expand` 参数增减字段。如果未定义该函数，则按原样投递。

  `ctx` 携带订阅的授权主体及请求元数据。参数语义（筛选、Glob、转换）由开发者定义，SDK 无法通用求值。开发者可通过钩子完成筛选和变换。`events/poll` 请求读取仅发送事件的环形缓冲区时，SDK 会调用相同的钩子，确保轮询、推送和 Webhook 应用同样的规则。此模式适合会发送全部事件、无法在上游按订阅参数筛选的来源。例如 PagerDuty 会对所有事故发出 Webhook，`match` 按 `severity` 筛选，再由 `transform` 针对各订阅者删除敏感字段。

- **定向发出。** 服务器按订阅 ID 发出事件。适合服务器为每个订阅配置了上游监听器，已知道事件对应哪个订阅的情况。

```python
@server.event(name="incident.created", ...)
class IncidentCreated:
    @staticmethod
    def match(ctx: Context, event: Event, arguments: dict) -> bool:
        sev = arguments.get("severity")
        return sev is None or event.data["severity"] == sev

    @staticmethod
    def transform(ctx: Context, event: Event, arguments: dict) -> Event:
        if arguments.get("redact_pii"):
            return event.replace(data={**event.data, "reporter": None})
        return event

# Broadcast emit: the SDK calls match and then transform per active subscription.
async def on_pagerduty_webhook(payload):
    server.emit(Event(
        name="incident.created",
        data={"incidentId": payload["id"], "severity": payload["severity"], ...}
    ))

# Targeted emit: the server already knows the subscription.
async def on_slack_message(subscription_id, message):
    server.emit(Event(
        name="slack.message",
        data={"text": message.text, "channel": message.channel, ...}
    ), subscription_id=subscription_id)
```

**仅发送的事件类型。** 很多上游只能推送，无法按游标访问变更流。服务器开发者通过 Webhook、WebSocket、消息总线等方式接收上游事件，无需编写检查函数。开发者以 `emit_only=True` 声明此类事件，并省略检查函数：

```python
@server.event(
    name="incident.created",
    description="Fires when a new PagerDuty incident is created",
    emit_only=True,  # no check function; poll is served from the SDK ring buffer
    input_schema={ ... },
    payload_schema={ ... },
)
class IncidentCreated:
    pass

async def on_pagerduty_webhook(payload):
    server.emit(Event(name="incident.created", data={...}))
```

SDK 应为每种事件类型提供内存环形缓冲区，保留已发出事件的有限窗口，支持按时间、按数量或同时限制。此类事件的 `events/poll` 从缓冲区读取。游标是进程内有效、属于该缓冲区的序号。服务器重启会使所有游标失效，客户端收到 `truncated: true` 和新游标。服务器停机期间的事件无法恢复。这与仅推送的上游提供的保证一致，且每个上游事件只需一次 `emit()` 调用。

```python
server = MCPServer(
    emit_buffer=EmitBuffer(
        max_age=timedelta(minutes=10),   # retain 10 minutes of events
        max_events=10_000,               # cap per event type
    ),
)
```

若上游 _能_ 提供持久化游标（如 Gmail 的 `historyId`、Kubernetes 的 `resourceVersion`、Stripe 的 `/v1/events` 或 Kafka 偏移量），开发者应优先实现直接查询上游的检查函数。MCP 游标使用上游游标，服务器重启后轮询也能无缝恢复。

**订阅生命周期钩子。** 对于关注特定 Slack 频道等需要为每个订阅配置上游来源的事件，服务器需要获知订阅的添加和移除时机。SDK 提供生命周期钩子：

```python
@server.on_subscribe("slack.message")
async def on_subscribe(context, arguments, subscription_id):
    """Set up the upstream listener for this subscription's arguments."""
    await slack.join_channel(arguments["channel"])

@server.on_unsubscribe("slack.message")
async def on_unsubscribe(context, arguments, subscription_id):
    """Tear down the upstream listener."""
    await slack.leave_channel(arguments["channel"])
```

SDK 在所有投递模式下调用这些钩子。服务器开发者只写一次上游资源的建立与回收逻辑，投递由 SDK 负责。服务器应在调用 `on_subscribe` 前按 `ResourceExhausted` 检查订阅数上限，以免为拒绝的订阅分配上游资源。

**各模式退订的时机。** 推送和 Webhook 都有明确的生命周期终止信号。推送在流关闭时触发 `on_unsubscribe`，Webhook 在 `events/unsubscribe` 被调用或 TTL 到期时触发。轮询的客户端只会停止调用 `events/poll`，服务器收不到结束信号。为防止轮询订阅分配的上游资源泄露，SDK 用租约管理轮询订阅。租约的键为 `(principal-or-null, eventName, canonicalHash(arguments))`。无需认证的服务器中，所有调用者按 `(name, arguments)` 共用同一租约。初次在轮询请求中看到某个键时触发 `on_subscribe`，后续每次使用相同键轮询都会续期，租约到期未续期则触发 `on_unsubscribe`。租约表是 SDK 的临时状态，不属于协议，不会持久化。服务器重启后，下一次轮询会再次触发 `on_subscribe`。租约窗口可通过 SDK 配置，默认应为服务器常用 `nextPollMs` 的较小倍数，以确保正常客户端的租约在轮询之间不会过期：

```python
server = MCPServer(
    poll_subscription_ttl=timedelta(minutes=5),
)
```

租约是 SDK 代开发者维护的软状态，重启后会丢失。重启后的下次轮询会被视为首次发现并触发 `on_subscribe`，重新建立上游监听器。开发者应确保 `on_subscribe` 幂等。

<a id="client-sdk-guidance"></a>

### 客户端 SDK 指南

事件名和参数在编写程序时尚不确定，通常由 LLM 驱动，在运行时通过 `events/list` 发现。客户端 SDK 提供动态订阅 API：

```python
client = MCPClient(
    server_url="...",
    webhook=WebhookConfig(                              # optional, global
        url="https://proxy.example.com/hooks/client123",
        # The SDK generates a whsec_ secret per subscription; pass secret_provider=... to supply your own
    ),
)

# Subscribe dynamically (for example, driven by an LLM decision after events/list)
sub = await client.subscribe(
    name="email.received",
    arguments={"from": "*@anthropic.com", "redact_pii": True},
)

# Receive events
async for event in sub:
    # Called regardless of delivery mode (poll, push or webhook)
    details = await client.call_tool("get_email", {"id": event.data["messageId"]})
    # ... process the email

# Unsubscribe
await sub.cancel()
```

SDK 管理投递方式选择、轮询循环、推送流生命周期、Webhook 刷新周期、游标跟踪、按 `eventId` 去重、缺口与 `truncated` 处理，以及重连。这些行为对调用者透明。

<a id="delivery-mode-selection"></a>

#### 投递方式的选择

SDK 取事件类型声明的 `delivery` 列表与客户端配置的方式的交集，并按以下优先顺序选择：

1. **Webhook**。客户端已设置 `WebhookConfig` 且服务器支持时可用。延迟低，也不占用持久连接。
2. **推送**。传输支持流式传输（stdio 或未配置 Webhook 时的 HTTP）且服务器支持时可用。延迟低，需要保持连接。
3. **轮询**。不需要服务器状态或持久连接。

若服务器为该事件类型声明的方式对客户端均不可用，SDK 抛出 `NoCompatibleDeliveryMode`。调用方可为每个订阅覆盖自动选择的方式：

```python
# Force poll
sub = await client.subscribe("email.received", arguments={...}, delivery="poll")

# Force push (error if the server does not support it)
sub = await client.subscribe("email.received", arguments={...}, delivery="push")

# Force webhook (error if WebhookConfig is not set or the server does not support it)
sub = await client.subscribe("incident.created", arguments={...}, delivery="webhook")
```

<a id="how-each-mode-works"></a>

#### 各投递方式的工作原理

**轮询模式。** SDK 为每个订阅运行后台循环，按服务器建议的间隔调用 `events/poll`，间隔不得低于可配置的下限（默认 1000 毫秒）。事件通过订阅的异步迭代器交付。轮询循环由 SDK 负责。

**推送模式。** SDK 为每个订阅打开一个 `events/stream` 请求，监听通知，并依 `_meta["io.modelcontextprotocol/subscriptionId"]` 路由。添加订阅时打开新流，移除订阅时取消其流。使用 HTTP/1.1 时，每个流占用一个 TCP 连接。活跃订阅较多时，SDK 应首选 HTTP/2。

**Webhook 模式。** SDK 生成 `whsec_` 密钥，在网关注册密钥或其派生输入，并用 `delivery: {url, secret}` 调用 `events/subscribe`。响应提供服务器派生的 `id` 用于路由。SDK 运行后台刷新循环，在 `refreshBefore` 前再次调用 `events/subscribe`。若服务器允许永不过期，则只偶尔进行健康检查。SDK 每次刷新时查看 `deliveryStatus` 以发现投递故障。Webhook 接收端可以是转发代理，它接收 POST，用 `X-MCP-Subscription-Id` 查找密钥，验证 Standard Webhooks 签名和时间戳有效性，再将事件路由到对应订阅的异步迭代器。首次订阅的 `verification` 信封会带有接收端尚未见过的 `id`。接收端用已注册但尚未关联 `id` 的密钥逐一验证签名，通过后原样返回验证随机值，并将 `id` 关联到该密钥。接收端自行处理验证信封。调用 `sub.cancel()` 时，SDK 调用 `events/unsubscribe` 立即清理订阅。

<a id="delivering-events-to-the-model"></a>

#### 将事件交给模型

无论事件通过何种方式到达，客户端 SDK 都会将其交给代理运行时。如何处理取决于代理框架，例如将事件注入会话上下文、触发新的代理轮次，或排入处理队列。由应用层决定。

<a id="appendix-b-end-to-end-example-a-github-mcp-server-with-webhook-delivery"></a>

## 附录 B：端到端示例，经 Webhook 投递的 GitHub MCP 服务器

本例展示从上游来源到代理响应的链路，通过转发代理进行 Webhook 投递。MCP 服务器封装 GitHub API，通过 GitHub 原生仓库 Webhook 接收拉取请求动态，这一 _上游_ 通道在本扩展范围之外。然后服务器通过 MCP Webhook（`events/subscribe`）投递到转发代理。代理缓冲事件，通过轮询或推送交付客户端。事件到达后，客户端 SDK 唤起 LLM 代理。

```mermaid
sequenceDiagram
    autonumber
    participant LLM as LLM Agent
    participant SDK as Client SDK
    participant Proxy as Forward Proxy<br/>(webhook endpoint)
    participant Server as GitHub MCP Server
    participant Redis as Redis<br/>(sub store, TTL)
    participant GH as GitHub.com<br/>(upstream)

    rect rgb(245,245,250)
        Note over SDK,Redis: Subscribe (webhook delivery)
        SDK->>Server: events/subscribe<br/>{name: "pull_request.opened", arguments: {repo: "acme/webapp"},<br/>delivery: {mode: "webhook", url: "https://proxy/.../hooks", secret: "whsec_..."}}
        Server->>Redis: SETEX sub:{derivedId} {ttl}<br/>{principal, name, arguments, url, secret}
        Server->>GH: ensure repo webhook registered<br/>(server-internal, idempotent)
        Server-->>SDK: {id, refreshBefore, cursor, truncated}
    end

    rect rgb(245,250,245)
        Note over GH,LLM: Event fires
        GH->>Server: POST /gh-webhook<br/>{action: "opened", pull_request: {...}}
        Server->>Redis: SCAN sub:* → match repo
        Redis-->>Server: [{id, url, secret}]
        Server->>Proxy: POST {eventId, name, timestamp, data: {number: 42, title, author, url}, cursor'}<br/>+ Standard Webhooks signature
        Proxy-->>Server: 200 OK
        Proxy--)SDK: deliver event<br/>(implementation-defined, e.g. poll/push)
        SDK->>LLM: invoke agent with event payload
    end

    rect rgb(250,245,245)
        Note over SDK,Redis: Keepalive
        SDK->>Server: events/subscribe (same key, refresh TTL)
        Server->>Redis: EXPIRE sub:{derivedId} {ttl}
        Server-->>SDK: {refreshBefore', cursor, deliveryStatus}
    end
    Note over Redis: no refresh → key expires,<br/>subscription gone
```

Redis 泳道仅用于说明。单进程服务器可用带 TTL 的内存状态。在负载均衡器后运行多副本的服务器需要 _共享_ 状态，以便任一副本将传入的上游事件匹配到其他副本创建的订阅。可使用带键 TTL 的 Redis 或任何支持过期的共享存储。像本例一样授予短 TTL 时，扩展无需这些状态具备 _持久性_。状态丢失后，客户端可在下次刷新时重建。由持久上游支撑的事件类型可用客户端持久化的游标填补缺口。授予永不过期订阅的服务器则需要持久化状态，参见[订阅 TTL](#subscription-ttl)。

此处有 _两段_ Webhook 链路。GitHub 到 MCP 服务器（第 5 步）是 GitHub 原生 Webhook，由服务端配置，在本扩展范围之外。MCP 服务器到转发代理（第 8 步）使用上文定义的 MCP `events/subscribe` Webhook。

**换用其他投递方式。** 只改变 _订阅_ 和 _事件触发_ 两部分，从 GitHub 到 MCP 服务器的上游链路在三种模式中相同。

- **推送。** 第 1 步改为 `events/stream`，去掉转发代理泳道和保活步骤。第 8 至 10 步合并为服务器向 SDK 发送一次 `notifications/events/event`。参见[基于推送的投递](#push-based-delivery)。
- **轮询。** 去掉第 1 步和转发代理泳道。SDK 在循环中调用 `events/poll`，将订阅参数直接放入每次请求，第 8 至 10 步成为轮询响应。参见[基于轮询的投递](#poll-based-delivery)。
