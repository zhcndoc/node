# QUIC

<!-- introduced_in=v23.8.0-->

<!-- YAML
added: v23.8.0
-->

> 稳定性：1.0 - 早期开发

<!-- source_link=lib/quic.js -->

`node:quic` 模块提供了 QUIC 协议的实现。
要访问它，请使用 `--experimental-quic` 选项启动 Node.js，然后：

```mjs
import quic from 'node:quic';
```

```cjs
const quic = require('node:quic');
```

该模块仅在 `node:` 方案下可用。

## 概览

`quic` 模块提供了用于创建 QUIC 客户端和服务器的 API。

### 相关 RFC 和规范

QUIC 和 HTTP/3 协议由一组 RFC 定义，这些 RFC 主要由 IETF QUIC 工作组制定。
强烈建议本模块的用户熟悉这些文档。

**核心 QUIC 传输：**

* [RFC 8999][] — 与版本无关的 QUIC 属性
* [RFC 9000][] — QUIC：基于 UDP 的多路复用安全传输
* [RFC 9001][] — 使用 TLS 保障 QUIC 安全
* [RFC 9002][] — QUIC 丢包检测与拥塞控制

**核心 HTTP/3：**

* [RFC 9114][] — HTTP/3
* [RFC 9204][] — QPACK：HTTP/3 字段压缩

**QUIC 扩展：**

* [RFC 9221][] — QUIC 的不可靠数据报扩展
* [RFC 9287][] — QUIC 位的混淆
* [RFC 9368][] — QUIC 的兼容版本协商
* [RFC 9369][] — QUIC 版本 2
* [RFC 9443][] — QUIC 的多路复用方案更新

**HTTP/3 扩展：**

* [RFC 9218][] — HTTP 可扩展优先级方案
* [RFC 9220][] — 使用 HTTP/3 引导 WebSockets
* [RFC 9297][] — HTTP 数据报与 Capsule 协议
* [RFC 9412][] — HTTP/3 中的 ORIGIN 扩展

**运营与信息性：**

* [RFC 9308][] — QUIC 传输协议的适用性
* [RFC 9312][] — QUIC 传输协议的可管理性。

## 架构

`quic` 模块基于四种核心抽象：

* `QuicEndpoint`：表示 QUIC 的本地 UDP 套接字绑定。它用于发送和接收 QUIC 数据包，并且可以在多个会话之间共享。单个 endpoint 可以同时作为客户端和服务器使用。

* `QuicConnection` 表示本地端点与远程对端间的 QUIC 连接。客户端通过 `quic.connect()` 发起连接，服务器通过 `quic.listen()` 接受远程发起的连接。

* `QuicSession` 和 `Http3Session` 是在连接上启动的应用协议会话，用于传输原始 QUIC 或 HTTP/3 的数据。

* `QuicStream`：表示会话中的 QUIC 流。流由本地或远程对等方创建，可以是双向的，也可以是单向的。

与传统基于 TCP 的协议不同，QUIC 的“连接”并不天然绑定到特定的本地端口 / 远程端口对。会话通过 QUIC endpoint 发起，但在其生命周期内可以迁移到不同的本地或远程地址，可以存活于创建它的 endpoint 之外，甚至可以同时关联多个 endpoint。这种灵活性支持连接迁移、多宿主和负载均衡等高级用例。不过，大多数情况下，endpoint 与 session 之间一对一的简单关系已经足够。

### 集成的 TLS 1.3

QUIC 协议将 TLS 1.3 直接集成到协议中，用于连接建立和安全保障。`quic` 模块的 API 通过暴露与 TLS 相关的信息和配置选项体现了这种集成。目前无法在不使用 TLS 的情况下使用 QUIC，也无法使用不同版本的 TLS。

每个 QUIC 会话都始于客户端和服务器执行 TLS 握手，以协商应用协议（通过 ALPN）、验证服务器身份（以及可选地验证客户端）、交换传输参数，并建立用于加密的共享密钥。

<a id="certificate-size-and-handshake-performance"></a>

#### 证书大小和握手性能

QUIC 包含反放大限制（[RFC 9000 第 8.1 节][]），该限制规定在客户端地址被验证之前，服务器发送的数据量最多只能是从客户端接收数据量的三倍。由于客户端的 Initial 数据包通常约为 1200 字节，因此服务器在必须等待客户端确认之前最多只能发送约 3600 字节。

服务器的初始响应主要由其 TLS 证书链占用。如果证书链超过了放大限制，握手就需要额外的一次往返——服务器必须暂停，等待客户端确认，然后继续发送证书的剩余部分。这会消除 QUIC 相比 TCP+TLS 的 1-RTT 握手优势，并可能在首次连接时增加 50–100 毫秒或更多的延迟，具体取决于网络路径。

为避免这种情况，服务器应使用紧凑的证书链：

* **使用 ECDSA 证书**（P-256 或 P-384）而不是 RSA。ECDSA 密钥和签名明显更小。一个典型的带有一个中间证书的 ECDSA P-256 证书链大约为 1.5–2 KB，完全在放大限制之内。等效的 RSA-2048 链通常为 3–5 KB，可能会超出限制。

* **尽量缩短证书链。** 只包含叶子证书和必要的中间证书。不要包含根证书（客户端已经在其信任库中拥有它）。当自签名根证书已经被广泛信任时，避免使用交叉签名中间证书。

* **优先选择证书链较短的证书颁发机构。** 一些 CA 签发的证书只需一个较小的中间证书，而另一些则需要多个较大的 RSA 中间证书。CA 的选择会直接影响握手延迟。

证书压缩（[RFC 8879][]）也可以通过在握手期间压缩证书链来解决此问题，通常可以使服务器的 Certificate 消息保持在放大限制以内，从而避免额外的往返。证书压缩通过 [`certificateCompression`][] TLS 选项选择启用，默认处于禁用状态。启用后，它既适用于服务器证书，也适用于双向 TLS 中的客户端证书。

<a id="rate-limiting"></a>

### 速率限制

QUIC 端点内置限流，用于防止拒绝服务。按主机实施的限制基于远程 IP 地址，涵盖该地址上的所有端口。对于 IPv6，通常以地址所属的整个 `/64` 前缀为单位，链路本地地址和映射 IPv4 的 IPv6 地址则按完整地址处理。因为通常为每台主机或每位订阅者分配一个 IPv6 `/64` 前缀，所以这样能统一限制其多个地址的流量。

**全局速率限制**会限制 endpoint 发送无状态响应的总速率，而不考虑源地址。这可防止来自伪造源 IP 地址的洪泛攻击，攻击者会通过轮换大量伪造源地址来绕过按主机限制。四种类型的无状态响应分别独立进行速率限制：

* **Retry 数据包** — 在连接建立期间用于验证客户端地址。可通过 [`endpointOptions.retryRate`][] 和 [`endpointOptions.retryBurst`][] 配置。
* **无状态重置数据包** — 在 endpoint 收到未知会话的数据包时发送。可通过 [`endpointOptions.statelessResetRate`][] 和 [`endpointOptions.statelessResetBurst`][] 配置。
* **版本协商数据包** — 当客户端使用不受支持的 QUIC 版本时发送。可通过 [`endpointOptions.versionNegotiationRate`][] 和 [`endpointOptions.versionNegotiationBurst`][] 配置。
* **立即关闭连接数据包** — 在服务器繁忙或令牌无效时发送。可通过 [`endpointOptions.immediateCloseRate`][] 和 [`endpointOptions.immediateCloseBurst`][] 配置。

每项限流都使用令牌桶。端点可立即发出不超过突发容量的响应，令牌按配置的速率逐秒补充。耗尽后会丢弃该类的额外响应。速率或突发容量为 `0` 表示关闭该限制。每秒 100 次、突发 200 次的默认值适合多数部署。Retry 数据包单独使用更高的默认值，每秒 10,000 次、突发 20,000 次。端点繁忙时，未通过地址验证的客户端都需要 Retry（参见 [`endpointOptions.validateAddress`][]），因此过低的限额可能妨碍合法连接。Retry 响应比触发它的数据包更小。

无状态响应的目的地址尚未验证，因此 Retry、版本协商和立即关闭连接的数据包使用全局限流，避免因为单个地址上的异常流量影响合法客户端。无状态重置例外。按 [RFC 9000 第 10.3.3 节][RFC 9000 Section 10.3.3]，端点每秒最多向每个远程 IP 和端口发送一次无状态重置。若抑制此次重置，对端连接会等到空闲超时才结束。

**按主机限制会话创建速率**，限制单个远程主机在一段时间内可建立的会话数，以防连接反复建立和关闭耗用服务器资源。默认关闭，原因和按主机限制连接数相同，参见 [`endpointOptions.maxConnectionsPerHost`][]。可通过 [`endpointOptions.sessionCreationRate`][] 启用，并用 [`endpointOptions.sessionCreationBurst`][] 配置突发容量。

除速率限制外，端点通过 `maxConnectionsPerHost`（默认关闭）和 `maxConnectionsTotal`（默认为 `10000`）限制**并发连接数**，也可用 [`endpoint.busy`][] 开启拒绝所有新连接的**繁忙模式**。按主机限制连接数时，共用相同地址的客户端共享额度，参见 [`endpointOptions.maxConnectionsPerHost`][]。

默认仅在端点有许多握手同时进行时，才会向未完成地址验证的新客户端发送 Retry，参见 [`endpointOptions.retryThreshold`][]。普通负载下客户端无需额外往返；高负载下，端点会在验证地址之前暂缓建立会话状态。将 [`endpointOptions.validateAddress`][] 设为 `true` 后，会向每个尚未通过地址验证的新客户端发送 Retry。

如果数据包来自 DNS、NTP 等常被用于反射攻击的 UDP 服务端口，而且本应生成无状态响应或创建会话，端点会丢弃该数据包。参见 [`endpointOptions.blockReflectionPorts`][]。

可以通过 endpoint 的统计对象监控速率限制活动。每个速率限制器都有相应的计数器
（例如 `endpoint.stats.retryRateLimited`、
`endpoint.stats.sessionCreationRateLimited`），用于跟踪被丢弃的响应数量。非零值表示速率限制器正在积极保护 endpoint。

#### 黑名单

endpoint 可以使用 [`net.BlockList`][] 根据源地址过滤传入的数据包。在任何 QUIC 处理发生之前都会检查黑名单，因此被阻止的数据包除了检查本身外不会消耗任何资源。

在**拒绝**模式（默认）下，来自列表中地址的数据包会被丢弃：

```mjs
import { BlockList } from 'node:net';
import { listen } from 'node:quic';

const blocked = new BlockList();
blocked.addSubnet('192.168.1.0', 24);  // 阻止整个子网
blocked.addAddress('10.0.0.5');        // 阻止特定地址

const endpoint = await listen(onSession, {
  endpoint: {
    blockList: blocked,
    blockListPolicy: 'deny',
  },
  // ...
});
```

在**允许**模式下，只有来自列表中地址的数据包才会被接受：

```mjs
const trusted = new BlockList();
trusted.addSubnet('10.0.0.0', 8);

const endpoint = await listen(onSession, {
  endpoint: {
    blockList: trusted,
    blockListPolicy: 'allow',
  },
  // ...
});
```

黑名单是动态评估的——在 endpoint 创建后添加或移除的规则会立即生效。`endpoint.stats.packetsBlocked` 计数器会跟踪有多少数据包被过滤器丢弃。

### 应用

每条 `QuicConnection` 都关联一个应用协议。应用协议在连接启动会话时选定。可以通过 ALPN 协商并用 [`sessionOptions.autoStart`][] 自动启动（默认），也可以设置 `autoStart: false` 后手动调用 [`QuicSession.start()`][] 或 [`Http3Session.start()`][]。参见[启动会话][Starting a session]。

`quic` 模块通常不限定应用协议，同时内置了 HTTP/3 支持。使用 HTTP/3 时，`quic` 模块提供处理标头、尾部字段和优先级等特性的额外 API。其他应用协议可基于核心 QUIC 传输提供的原始 [`QuicSession`][]，自行定义消息分帧和多路复用。

启动 TLS 握手时，客户端将支持的 ALPN 协议列表放在 `ClientHello` 中。服务器如有可选协议，则选定一项并将它放入 `ServerHello`。例如，协商出 HTTP/3 的 `h3` 协议且启用了 [`sessionOptions.autoStart`][]（默认）时，连接会以 [`Http3Session`][] 实例提供，可使用 HTTP/3 专用 API。

HTTP/3 是当前唯一的内置应用协议。其余协议可以在原始 [`QuicSession`][] 上实现。如果要自行实现 HTTP/3，也可设置 `autoStart: false`，并在协商出 `h3` 的连接上启动 [`QuicSession`][]，而非 [`Http3Session`][]。

### 配置

QUIC API 提供多种配置方式，支持不同的使用场景。通过传给 `quic.connect()` 和 `quic.listen()` 的选项，可以配置 QUIC 传输、TLS 握手和应用行为，也可在 `QuicEndpoint`、`QuicConnection` 和会话实例上动态修改支持的选项。此外，可获取详细的统计数据和事件进行监控与调试。

QUIC 传输参数会在 TLS 握手期间交换，用于协商各种传输级设置，例如最大流数量、空闲超时和数据报支持。`quic` 模块允许用户配置其 endpoint 向对等方宣告的传输参数，也允许访问对等方宣告的传输参数。这些参数会与对等方协同，配置 QUIC 连接的能力和限制。

此外，还提供了一组丰富的本地设置，用于配置本地 endpoint 和会话的行为。这些设置包括连接限制、拥塞控制、流优先级等。

### 回调和 Promise

`quic` 模块的异步操作结合使用回调和 Promise。`quic.connect()` 发起连接并返回表示已建立会话的 Promise；服务端通过传给 `quic.listen()` 的回调处理传入会话。会话中的入站流、数据报和状态变化等事件，由会话或连接上的回调处理。TLS 握手完成、会话正常关闭等有明确完成时机的操作则使用 Promise。

所有回调都以同步方式调用，并且可以同步返回，也可以返回一个 Promise。如果某个回调返回的 Promise 被拒绝，或者抛出错误，而未指定 `onerror` 回调，则对象将以该错误作为原因被销毁。

### 流

流是 QUIC 中承载数据的主要抽象。在会话建立后，流可以由本地 endpoint 或远程对等方发起。

流可以是双向的（数据双向流动），也可以是单向的（数据仅单向流动）。`quic` 模块提供了分别用于创建这两种流的 API：[`session.createBidirectionalStream()`][] 和 [`session.createUnidirectionalStream()`][]。远程对等方发起的流会通过 [`session.onstream`][] 回调传递。当协商出的应用协议支持流级回调（例如 HTTP/3）且配置了 `onheaders` 回调时，也可以完全通过该回调消费传入流，此时注册 `onstream` 为可选操作。

向流写入数据有两种方式：

* **Body source** — 创建流时传入 `body` 选项（或调用 [`stream.setBody()`][]）。body 可以是字符串、`ArrayBuffer`、`ArrayBufferView`、`Blob`、`FileHandle`、`AsyncIterable`、同步 `Iterable`，或解析为以上任意类型的 `Promise`。`null` body 会立即关闭可写端。当数据预先可用或可以表示为可迭代对象时，这是最简单的做法。
* **写入器**。通过 [`stream.writer`][] 增量写入数据。写入器提供立即返回的同步方法（`writeSync()`、`writevSync()`、`endSync()`），也提供对应的异步方法（`write()`、`writev()`、`end()`）。异步 `write()` 和 `writev()` 遵循 stream/iter 的严格背压策略。写缓冲区满时以 `ERR_INVALID_STATE` 拒绝，不等待容量。如果有写入在等待容量，`end()` 会等它结束后关闭。写入前请检查 `writer.canWrite`。可以使用 `node:stream/iter` 的 `ondrain()` 等待获得容量，随后重试。流的 `onblocked` 回调只报告传输流控阻止了进度，不能用来判断写入器何时有容量。缓冲区满时，`writeSync()` 返回 `false`，请先通过 `ondrain()` 等待，再重试。

这两种方式对于同一流而言是互斥的。

读取通过将流作为异步可迭代对象进行迭代来完成。每次迭代都会产出一批 `Uint8Array` 块：

```mjs
for await (const chunks of stream) {
  for (const chunk of chunks) {
    // 处理每个 Uint8Array 块
  }
}
```

每个流只能获取一个异步迭代器。该流也兼容 `node:stream/iter` 工具，例如 `Stream.bytes()`、`Stream.text()` 和 `Stream.pipeTo()`。

消费流时才会向对端归还流量控制额度。因此，即使无需流的载荷，也应读到结束。可通过 `Stream.dump()` 读取流而不保留数据。

### 数据报

除了流之外，QUIC 还支持不可靠数据报（[RFC 9221][]），适用于需要低延迟、尽力而为消息传递的用例。

数据报支持在两个层面启用。在 QUIC 传输层面，双方都必须在握手期间宣告一个非零的 [`maxDatagramFrameSize`][] 传输参数。对于 HTTP/3 会话，双方还必须额外将 [`application.enableDatagrams`][] 设置为 `true`，这会在 HTTP/3 控制流上交换 `SETTINGS_H3_DATAGRAM` 设置。

一个数据报通过单次调用 [`session.sendDatagram()`][] 发送。每个数据报都必须能放入单个 QUIC 数据包中——数据报不能分片。最大负载大小由对等方的 `maxDatagramFrameSize` 和路径 MTU 决定。如果数据报过大，或者对等方不支持数据报，`sendDatagram()` 会返回 `0n`，而不是抛出错误。

不保证送达。数据报可能丢失、重复或乱序到达。[`session.ondatagramstatus`][] 回调会报告每个已发送数据报是 `'acknowledged'`、`'lost'` 还是 `'abandoned'`（从未在线路上发送）。

### 0-RTT 早期数据和会话恢复

QUIC 支持 0-RTT 早期数据，允许之前曾连接到服务器的客户端在第一个数据包中就发送应用数据，而无需等待握手完成。这可以在重新连接时消除完整的一次往返延迟。

先前连接中的两项状态使这成为可能：

* 通过 [`connection.onsessionticket`][] 回调收到的**会话票据**可用于 TLS 会话恢复及 0-RTT 加密。下次连接同一服务器时，将票据作为 [`sessionOptions.sessionTicket`][] 选项传入。
* 通过 [`connection.onnewtoken`][] 回调收到的**地址验证令牌**可向服务器证明客户端此前已通过验证，从而省去一次 Retry 往返。将令牌作为 [`sessionOptions.token`][] 选项传入。

如果服务器接受会话票据，则握手完成前发送的数据属于 0-RTT 早期数据。服务端承载早期数据的流将 `stream.early` 设置为 `true`。如果发出票据后配置发生变化等原因导致服务端拒绝 0-RTT，服务器会销毁该阶段打开的流，触发客户端的 [`connection.onearlyrejected`][] 回调。连接会回退到普通的 1-RTT 握手，应用可重新打开流。

早期数据比握手完成后发送的数据更不安全——它可能被攻击者重放。应用程序应当对 0-RTT 数据保持适当谨慎，并避免在早期数据阶段执行非幂等操作。

### 连接生命周期

典型的客户端会话会按以下阶段进行：

1. 用服务器地址和选项调用 [`quic.connect()`][] 会返回会话。HTTP/3 返回 `Http3Session`，其他协议返回 `QuicSession`。
2. TLS 握手自动运行。握手完成时，`session.opened` 会被解析，并提供协商出的 ALPN、密码套件和证书验证结果。
3. 打开流、发送数据报并交换数据。
4. 调用 [`session.close()`][] 发起优雅关闭。现有流被允许完成，然后会话被销毁。返回的 Promise（也可通过 `session.closed` 访问）会在拆除完成时解析。

在服务器端，调用 [`quic.listen`][] 并传入回调。TLS 握手开始后，每个传入会话都会触发该回调。传入流通过 [`session.onstream`][] 回调到达；对于配置了 `onheaders` 回调的 HTTP/3 会话，则会直接通过该回调传递（参见[最小 HTTP/3 服务器][]示例）。

[`connection.destroy()`][] 可立即清理会话。它会停止所有打开的流，无需等它们完成便关闭会话。

`QuicEndpoint`、`QuicConnection`、`QuicSession` 和 `Http3Session` 支持 `Symbol.asyncDispose`，因此可以通过 `await using` 自动清理。

### 错误处理

`quic` 模块中的错误通过两种互补机制传达：`onerror` 回调和 `closed` Promise。

会话和 `QuicStream` 可设置 `onerror` 回调。因错误销毁会话或流时，会在释放对象前用该错误调用 `onerror`，包括其他用户回调抛出的错误。设置 `onerror` 后，`closed` Promise 会标记为已处理，避免未处理的拒绝警告。未设置 `onerror` 时，通过 `closed` Promise 的拒绝传递错误。

[`QuicError`][] 类携带一个显式的数值 QUIC 错误码（[`error.errorCode`][]），以及常规的 `message` 和 `code` 属性。当将 `QuicError` 传递给 [`stream.destroy()`][] 或 [`writer.fail()`][] 时，其 `errorCode` 会用于发送给对等方的 `RESET_STREAM` 或 `STOP_SENDING` 帧。任何其他错误类型都会回退为所协商协议的通用内部错误码。

### 权限模型

在使用[权限模型][]时，必须传入 `--allow-net` 标志才能允许 QUIC 网络操作。如果没有它，调用 [`quic.connect()`][] 或 [`quic.listen()`][] 将抛出 `ERR_ACCESS_DENIED` 错误。

```console
$ node --permission --allow-fs-read=* --experimental-quic index.mjs
Error: 访问此 API 已受限制。请使用 --allow-net 来管理权限。
  code: 'ERR_ACCESS_DENIED',
  permission: 'Net',
}
```

即使没有 `--allow-net`，也可以创建一个未连接或未监听的 [`QuicEndpoint`][] 实例，因为直到调用 [`quic.connect()`][] 或 [`quic.listen()`][] 之前都不会发生网络 I/O。

## `quic.connect(address[, options])`

<!-- YAML
added: v23.8.0
-->

* `address` {string|net.SocketAddress}
* `options` {quic.SessionOptions}
* 返回：{Promise} 如果 [`sessionOptions.autoStart`][] 为 true（默认），Promise 会根据 ALPN 协商结果返回 {quic.QuicSession} 或 {quic.Http3Session}。否则返回 {quic.QuicConnection}。

发起一个新的客户端会话。

```mjs
import { connect } from 'node:quic';
import { Buffer } from 'node:buffer';

const enc = new TextEncoder();
const alpn = 'foo';
const client = await connect('123.123.123.123:8888', { alpn });
client.createUnidirectionalStream({
  body: enc.encode('hello world'),
});
```

默认情况下，每次调用 `connect(...)` 都会创建一个新的本地
`QuicEndpoint` 实例，绑定到一个新的随机本地 IP 端口。要
指定要使用的确切本地地址，或在单个本地端口上复用多个
QUIC 会话，请传递 `endpoint` 选项，
参数为 `QuicEndpoint` 或 `EndpointOptions`。

```mjs
import { QuicEndpoint, connect } from 'node:quic';

const endpoint = new QuicEndpoint({
  address: '127.0.0.1:1234',
});

const client = await connect('123.123.123.123:8888', {
  alpn: 'h3',
  endpoint,
});
```

## `quic.listen(onsession[, options])`

<!-- YAML
added: v23.8.0
-->

* `onsession` {quic.OnSessionCallback}
* `options` {quic.SessionOptions}
* 返回：{Promise} 一个解析为 {quic.QuicEndpoint} 的 Promise

配置端点以作为服务器进行监听。当远程对等方发起新会话时，
给定的 `onsession` 回调将与创建的会话一起被调用。

```mjs
import { listen } from 'node:quic';

const endpoint = await listen((session) => {
  // ... handle the session
}, { alpn: ['h3'] });

// Closing the endpoint allows any sessions open when close is called
// to complete naturally while preventing new sessions from being
// initiated. Once all existing sessions have finished, the endpoint
// will be destroyed. The call returns a promise that is resolved once
// the endpoint is destroyed.
await endpoint.close();
```

服务器如果提供多个 ALPN 协议，会根据客户端为每个连接选择的协议收到不同类型的会话实例：

```mjs
import { listen, Http3Session } from 'node:quic';

const endpoint = await listen((session) => {
  if (session instanceof Http3Session) {
    // The client negotiated 'h3'.
  } else {
    // A raw QuicSession for 'my-protocol'.
  }
}, { alpn: ['h3', 'my-protocol'] }); // Two offered protocols
```

默认情况下，每次调用 `listen(...)` 都会创建一个新的本地
`QuicEndpoint` 实例，并绑定到一个新的随机本地 IP 端口。若要
指定要使用的确切本地地址，或在单个本地端口上复用多个
QUIC 会话，请传递 `endpoint` 选项，其参数为
`QuicEndpoint` 或 `EndpointOptions`。

任何单个 `QuicEndpoint` 最多只能配置为监听服务器一次。

## `quic.listEndpoints([options])`

<!-- YAML
added:
 - v26.4.0
 - v24.20.0
-->

* `options` {object}
  * `active` {boolean} 如果为 `true`（默认值），则仅返回处于活动状态（未销毁、未关闭且未繁忙）的端点。如果为 `false`，则返回所有端点。
* 返回：{quic.QuicEndpoint\[]}

返回所有 `QuicEndpoint` 实例的列表。默认情况下，仅返回活动端点。

## `quic.constants`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* {Object}

一个包含 QUIC 配置中常用常量的对象。

### `quic.constants.cc`

* {Object}

拥塞控制算法标识符，可与
[`sessionOptions.cc`][] 选项一起使用：

* `quic.constants.cc.RENO` — Reno 拥塞控制。
* `quic.constants.cc.CUBIC` — CUBIC 拥塞控制。
* `quic.constants.cc.BBR` — BBR 拥塞控制。

### `quic.constants.DEFAULT_CIPHERS`

* {string}

当未指定 [`sessionOptions.ciphers`][] 时使用的默认 TLS 1.3 密码套件列表。

### `quic.constants.DEFAULT_GROUPS`

* {string}

当未指定 [`sessionOptions.groups`][] 时使用的默认 TLS 1.3 密钥交换组列表。

<a id="class-quicendpoint"></a>

## 类：`QuicEndpoint`

`QuicEndpoint` 封装了 QUIC 的本地 UDP 端口绑定。它既可用作客户端，也可用作服务器。

### `new QuicEndpoint([options])`

<!-- YAML
added: v23.8.0
-->

* `options` {quic.EndpointOptions}

### `endpoint.address`

<!-- YAML
added: v23.8.0
-->

* 类型：{net.SocketAddress|undefined}

端点绑定的本地 UDP 套接字地址（如果有）。

如果端点当前未绑定，则值为 `undefined`。只读。

### `endpoint.busy`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

当 `endpoint.busy` 设置为 true 时，端点将暂时拒绝创建新会话。读/写。

```mjs
// 标记端点为忙。将防止新会话。
endpoint.busy = true;

// 标记端点为空闲。将允许新会话。
endpoint.busy = false;
```

当端点负载过重需要暂时拒绝新会话以赶上进度时，`busy` 属性很有用。

### `endpoint.close()`

<!-- YAML
added: v23.8.0
-->

* 返回：{Promise}

优雅地关闭端点。当所有当前打开的会话关闭时，端点将关闭并销毁自身。一旦调用，新会话将被拒绝。

返回一个在端点销毁时履行的 promise。

### `endpoint.closed`

<!-- YAML
added: v23.8.0
-->

* 类型：{Promise}

当端点销毁时履行的 promise。这与 `endpoint.close()` 函数返回的 promise 相同。只读。

### `endpoint.closing`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

如果已调用 `endpoint.close()` 且关闭端点尚未完成，则为 true。只读。

### `endpoint.destroy([error])`

<!-- YAML
added: v23.8.0
-->

* `error` {any}

通过强制所有打开的会话立即关闭来强制关闭端点。

### `endpoint.destroyed`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

如果已调用 `endpoint.destroy()`，则为 true。只读。

### `endpoint.listening`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean}

如果端点正在主动监听传入连接，则为 true。只读。

<a id="endpointmaxconnectionsperhosttotal"></a>

### `endpoint.maxConnectionsPerHost`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: The default changed from `100` to `0` (unlimited).
-->

* 类型：{number}

单个远程主机允许的最大并发连接数，主机识别方式参见[限流][Rate limiting]。`0` 表示不限制（默认）。可在构建时通过 `maxConnectionsPerHost` 选项设置，也可以随时修改。有效范围为 `0` 到 `65535`。

### `endpoint.maxConnectionsTotal`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}

所有远程地址合计允许的最大并发连接数。`0` 表示不限制，默认为 `10000`。可在构建时通过 `maxConnectionsTotal` 选项设置，也可随时修改。有效范围为 `0` 到 `65535`。

### `endpoint.setSNIContexts(entries[, options])`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* `entries` {object} 将主机名映射到 TLS 身份选项的对象。
  每个条目都必须包含 `keys` 和 `certs`。
* `options` {object}
  * `replace` {boolean} 如果为 `true`，则替换整个 SNI 映射。如果为 `false`
    （默认值），则将条目标记合并到现有映射中。

为此端点替换或更新 SNI TLS 上下文。这允许
在不重启端点的情况下，改变用于特定主机名的 TLS 身份（密钥/证书）。
现有会话不受影响——仅新的会话将使用更新后的上下文。

```mjs
endpoint.setSNIContexts({
  'api.example.com': { keys: [newApiKey], certs: [newApiCert] },
});

// 替换整个 SNI 映射
endpoint.setSNIContexts({
  'api.example.com': { keys: [newApiKey], certs: [newApiCert] },
}, { replace: true });
```

### `endpoint.stats`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.QuicEndpoint.Stats}

活动端点收集的统计信息。只读。

### `endpoint[Symbol.asyncDispose]()`

<!-- YAML
added: v23.8.0
-->

调用 `endpoint.close()` 并返回一个在端点关闭时履行的 promise。

## 类：`QuicEndpoint.Stats`

<!-- YAML
added: v23.8.0
-->

端点收集统计信息的视图。

### `endpointStats.createdAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 指示端点创建时刻的时间戳。只读。

### `endpointStats.destroyedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 指示端点销毁时刻的时间戳。只读。

### `endpointStats.bytesReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点接收的总字节数。只读。

### `endpointStats.bytesSent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点发送的总字节数。只读。

### `endpointStats.packetsReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点成功接收的 QUIC 数据包总数。只读。

### `endpointStats.packetsSent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点成功发送的 QUIC 数据包总数。只读。

### `endpointStats.serverSessions`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点接收的对等方发起的会话总数。只读。

### `endpointStats.clientSessions`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 由此端点发起的会话总数。只读。

### `endpointStats.serverBusyCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 由于端点被标记为忙而拒绝初始数据包的总次数。只读。

### `endpointStats.retryCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点发送的重试数据包总数。只读。

### `endpointStats.retryRateLimited`

* 类型：{bigint} 由全局速率限制器丢弃的重试数据包总数。只读。非零值表示端点正承受重试洪泛压力。

### `endpointStats.versionNegotiationCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点发送的版本协商数据包总数。只读。

### `endpointStats.versionNegotiationRateLimited`

* 类型：{bigint} 由全局速率限制器丢弃的版本协商数据包总数。只读。

### `endpointStats.statelessResetCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点发送的无状态重置数据包总数。只读。

### `endpointStats.statelessResetRateLimited`

* 类型：{bigint} 由全局速率限制器丢弃的无状态重置数据包总数。只读。

### `endpointStats.immediateCloseCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint} 此端点发送的立即关闭连接数据包总数。只读。

### `endpointStats.immediateCloseRateLimited`

* 类型：{bigint} 由全局速率限制器丢弃的立即关闭连接数据包总数。只读。

### `endpointStats.sessionCreationRateLimited`

* 类型：{bigint} 由每主机速率限制器丢弃的会话创建尝试总数。只读。非零值表示一个或多个远程地址创建会话的速度超过了配置的速率上限。

### `endpointStats.packetsBlocked`

* 类型：{bigint} 被阻止列表过滤器丢弃的传入数据包总数。只读。

### `endpointStats.reflectionPacketsBlocked`

<!-- YAML
added: v27.0.0-alpha.0.5.0
-->

* 类型：{bigint} 因来源端口属于反射攻击常用端口而丢弃的入站数据包总数。参见 [`endpointOptions.blockReflectionPorts`][]。只读。

<a id="class-quicconnection"></a>
<a id="class-quicquicconnection"></a>

## 类 `QuicConnection`

<!-- YAML
added: v23.8.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/65993
    description: Renamed from `QuicSession`, which is now the raw QUIC session
                 started on a connection.
-->

`QuicConnection` 表示 QUIC 连接的本地端，包含 TLS 状态、网络路径、传输参数、统计数据和生命周期。应用数据由连接上启动的会话承载。原始 QUIC 对应 [`QuicSession`][]，HTTP/3 对应 [`Http3Session`][]。会话通过 `session.connection` 提供底层连接。

`QuicConnection` 没有 `close()` 方法，因为不同应用协议对正常关闭的定义不同。可使用 [`connection.destroy()`][] 立即关闭连接。

<a id="starting-a-session"></a>

### 启动会话

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

默认 [`sessionOptions.autoStart`][] 为 `true`，[`quic.connect()`][] 与 [`quic.listen()`][] 都会按照连接协商出的 ALPN 协议自动启动并提供会话。

将其设为 `false` 后，两个 API 会改为提供 [`QuicConnection`][]，需要手动启动会话。服务端必须在执行 [`quic.listen()`][] 回调的同一轮中启动。客户端必须在 [`connection.opened`][] Promise 兑现的同一轮中启动。如果到时尚未启动，会以 QUIC 传输错误关闭连接，服务器发送 `CONNECTION_REFUSED`，客户端发送 `APPLICATION_ERROR`。

```mjs
import { connect, listen, Http3Session } from 'node:quic';

const endpoint = await listen((connection) => {
  // Servers must start the session within the tick of this callback call:
  const session = Http3Session.start(connection);
  session.onstream = handleRequest;
}, {
  alpn: ['h3'],
  autoStart: false,
  sni: { '*': { keys: [key], certs: [cert] } },
});

const connection = await connect(endpoint.address, {
  alpn: 'h3',
  autoStart: false,
  servername: 'example.com',
});

// Clients can inspect the handshake result once `opened` resolves, but must
// start a session within the same tick:
const { protocol } = await connection.opened;
if (protocol === 'h3') {
  const session = Http3Session.start(connection);
  await session.close();
}
```

若连接已有会话、已销毁，或本地会话初始化失败，启动会话会抛出 `ERR_INVALID_STATE`。

### `connection.applicationOptions`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{quic.ApplicationOptions|null}

当前连接的应用层选项，包含协商出的应用协议（如 HTTP/3）的专有设置，可独立于传输参数进行协商。会话启动前或连接销毁后，该属性为 `null`。只读。收到对端设置时可通过 [`http3session.onsettings`][] 得到通知。

### `connection.opened`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Promise} 一个关于 {Object} 的 promise
  * `local` {net.SocketAddress} 本地套接字地址。
  * `remote` {net.SocketAddress} 远程套接字地址。
  * `servername` {string} 在握手期间协商的 SNI 服务器名称。
  * `protocol` {string} 在握手期间协商的 ALPN 协议。
  * `cipher` {string} 协商后的 TLS 密码套件名称。
  * `cipherVersion` {string} 密码套件的 TLS 协议版本
    （例如，`'TLSv1.3'`）。
  * `validationErrorReason` {string} 如果证书验证失败，则为
    原因字符串。验证成功时为空字符串。
  * `validationErrorCode` {number} 如果证书验证失败，则为
    错误码。验证成功时为 `0`。
  * `earlyDataAttempted` {boolean} 是否尝试了 0-RTT 早期数据。
  * `earlyDataAccepted` {boolean} 服务器是否接受了 0-RTT 早期数据。

在 TLS 握手成功完成后兑现的 Promise。兑现值包含已建立连接的信息，包括协商出的协议、密码套件、证书验证状态和 0-RTT 早期数据状态。

如果握手失败，或连接在握手完成前被销毁，该 Promise 会拒绝。

### `connection.closed`

<!-- YAML
added: v23.8.0
-->

* 类型：{Promise}

在连接销毁后兑现的 Promise。

### `connection.closing`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean}

已对会话调用 [`session.close()`][]，连接正在正常关闭且尚未被销毁时，其值为 true。只读。

### `connection.destroy([error[, options]])`

<!-- YAML
added: v23.8.0
-->

* `error` {any}
* `options` {Object}
  * `code` {bigint|number} 要包含在发送给对端的 `CONNECTION_CLOSE` 帧中的错误码。必须为非负的 62 位无符号变长整数（`0n <= code <= 2n ** 62n - 1n`）。**默认值：** `0`。
  * `type` {string} `'transport'` 或 `'application'` 之一。**默认：**
    `'transport'`。
  * `reason` {string} 可选的可读原因字符串，包含在 `CONNECTION_CLOSE` 帧中。根据 RFC 9000，这仅用于诊断，不应作为机器可读的错误描述。如果 UTF-8 编码超过 256 字节，则截断至最多 256 字节。

立即销毁连接，所有流都会销毁，连接随即关闭。无论该连接是否已启动会话，都可调用此方法。

如果提供 `error`，`connection.closed` Promise 会以该错误拒绝。如果已启动会话，而且设置了 `onerror` 回调（例如 [`session.onerror`][]），还会在销毁前将错误传给回调。否则 `connection.closed` 会兑现。

如果握手尚未完成，`connection.opened` Promise 也会拒绝。传入 `error` 时使用该错误，否则使用 `ERR_INVALID_STATE` 错误。

如果提供了 `options`，发送给对端的 `CONNECTION_CLOSE` 帧将包含指定的错误码、类型和原因。

### `connection.destroyed`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

已调用 `connection.destroy()` 时为 true。只读。

### `connection.localTransportParams`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{quic.TransportParams|null}

本地端点在握手时提供的传输参数。连接已销毁时返回 `null`。只读。

### `connection.endpoint`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.QuicEndpoint|null}

创建此连接的端点。连接已销毁时返回 `null`。只读。

### `connection.onearlyrejected`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function|undefined}

当服务器拒绝 0-RTT 早期数据时调用的回调。当
此回调触发时，在 0-RTT 阶段打开的所有流都已被销毁。
应用程序应在需要时重新打开流。

此回调仅在客户端侧触发，当服务器拒绝
客户端的 0-RTT 尝试时。连接将回退到 1-RTT 并
正常继续。

### `connection.onpathvalidation`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnPathValidationCallback}

当路径验证更新时调用的回调。读/写。

### `connection.onsessionticket`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnSessionTicketCallback}

当收到新的会话票据时调用的回调。可读/可写。

### `connection.onversionnegotiation`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnVersionNegotiationCallback}

当发起版本协商时调用的回调。读/写。

### `connection.onhandshake`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnHandshakeCallback}

当 TLS 握手完成时调用的回调。读/写。

### `connection.onnewtoken`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{quic.OnNewTokenCallback}

当从服务器收到 NEW\_TOKEN 令牌时调用的回调。该令牌可以在未来连接到
同一服务器时作为 `token` 选项传递，以跳过地址验证。读/写。

### `connection.onkeylog`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{quic.OnKeylogCallback}

当 TLS 密钥材料可用时调用的回调。要求
[`sessionOptions.keylog`][] 为 `true`。每次调用接收一行
[NSS 密钥日志格式][] 文本（包括尾随换行符）。这对于使用
Wireshark 等工具解密数据包捕获非常有用。读/写。

也可以通过 [`quic.connect()`][] 或
[`quic.listen()`][] 中的 `onkeylog` 选项设置。

### `connection.onqlog`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{quic.OnQlogCallback}

提供 qlog 数据时调用的回调。要求 [`sessionOptions.qlog`][] 为 `true`。回调接收一段 [JSON-SEQ][] 格式的 qlog 数据字符串，以及布尔标志 `fin`。`fin` 为 `true` 时，该块是本连接的最后一块 qlog 输出，拼接所有块即可得到完整跟踪。可读写。

Qlog 数据在连接生命周期内陆续到达。第一块含 qlog 头和格式元数据，随后是跟踪事件。连接销毁时发出最后一块（`fin` 为 `true`），补齐 JSON-SEQ 输出。

也可以通过 [`quic.connect()`][] 或
[`quic.listen()`][] 中的 `onqlog` 选项设置。

### `connection.path`

<!-- YAML
added: v23.8.0
-->

* 类型：{Object|undefined}
  * `local` {net.SocketAddress}
  * `remote` {net.SocketAddress}

与该连接关联的本地和远程套接字地址。只读。

### `connection.remoteTransportParams`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{quic.TransportParams|null|undefined}

对端在握手时提供的传输参数。连接销毁后返回 `null`。握手尚未完成且远程参数仍不可用时返回 `undefined`。只读。

### `connection.servername`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* 类型：{string|boolean|null}

与连接关联的 SNI（服务器名称指示）主机名。处理客户端问候消息前为 `null`。处理后为主机名字符串，握手未提供 SNI 时为 `false`。

### `connection.alpnProtocol`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* 类型：{string|null}

协商的 ALPN 协议。在处理客户端问候之前，此值为 `null`。ALPN 协商完成后，此值为协议字符串。在 QUIC 中，ALPN 是强制性的，因此在成功建立连接时此值永远不会是 `false`，不同于 `node:tls`，后者中的 ALPN 是可选的。

### `connection.certificate`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{crypto.X509Certificate|undefined}

本地证书的 [`crypto.X509Certificate`][] 实例。服务端连接返回为协商出的 SNI 主机配置的证书。客户端连接若未发送客户端证书则返回 `undefined`。连接销毁后返回 `undefined`。

### `connection.peerCertificate`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{crypto.X509Certificate|undefined}

对端证书的 [`crypto.X509Certificate`][] 实例。对端未提供证书或连接已销毁时返回 `undefined`。

### `connection.ephemeralKeyInfo`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Object|undefined}

连接的临时密钥信息，包含 `type`、`name` 和 `size` 等属性。仅客户端连接可用。服务器连接或已经销毁的连接返回 `undefined`。

### `connection.stats`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.QuicConnection.Stats}

返回连接当前的统计数据。只读。

### `connection.updateKey()`

<!-- YAML
added: v23.8.0
-->

为此连接发起密钥更新。

### `connection[Symbol.asyncDispose]()`

<!-- YAML
added: v23.8.0
-->

调用 `connection.destroy()`。如需正常关闭，请释放连接上启动的会话。

<a id="class-quicsession"></a>

## 类：`QuicSession`

<!-- YAML
added: v23.8.0
-->

`QuicSession` 是原始 QUIC 会话，它直接通过其 [`QuicConnection`][] 的流和数据报交换应用数据。它提供原始 QUIC API，用于实现自定义应用协议。

### `QuicSession.start(connection)`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* `connection` {quic.QuicConnection} 要在其上启动会话的连接。
* 返回：{quic.QuicSession}

在尚未启动会话的连接上启动原始 QUIC 会话。参见[启动会话][Starting a session]。

### 转发至连接的 `QuicSession` 成员

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

以下成员与底层 [`QuicConnection`][] 上的同名成员行为一致：`closed`、`closing`、`destroy()`、`destroyed`、`opened` 和 `stats`。

通过 `QuicSession` 设置的回调在调用时均以 `QuicSession` 为 `this`。

### `session.connection`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{quic.QuicConnection}

承载此会话的 QUIC 连接。

### `session.close([options])`

<!-- YAML
新增：v23.8.0
-->

* `options` {Object}
  * `code` {bigint|number} 要包含在发送给对端的 `CONNECTION_CLOSE` 帧中的错误码。必须为非负的 62 位无符号变长整数（`0n <= code <= 2n ** 62n - 1n`）。**默认值：** `0`（无错误）。
  * `type` {string} `'transport'` 或 `'application'` 之一。它决定
    `CONNECTION_CLOSE` 帧中使用的错误码命名空间。当为 `'transport'`
    （默认值）时，帧类型为 `0x1c`，该代码将被解释为 QUIC
    传输错误。当为 `'application'` 时，帧类型为 `0x1d`，该代码
    为应用程序特定。**默认：** `'transport'`。
  * `reason` {string} 可选的可读原因字符串，包含在 `CONNECTION_CLOSE` 帧中。根据 RFC 9000，这仅用于诊断，不应作为机器可读的错误描述。如果 UTF-8 编码超过 256 字节，则截断至最多 256 字节。
* 返回：{Promise}

发起会话的优雅关闭。现有流将被允许完成，但不会打开新流。
一旦所有流都关闭，会话将被销毁。返回的 promise 将在
会话销毁后履行。如果指定了非零 `code`，
则 promise 将根据 `type` 拒绝并抛出
`ERR_QUIC_TRANSPORT_ERROR` 或
`ERR_QUIC_APPLICATION_ERROR`。

### `session.onerror`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function|undefined}

当会话因错误而被销毁时调用的可选回调。这包括
由抛出或拒绝的用户回调引起的错误（参见
[回调错误处理][]）。该回调接收一个参数：
触发销毁的错误。如果 `onerror` 回调本身抛出
错误，或返回一个被拒绝的 promise，则该错误将作为未捕获
异常暴露。读/写。

也可以通过 [`quic.connect()`][] 或
[`quic.listen()`][] 中的 `onerror` 选项设置。

### `session.onstream`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnStreamCallback}

当远程对等方发起新流时调用的回调。读/写。

如果未设置 `onstream` 回调且该流没有其他使用者，则传入流会在到达时被销毁并发出警告。当协商的应用协议支持 `onheaders` 回调（例如 HTTP/3）时，该回调会被视为使用者，因为它会针对每个传入请求流调用。其他流级回调（`ontrailers`、`oninfo`、`onwanttrailers`）则不算，因为它们是有条件触发的或仅用于出站流，会导致该流无法被观察到。完全通过 `onheaders` 处理请求的 HTTP/3 服务器无需设置 `onstream`。

### `session.ondatagram`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnDatagramCallback}

从远程对等方收到新数据报时调用的回调。可读/可写。

### `session.ondatagramstatus`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnDatagramStatusCallback}

当数据报状态更新时调用的回调。读/写。

### `session.createBidirectionalStream([options])`

<!-- YAML
added: v23.8.0
-->

* `options` {Object}
  * `body` {string | ArrayBuffer | SharedArrayBuffer | ArrayBufferView |
    Blob | FileHandle | AsyncIterable | Iterable | Promise | null}
    出站正文源。有关支持类型的详细信息，请参阅 [`stream.setBody()`][]。
    如果省略此选项，流的发送端将保持可写状态，且不会排队任何正文；不会立即发送 FIN。
  * `headers` {Object} 要发送的初始请求或响应标头。仅在会话支持标头时使用（例如 HTTP/3）。
    如果未指定 `body` 但提供了 `headers`，则该流将被视为仅包含标头的流（终止状态）。
  * `priority` {string} 流的优先级。可选值为 `'high'`、`'default'` 或
    `'low'`。**默认值：**`'default'`。
  * `incremental` {boolean} 为 `true` 时，此流中的数据可以与相同优先级的其他流中的数据交错。
    为 `false` 时，应在处理相同优先级的其他流之前完成此流。
    **默认值：**`false`。
  * `budget` {number} 写入器在 `writeSync()` 返回 `false` 之前可以缓冲的最大字节数。
    当缓冲数据超过此限制时，调用方应等待排空后再写入更多数据。
    **默认值：**`65536`（64 KB）。
  * `waitUntilAvailable` {boolean} 为 `true` 时，如果流无法立即打开（握手尚未完成或已达到对端的流数量上限），则返回待打开的流，并在条件满足时打开。为 `false` 时会抛出错误，不会创建待打开的流。**默认值：** `true`。
  * `onheaders` {Function} 接收初始响应标头时的回调。
    使用 `(headers)` 调用。
  * `ontrailers` {Function} 接收尾部标头时的回调。
    使用 `(trailers)` 调用。
  * `oninfo` {Function} 接收信息性（1xx）标头时的回调。
    使用 `(headers)` 调用。
  * `onwanttrailers` {Function} 应发送尾部标头时的回调。
    不带参数调用；在回调中使用 [`stream.sendTrailers()`][]。
* 返回：{quic.QuicStream}

打开一个新的双向流。如果未指定 `body` 选项，流的发送端将保持可写状态，且不会立即发送 FIN。
仅当会话支持优先级时（例如 HTTP/3），才会使用 `priority` 和 `incremental`
选项。仅当会话支持标头时（例如 HTTP/3），才会使用
`headers`、`onheaders`、`ontrailers`、`oninfo` 和 `onwanttrailers` 选项。

流会同步返回。如果无法立即打开，则以待打开状态返回，后续操作会排队等待流打开。请参阅 [`stream.pending`][]。

### `session.createUnidirectionalStream([options])`

<!-- YAML
added: v23.8.0
-->

* `options` {Object}
  * `body` {string | ArrayBuffer | SharedArrayBuffer | ArrayBufferView |
    Blob | FileHandle | AsyncIterable | Iterable | Promise | null}
    出站正文源。有关支持类型的详细信息，请参阅 [`stream.setBody()`][]。
    如果省略此选项，流的发送端将保持可写状态，且不会排入正文；不会立即发送 FIN。
  * `headers` {Object} 要发送的初始请求标头。
  * `priority` {string} 流的优先级别。可以是 `'high'`、`'default'` 或
    `'low'`。**默认值：**`'default'`。
  * `incremental` {boolean} 为 `true` 时，此流中的数据可以与其他相同优先级流中的数据交错传输。
    为 `false` 时，应在同优先级的对等流之前完成此流。
    **默认值：**`false`。
  * `budget` {number} 写入器在 `writeSync()` 返回 `false` 之前将缓冲的最大字节数。
    当缓冲数据超过此限制时，调用方应等待排空后再写入更多数据。
    **默认值：**`65536`（64 KB）。
  * `waitUntilAvailable` {boolean} 为 `true` 时，如果流无法立即打开（握手尚未完成或已达到对端的流数量上限），则返回待打开的流，并在条件满足时打开。为 `false` 时会抛出错误，不会创建待打开的流。**默认值：** `true`。
  * `onheaders` {Function} 接收到初始响应标头时的回调。
    使用 `(headers)` 调用。
  * `ontrailers` {Function} 接收到尾部标头时的回调。
    使用 `(trailers)` 调用。
  * `oninfo` {Function} 接收到信息性（1xx）标头时的回调。
    使用 `(headers)` 调用。
  * `onwanttrailers` {Function} 应发送尾部标头时的回调。
* 返回：{quic.QuicStream}

打开一个新的单向流。如果未指定 `body` 选项，
流的发送端将保持可写状态，且不会立即发送 FIN。仅当会话支持优先级（例如 HTTP/3）时，
才会使用 `priority` 和 `incremental` 选项。

与 [`session.createBidirectionalStream()`][] 一样，流会同步返回，并且可能处于待打开状态。

### `session.sendDatagram(datagram[, encoding])`

<!-- YAML
added: v23.8.0
-->

* `datagram` {string|ArrayBufferView}
* `encoding` {string} 如果 `datagram` 是字符串，则使用的编码。
  **默认：** `'utf8'`。
* 返回：{bigint} 数据报 ID。

向远程对等方发送不可靠数据报，并返回一个包含
数据报 ID 的 promise。

如果 `datagram` 是字符串，将使用指定的 `encoding` 进行编码。

如果 `datagram` 是 `ArrayBufferView`，字节会被复制到
内部缓冲区中；调用方的源缓冲区保持不变，并且可在调用返回后立即
重用或修改。希望确保源在调用后不可被修改的调用方
（例如，将缓冲区交给另一个异步消费者时）可以在传入缓冲区前
自行调用 `ArrayBuffer.prototype.transfer()`。

如果数据报负载长度为零（编码后为空字符串、分离缓冲区或零长度视图），
则返回 `0n`，且不会发送数据报。

对于 HTTP/3 会话，对等方必须声明 `SETTINGS_H3_DATAGRAM=1`
（通过 `application: { enableDatagrams: true }`）才能发送数据报。
如果对等方的设置为 `0`，`sendDatagram()` 返回 `0n`（根据 RFC 9297
§3，除非对等方表示支持，否则端点不得发送 HTTP 数据报）。

数据报不能分片，每个都必须装入同一个 QUIC 数据包。对端在握手期间提供的 `maxDatagramFrameSize` 传输参数决定了数据报上限。对端将其设为 `0` 时不支持数据报，返回 `0n`。数据报超过对端限制时会被静默丢弃，并返回 `0n`。本地 `maxDatagramFrameSize`（默认为 `1200` 字节）控制本端向对端声明的上限。

### `session.maxDatagramSize`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}

对等方将接受的最大数据报负载大小（以字节为单位）。
它由对等方的 `maxDatagramFrameSize` 传输参数减去 DATAGRAM 帧开销
（类型字节和变长整数编码）得出。如果对等方不支持数据报或
握手尚未完成，则返回 `0`。大于该值的数据报将不会被发送。

### `session.maxPendingDatagrams`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}
* **默认：** `128`

可排队等待发送的数据报最大数量。调用 `sendDatagram()` 时，数据报会被排队，
并由数据包序列化循环与流数据一起机会性发送。当队列已满时，
[`sessionOptions.datagramDropPolicy`][] 决定丢弃最旧还是最新的数据报。
被丢弃的数据报会通过 `ondatagramstatus` 回调报告为丢失。

此属性可动态更改，以根据应用活动或内存压力调整队列容量。
有效范围是 `0` 到 `65535`。

### `session[Symbol.asyncDispose]()`  

<!-- YAML
added: v23.8.0
-->

调用 `session.close()` 并返回一个在会话关闭时履行的 Promise。

<a id="class-quicquicconnectionstats"></a>

## 类 `QuicConnection.Stats`

<!-- YAML
added: v23.8.0
-->

### `sessionStats.createdAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.closingAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.handshakeCompletedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.handshakeConfirmedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.bytesReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.bytesSent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.bidiInStreamCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.bidiOutStreamCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.uniInStreamCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.uniOutStreamCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.maxBytesInFlight`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.bytesInFlight`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.blockCount`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.cwnd`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.latestRtt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.minRtt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.rttVar`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.smoothedRtt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.ssthresh`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.datagramsReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.datagramsSent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.datagramsAcknowledged`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.datagramsLost`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `sessionStats.streamsIdleTimedOut`

* 类型：{bigint} 由于流空闲超时而被销毁的由对端发起的流的总数。只读。

<a id="class-quicerror"></a>

## 类：`QuicError`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

`QuicError` 是一个 `Error` 子类，携带显式的数值型 QUIC 错误码。可用它以特定的、由应用协议定义的错误码中止 QUIC 流或会话，而不是让实现选择一个通用的回退错误码。

该类从 `node:quic` 导出：

```mjs
import { QuicError } from 'node:quic';
```

```cjs
const { QuicError } = require('node:quic');
```

当将 `QuicError` 传递给会发出线上帧的 API
（[`writer.fail()`][]、[`stream.destroy()`][]）时，QUIC 栈会使用
[`error.errorCode`][] 作为结果帧的线上错误码。
当传入任何其他值（例如普通 `Error`）时，实现会回退到协商出的应用协议
“内部错误”码（HTTP/3 使用 `H3_INTERNAL_ERROR`（`0x102`），原生 QUIC 使用
QUIC 传输层的 `INTERNAL_ERROR`（`0x1`））。

Node.js 错误码（`error.code`）默认为
`'ERR_QUIC_STREAM_ABORTED'`。需要更具体代码字符串的调用方可以通过
`options.code` 覆盖它——数值型 QUIC 错误码不受影响。

Node.js 错误码固定为 `'ERR_QUIC_STREAM_ABORTED'`，这样 catch 块无需检查原型链
就能区分 `QuicError` 与其他 Node.js 错误。数值型 QUIC 错误码位于独立的
[`error.errorCode`][] 属性上，以避免与 Node.js 约定中的 `error.code` 字符串冲突。

### `new QuicError(message, options)`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `message` {string} 错误的人类可读描述。
* `options` {Object}
  * `errorCode` {bigint | number} 数值型 QUIC 错误码。数字会被强制转换为 `BigInt`。
    必须是非负的 62 位无符号 varint（`0n <= errorCode <= 2n ** 62n - 1n`）。
  * `code` {string} 分配给 `error.code` 的 Node.js 风格错误码字符串。默认值为
    `'ERR_QUIC_STREAM_ABORTED'`。
  * `type` {string} 取 `'application'`（默认）或 `'transport'` 之一。
    指示该错误码是由协商出的应用协议定义的（例如 HTTP/3 的 RFC 9114），还是由 QUIC
    传输层（RFC 9000）定义的。流重置始终携带应用层错误码，因此默认值为
    `'application'`。

```mjs
import { QuicError } from 'node:quic';

const err = new QuicError('拒绝流', { errorCode: 0x10cn });
console.log(err.code);       // 'ERR_QUIC_STREAM_ABORTED'
console.log(err.errorCode);  // 268n
console.log(err.type);       // 'application'

const custom = new QuicError('自定义失败', {
  errorCode: 0x10cn,
  code: 'ERR_MY_QUIC_FAILURE',
});
console.log(custom.code);    // 'ERR_MY_QUIC_FAILURE'
```

### `error.errorCode`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{bigint}

此错误携带的数值型 QUIC 错误码。

### `error.type`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{string}

`'application'` 或 `'transport'` 之一。指示 [`error.errorCode`][] 的命名空间。

## 类：`QuicStream`

<!-- YAML
added: v23.8.0
-->

### `stream.opened`

<!-- YAML
added: v26.10.0
-->

* 类型：{Promise}

一个 Promise。如果流未超出流量控制限制，则立即兑现，否则在待打开的流打开时兑现。如果待打开的流在打开前因错误关闭，则拒绝。

### `stream.pending`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

如果流已在本地创建，但因握手尚未完成或达到对端流数量上限而尚未打开，则为 `true`。只读。

流处于待打开状态时，[`stream.id`][] 为 `null`。流打开后，[`stream.opened`][] 会兑现。待打开的流与其他流的使用方式相同，其正文和标头会排队直到流打开。

### `stream.closed`

<!-- YAML
added: v23.8.0
-->

* 类型：{Promise}

在流完全关闭时兑现的 Promise。如果流关闭时没有 QUIC 错误（包括空闲超时，以及应用错误码表示无错误的 `RESET_STREAM`），则兑现。因 QUIC 错误关闭时，以 `ERR_QUIC_APPLICATION_ERROR` 或 `ERR_QUIC_TRANSPORT_ERROR` 拒绝。

### `stream.destroy([error[, options]])`

<!-- YAML
added: v23.8.0
changes:
  - version:
     - v26.2.0
     - v24.20.0
    pr-url: https://github.com/nodejs/node/pull/62876
    description: 添加了接受 `code` 和 `reason` 的 `options` 参数。
-->

* `error` {any}
* `options` {Object}
  * `code` {bigint|number} 要包含在发往对端的 `RESET_STREAM` 和 `STOP_SENDING` 帧中的应用错误码。必须为非负的 62 位无符号变长整数（`0n <= code <= 2n ** 62n - 1n`）。数值会强制转换为 `BigInt`。省略时，从 `error` 派生线上传输的错误码（见下文）。
  * `reason` {string} 可供阅读的原因字符串，可选。与 [`session.close()`][] 和 [`connection.destroy()`][] 对称接受该参数，但**不会在网络上传输**，因为 `RESET_STREAM` 和 `STOP_SENDING` 帧均无原因字段。它仅用于应用日志和 [`stream.onerror`][] 回调。

立即并粗暴地销毁流。如果提供了 `error` 且设置了 [`stream.onerror`][]，则在销毁前会调用
`onerror` 回调。`stream.closed` promise 会以该错误拒绝。

流销毁后仍可读取已缓冲的入站数据，即使尚未开始迭代。如果可读端未收到 FIN 就已结束，迭代器会先产出这些数据，再按 [`sessionOptions.truncatedReads`][] 的设置报告截断或错误。

当流带着 `error`（或带显式的 `options.code`）被销毁时，QUIC 栈会向对端通知中止：

* 如果可写侧仍然打开，则发送 `RESET_STREAM` 帧。
* 如果可读侧仍然打开（双向流，或远端发起的单向流），则发送 `STOP_SENDING` 帧。

两个帧都携带相同的线上错误码，其解析优先级如下：

1. `options.code`，当显式提供时。
2. [`error.errorCode`][]，当 `error` 是 [`QuicError`][] 时。
3. 协商出的应用协议的“内部错误”码（HTTP/3 使用 `H3_INTERNAL_ERROR`（`0x102`），
   原生 QUIC 使用 QUIC 传输层的 `INTERNAL_ERROR`（`0x1`））。

干净销毁——即没有 `error` 且没有 `options.code`——不会发送 `RESET_STREAM` 或
`STOP_SENDING`；流现有的关闭机制会处理拆除。

有关可用流中止 API 的概览，请参见[中止一个流][]。

### `stream.destroyed`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

如果已调用 `stream.destroy()` 则为 true。

### 中止一个流

QuicStream 可以通过多种方式中止，每种方式都会产生不同的
线上帧副作用：

* [`stream.stopSending()`][] — 仅中止可读端。向对端发送
  `STOP_SENDING`。可写端不受影响。
* [`stream.resetStream()`][] — 仅中止可写端。向对端发送
  `RESET_STREAM`。与 [`writer.fail(reason)`][] 不同，线上错误码会直接给出，而不是从错误中推导。
* [`writer.fail(reason)`][] — 仅中止可写端。向对端发送
  `RESET_STREAM`。可读端不受影响；任何已经缓冲、等待读取的数据仍然可用。
* [`stream.destroy()`][] 带有 `error` 参数 — 完全关闭该流。在任何仍处于打开状态的可写端发送
  `RESET_STREAM`，并在任何仍处于打开状态的可读端发送 `STOP_SENDING`。线上错误码从
  `error` 推导得出（优先级规则请参见 [`stream.destroy()`][]）。
* [`stream.destroy()`][] 带有显式的 `options.code` — 与上一种形式相同，但使用调用方提供的线上错误码；该错误码的优先级高于 `error` 中携带的任何错误码。

当 `error` 是 [`QuicError`][] 时，其 [`error.errorCode`][] 会被用作
`writer.fail()` 和 `stream.destroy()` 的线上错误码。否则实现会回退到协商出的应用协议的
“内部错误”码（见 [`QuicError`][]）。

[`stream.stopSending()`][] 和 [`stream.resetStream()`][] 不会执行此推导：它们会按原样发送 `code`。

### `stream.resetStream([code])`

<!-- YAML
added: v23.8.0
-->

* `code` {number|bigint} 要发送给对端的应用错误码。必须为非负的 62 位无符号变长整数（`0n <= code <= 2n ** 62n - 1n`）。**默认值：** `0n`。

告知对端此端将不再在此流上发送任何数据，并发送一个携带 `code` 的 `RESET_STREAM` 帧。可读端保持打开状态，因此对端已经发送的数据仍可供读取。

所有仍在排队等待发送的数据都会被丢弃。重置流不会得到对端的确认，因此出站队列将无法再排空。

不会提供对此操作的确认。如果流已被销毁、已经被重置，或者是由远端发起的单向流（没有可中止的可写端），则调用不会执行任何操作。

### `stream.stopSending([code])`

<!-- YAML
added: v23.8.0
-->

* `code` {number|bigint} 要发送给对端的应用错误码。必须为非负的 62 位无符号变长整数（`0n <= code <= 2n ** 62n - 1n`）。**默认值：** `0n`。

请求对端停止在此流上发送数据，并发送一个携带 `code` 的 `STOP_SENDING`
帧。可写端保持打开状态，因此此端仍可发送数据。

不会提供此操作的确认。如果流已被销毁，或者这是一个本地发起的单向流（没有可中止的可读端），则调用不会执行任何操作。

### `stream.early`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean}

如果该流上的任何数据是在 TLS 握手完成前作为 0-RTT（早期数据）接收的，则为 真。
早期数据安全性较低，攻击者可能会重放。应用程序应当以适当谨慎的方式对待早期数据。

此属性仅在服务端有意义。在客户端，它始终为 `false`。

### `stream.direction`

<!-- YAML
添加于: v23.8.0
-->

* 类型：{string} `'bidi'` 或 `'uni'`。

流的方向。只读。

### `stream.budget`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}

在 `writeSync()` 返回 `false` 之前，写入器将缓冲的最大字节数。当缓冲数据超过此限制时，
调用方在继续写入前应等待 drain。

该值可随时动态更改。这对于通过 `onstream` 回调接收的流尤其有用，因为默认值（65536）
可能需要根据应用需求进行调整。有效范围为 `0` 到 `4294967295`。

### `stream.id`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|null}

流 ID，流待打开时为 `null`。只读。

### `stream.onerror`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function|undefined}

当流因错误被销毁时调用的可选回调。这包括由抛出或拒绝的用户回调引起的错误
（参见[回调错误处理][]）。回调接收一个参数：触发销毁的错误。如果 `onerror` 回调自身抛出
或返回一个拒绝的 promise，则该错误会作为未捕获异常暴露。可读/可写。

### `stream.onblocked`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnBlockedCallback}

当流被阻塞时调用的回调。可读/可写。

### `stream.onreset`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.OnStreamErrorCallback}

当对端通过发送 `RESET_STREAM` 帧中止流的一个方向时调用的回调（对端放弃了其可写侧，
因此我们的可读侧不会再收到任何数据）。

回调接收一个 Node.js 错误，其 `errorCode`（`bigint`）属性携带来自线上帧的应用错误码。

当此回调触发时，流**不会**自动销毁——由应用程序决定如何响应。常见模式有：忽略（并继续使用双向流中仍然活跃的方向）、
通过 [`writer.fail()`][] 中止另一方向，或通过 [`stream.destroy()`][] 拆除整个流。可读/可写。

### `stream.onstopsending`

<!-- YAML
added:
 - v26.7.0
 - v24.20.0
-->

* 类型：{quic.OnStreamErrorCallback}

当对端通过发送 `STOP_SENDING` 帧中止流的一个方向时调用的回调（对端要求我们停止在
可写侧上写入）。

回调接收一个 Node.js 错误，其 `errorCode`（`bigint`）属性携带来自线上帧的应用错误码。
可读/可写。

### `stream.headers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Object|undefined}

在该流上缓冲接收到的初始头部；如果应用程序不支持头部或尚未接收到头部，则为 `undefined`。
对于服务端流，这包含请求头（例如 `:method`、`:path`、`:scheme`）。对于客户端流，这包含响应头
（例如 `:status`）。

头部名称为小写字符串。多值头部表示为数组。对象具有 `__proto__: null`。

### `stream.onheaders`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function}

当在流上接收到初始头部时要调用的回调。回调接收 `(headers)`，其中 `headers` 是一个对象
（格式与 `stream.headers` 相同）。对于 HTTP/3，这会在服务端传递请求伪头部，在客户端传递响应头。
如果设置在不支持头部的会话上，则抛出 `ERR_INVALID_STATE`。可读/可写。

### `stream.ontrailers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function}

当收到来自对端的尾部标头时要调用的回调。回调接收 `(trailers)`，其中 `trailers` 是一个对象，
格式与 `stream.headers` 相同。如果设置在不支持标头的会话上，则抛出 `ERR_INVALID_STATE`。可读/可写。

### `stream.oninfo`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function}

当从服务器接收到信息性（1xx）标头时要调用的回调。回调接收 `(headers)`，其中 `headers` 是一个对象，
格式与 `stream.headers` 相同。信息性标头在最终响应之前发送（例如 103 早期提示）。
如果设置在不支持标头的会话上，则抛出 `ERR_INVALID_STATE`。可读/可写。

### `stream.onwanttrailers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Function}

当应用程序已准备好发送尾部标头时要调用的回调。该回调是同步调用的——用户必须在此回调中调用
[`stream.sendTrailers()`][]。如果设置在不支持标头的会话上，则抛出 `ERR_INVALID_STATE`。可读/可写。

### `stream.pendingTrailers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Object|undefined}

设置在应用程序请求尾部头部时自动发送的尾部头部。这是 [`stream.onwanttrailers`][] 回调的替代方案，
适用于在主体完成之前就已知尾部头部的情况。如果设置在不支持头部的会话上，则抛出
`ERR_INVALID_STATE`。可读/可写。

### `stream.sendHeaders(headers[, options])`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `headers` {Object} 带字符串键以及字符串或字符串数组值的头部对象。伪头部（`:method`、`:path` 等）
  必须出现在普通头部之前。
* `options` {Object}
  * `terminal` {boolean} 如果为 `true`，则在发送头部后关闭流的发送方向（后续不会再有主体）。
    **默认值：** `false`。
* 返回：{boolean}

在流上发送初始头部或响应头。对于客户端流，这会发送请求头。对于服务端流，这会发送响应头。
如果会话不支持头部，则抛出 `ERR_INVALID_STATE`。

### `stream.sendInformationalHeaders(headers)`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `headers` {Object} 头部对象。必须包含 `:status` 且值为 1xx（例如 `{ ':status': '103', 'link': '</style.css>; rel=preload' }`）。
* 返回：{boolean}

发送信息性（1xx）响应头。仅限服务器端。如果会话不支持头部，则抛出 `ERR_INVALID_STATE`。

### `stream.sendTrailers(headers)`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `headers` {Object} 尾部标头对象。尾部不得包含伪标头。
* 返回：{boolean}

在流上发送尾部标头。必须在 [`stream.onwanttrailers`][] 回调期间同步调用，或者提前通过
[`stream.pendingTrailers`][] 设置。如果会话不支持标头，则抛出 `ERR_INVALID_STATE`。

### `stream.priority`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Object|null}
  * `level` {string} 取 `'high'`、`'default'` 或 `'low'` 之一。
  * `incremental` {boolean} 流数据是否应与同优先级级别的其他流交错传输。

流的当前优先级。如果会话不支持优先级（例如非 HTTP/3），或如果流已被销毁，则返回 `null`。
只读。使用 [`stream.setPriority()`][] 更改优先级。

在客户端 HTTP/3 会话中，该值反映通过 [`stream.setPriority()`][] 设置的内容。在服务端 HTTP/3 会话中，
该值反映对端请求的优先级（例如来自 `PRIORITY_UPDATE` 帧）。

### `stream.setPriority([options])`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `options` {Object}
  * `level` {string} 优先级级别。取 `'high'`、`'default'` 或 `'low'` 之一。
    **默认值：** `'default'`。
  * `incremental` {boolean} 为 `true` 时，此流的数据可以与同优先级级别的其他流的数据交错。
    **默认值：** `false`。

设置流的优先级。如果会话不支持优先级（例如非 HTTP/3），则抛出 `ERR_INVALID_STATE`。
如果流已被销毁，则无效。

### `stream[Symbol.asyncIterator]()`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 返回：{AsyncIterableIterator} 产出 {Uint8Array\[]}

该流实现了 `Symbol.asyncIterator`，因此可直接用于 `for await...of` 循环。每次迭代都会产出一批
`Uint8Array` 块。

每个流只能获得一个异步迭代器。第二次调用会抛出 `ERR_INVALID_STATE`。不可读流（仅出站的单向流
或已关闭流）会返回一个立即完成的迭代器。

```mjs
for await (const chunks of stream) {
  for (const chunk of chunks) {
    // 处理每个 Uint8Array 块
  }
}
```

与 stream/iter 工具兼容：

```mjs
import Stream from 'node:stream/iter';
const body = await Stream.bytes(stream);
const text = await Stream.text(stream);
await Stream.pipeTo(stream, someWriter);
```

<a id="streamwriter"></a>

### 写入器

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{Object}

返回一个 Writer 对象，用于逐步向流推送数据。Writer 实现了带有
try-sync-fallback-to-async 模式的 stream/iter Writer 接口。

仅在创建时或通过 [`stream.setBody()`][] 未提供 `body` 源时可用。不可写流会返回一个已关闭的 Writer。
如果出站已配置，则抛出 `ERR_INVALID_STATE`。

Writer 具有以下方法：

* `writeSync(chunk)` — 同步写入。接受时返回 `true`，受流控时返回 `false`。返回 `false` 时，数据不会被接受。
* `write(chunk[, options])` — 异步写入。流受流控时会以 `ERR_INVALID_STATE` 拒绝，而不是等待可用容量。`options.signal` 会在入口处检查，但写入期间不会继续监听。
* `writevSync(chunks)` — 同步向量化写入。要么全部写入，要么全部不写入。
* `writev(chunks[, options])` — 异步向量化写入。流受流控时会以 `ERR_INVALID_STATE` 拒绝，而不是等待可用容量。
* `endSync()` — 同步关闭。返回总字节数或 `-1`。
* `end([options])` 异步关闭。如果有写入在等待容量，则在它结束后关闭。等待中的 `ondrain()` Promise 会以 `false` 兑现。
* `fail(reason)` 使流失败，并向对端发送 `RESET_STREAM`。后续写入和 `end()` 会以 `reason` 拒绝。省略 `AbortError` 或它为 `reason` 时，会用 `undefined` {DOMException} 拒绝。如果 `reason` 是 [`QuicError`][]，其 [`error.errorCode`][] 会被用作 `RESET_STREAM` 帧的错误码。否则，使用已协商协议的内部错误码。HTTP/3 使用 `H3_INTERNAL_ERROR`（`0x102`），原始 QUIC 使用传输层的 `INTERNAL_ERROR`（`0x1`）。参见 [`stream.destroy()`][]，它会中止整个流，并通过 `STOP_SENDING` 重置可读端。
* `canWrite` 在可接受写入时为 `true`，达到容量时为 `false`，处于关闭中、已关闭或发生错误时为 `null`。`writeSync()` 返回 `false` 时，请用 `node:stream/iter` 中的 `ondrain()` 等待容量，再重试。

Writer 实现了 `ondrain()` 使用的可等待排空协议，与 `node:stream/iter` 的写入器相同。当 `null` 为 `writer.canWrite` 时，`ondrain(writer)` 返回 `null`。此时不能等待排空，不应重试。其他情况下返回 Promise。流已有或恢复可用容量时以 `true` 兑现，写入器先结束时以 `false` 兑现，通过 `fail()` 或因对端发送 `STOP_SENDING` 使写入器先失败时拒绝。

```mjs
import { ondrain } from 'node:stream/iter';

while (!writer.writeSync(chunk)) {
  // Null once the writer is closed or errored, false once it is ended.
  if (!await ondrain(writer)) break;
}
```

每个 `writeSync()` / `writevSync()` / `write()` / `writev()` 输入块中的字节都会被复制到内部缓冲区，因此调用方的源缓冲区不会改变，并且可在调用返回后立即复用或修改。希望确保源缓冲区在交出后不能被修改的调用方，可以在传入缓冲区之前自行调用 `ArrayBuffer.prototype.transfer()`。

<a id="streamsetbodybody"></a>

### 出站主体源

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `body` {string | ArrayBuffer | SharedArrayBuffer | ArrayBufferView | Blob | FileHandle | AsyncIterable | Iterable | Promise | null}

设置该流的出站主体源。只能调用一次。与 [`stream.writer`][] 互斥。

支持以下主体源类型：

* `null` — 可写侧立即关闭（发送不带数据的 FIN）。
* `string` — 以 UTF-8 编码并作为单个块发送。
* `ArrayBuffer`、`SharedArrayBuffer`、`ArrayBufferView` — 作为单个块发送。字节会被复制到内部缓冲区，因此调用方的源缓冲区不会改变，并且可在调用返回后立即复用或修改。希望确保源在交出后不能被修改的调用方，可以在传入缓冲区之前自行调用 `ArrayBuffer.prototype.transfer()`。
* `Blob` — 从 Blob 底层的数据队列发送。
* {FileHandle} — 通过基于文件描述符的数据源异步读取文件内容。`FileHandle` 必须以读方式打开（例如通过 [`fs.promises.open(path, 'r')`][]）。一旦作为主体传入，该 `FileHandle` 就会被锁定，不能再用作另一个流的主体。流结束时会自动关闭 `FileHandle`。
* `AsyncIterable`、`Iterable` — 逐个将每个产出的块（字符串或 `Uint8Array`）以流式模式增量写入。
* `Promise` — 等待其兑现；将兑现值用作主体（并遵循相同的类型规则）。

如果出站已配置或已访问 writer，则抛出 `ERR_INVALID_STATE`。

### 会话

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.QuicSession|quic.Http3Session|null}

创建此流的会话；如果流已被销毁，则为 `null`。只读。

### 统计信息

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.QuicStream.Stats}

流的当前统计信息。只读。

## 类：`QuicStream.Stats`

<!-- YAML
added: v23.8.0
-->

### `streamStats.ackedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.bytesAccumulated`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{bigint}

流的接收累积缓冲区中当前等待传递给应用程序的字节数。接近零的值表示读取端能够跟上接收数据。接近流控窗口上限的值表示应用程序消费数据的速度不够快。

### `streamStats.bytesReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.bytesSent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.createdAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.destroyedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.finalSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.isConnected`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.maxBytesAccumulated`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{bigint}

在流生命周期内任意时刻，流的接收缓冲区中累积的字节峰值。该值只会单调增加。它有助于诊断流是否经历过背压，以及累积缓冲区大小是否适合工作负载。

### `streamStats.maxOffset`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.maxOffsetAcknowledged`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.maxOffsetReceived`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.openedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

### `streamStats.receivedAt`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint}

## 类型

### 类型：`ApplicationOptions`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{Object}

专用于应用的选项。HTTP/3 的选项由 [`Http3Session.start()`][] 配置。

#### `applicationOptions.maxHeaderPairs`

* 类型：{bigint|number}

每个标头块接受的标头名称-值对最大数量。超过此限制的标头会被静默丢弃。**默认值：** `128`

#### `applicationOptions.maxHeaderLength`

* 类型：{bigint|number}

每个标头块中所有标头名称和值的总字节长度上限。会使总长度超过此限制的标头被静默丢弃。**默认值：** `8192`

#### `applicationOptions.maxFieldSectionSize`

* 类型：{bigint|number}

压缩后的标头字段部分（QPACK）的最大大小。`0` 表示无限制。**默认值：** `0`

#### `applicationOptions.qpackMaxDTableCapacity`

* 类型：{bigint|number}

QPACK 动态表容量（字节）。设为 `0` 可禁用动态表。**默认值：** `4096`

#### `applicationOptions.qpackEncoderMaxDTableCapacity`

* 类型：{bigint|number}

QPACK 编码器动态表的最大容量。**默认值：** `4096`

#### `applicationOptions.qpackBlockedStreams`

* 类型：{bigint|number}

可因等待 QPACK 动态表更新而被阻塞的流的最大数量。**默认值：** `100`

#### `applicationOptions.enableConnectProtocol`

* 类型：{boolean}

启用扩展 CONNECT 协议（RFC 9220）。**默认值：** `false`

#### `applicationOptions.enableDatagrams`

* 类型：{boolean}

启用 HTTP/3 数据报（RFC 9297）。**默认值：** `false`

### 类型：`EndpointOptions`

<!-- YAML
added: v23.8.0
-->

* 类型：{Object}

构建新的 `QuicEndpoint` 实例时传递的端点配置选项。

#### `endpointOptions.address`

<!-- YAML
added: v23.8.0
-->

* 类型：{net.SocketAddress | string} 端点应绑定的本地 UDP 地址和端口。

如果未指定，端点将绑定到随机端口上的 IPv4 `localhost`。

#### `endpointOptions.blockList`

* 类型：{net.BlockList}

用于按源地址过滤传入数据包的可选 [`net.BlockList`][] 实例。配置后，每个收到的 UDP 数据包都会在进行任何 QUIC 处理之前先与阻止列表进行检查，从而最大限度减少被阻止来源的资源消耗。阻止列表是实时生效的——端点创建后添加到 `BlockList` 对象中的规则会立即生效。

有关如何解释匹配项，请参见 [`endpointOptions.blockListPolicy`][]。

#### `endpointOptions.blockListPolicy`

* 类型：{string} 取值为 `'deny'` 或 `'allow'` 之一。
* **默认值：** `'deny'`

控制如何解释 [`endpointOptions.blockList`][]：

* `'deny'` — 来自与阻止列表匹配的地址的数据包会被丢弃。其他所有地址都会被接受。这是典型的阻止列表模式。
* `'allow'` — 只有来自与阻止列表匹配的地址的数据包才会被接受。其他所有地址都会被丢弃。这是一种用于限制已知客户端访问的允许列表模式。

如果未配置阻止列表，则此选项无效。

#### `endpointOptions.blockReflectionPorts`

<!-- YAML
added: v27.0.0-alpha.0.5.0
-->

* 类型：{boolean}
* **默认值：** `true`。

为 `true` 时，来自内置列表中的常见反射风险 UDP 源端口的包会直接丢弃，不会触发响应或创建新会话。该防护可防止端点充当 UDP 反射源，参见 [RFC 9308 第 8.1 节][RFC 9308 Section 8.1]。已有会话的包不受影响。被丢弃的包会计入 [`endpointStats.reflectionPacketsBlocked`][]。

正常情况下，QUIC 客户端无需使用此类端口。个别客户端或 NAT 设备可能分配到这些源端口，导致合法客户端无法连接。如果 [`endpointStats.reflectionPacketsBlocked`][] 在没有攻击迹象时仍增长，请核查客户端端口配置和 NAT 映射。

#### `endpointOptions.addressLRUSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

端点维护两个内部缓存，分别保存已验证的套接字地址与各主机的限流状态。此选项决定每个缓存的最大条目数，必须大于 `0`。这是高级选项，通常不需要设置。

#### `endpointOptions.disableStatelessReset`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean}

当为 `true` 时，端点不会针对来自未知连接的数据包发送无状态重置数据包。无状态重置允许对等方在服务器没有该连接状态时，仍能检测到连接已丢失。禁用它们可能在测试中有用，或者在无状态重置由不同层处理时有用。

#### `endpointOptions.idleTimeout`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}
* 默认值：`0`

在所有会话关闭且端点不再监听后，端点保持存活的秒数。值为 `0`（默认）表示仅在通过 `endpoint.close()` 或 `endpoint.destroy()` 显式关闭时才销毁端点。正值会在端点变为空闲时启动空闲计时器；如果在计时器触发前没有创建新会话，端点将自动销毁。这对于连接池很有用，因为端点应短暂保留以便未来的 `connect()` 调用复用。

#### `endpointOptions.ipv6Only`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

当为 `true` 时，表示端点应仅绑定到 IPv6 地址。

#### `endpointOptions.reusePort`

<!-- YAML
added:
  - v26.3.0
  - v24.18.0
-->

* 类型：{boolean}
* 默认值：`false`

当为 `true` 时，允许多个端点（跨独立进程）绑定到相同的地址和端口。内核会在所有使用此选项绑定的套接字之间对传入的 UDP 数据报进行负载均衡。这使得可以通过在同一端口上运行多个 Node.js 进程来横向扩展 QUIC 服务器。

支持 Linux 3.9+ 和 DragonFlyBSD 3.6+。在不支持的平台上，绑定将失败并报错。

#### `endpointOptions.maxConnectionsPerHost`

<!-- YAML
added: v23.8.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: The default changed from `100` to `0` (unlimited).
-->

* 类型：{number}
* 默认值：`0`（无限制）

指定每个远程主机的最大并发会话数。主机按不含端口的 IP 地址判定，对于 IPv6 则按 `/64` 前缀判定。参见[限流][Rate limiting]。`0` 表示禁用该限制，最大值为 `65535`。

只有已验证地址的客户端会话才占用名额。提供有效令牌、完成 Retry 地址验证或成功完成握手均可通过验证，未通过验证的流量无需占用合法主机的额度。达到限制后，同一主机内地址已验证的客户端会收到 `CONNECTION_REFUSED`，没有通过验证的客户端会先收到 Retry。如果 [`endpointOptions.validateAddress`][] 为 `false`，则不发送 Retry，直接拒绝客户端。

此限制默认关闭，因为多个客户端可能共用同一地址。若负载均衡器或代理不保留客户端地址，所有连接可能只显示为来自少数几个地址。即使直接连接，运营商级 NAT 和其他共享网络也可让多个用户共用同一个地址，端点无法区分。请按共用一个地址的所有用户来评估限额，其中一些合法连接可能会被拒绝。如需拒绝特定地址或地址范围，使用可随时更新的 [`endpointOptions.blockList`][]。

该限制也可以在构建后通过 [`endpoint.maxConnectionsPerHost`][] 动态更改。

#### `endpointOptions.maxConnectionsTotal`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}
* 默认值：`10000`。

指定所有远程地址上的最大并发会话总数。达到限制时，新连接将以 `CONNECTION_REFUSED` 被拒绝。值为 `0` 可禁用该限制。最大值为 `65535`。

该限制也可以在构建后通过 [`endpoint.maxConnectionsTotal`][] 动态更改。

#### `endpointOptions.retryRate`

<!-- YAML
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: The default changed from `100` to `10000`.
-->

* 类型：{number}
* **默认值：** `10000`。

端点每秒最多发送的 QUIC Retry 数据包数。它是服务器级的全局限制，避免异常流量无限消耗资源。将这一选项或 [`endpointOptions.retryBurst`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.retryBurst`

<!-- YAML
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: The default changed from `200` to `20000`.
-->

* 类型：{number}
* **默认值：** `20000`。

限流前 Retry 数据包最多允许的突发数量。将这一选项或 [`endpointOptions.retryRate`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.statelessResetRate`

* 类型：{number}
* **默认值：** `100`

端点每秒最多发送的无状态重置数据包数。这是全局限制。无论是否设置全局限制，端点每秒最多向同一个远程地址发送一条无状态重置，参见[限流][Rate limiting]。将这一选项或 [`endpointOptions.statelessResetBurst`][] 设为 `0` 可以禁用全局限制。

#### `endpointOptions.statelessResetBurst`

* 类型：{number}
* **默认值：** `200`

限流前无状态重置数据包最多允许的突发数量。将这一选项或 [`endpointOptions.statelessResetRate`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.versionNegotiationRate`

* 类型：{number}
* **默认值：** `100`

端点每秒最多发送的版本协商数据包数。将这一选项或 [`endpointOptions.versionNegotiationBurst`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.versionNegotiationBurst`

* 类型：{number}
* **默认值：** `200`

限流前版本协商数据包最多允许的突发数量。将这一选项或 [`endpointOptions.versionNegotiationRate`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.immediateCloseRate`

* 类型：{number}
* **默认值：** `100`

端点每秒最多发送的立即关闭连接数据包数。将这一选项或 [`endpointOptions.immediateCloseBurst`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.immediateCloseBurst`

* 类型：{number}
* **默认值：** `200`

限流前立即关闭连接的数据包最多允许的突发数量。将这一选项或 [`endpointOptions.immediateCloseRate`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.sessionCreationRate`

<!-- YAML
added:
  - v26.3.0
  - v24.20.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: The default changed from `50` to `0` (disabled).
-->

* 类型：{number}
* **默认值：** `0`。

单个远程主机每秒最多可以创建的新会话数。主机识别方式参见[限流][Rate limiting]。它防止单个主机频繁创建和关闭连接而耗尽服务器资源。将这一选项或 [`endpointOptions.sessionCreationBurst`][] 设为 `0` 可以禁用限制。

限制默认关闭，因为多个客户端可能共用一个地址，例如负载均衡器或代理不保留客户端地址，或者客户端位于运营商级 NAT 之后。这些客户端的新会话会计入同一限额。

#### `endpointOptions.sessionCreationBurst`

* 类型：{number}
* **默认值：** `100`

限流前单个远程主机可创建的新会话最大突发数。将这一选项或 [`endpointOptions.sessionCreationRate`][] 设为 `0` 可以禁用限制。

#### `endpointOptions.retryTokenExpiration`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定 QUIC 重试令牌被视为有效的时长。

#### `endpointOptions.resetTokenSecret`

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBufferView}

指定用于生成 QUIC 重试令牌的 16 字节密钥。

#### `endpointOptions.tokenExpiration`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定 QUIC 令牌被视为有效的时长。

#### `endpointOptions.tokenSecret`

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBufferView}

指定用于生成 QUIC 令牌的 16 字节密钥。

#### `endpointOptions.udpReceiveBufferSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}

#### `endpointOptions.udpSendBufferSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}

#### `endpointOptions.udpTTL`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}

#### `endpointOptions.validateAddress`

<!-- YAML
added: v23.8.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68226
    description: Added the `'auto'` value and made it the default.
-->

* 类型：{boolean|string}
* **默认值：** `'auto'`

控制端点在建立新会话前，是否发送 Retry 以验证客户端地址。如果客户端提交了先前连接接收的有效令牌，则不会收到 Retry。

* `true`。向每个尚未通过验证的客户端发送 Retry。首次连接会多一次往返，但验证完成前不会为该地址创建会话状态。
* `'auto'`。仅当至少有 [`endpointOptions.retryThreshold`][] 个服务器会话正在握手时，才会发送 Retry。普通负载下不需要多一次往返。连接请求激增时，端点会退回逐个验证新客户端的地址。
* `false`。不向客户端发送 Retry。只适用于受信任的封闭环境。

#### `endpointOptions.retryThreshold`

<!-- YAML
added: v27.0.0-alpha.0.5.0
-->

* 类型：{number|bigint}
* **默认值：** `100`

[`endpointOptions.validateAddress`][] 为 `'auto'` 时生效。正在握手的服务器会话数达到此值时，端点开始向未通过验证的客户端发送 Retry。

### 类型：`SessionOptions`

<!-- YAML
added: v23.8.0
-->

#### `sessionOptions.alpn`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* 类型：{string}（客户端）| {string\[]}（服务器）

ALPN（应用层协议协商）标识符。

对于 **客户端** 会话，这是指定客户端想要使用的协议的单个字符串（例如 `'h3'`）。

对于 **服务器** 会话，这是一个按首选顺序排列的非空协议名称数组，表示服务器支持的协议（例如 `['h3', 'h3-29']`）。在 TLS 握手期间，服务器会从其列表中选择客户端也支持的第一个协议。

此选项必填，省略时会抛出 `ERR_MISSING_OPTION`。

#### `sessionOptions.application`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{quic.ApplicationOptions}

由 [`sessionOptions.autoStart`][] 自动启动的会话所用的应用专有选项，例如 [`Http3Session`][] 的 HTTP/3 设置。`autoStart` 为 `false` 时，请将设置传给 [`Http3Session.start()`][]。

```mjs
const { listen } = await import('node:quic');

await listen((session) => { /* ... */ }, {
  alpn: ['h3'],
  application: {
    maxHeaderPairs: 64,
    qpackMaxDTableCapacity: 8192,
    enableDatagrams: true,
  },
  // ... other session options
});
```

#### `sessionOptions.autoStart`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{boolean}
* **默认值：** `true`。

为 `true` 时，[`quic.connect()`][] 或 [`quic.listen()`][] 会根据协商出的 ALPN 值自动以 [`Http3Session`][] 或原始 [`QuicSession`][] 实例提供连接。

设为 `false` 时，两个 API 都改为返回 [`QuicConnection`][]。此时不会自动启动会话，须手动选定并启动应用协议会话，参见[启动会话][Starting a session]。

`onerror`、`onstream`、`ondatagram`、`ondatagramstatus` 和 `application` 仅配置自动启动的会话。与 `autoStart: false` 同时提供时会抛出错误。

#### `sessionOptions.ca`

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBuffer|ArrayBufferView|ArrayBuffer\[]|ArrayBufferView\[]}

用于会话的 CA 证书。

#### `sessionOptions.cc`

<!-- YAML
added: v23.8.0
-->

* 类型：{string}

指定将要使用的拥塞控制算法。必须设置为 `'reno'`、`'cubic'` 或 `'bbr'` 之一。

这是一个高级选项，用户通常无需指定。

#### `sessionOptions.certs`（仅限客户端）

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBuffer|ArrayBufferView|ArrayBuffer\[]|ArrayBufferView\[]}

客户端会话使用的 TLS 证书。对于服务器会话，证书在 [`sessionOptions.sni`][] 地图中按身份指定。

#### `sessionOptions.certificateCompression`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* 类型：{string\[]} `'zlib'`、`'brotli'` 或 `'zstd'` 中的一个或多个，按首选项排序。

为此会话启用 TLS 证书压缩（[RFC 8879][]）。省略时，证书压缩处于禁用状态。

在服务器端，证书链会使用客户端通告支持的算法列表中排在最前面的算法进行压缩。在客户端，所列算法会通告给服务器，以便服务器可以压缩其证书。当使用客户端身份验证时，此选项还控制客户端证书的压缩。

压缩证书链对 QUIC 尤其有用，因为它可以减小服务器首次发送的数据量，而该数据量受反放大限制约束（参见[证书大小和握手性能][]）。证书压缩要求使用 TLS 1.3，而 QUIC 始终使用 TLS 1.3。

最多可以指定三种算法。如果 Node.js 使用不支持证书压缩的共享 OpenSSL 构建，则会静默忽略此选项。

#### `sessionOptions.ciphers`

<!-- YAML
added: v23.8.0
-->

* 类型：{string}

支持的 TLS 1.3 加密算法列表。

#### `sessionOptions.crl`

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBuffer|ArrayBufferView|ArrayBuffer\[]|ArrayBufferView\[]}

用于会话的 CRL。

#### `sessionOptions.enableEarlyData`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean} **默认值：** `true`

当为 `true` 时，为此会话启用 TLS 0-RTT 早期数据。早期数据允许客户端在 TLS 握手完成之前发送应用数据，从而在有有效会话票据可用时降低重连延迟。设置为 `false` 可禁用早期数据支持。

#### `sessionOptions.groups`

<!-- YAML
added: v23.8.0
-->

* 类型：{string}

支持的 TLS 1.3 密码组列表。

#### `sessionOptions.keylog`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

为 `true` 时，启用当前会话的 TLS 密钥日志。密钥材料会按 [NSS 密钥日志格式][NSS Key Log Format]传给 [`connection.onkeylog`][] 回调，每次调用接收一行。密钥日志属于敏感材料，只应在受控诊断环境中处理。

#### `sessionOptions.keys`（仅限客户端）

<!-- YAML
added: v23.8.0
changes:
  - version:
     - v25.9.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/62335
    description: 不再接受 CryptoKey。
-->

* 类型：{KeyObject|KeyObject\[]}

客户端会话使用的 TLS 加密密钥。对于服务器会话，密钥在 [`sessionOptions.sni`][] 地图中按身份指定。

#### `sessionOptions.maxPayloadSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

* **默认值：** `1200`

指定 UDP 数据包载荷的最大大小。有效范围为 `1200` 到 `65527`。

#### `sessionOptions.maxStreamWindow`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定最大流流控窗口大小。

#### `sessionOptions.maxWindow`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定最大会话流控窗口大小。

#### `sessionOptions.minVersion`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}

允许的最小 QUIC 版本号。这是一个高级选项，用户通常无需指定。

#### `sessionOptions.preferredAddressPolicy`

<!-- YAML
added: v23.8.0
-->

* 类型：{string} 取值为 `'use'`、`'ignore'` 或 `'default'` 之一。
* **默认值：** `'ignore'`

当远程对等方通告首选地址时，此选项指定是使用它还是忽略它。默认值为 `'ignore'`，因为遵从服务器的首选地址会导致客户端将连接迁移到不同的 IP 地址，这可能被利用进行数据外泄攻击，而且在网络层面上与合法的 QUIC 连接迁移无法区分。仅当连接到需要首选地址迁移的可信服务器时才设置为 `'use'`。

#### `sessionOptions.qlog`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

为 `true` 时，启用会话的 [qlog][] 诊断输出。数据以 [JSON-SEQ][] 格式的文本块传给 [`connection.onqlog`][]。可使用 [qvis][] 等 qlog 可视化工具分析。

#### `sessionOptions.sessionTicket`

<!-- YAML
added: v23.8.0
-->

* 类型：{ArrayBufferView} 用于 0RTT 会话恢复的会话令牌。

#### `sessionOptions.datagramDropPolicy`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{string}
* **默认值：** `'drop-oldest'`

控制当待处理数据报队列（由 [`session.maxPendingDatagrams`][] 决定大小）已满时丢弃哪个数据报。必须是 `'drop-oldest'`（丢弃队列中最旧的数据报以腾出空间）或 `'drop-newest'`（拒绝传入的数据报）之一。被丢弃的数据报会通过 `ondatagramstatus` 回调报告为丢失。

此选项在会话创建后不可变。

#### `sessionOptions.streamIdleTimeout`

* 类型：{bigint|number}
* **默认值：** `30000`（30 秒）

对等方发起的流在被自动销毁之前可以空闲（未接收数据）的最长时间（毫秒）。这可防御慢速攻击（slowloris）式攻击，即远程对等方打开流但从不发送数据，从而无限期占用服务器资源。仅检查由对等方发起的流——本地发起的流由应用程序负责。设为 `0` 可禁用。

空闲检查作为正常发送处理循环的一部分运行，因此不会增加额外的计时器或事件循环开销。`session.stats.streamsIdleTimedOut` 计数器会跟踪有多少流因此机制被销毁。

#### `sessionOptions.maxDatagramSendAttempts`

* 类型：{number}
* **默认值：** `5`

数据报在被放弃之前，在未发送状态下最多可经历的 `SendPendingData` 循环次数。当由于拥塞控制或数据包大小限制而无法发送数据报时，它会留在队列中，尝试计数器递增。一旦达到限制，该数据报将被丢弃，并通过 `ondatagramstatus` 回调报告为 `'abandoned'`。有效范围：`1` 到 `255`。

#### `sessionOptions.drainingPeriodMultiplier`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{number}
* **默认值：** `3`

用于计算在从对等方接收到 `CONNECTION_CLOSE` 帧后排空期持续时间的 Probe Timeout（PTO）乘数。RFC 9000 第 10.2 节要求排空期至少持续当前 PTO 的三倍。有效范围为 `3` 到 `255`。低于 `3` 的值会被钳制为 `3`。

#### `sessionOptions.handshakeTimeout`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定 TLS 握手在完成前允许花费的最大毫秒数，超过该时间将超时。

#### `sessionOptions.initialRtt`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{bigint|number}
* **默认值：** `0`（使用 ngtcp2 的默认值 333ms）

指定初始往返时间估计值，单位为毫秒。此值用于 Probe Timeout（PTO）计算、初始 pacing，以及在首次从连接收集到实际 RTT 样本之前的早期丢包检测。333ms 的默认值适用于通用互联网。对于环回或同机架部署等低延迟环境，将其设置为更接近实际 RTT 的值（例如 `1`）可避免初始行为过于保守。

#### `sessionOptions.keepAlive`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{bigint|number}
* **默认值：** `0`（已禁用）

指定保活超时时间，单位为毫秒。当设置为非零值时，会自动发送 PING 帧，以便在空闲超时触发之前保持连接存活。该值应小于有效的空闲超时（`maxIdleTimeout` 传输参数），这样才有意义。

#### `sessionOptions.truncatedReads`

* 类型：{string} 取值为 `'error'` 或 `'ignore'` 之一。
* **默认值：** `'error'`

控制读取流时如何报告截断读取。流的读取端可能在未收到 QUIC FIN 的情况下结束，这意味着对等方从未发出信号表明整个流已发送，且收到的数据可能不完整。此选项指定流的异步迭代器如何报告这种情况：

* `'error'` - 默认值。预期对等方始终会发送 FIN，以明确结束其数据，因此任何截断都是错误。迭代器会先返回已到达的数据，然后抛出错误，因此不完整的流绝不会被误认为完整。未完成的流会抛出携带对等方错误代码的 `ERR_QUIC_STREAM_RESET`、连接错误，或其他情况下的 `ERR_QUIC_STREAM_ABORTED`。

* `'ignore'` - 忽略截断本身，只报告流或连接错误。正常中止、取消或类似操作只会结束流。如果对端重置或本地停止发送时携带表示错误的应用错误码，或者连接发生错误，读取仍会失败。如果截断时没有任何错误，例如空闲超时、正常关闭或普通的 `stopSending()`，读取会正常结束并交付已收到的数据。这与仅在出错时拒绝的 `stream.closed` 行为一致。

#### `sessionOptions.verifyPeer`（仅限客户端）

* 类型：{string} 取值为 `'strict'`、`'auto'` 或 `'manual'` 之一。
* **默认值：** `'auto'`

控制客户端如何处理服务器证书验证：

* `'strict'` — 如果服务器证书验证失败，OpenSSL 会立即中止 TLS 握手。`session.opened` promise 会以 TLS 错误拒绝。应用程序无法检查证书或错误详细信息。这是最安全的模式。

* `'auto'` — 无论验证结果如何，TLS 握手都会完成。
  如果验证失败，`session.opened` promise 会以包含验证原因的错误被拒绝，并且会话会被销毁。
  `onhandshake` 回调（如果设置）会在拒绝之前触发，从而允许记录诊断日志。这是默认值，并且与 `tls.connect()` 在 `rejectUnauthorized: true` 时的行为一致。

* `'manual'` — 无论验证结果如何，TLS 握手都会完成。
  `session.opened` promise 会解析为握手信息，其中如果验证失败，会包含 `validationErrorReason` 和 `validationErrorCode`。
  应用程序负责检查这些值并决定是否继续。此模式适用于自定义验证逻辑、证书固定，或有意接受自签名证书。

#### `sessionOptions.servername`（仅限客户端）

<!-- YAML
added: v23.8.0
-->

* 类型：{string}

目标对等服务器名称（SNI）。默认为 `'localhost'`。

<a id="sessionoptionssni-server-only"></a>

#### `sessionOptions.sni`（仅限服务器）

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* 类型：{Object}

一个将主机名映射到 TLS 身份选项的对象，用于支持服务器名称指示（SNI）。这对于服务器会话是必需的，并且至少必须包含一个条目。特殊键 `'*'` 指定当没有其他主机名匹配时使用的可选默认/回退身份。如果未提供通配符条目，则带有无法识别的服务器名称的连接将以 TLS `unrecognized_name` 警报被拒绝。每个条目可包含：

* `keys` {KeyObject|KeyObject\[]} TLS 私钥。**必需。**
* `certs` {ArrayBuffer|ArrayBufferView|ArrayBuffer\[]|ArrayBufferView\[]}
  TLS 证书。**必需。**
* `verifyPrivateKey` {boolean} 验证私钥。默认值：`false`。
* `port` {number} 在针对此主机名的 ORIGIN 帧（RFC 9412）中通告的端口。**默认值：** `443`。仅用于 HTTP/3 会话。
* `authoritative` {boolean} 是否在 ORIGIN 帧中包含此主机名。**默认值：** `true`。设置为 `false` 可将主机名排除在 ORIGIN 通告之外。无论此设置如何，通配符（`'*'`）条目始终会被排除。

```mjs
const endpoint = await listen(callback, {
  alpn: ['h3'],
  sni: {
    '*': { keys: [defaultKey], certs: [defaultCert] },
    'api.example.com': { keys: [apiKey], certs: [apiCert], port: 8443 },
    'www.example.com': { keys: [wwwKey], certs: [wwwCert] },
    'internal.example.com': { keys: [intKey], certs: [intCert], authoritative: false },
  },
});
```

共享的 TLS 选项（例如 `ciphers`、`groups`、`keylog` 和 `verifyClient`）在会话选项的顶层指定，并适用于所有身份。每个 SNI 条目仅覆盖每个身份的证书字段。

可以通过在运行时使用 `endpoint.setSNIContexts()` 来替换 SNI 映射，该方法会原子地交换映射以供新会话使用，而现有会话将继续使用其原始身份。

#### `sessionOptions.tlsTrace`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

设为 `true` 以启用 TLS 追踪输出。

<a id="sessionoptionstoken-client-only"></a>

#### `sessionOptions.token`（仅限客户端）

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{ArrayBufferView}

由服务器通过 [`connection.onnewtoken`][] 回调发出的不透明地址验证令牌。重新连接时出示有效令牌可利用已有的地址验证，减少握手延迟。

#### `sessionOptions.transportParams`

<!-- YAML
added: v23.8.0
-->

* 类型：{quic.TransportParams}

用于会话的 QUIC 传输参数。

#### `sessionOptions.unacknowledgedPacketThreshold`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

指定会话允许的最大未确认数据包数。

#### `sessionOptions.rejectUnauthorized`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean} **默认值：** `true`

如果为 `true`，则会根据提供的 CA 列表验证对等证书。如果验证失败则会发出错误；可在握手回调中的 `validationErrorReason` 和 `validationErrorCode` 字段查看该错误。如果为 `false`，则会忽略对等证书验证错误。

#### `sessionOptions.reuseEndpoint`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* 类型：{boolean}
* 默认值：`true`

当为 `true`（默认值）时，`connect()` 会尝试复用现有端点，而不是为每个会话创建新端点。这提供了连接池行为——多个会话可以共享一个 UDP 套接字。复用逻辑不会返回监听于与连接目标相同地址上的端点（以防止 CID 路由冲突）。

设置为 `false` 可强制为该会话创建新端点。当需要端点隔离时，这很有用（例如，测试无状态重置行为时，源端口身份很重要）。

#### `sessionOptions.verifyClient`

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

为 `true` 以要求验证 TLS 客户端证书。

#### `sessionOptions.verifyPrivateKey`（仅限客户端）

<!-- YAML
added: v23.8.0
-->

* 类型：{boolean}

为 `true` 以要求客户端会话的私钥验证。对于服务器会话，此选项在 [`sessionOptions.sni`][] 地图中按身份指定。

#### `sessionOptions.version`

<!-- YAML
added: v23.8.0
-->

* 类型：{number}

要使用的 QUIC 版本号。这是一个高级选项，用户通常无需指定。

### 类型：`TransportParams`

<!-- YAML
added: v23.8.0
-->

`TransportParams` 表示建立会话时协商的 QUIC 传输参数，用于创建会话。可通过 `connection.localTransportParams` 和 `connection.remoteTransportParams` 查看协商值。

#### `transportParams.initialSCID`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{string}

初始源连接 ID（SCID）。创建会话时忽略此字段。它仅在 `connection.localTransportParams` 和 `connection.remoteTransportParams` 可用时报告，用于展示信息。

#### `transportParams.originalDCID`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{string}

原始目标连接 ID（DCID）。创建会话时忽略此字段。它仅在 `connection.localTransportParams` 和 `connection.remoteTransportParams` 可用时报告，用于展示信息。

#### `transportParams.preferredAddressIpv4`

<!-- YAML
added: v23.8.0
-->

* 类型：{net.SocketAddress} 要通告的首选 IPv4 地址（仅由服务器使用）。

#### `transportParams.preferredAddressIpv6`

<!-- YAML
added: v23.8.0
-->

* 类型：{net.SocketAddress} 要通告的首选 IPv6 地址（仅由服务器使用）

#### `transportParams.initialMaxStreamDataBidiLocal`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.initialMaxStreamDataBidiRemote`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.initialMaxStreamDataUni`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.initialMaxData`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.initialMaxStreamsBidi`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.initialMaxStreamsUni`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.maxIdleTimeout`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.activeConnectionIDLimit`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.ackDelayExponent`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.maxAckDelay`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}

#### `transportParams.maxDatagramFrameSize`

<!-- YAML
added: v23.8.0
-->

* 类型：{bigint|number}
* **默认值：** `1200`

此端点愿意接收的 DATAGRAM 帧负载的最大字节数。设置为 `0` 可禁用数据报支持。对等方不会发送大于此值的数据报。实际可 _发送_ 的数据报最大大小由对等方的 `maxDatagramFrameSize` 决定，而不是此端点的值。

#### `transportParams.retrySCID`

<!-- YAML
added:
 - v26.3.0
 - v24.20.0
-->

* 类型：{string}

Retry 连接 ID。创建会话时忽略此字段。它仅在 `connection.localTransportParams` 和 `connection.remoteTransportParams` 可用时报告，用于展示信息。

## 回调

<a id="callback-error-handling"></a>

### 回调错误处理

所有会话和流回调都可以是同步函数或异步函数。如果回调同步抛出错误或返回一个被拒绝的 promise，则该错误会被捕获，并且所属会话或流会因该错误而被销毁：

* 流回调（`onblocked`、`onreset`、`onstopsending`、`onheaders`、
  `ontrailers`、`oninfo`、`onwanttrailers`）：流会被销毁。
* 会话回调（`onstream`、`ondatagram`、`ondatagramstatus`、`onpathvalidation`、`onsessionticket`、`onnewtoken`、`onversionnegotiation`、`onhandshake`、`onkeylog`、`onqlog`，以及 [`Http3Session`][] 的 `onsettings`、`onorigin` 和 `ongoaway`）。回调失败时会销毁会话及其所有流。

在销毁之前，会先调用可选的 [`session.onerror`][] 或
[`stream.onerror`][] 回调（如果已设置），让应用有机会观察或记录该错误。`session.closed` 或 `stream.closed`
promise 将以该错误拒绝。

如果 `onerror` 回调本身抛出错误或返回一个被拒绝的 promise，
则 `onerror` 中的错误会作为未捕获异常抛出。

### 回调：`OnSessionCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicEndpoint}
* `session` {quic.QuicSession|quic.Http3Session|quic.QuicConnection} 新连接上启动的会话。如果 [`sessionOptions.autoStart`][] 为 `false`，则传入连接本身。

当远程对端发起新的服务器会话时调用的回调函数。在对端的 TLS `ClientHello` 处理完毕后调用，因此回调运行时即可立即获得协商完成的 TLS 参数。在此之前握手被拒绝的会话不会被提供给应用。

### 回调：`OnStreamCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicSession|quic.Http3Session}
* `stream` {quic.QuicStream}

### 回调：`OnDatagramCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicSession|quic.Http3Session}
* `datagram` {Uint8Array}
* `early` {boolean}

### 回调：`OnDatagramStatusCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicSession|quic.Http3Session}
* `id` {bigint}
* `status` {string} `'acknowledged'`、`'lost'` 或 `'abandoned'` 之一。
  `'acknowledged'` 表示对端已确认接收。`'lost'` 表示
  数据报已发送但在网络中丢失。`'abandoned'` 表示
  数据报从未在链路上传输（由于队列溢出、
  超过发送尝试限制或帧大小被拒绝而被丢弃）。

### 回调：`OnApplicationCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.Http3Session}
* `applicationoption` {quic.QuicSession}

当应用选项发生变化时调用的回调函数。例如，对于 HTTP/3，
设置会包含在应用选项中，并且可能在连接建立后才到达。

### 回调：`OnPathValidationCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicConnection}
* `result` {string} `'success'`、`'failure'` 或 `'aborted'` 之一。
* `newLocalAddress` {net.SocketAddress} 已验证路径的本地地址。
* `newRemoteAddress` {net.SocketAddress} 已验证路径的远程地址。
* `oldLocalAddress` {net.SocketAddress | null} 先前
  路径的本地地址；如果这是首次路径验证，则为 `null`（例如，从客户端视角看的首选地址迁移）。
* `oldRemoteAddress` {net.SocketAddress | null} 先前
  路径的远程地址；如果没有则为 `null`。
* `preferredAddress` {boolean} 如果路径验证是由
  客户端侧的首选地址迁移触发，则为 `true`。在服务器端为 `undefined`。

### 回调：`OnSessionTicketCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicConnection}
* `ticket` {Object}

### 回调：`OnVersionNegotiationCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicConnection}
* `version` {number} 为此会话配置的 QUIC 版本
  （服务器不支持的版本）。
* `requestedVersions` {number\[]} 服务器在版本协商包中宣布的版本。这些是服务器支持的版本。
* `supportedVersions` {number\[]} 本地支持的版本，以
  二元数组 `[minVersion, maxVersion]` 表示。

当服务器用版本协商包响应客户端的 Initial 包，
表明客户端使用的版本不受支持时调用。此回调返回后，
会话总是立即被销毁。

### 回调：`OnHandshakeCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicConnection}
* `info` {Object} 与 `connection.opened` 兑现时提供的对象相同。
  * `local` {net.SocketAddress} 本地套接字地址。
  * `remote` {net.SocketAddress} 远程套接字地址。
  * `servername` {string} 在握手期间协商得到的 SNI 服务器名。
  * `protocol` {string} 在握手期间协商得到的 ALPN 协议。
  * `cipher` {string} 协商得到的 TLS 密码套件名称。
  * `cipherVersion` {string} 该密码套件所使用的 TLS 协议版本。
  * `validationErrorReason` {string} 如果证书验证失败，则为原因字符串。验证成功时为空字符串。
  * `validationErrorCode` {number} 如果证书验证失败，则为错误代码。验证成功时为 `0`。
  * `earlyDataAttempted` {boolean} 是否尝试了 0-RTT 早期数据。
  * `earlyDataAccepted` {boolean} 是否接受了 0-RTT 早期数据。

### 回调：`OnNewTokenCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicConnection}
* `token` {Buffer} NEW_TOKEN 令牌数据。
* `address` {SocketAddress} 与该令牌关联的远程地址。

### 回调：`OnOriginCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.Http3Session}
* `origins` {string\[]} 服务器具有权威性的 origin 列表。

### 回调：`OnKeylogCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicConnection}
* `line` {string} [NSS 密钥日志格式][] 文本的一行，
  包括末尾的换行符。

当 TLS 密钥材料可用时调用。仅当
[`sessionOptions.keylog`][] 为 `true` 时触发。在
TLS 1.3 握手期间会发出多行，每行包含一个密钥标签、客户端随机数和
密钥值。

### 回调：`OnQlogCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicConnection}
* `data` {string} 一段 [JSON-SEQ][] 格式的 [qlog][] 数据。
* `fin` {boolean} 如果这是该会话最后一个 qlog 数据块，则为 `true`。

当 qlog 诊断数据可用时调用。仅当
[`sessionOptions.qlog`][] 为 `true` 时触发。`data` 数据块应按顺序
拼接，以生成完整的 qlog 输出。当 `fin` 为
`true` 时，不会再发出更多数据块，拼接结果是一个完整的 JSON-SEQ 文档。

### 回调：`OnBlockedCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicStream}

### 回调：`OnStreamErrorCallback`

<!-- YAML
added: v23.8.0
-->

* `this` {quic.QuicStream}
* `error` {Error}

### 回调：`OnHeadersCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicStream}
* `headers` {Object} 标头对象，键为小写字符串，
  值为字符串或字符串数组。

当接收到初始请求或响应标头时调用。对于 HTTP/3，
这会在服务器端传递请求伪标头，在客户端传递响应标头。

### 回调：`OnTrailersCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicStream}
* `trailers` {Object} 尾随标头对象。

当从对端接收到尾随标头时调用。

### 回调：`OnInfoCallback`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `this` {quic.QuicStream}
* `headers` {Object} 信息性标头对象。

当从服务器接收到信息性（1xx）标头时调用
（例如，103 早期提示）。

## HTTP/3 支持

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

由 `nghttp3` 提供支持的 HTTP/3 以 [`Http3Session`][] 形式在 QUIC 会话上运行。默认情况下，如果协商出 HTTP/3 ALPN，[`quic.listen()`][] 和 [`quic.connect()`][] 会提供相应会话，参见 [`sessionOptions.autoStart`][]。

还可以设为 `autoStart: false`，通过 [`Http3Session.start()`][] 在 QUIC 连接上手动启动 HTTP/3。

选择 HTTP/3 应用后，会启用一系列流级和
会话级能力，这些能力对非 HTTP/3
应用不可用：

* **标头和尾随标头** — 请求和响应标头块
  （包括诸如 `:method`、`:path`、`:scheme`、
  `:authority` 和 `:status` 之类的伪标头）、尾随标头，以及信息性
  （`1xx`）响应。参见 [`stream.sendHeaders()`][]、
  [`stream.sendTrailers()`][]，以及
  [`stream.sendInformationalHeaders()`][]。
* **流优先级（RFC 9218）** — 每个流的紧急度和
  增量标志。参见 [`stream.priority`][] 和
  [`stream.setPriority()`][]。
* **HTTP/3 数据报（RFC 9297）** — 不可靠的应用层
  数据报。对端必须声明 `SETTINGS_H3_DATAGRAM=1`，这
  可以通过在双方都将 [`application.enableDatagrams`][] 设置为 `true`
  来启用。参见 [`session.sendDatagram()`][] 和
  [`session.ondatagram`][]。
* **ORIGIN 帧（RFC 9412）**。服务器会自动公布 [`sessionOptions.sni`][] 映射中标记为 `authoritative: true` 的主机名，客户端通过 [`http3session.onorigin`][] 接收列表。
* **GOAWAY**。用于正常关闭。服务器通过 [`session.close()`][] 发出 `GOAWAY`，客户端从 [`http3session.ongoaway`][] 接收后不再打开新的双向流。
* **扩展 CONNECT 设置（RFC 9220）**。可通过 [`application.enableConnectProtocol`][] 启用 `SETTINGS_ENABLE_CONNECT_PROTOCOL`，参见 [`sessionOptions.application`][]。双方会交换这个设置，但应用需自行处理 `:protocol` 伪标头及其上的载荷分帧。
* **调优 QPACK**。通过 [`application.qpackMaxDTableCapacity`][] 等选项限制动态表大小和阻塞流数，参见 [`sessionOptions.application`][]。

### 最小 HTTP/3 客户端

```mjs
import { connect } from 'node:quic';
import process from 'node:process';

const session = await connect('example.com:443', {
  alpn: 'h3',
  servername: 'example.com',
});
await session.opened;

const stream = session.createBidirectionalStream({
  headers: {
    ':method': 'GET',
    ':path': '/',
    ':scheme': 'https',
    ':authority': 'example.com',
  },
  onheaders(headers) {
    console.log('status:', headers[':status']);
  },
});

const decoder = new TextDecoder();
for await (const chunks of stream) {
  for (const chunk of chunks) {
    process.stdout.write(decoder.decode(chunk, { stream: true }));
  }
}

await session.close();
```

有几点需要注意：

* `session.createBidirectionalStream({ headers })` 在未提供 `body`
  时会自动将 HEADERS 帧标记为终止帧 —
  请求由 `HEADERS` 后跟 `END_STREAM` 组成。
* `onheaders` 回调会在同一个对象中接收响应伪标头和
  常规标头，其键为小写字符串。对于传入的标头，
  `:status` 伪标头会转换为 `number`，与 HTTP/2 的行为一致。
  回调返回后，同一个对象也可通过 [`stream.headers`][] 访问。
* 读取 `for await (const chunks of stream)` 会消费响应主体。
  每次迭代都会产生一个由 `Uint8Array[]` 组成的分块批次。
* HTTP 语义辅助功能（URL 解析、方法/状态验证、
  重定向、内容协商等）不会内置。除线级分帧之外的任何
  HTTP 层处理都由调用方负责。

### 最小 HTTP/3 服务器

```mjs
import { listen } from 'node:quic';

const encoder = new TextEncoder();

const endpoint = await listen((session) => {
  // The session.onstream callback fires for each new client-initiated
  // stream. It is optional here: with `onheaders` configured below,
  // request streams are consumed through that callback.
}, {
  alpn: ['h3'],
  sni: { '*': { keys: [defaultKey], certs: [defaultCert] } },
  onheaders(headers) {
    // `this` is the QuicStream. Pseudo-headers are available on the
    // request header block (`:method`, `:path`, `:scheme`,
    // `:authority`).
    if (headers[':path'] === '/health') {
      this.sendHeaders({ ':status': '200', 'content-type': 'text/plain' });
      const w = this.writer;
      w.writeSync(encoder.encode('ok\n'));
      w.endSync();
    } else {
      this.sendHeaders({ ':status': '404' }, { terminal: true });
    }
  },
});

console.log('listening on', endpoint.address);
```

服务器端说明：

* 在 [`listen()`][`quic.listen()`] 级别设置 `onheaders`
  会将其应用于每个传入流（它会在
  `onstream` 触发之前就已接线）。在 `onstream` 中设置它
  对 HTTP/3 来说已经太晚了，因为请求 HEADERS 帧是到达流上的第一件事。
* `this.sendHeaders(headers, { terminal: true })` 会将
  响应 HEADERS 帧标记为终止帧（后面不再跟随主体）。
* 对于带主体的响应，请先发送标头，然后写入
  `this.writer` 并调用 `endSync()`，以发送主体并干净地关闭
  流。

### 未实现内容

* **服务器推送** — `PUSH_PROMISE` 及相关的推送流
  机制尚未实现，也不在近期
  路线图中。服务器推送在实际部署中的使用有限，而且大多数
  用例更适合使用 Early Hints（`103`）或由客户端直接
  发起获取。
* **WebTransport / 扩展 CONNECT 辅助功能** — 可以协商
  `SETTINGS_ENABLE_CONNECT_PROTOCOL` 设置，但目前没有对 `:protocol`
  伪标头、WebTransport 数据报去复用或胶囊分帧的
  内置支持。
* **更高层的 HTTP 语义** — 没有内置的
  请求/响应路由器、URL 解析、内容编码
  协商、主体类型强制转换、重定向跟随或
  Cookie 处理。这些都刻意留给建立在 `node:quic` 之上的
  更高层库来实现。

<a id="class-http3session"></a>
<a id="class-quichttp3session"></a>

## 类 `Http3Session`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

在 [`QuicConnection`][] 上启动的 HTTP/3 会话。HTTP/3 解释连接的流数据，并公开在 QUIC 上使用 HTTP/3 所需的 API。会话公开的流仍是 `QuicStream` 实例，但增加了 HTTP/3 的 API、功能和语义。

HTTP/3 会话 API 提供会话设置、统计数据和 HTTP/3 级事件。底层连接的 TLS 身份、协商出的 ALPN、路径、传输参数和密钥更新等信息，可通过 [`http3session.connection`][] 访问。

### `Http3Session.start(connection[, options])`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* `connection` {quic.QuicConnection} 要在其上启动 HTTP/3 的连接。
* `options` {Object}
  * `settings` {quic.ApplicationOptions} 要使用的 HTTP/3 设置，未提供的选项使用默认值。
  * `ongoaway` {Function} 参见 [`http3session.ongoaway`][]。
  * `onorigin` {Function} 参见 [`http3session.onorigin`][]。
  * `onsettings` {Function} 参见 [`http3session.onsettings`][]。
* 返回：{quic.Http3Session}

在尚未启动会话的连接上启动 HTTP/3。参见[启动会话][Starting a session]。

### 转发至连接的 `Http3Session` 成员

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

以下成员与底层 [`QuicConnection`][] 上的同名成员行为一致：`closed`、`closing`、`destroy()`、`destroyed`、`opened` 和 `stats`。

数据报相关的 `sendDatagram()`、`ondatagram`、`ondatagramstatus`、`maxDatagramSize` 及 `maxPendingDatagrams` 成员与 [`QuicSession`][] 上的同名成员行为相同。

通过 `Http3Session` 设置的所有回调，包括 `onerror` 及下列 HTTP/3 专用回调，在调用时均以 `Http3Session` 为 `this`。

### `http3session.onerror`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{Function|undefined}

HTTP/3 会话的错误处理程序，接收销毁会话时的错误。行为与 [`session.onerror`][] 相同。读写。

### `http3session.close([options])`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* `options` {Object} 与 [`session.close()`][] 接受的选项相同。
* 返回：{Promise}

启动 HTTP/3 会话的正常关闭流程，向对端发送 `GOAWAY` 帧。正在处理的请求仍可完成，不能再发起新请求。所有请求结束后会关闭连接，返回的 Promise 行为与 [`session.close()`][] 相同。

### `http3session.createBidirectionalStream([options])`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 返回：{quic.QuicStream}

打开 HTTP/3 请求流，接受与 [`session.createBidirectionalStream()`][] 相同的选项。

HTTP/3 没有由服务器发起的请求流，因此在服务器会话上调用此方法会抛出 `ERR_INVALID_STATE`。

### `http3session.ongoaway`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{Function}

当对等方发送 HTTP/3 GOAWAY 帧时调用的回调，表示它正在发起
优雅关闭。该回调接收 `(lastStreamId)`，其中 `lastStreamId`
是一个 `{bigint}`：

* 当 `lastStreamId` 为 `-1n` 时，对等方发送了关闭通知（意图
  关闭），但未指定流边界。所有现有流仍可继续处理。
* 当 `lastStreamId` `>= 0n` 时，它是对等方可能已处理的
  最高流 ID。ID 高于此值的流未被处理，
  并且可以在新连接上安全重试。

收到 GOAWAY 后，`http3session.createBidirectionalStream()` 会抛出 `ERR_INVALID_STATE`。已有的流会继续运行，直到自身完成或会话关闭。读写。

### `http3session.onorigin`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{quic.OnOriginCallback}

当从服务器收到 ORIGIN 帧（RFC 9412）时调用的回调，指示服务器
对哪些源具有权威性。读/写。

单个 ORIGIN 帧最多保留 256 个来源，总大小不超过 64 KiB，超出的来源会被忽略。仅在设置了回调时收集来源。

### `http3session.onstream`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{Function}

客户端打开每个请求流时会调用 `onstream(stream)`。HTTP/3 没有由服务器发起的请求，因此不会在客户端会话上调用。参见 [`session.onstream`][]。读写。

### `http3session.onsettings`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{quic.OnApplicationCallback}

对端的 HTTP/3 SETTINGS 到达时调用的回调，这可能发生在会话打开后。参见 [`http3session.settings`][]。读写。

### `http3session.connection`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{quic.QuicConnection}

承载该 HTTP/3 会话的 QUIC 连接。

### `http3session.settings`

<!-- YAML
added: v27.0.0-alpha.0.4.0
-->

* 类型：{quic.ApplicationOptions|null}

当前生效的 HTTP/3 设置，包括从对端 SETTINGS 帧收到的更新，帧可能在会话打开后到达。会话销毁后为 `null`。只读。

## 性能测量

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

QUIC 连接、流和端点会发出 [`PerformanceEntry`][] 对象，其 `entryType` 为 `'quic'`。只有 [`PerformanceObserver`][] 正在观察 `'quic'` 类型时，才创建这些条目，未使用时没有额外开销。

每个条目提供：

* `name` {string} 为 `'QuicEndpoint'`、`'QuicConnection'` 或 `'QuicStream'`。
* `entryType` {string} 始终为 `'quic'`。
* `startTime` {number} 对象创建时的高精度时间戳（ms）。
* `duration` {number} 从创建到销毁的生命周期，单位为毫秒。
* `detail` {Object} 条目特定的元数据（见下文）。

### `QuicEndpoint` 条目

* `detail.stats` {QuicEndpointStats} 端点的统计对象
  （在销毁时冻结）。

### `QuicConnection` 条目

* `detail.stats` {quic.QuicConnection.Stats} 连接统计对象，在销毁时冻结。含发送和接收字节数、RTT、拥塞窗口、包数等数据。
* `detail.handshake` {Object|undefined} 与时序相关的握手元数据，
  如果握手在销毁前未完成，则为 `undefined`。
  * `servername` {string} 协商得到的 SNI 服务器名。
  * `protocol` {string} 协商得到的 ALPN 协议。
  * `earlyDataAttempted` {boolean} 是否尝试了 0-RTT 早期数据。
  * `earlyDataAccepted` {boolean} 是否接受了 0-RTT 早期数据。
* `detail.path` {Object|undefined} 连接的网络路径，尚未建立时为 `undefined`。
  * `local` {net.SocketAddress}
  * `remote` {net.SocketAddress}

### `QuicStream` 条目

* `detail.stats` {QuicStreamStats} 流的统计对象
  （在销毁时冻结）。包括发送/接收字节数、时间
  时间戳以及偏移跟踪。
* `detail.direction` {string} 为 `'bidi'` 或 `'uni'`。

### 示例

```mjs
import { PerformanceObserver } from 'node:perf_hooks';

const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(`${entry.name}: ${entry.duration.toFixed(1)}ms`);
    if (entry.name === 'QuicConnection') {
      const { stats, handshake } = entry.detail;
      console.log(`  protocol: ${handshake?.protocol}`);
      console.log(`  bytes sent: ${stats.bytesSent}`);
      console.log(`  smoothed RTT: ${stats.smoothedRtt}ns`);
    }
  }
});
obs.observe({ entryTypes: ['quic'] });
```

## 诊断通道。

### 通道：`quic.endpoint.created`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `config` {quic.EndpointOptions}

在创建新的端点时发布。

### 通道：`quic.endpoint.listen`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `options` {quic.SessionOptions}

在端点开始监听传入连接时发布。

### 通道：`quic.endpoint.connect`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `endpoint` {quic.QuicEndpoint}
* `address` {net.SocketAddress} 目标服务器地址。
* `options` {quic.SessionOptions}

在 [`quic.connect()`][] 即将创建客户端会话时发布。
它会在 ngtcp2 连接建立之前触发，使诊断
订阅者能够观察连接意图。

### 通道：`quic.endpoint.closing`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `hasPendingError` {boolean}

在端点开始正常关闭时发布。

### 通道：`quic.endpoint.closed`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `stats` {quic.QuicEndpoint.Stats} 最终端点统计信息。

在端点完成关闭并被销毁时发布。

### 通道：`quic.endpoint.error`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `error` {any}

在端点遇到会导致其关闭的错误时发布。

### 通道：`quic.endpoint.busy.change`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `busy` {boolean}

在端点的繁忙状态发生变化时发布。

### 频道：`quic.session.application`

<!-- YAML
added: v23.8.0
-->

* `applicationoptions` {quic.ApplicationOptions} 当前应用程序选项。
* `session` {quic.QuicConnection}

在本地发起的流打开时发布。

### 频道：`quic.session.created.client`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `session` {quic.QuicConnection}
* `address` {net.SocketAddress} 远程服务器地址。
* `options` {quic.SessionOptions}

在创建客户端发起的会话时发布。

### 通道：`quic.session.created.server`

<!-- YAML
已添加：v23.8.0
-->

* `endpoint` {quic.QuicEndpoint}
* `session` {quic.QuicConnection}
* `address` {net.SocketAddress|undefined} 远程对等方地址。

在为传入连接创建服务器端会话时发布。

### 通道：`quic.session.open.stream`

<!-- YAML
已添加：v23.8.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `direction` {string} 为 `'bidi'` 或 `'uni'`。

在本地发起的流被打开时发布。

### 通道：`quic.session.received.stream`

<!-- YAML
已添加：v23.8.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `direction` {string} 为 `'bidi'` 或 `'uni'`。

在接收到远程发起的流时发布。

### 通道：`quic.session.send.datagram`

<!-- YAML
已添加：v23.8.0
-->

* `id` {bigint} 数据报 ID。
* `length` {number} 数据报负载大小，单位为字节。
* `session` {quic.QuicConnection}

在数据报被排队等待发送时发布。

### 通道：`quic.session.update.key`

<!-- YAML
已添加：v23.8.0
-->

* `session` {quic.QuicConnection}

在发起 TLS 密钥更新时发布。

### 通道：`quic.session.closing`

<!-- YAML
已添加：v23.8.0
-->

* `session` {quic.QuicConnection}

在会话开始正常关闭时发布（包括从对等方接收到
GOAWAY 帧时）。

### 通道：`quic.session.closed`

<!-- YAML
已添加：v23.8.0
-->

* `session` {quic.QuicConnection}
* `error` {any} 导致关闭的错误；如果是正常关闭则为 `undefined`。
* `stats` {quic.QuicConnection.Stats} 连接结束时的统计数据。

在会话被销毁时发布。`stats` 对象是销毁时刻最终统计
信息的快照。

### 通道：`quic.session.error`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `session` {quic.QuicConnection}
* `error` {any} 导致会话被销毁的错误。

在会话因错误而被销毁时发布。它会在
`onerror` 回调之前以及流被拆除之前触发。与
`quic.session.closed`（该通道在正常关闭和错误关闭时都会触发）不同，这个
通道仅在存在错误时触发，因此适合
仅错误告警。

### 通道：`quic.session.receive.datagram`

<!-- YAML
已添加：v23.8.0
-->

* `length` {number} 数据报负载大小，单位为字节。
* `early` {boolean} 该数据报是否作为 0-RTT 早期数据接收。
* `session` {quic.QuicConnection}

在从远程对等方接收到数据报时发布。

### 通道：`quic.session.receive.datagram.status`

<!-- YAML
已添加：v23.8.0
-->

* `id` {bigint} 数据报 ID。
* `status` {string} 为 `'acknowledged'`、`'lost'` 或 `'abandoned'` 之一。
* `session` {quic.QuicConnection}

在已发送数据报的送达状态更新时发布。

### 通道：`quic.session.path.validation`

<!-- YAML
已添加：v23.8.0
-->

* `result` {string} 为 `'success'`、`'failure'` 或 `'aborted'` 之一。
* `newLocalAddress` {net.SocketAddress}
* `newRemoteAddress` {net.SocketAddress}
* `oldLocalAddress` {net.SocketAddress|null}
* `oldRemoteAddress` {net.SocketAddress|null}
* `preferredAddress` {boolean}
* `session` {quic.QuicConnection}

在路径验证尝试完成时发布。

### 通道：`quic.session.new.token`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `token` {Buffer} NEW_TOKEN 令牌数据。
* `address` {net.SocketAddress} 远程服务器地址。
* `session` {quic.QuicConnection}

在客户端会话从服务器接收到 NEW_TOKEN 帧时发布。

### 通道：`quic.session.ticket`

<!-- YAML
已添加：v23.8.0
-->

* `ticket` {Object} 不透明的会话票据。
* `session` {quic.QuicConnection}

在接收到新的 TLS 会话票据时发布。

### 通道：`quic.session.version.negotiation`

<!-- YAML
已添加：v23.8.0
-->

* `version` {number} 为此会话配置的 QUIC 版本。
* `requestedVersions` {number\[]} 服务器通告的版本。
* `supportedVersions` {number\[]} 本地支持的版本。
* `session` {quic.QuicConnection}

在客户端从服务器接收到版本协商包时发布。会话总是在之后立即被销毁。

### 通道：`quic.session.receive.origin`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `origins` {string\[]} 服务器具有权威性的来源列表。
* `session` {quic.QuicConnection}

在会话从对等方接收到 ORIGIN 帧（RFC 9412）时发布。

### 通道：`quic.session.handshake`

<!-- YAML
已添加：v23.8.0
-->

* `session` {quic.QuicConnection}
* `servername` {string}
* `protocol` {string}
* `cipher` {string}
* `cipherVersion` {string}
* `validationErrorReason` {string}
* `validationErrorCode` {number}
* `earlyDataAttempted` {boolean}
* `earlyDataAccepted` {boolean}

在 TLS 握手完成时发布。

### 通道：`quic.session.goaway`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `session` {quic.QuicConnection}
* `lastStreamId` {bigint} 对端可能已处理的最高流 ID。

在对端发送 HTTP/3 GOAWAY 帧时触发。ID 高于
`lastStreamId` 的流未被处理，可在新的
连接上重试。`lastStreamId` 为 `-1n` 表示在没有
流边界的情况下发出的关闭通知。

### 通道：`quic.session.early.rejected`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `session` {quic.QuicConnection}

在服务器拒绝 0-RTT 早期数据时触发。在 0-RTT 阶段打开的所有流都已被销毁。用于在预期
0-RTT 应该成功时诊断延迟回退。

### 通道：`quic.stream.closed`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `error` {any} 导致关闭的错误；如果是正常关闭则为 `undefined`。
* `stats` {quic.QuicStream.Stats} 最终流统计信息。

在流被销毁时触发。`stats` 对象是销毁时刻最终统计
信息的快照。

### 通道：`quic.stream.headers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `headers` {Object} 初始请求或响应头。

在流上接收到初始头时触发。对于 HTTP/3
服务器端流，这包含请求伪首部（`:method`、
`:path` 等）。对于客户端流，这包含响应头
（`:status` 等）。

### 通道：`quic.stream.trailers`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `trailers` {Object} 尾部标头。

在流上接收到尾部标头时触发。

### 通道：`quic.stream.info`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `headers` {Object} 信息性标头。

在流上接收到信息性（1xx）标头时触发
（例如 103 Early Hints）。

### 通道：`quic.stream.reset`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}
* `error` {Error} 与此次重置关联的 QUIC 错误。

当流从对端接收到 RESET\_STREAM 帧时发布，表示对端已中止其发送方向。这是诊断应用程序级问题（例如已取消的请求）的关键信号。

### 通道：`quic.stream.blocked`

<!-- YAML
added:
 - v26.2.0
 - v24.20.0
-->

* `stream` {quic.QuicStream}
* `session` {quic.QuicConnection}

在流因流控而被阻塞、且在对端增加流控窗口
之前无法发送数据时触发。用于诊断由流控导致的吞吐量问题。

[中止流]: #aborting-a-stream
[回调错误处理]: #callback-error-handling
[证书大小和握手性能]: #certificate-size-and-handshake-performance
[JSON-SEQ]: https://www.rfc-editor.org/rfc/rfc7464
[NSS Key Log Format]: https://udn.realityripple.com/docs/Mozilla/Projects/NSS/Key_Log_Format
[权限模型]: permissions.md#permission-model
[RFC 8879]: https://www.rfc-editor.org/rfc/rfc8879
[RFC 8999]: https://www.rfc-editor.org/rfc/rfc8999
[RFC 9000]: https://www.rfc-editor.org/rfc/rfc9000
[RFC 9000 Section 10.3.3]: https://www.rfc-editor.org/rfc/rfc9000#section-10.3.3
[RFC 9000 Section 8.1]: https://www.rfc-editor.org/rfc/rfc9000#section-8.1
[RFC 9001]: https://www.rfc-editor.org/rfc/rfc9001
[RFC 9002]: https://www.rfc-editor.org/rfc/rfc9002
[RFC 9114]: https://www.rfc-editor.org/rfc/rfc9114
[RFC 9204]: https://www.rfc-editor.org/rfc/rfc9204
[RFC 9218]: https://www.rfc-editor.org/rfc/rfc9218
[RFC 9220]: https://www.rfc-editor.org/rfc/rfc9220
[RFC 9221]: https://www.rfc-editor.org/rfc/rfc9221
[RFC 9287]: https://www.rfc-editor.org/rfc/rfc9287
[RFC 9297]: https://www.rfc-editor.org/rfc/rfc9297
[RFC 9308]: https://www.rfc-editor.org/rfc/rfc9308
[RFC 9308 Section 8.1]: https://www.rfc-editor.org/rfc/rfc9308#section-8.1
[RFC 9312]: https://www.rfc-editor.org/rfc/rfc9312
[RFC 9368]: https://www.rfc-editor.org/rfc/rfc9368
[RFC 9369]: https://www.rfc-editor.org/rfc/rfc9369
[RFC 9412]: https://www.rfc-editor.org/rfc/rfc9412
[RFC 9443]: https://www.rfc-editor.org/rfc/rfc9443
[Rate limiting]: #rate-limiting
[Starting a session]: #starting-a-session
[`Http3Session.start()`]: #http3sessionstartconnection-options
[`Http3Session`]: #class-http3session
[`PerformanceEntry`]: perf_hooks.md#class-performanceentry
[`PerformanceObserver`]: perf_hooks.md#class-performanceobserver
[`QuicConnection`]: #class-quicconnection
[`QuicEndpoint`]: #class-quicendpoint
[`QuicError`]: #class-quicerror
[`QuicSession.start()`]: #quicsessionstartconnection
[`QuicSession`]: #class-quicsession
[`application.enableConnectProtocol`]: #applicationoptionsenableconnectprotocol
[`application.enableDatagrams`]: #applicationoptionsenabledatagrams
[`application.qpackMaxDTableCapacity`]: #applicationoptionsqpackmaxdtablecapacity
[`certificateCompression`]: #sessionoptionscertificatecompression
[`connection.destroy()`]: #connectiondestroyerror-options
[`connection.onearlyrejected`]: #connectiononearlyrejected
[`connection.onkeylog`]: #connectiononkeylog
[`connection.onnewtoken`]: #connectiononnewtoken
[`connection.onqlog`]: #connectiononqlog
[`connection.onsessionticket`]: #connectiononsessionticket
[`connection.opened`]: #connectionopened
[`crypto.X509Certificate`]: crypto.md#class-x509certificate
[`endpoint.busy`]: #endpointbusy
[`endpoint.maxConnectionsPerHost`]: #endpointmaxconnectionsperhost
[`endpoint.maxConnectionsTotal`]: #endpointmaxconnectionsperhosttotal
[`endpointOptions.blockListPolicy`]: #endpointoptionsblocklistpolicy
[`endpointOptions.blockList`]: #endpointoptionsblocklist
[`endpointOptions.blockReflectionPorts`]: #endpointoptionsblockreflectionports
[`endpointOptions.immediateCloseBurst`]: #endpointoptionsimmediatecloseburst
[`endpointOptions.immediateCloseRate`]: #endpointoptionsimmediatecloserate
[`endpointOptions.maxConnectionsPerHost`]: #endpointoptionsmaxconnectionsperhost
[`endpointOptions.retryBurst`]: #endpointoptionsretryburst
[`endpointOptions.retryRate`]: #endpointoptionsretryrate
[`endpointOptions.retryThreshold`]: #endpointoptionsretrythreshold
[`endpointOptions.sessionCreationBurst`]: #endpointoptionssessioncreationburst
[`endpointOptions.sessionCreationRate`]: #endpointoptionssessioncreationrate
[`endpointOptions.statelessResetBurst`]: #endpointoptionsstatelessresetburst
[`endpointOptions.statelessResetRate`]: #endpointoptionsstatelessresetrate
[`endpointOptions.validateAddress`]: #endpointoptionsvalidateaddress
[`endpointOptions.versionNegotiationBurst`]: #endpointoptionsversionnegotiationburst
[`endpointOptions.versionNegotiationRate`]: #endpointoptionsversionnegotiationrate
[`endpointStats.reflectionPacketsBlocked`]: #endpointstatsreflectionpacketsblocked
[`error.errorCode`]: #errorerrorcode
[`fs.promises.open(path, 'r')`]: fs.md#fspromisesopenpath-flags-mode
[`http3session.connection`]: #http3sessionconnection
[`http3session.ongoaway`]: #http3sessionongoaway
[`http3session.onorigin`]: #http3sessiononorigin
[`http3session.onsettings`]: #http3sessiononsettings
[`http3session.settings`]: #http3sessionsettings
[`maxDatagramFrameSize`]: #transportparamsmaxdatagramframesize
[`net.BlockList`]: net.md#class-netblocklist
[`quic.connect()`]: #quicconnectaddress-options
[`quic.listen()`]: #quiclistenonsession-options
[`session.close()`]: #sessioncloseoptions
[`session.createBidirectionalStream()`]: #sessioncreatebidirectionalstreamoptions
[`session.createUnidirectionalStream()`]: #sessioncreateunidirectionalstreamoptions
[`session.maxPendingDatagrams`]: #sessionmaxpendingdatagrams
[`session.ondatagram`]: #sessionondatagram
[`session.ondatagramstatus`]: #sessionondatagramstatus
[`session.onerror`]: #sessiononerror
[`session.onstream`]: #sessiononstream
[`session.sendDatagram()`]: #sessionsenddatagramdatagram-encoding
[`sessionOptions.application`]: #sessionoptionsapplication
[`sessionOptions.autoStart`]: #sessionoptionsautostart
[`sessionOptions.cc`]: #sessionoptionscc
[`sessionOptions.ciphers`]: #sessionoptionsciphers
[`sessionOptions.datagramDropPolicy`]: #sessionoptionsdatagramdroppolicy
[`sessionOptions.groups`]: #sessionoptionsgroups
[`sessionOptions.keylog`]: #sessionoptionskeylog
[`sessionOptions.qlog`]: #sessionoptionsqlog
[`sessionOptions.sessionTicket`]: #sessionoptionssessionticket
[`sessionOptions.sni`]: #sessionoptionssni-server-only
[`sessionOptions.token`]: #sessionoptionstoken-client-only
[`sessionOptions.truncatedReads`]: #sessionoptionstruncatedreads
[`stream.destroy()`]: #streamdestroyerror-options
[`stream.headers`]: #streamheaders
[`stream.id`]: #streamid
[`stream.onerror`]: #streamonerror
[`stream.onwanttrailers`]: #streamonwanttrailers
[`stream.opened`]: #streamopened
[`stream.pendingTrailers`]: #streampendingtrailers
[`stream.pending`]: #streampending
[`stream.priority`]: #streampriority
[`stream.resetStream()`]: #streamresetstreamcode
[`stream.sendHeaders()`]: #streamsendheadersheaders-options
[`stream.sendInformationalHeaders()`]: #streamsendinformationalheadersheaders
[`stream.sendTrailers()`]: #streamsendtrailersheaders
[`stream.setBody()`]: #streamsetbodybody
[`stream.setPriority()`]: #streamsetpriorityoptions
[`stream.stopSending()`]: #streamstopsendingcode
[`stream.writer`]: #streamwriter
[`writer.fail()`]: #streamwriter
[`writer.fail(reason)`]: #streamwriter
[minimal HTTP/3 server]: #minimal-http3-server
[qlog]: https://datatracker.ietf.org/doc/draft-ietf-quic-qlog-main-schema/
[qvis]: https://qvis.quictools.info/
