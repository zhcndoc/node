# DTLS

<!-- YAML
added: v26.9.0
-->

<!-- introduced_in=v26.9.0 -->

> 稳定性：1.1 - 活跃开发中

<!-- source_link=lib/dtls.js -->

`node:dtls` 模块提供了在 UDP 之上实现的数据报传输层安全（DTLS）协议。DTLS 为基于数据报的通信提供与 TLS 等价的安全保障，包括机密性、完整性和身份认证。

要使用此模块，必须在构建时通过 `--experimental-dtls` 配置标志启用，并在运行时通过 `--experimental-dtls` CLI 标志启用。

```bash
node --experimental-dtls app.mjs
```

```mjs
import { listen, connect } from 'node:dtls';
```

```cjs
const { listen, connect } = require('node:dtls');
```

## 权限模型

使用 [权限模型][] 时，必须传入 `--allow-net` 标志以允许 DTLS 网络操作。
如果没有它，调用 [`dtls.connect()`][] 或 [`dtls.listen()`][] 将抛出
`ERR_ACCESS_DENIED` 错误。

```console
node --permission --allow-fs-read=* --experimental-dtls index.mjs
Error: 对此 API 的访问已受限。请使用 --allow-net 来管理权限。
  code: 'ERR_ACCESS_DENIED',
  permission: 'Net',
}
```

即使没有 `--allow-net`，也允许创建一个 [`DTLSEndpoint`][] 实例而不进行连接或监听，
因为在调用 [`dtls.connect()`][] 或 [`dtls.listen()`][] 之前不会发生网络 I/O。

## DTLS 与 TLS

DTLS 专为 UDP 传输而设计，并在以下几个关键方面与 TLS 不同：

* 不保证流式传输：消息可能乱序到达或丢失。
  DTLS 保留数据报语义。
* 一个套接字，多个对端：单个 UDP 套接字可服务多个 DTLS
  会话。`DTLSEndpoint` 负责管理这种多路复用。
* Cookie 交换。DTLS 服务器在握手前使用 Cookie（DTLS 1.2 中的 HelloVerifyRequest，或 DTLS 1.3 中的 HelloRetryRequest）验证新对端的地址，以防止拒绝服务放大攻击。
* 重传：由于 UDP 不保证送达，DTLS 会在内部处理握手重传。

## `dtls.listen(callback, options)`

<!-- YAML
added: v26.9.0
changes:
  - version: v27.0.0-alpha.0.3.0
    pr-url: https://github.com/nodejs/node/pull/67837
    description: Added DTLS 1.3, enabled by default, and the `minVersion`
                 and `maxVersion` options.
-->

* `callback` {Function} 对服务器接受的每个新 DTLS 会话都会调用此回调。
  * `session` {DTLSSession} 新会话。
* `options` {Object}
  * `cert` {string|Buffer} PEM 格式的服务器证书。**必需。**
  * `key` {string|Buffer} PEM 格式的服务器私钥。**必需。**
  * `secureContext` {DTLSSecureContext} 来自
    [`dtls.createSecureContext()`][] 的上下文，用于替代根据以下凭证选项创建上下文。
    必须使用 `isServer: true` 创建。
    不能与该上下文已有的任何选项组合使用。
  * `sni` {Object|Function} 服务器名称指示。主机名到对应身份的映射，或返回该身份的函数。不能与
    `secureContext` 组合使用；应改为在上下文上设置。参见
    [服务器名称指示][]。
  * `passphrase` {string} 如果 `key` 已加密，用于解密 `key` 的密码短语。
    如果 `key` 未加密，则忽略。与 `key` 和 `cert` 不同，此项必须是
    字符串，与 [`tls.createSecureContext()`][] 保持一致。
  * `port` {number} 要绑定的端口。**必需。**
  * `host` {string} 要绑定的地址。**默认值：** `'0.0.0.0'`。
  * `ca` {string|Buffer|string\[]|Buffer\[]} PEM 格式的 CA 证书。
  * `ciphers` {string} OpenSSL 密码套件列表字符串。以 `TLS_` 开头的名称选择 DTLS 1.3 密码套件，其余名称选择 DTLS 1.2 密码套件。参见[协议版本][Protocol versions]。
  * `minVersion` {string} 接受的最低协议版本，可为 `'DTLSv1.2'` 或 `'DTLSv1.3'`。**默认值：** `'DTLSv1.2'`。参见[协议版本][Protocol versions]。
  * `maxVersion` {string} 提供的最高协议版本，可为 `'DTLSv1.2'` 或 `'DTLSv1.3'`。**默认值：** `'DTLSv1.3'`，不支持 DTLS 1.3 时为 `'DTLSv1.2'`。参见[协议版本][Protocol versions]。
  * `alpn` {string\[]|Buffer} ALPN 协议名称。每个名称必须介于
    1 到 255 个字节之间。`Buffer` 必须已经是 ALPN 线上格式：一个
    长度字节后跟相应数量的字节，并重复此结构。
  * `srtp` {string} 以冒号分隔的 SRTP 保护配置文件名称
    （例如，`'SRTP_AES128_CM_SHA1_80:SRTP_AEAD_AES_128_GCM'`）。
  * `requestCert` {boolean} 请求客户端提供证书。
    **默认值：** `false`。
  * `rejectUnauthorized` {boolean} 仅在与
    `requestCert` 一起使用时有效。为 `true` 时，未提供证书或证书链未指向受信任 CA 的客户端会在握手期间被拒绝，
    并收到 TLS 警报。为 `false` 时，仍会请求并验证证书，但无论结果如何都会完成握手，由应用通过
    [`session.authorized`][] 作出决定。**默认值：** `true`。
  * `mtu` {number} DTLS 数据报的最大字节数。**默认值：**
    `1200`。
  * `handshakeTimeout` {number} 握手在被放弃前允许持续的毫秒数。`0` 表示禁用。**默认值：** `60000`。参见
    [握手超时][]。
  * `ipv6Only` {boolean} 为 `true` 时，IPv6 端点仅服务 IPv6。为 `false` 时，绑定 `'::'` 也会接受 IPv4 对端，这些对端会以映射地址形式到达，例如 `'::ffff:203.0.113.1'`——任何以对端地址为键的内容，包括 `maxSessionsPerHost`，都会看到这种形式。对 IPv4 端点无效。**默认值：** `false`。
  * `reusePort` {boolean} 为 `true` 时，设置 `SO_REUSEPORT`，因此多个进程可以绑定同一个端口，内核会将到达的数据报分散给它们。所有进程都必须设置此项。**默认值：**
    `false`。
  * `udpReceiveBufferSize` {number} 套接字接收缓冲区（`SO_RCVBUF`）的字节数。增大此值可让端点有能力处理默认设置下会被丢弃的突发流量。内核会将其限制在自身的最大值以内。
    **默认值：** 系统默认值。
  * `udpSendBufferSize` {number} 套接字发送缓冲区（`SO_SNDBUF`）的字节数。限制方式同上。**默认值：** 系统默认值。
  * `udpTTL` {number} 发出数据报的 IP 生存时间，范围为 `1` 到
    `255`。**默认值：** 系统默认值。
  * `maxSessions` {number} 端点可容纳的最大并发会话数。设为 `0` 表示不限制。**默认值：** `10000`。
  * `maxSessionsPerHost` {number} 来自任一单个源 IP 地址（忽略端口）的最大并发会话数。设为 `0` 表示不限制。
    **默认值：** `1000`。
  * `sessionIdContext` {string} 用于将可恢复会话限定到此服务器的不透明标识符，最多 32 个字节。**默认值：** 根据
    `process.argv` 生成的值，与 `tls.createServer()` 中的做法相同。
* 返回：{DTLSEndpoint}

创建一个绑定到指定地址和端口的 DTLS 服务器。服务器会使用基于 HMAC 的自动 cookie 交换来防范 DoS。参见
[拒绝服务][]。

绑定失败时会抛出操作系统提供的错误代码，与 `net` 和 `dgram` 一样：地址已被占用时会抛出错误，其 `code` 为
`'EADDRINUSE'`，并设置 `errno` 和 `syscall`。

每个服务端会话都可能失败，因此应在 `callback` 中为每个收到的会话设置 [`session.onerror`][]，或处理其 Promise。否则失败会产生未处理的拒绝，默认导致进程退出。参见[会话失败][Session failures]。

```mjs
import { listen } from 'node:dtls';
import { readFileSync } from 'node:fs';

const endpoint = listen((session) => {
  session.onerror = (error) => {
    console.error('Session failed:', error.message);
  };

  session.onmessage = (data) => {
    console.log('Received:', data.toString());
    session.send('pong');
  };

  session.onhandshake = (protocol) => {
    console.log('Handshake complete:', protocol);
  };
}, {
  cert: readFileSync('server-cert.pem'),
  key: readFileSync('server-key.pem'),
  port: 4433,
});

console.log('DTLS server listening on', endpoint.address);
```

## `dtls.connect(host, port[, options])`

<!-- YAML
added: v26.9.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/68344
    description: A pre-shared key may name the hash it is bound to under
                 DTLS 1.3.
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68039
    description: The handshake starts on the next tick, so handlers set on
                 the returned session see errors from the first flight.
  - version: v27.0.0-alpha.0.3.0
    pr-url: https://github.com/nodejs/node/pull/67837
    description: Added DTLS 1.3, enabled by default, and the `minVersion`
                 and `maxVersion` options.
-->

* `host` {string} 要连接的远程主机，以 IPv4 或 IPv6 字面量表示。
  不会解析主机名。
* `port` {number} 远程端口。
* `options` {Object}
  * `ca` {string|Buffer|string\[]|Buffer\[]} PEM 格式的 CA 证书。
  * `cert` {string|Buffer} PEM 格式的客户端证书。
  * `key` {string|Buffer} PEM 格式的客户端私钥。
  * `secureContext` {DTLSSecureContext} 来自
    [`dtls.createSecureContext()`][] 的上下文，用于替代根据以下凭证选项创建上下文。
    创建时**不能**使用 `isServer: true`。
    不能与该上下文已有的任何选项组合使用。
  * `psk` {Object|Function} 预共享密钥，可为 `{ identity, key[, hash] }` 或返回这种对象的函数。`hash` 可为 `'sha256'` 或 `'sha384'`，用于指定 DTLS 1.3 下绑定到密钥的哈希算法。**默认值：** `'sha256'`。参见[预共享密钥][Pre-shared keys]。
  * `session` {Buffer} 通过先前连接上的 [`session.session`][] 获取的会话，用于恢复会话而非完整握手。参见
    [会话恢复][]。
  * `passphrase` {string} 如果 `key` 已加密，用于解密 `key` 的密码短语。
    如果 `key` 未加密，则忽略。与 `key` 和 `cert` 不同，此项必须是
    字符串，与 [`tls.createSecureContext()`][] 保持一致。
  * `rejectUnauthorized` {boolean} 为 `true` 时，服务器证书必须同时链接到受信任的 CA，并匹配预期身份（`servername`，如果未设置 `servername`，则使用 `host`）；否则会中止握手，并使 `session.opened` 拒绝。为 `false` 时，仍会验证证书，但无论结果如何都会完成握手，由应用通过 [`session.authorized`][] 和
    [`session.authorizationError`][] 作出决定。**默认值：** `true`。
  * `servername` {string} 用于 SNI（服务器名称指示）扩展以及证书验证时检查身份的服务器名称。**默认值：** `host` 参数。设为 `''` 可禁用 SNI。
    对 IP 地址字面量永远不会发送 SNI。
  * `bindHost` {string} 本地绑定地址。**默认值：** 当 `host` 是
    IPv6 字面量时为 `'::'`，否则为 `'0.0.0.0'`。本地套接字必须与对端属于相同的地址族。
  * `bindPort` {number} 本地绑定端口。**默认值：** `0`（临时端口）。
  * `alpn` {string\[]|Buffer} ALPN 协议名称。每个名称必须介于
    1 到 255 个字节之间。`Buffer` 必须已经是 ALPN 线上格式：一个
    长度字节后跟相应数量的字节，并重复此结构。
  * `srtp` {string} SRTP 保护配置文件名称。
  * `minVersion` {string} 接受的最低协议版本，可为 `'DTLSv1.2'` 或 `'DTLSv1.3'`。**默认值：** `'DTLSv1.2'`。参见[协议版本][Protocol versions]。
  * `maxVersion` {string} 提供的最高协议版本，可为 `'DTLSv1.2'` 或 `'DTLSv1.3'`。**默认值：** `'DTLSv1.3'`，不支持 DTLS 1.3 时为 `'DTLSv1.2'`。参见[协议版本][Protocol versions]。
  * `mtu` {number} DTLS 数据报的最大字节数。**默认值：**
    `1200`。
  * `handshakeTimeout` {number} 握手在被放弃并使 `session.opened` 拒绝前允许持续的毫秒数。`0` 表示禁用。**默认值：**
    `60000`。参见[握手超时][]。
* 返回：{DTLSSession}

连接到 DTLS 服务器。返回一个 `DTLSSession`，其 `opened` 属性是一个
`Promise`，在握手完成时解析。

握手会在下一个事件循环时机开始。请在调用 `connect()` 并取得会话后，当即设置处理程序，尤其是 [`session.onerror`][]，以处理构建或发送首批握手数据期间的问题。

```mjs
import { connect } from 'node:dtls';
import { readFileSync } from 'node:fs';

const session = connect('127.0.0.1', 4433, {
  ca: [readFileSync('ca-cert.pem')],
});
session.onerror = (error) => {
  console.error('Session failed:', error);
};

await session.opened;
session.send('hello');

session.onmessage = (data) => {
  console.log('Received:', data.toString());
};
```

## `dtls.createSecureContext([options])`

<!-- YAML
added: v26.10.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/68344
    description: A pre-shared key may name the hash it is bound to under
                 DTLS 1.3.
  - version: v27.0.0-alpha.0.3.0
    pr-url: https://github.com/nodejs/node/pull/67837
    description: Added DTLS 1.3, enabled by default, and the `minVersion`
                 and `maxVersion` options.
-->

* `options` {Object}
  * `alpn` {string\[]} ALPN 协议。
  * `ca` {string|Buffer|Array} PEM 格式的 CA 证书。省略时，使用捆绑的默认证书颁发机构。
  * `cert` {string|Buffer} PEM 格式的证书。
  * `ciphers` {string} OpenSSL 密码套件列表字符串。以 `TLS_` 开头的名称选择 DTLS 1.3 密码套件，其余名称选择 DTLS 1.2 密码套件。参见[协议版本][Protocol versions]。
  * `ecdhCurve` {string} ECDH 的命名曲线或曲线列表。
  * `isServer` {boolean} 创建用于服务器的上下文。**默认值：** `false`。
  * `key` {string|Buffer} PEM 格式的私钥。
  * `maxVersion` {string} 提供的最高协议版本。参见[协议版本][Protocol versions]。
  * `minVersion` {string} 接受的最低协议版本。参见[协议版本][Protocol versions]。
  * `passphrase` {string} 如果 `key` 已加密，用于解密 `key` 的密码短语。
  * `rejectUnauthorized` {boolean} 验证行为，与
    [`dtls.listen()`][] 和 [`dtls.connect()`][] 相同。
  * `requestCert` {boolean} 请求对端提供证书。仅限服务器。
  * `sessionIdContext` {string} 会话 ID 上下文。仅限服务器。
  * `sni` {Object|Function} 服务器名称指示。仅限服务器。参见
    [服务器名称指示][]。
  * `psk` {Object|Function} 预共享密钥。在服务端，可提供身份到密钥的映射，各密钥为 {Buffer|TypedArray|DataView} 或 `{ key[, hash] }`，也可以提供返回映射的函数。在客户端，格式与 [`dtls.connect()`][] 相同。参见[预共享密钥][Pre-shared keys]。
  * `pskIdentityHint` {string} 服务器向客户端提供的身份提示，用于指示应选用哪个密钥。仅服务器可用，需要设置 `psk`。DTLS 1.3 没有身份提示，因此只在 DTLS 1.2 握手时发送。
  * `srtp` {string} SRTP 配置文件列表。
  * `ticketKeys` {Buffer} 会话票据密钥，用于跨端点和重启恢复会话。仅限服务器。参见[会话恢复][]。
* 返回：{DTLSSecureContext}

标记为“仅限服务器”的选项要求 `isServer: true`。将此类选项传入客户端上下文会抛出 `ERR_INVALID_ARG_VALUE`，而不会忽略该选项或在其无法生效的情况下应用该选项。

创建可复用的安全上下文。将其作为 `secureContext` 传入
[`dtls.listen()`][] 或 [`dtls.connect()`][]，以替代凭证选项。

上下文会保存已解析的证书和密钥；如果提供了 `ca`，还会保存自己的证书存储；总计约为 28 KiB。因此，每个连接都创建一个上下文，消耗的是内存而非时间——创建两千个上下文会耗费约 54 MiB，而共享单个上下文只需 2 MiB。打开许多连接的客户端应只创建一次上下文。

验证时检查的对端身份**不属于**上下文。它会根据 `servername`（或主机）绑定到每个连接，因此同一个上下文可以用于连接不同对端，同时仍能拒绝错误证书。

创建上下文时会固定 `isServer`，因为它会选择底层的 OpenSSL 方法。将服务器上下文传给 [`dtls.connect()`][]，或将客户端上下文传给 [`dtls.listen()`][]，都会抛出错误。

```mjs
import { connect, createSecureContext, listen } from 'node:dtls';
import { readFileSync } from 'node:fs';

const serverContext = createSecureContext({
  cert: readFileSync('server-cert.pem'),
  key: readFileSync('server-key.pem'),
  isServer: true,
});

// One context, several endpoints.
const a = listen(onsession, { secureContext: serverContext, port: 5684 });
const b = listen(onsession, { secureContext: serverContext, port: 5685 });

const clientContext = createSecureContext({
  ca: readFileSync('ca-cert.pem'),
});

// One context, many connections, each verified against its own name.
const s1 = connect('192.0.2.1', 5684, {
  secureContext: clientContext,
  servername: 'a.example.com',
});
const s2 = connect('192.0.2.2', 5684, {
  secureContext: clientContext,
  servername: 'b.example.com',
});
```

<a id="session-failures"></a>

## 会话失败

握手失败或握手完成后发生错误时，会话会失败，例如收到对端的致命告警，或无法接受收到的记录。失败的会话会被销毁，并在以下三个地方报告错误：

* 用该错误调用 [`session.onerror`][]。
* 如果握手尚未完成，`session.opened` 会以该错误拒绝。
* 无论握手是否完成，`session.closed` 都会以该错误拒绝。只有会话无错误地结束时才会兑现，例如调用 [`session.close()`][]、对端发送 `close_notify`、端点关闭，或不带错误调用 [`session.destroy()`][]。

在握手完成前关闭或销毁会话，`session.opened` 也会以 `ERR_INVALID_STATE` 拒绝。这包括端点关闭时仍在握手的服务端会话。带错误调用 [`session.destroy()`][] 或 [`endpoint.destroy()`][] 时，`session.closed` 会以该错误拒绝。如果握手尚未完成，`session.opened` 也会以该错误拒绝。

满足以下任一条件时，失败会被视为已处理：

* 将 `session.onerror` 设置为函数。这样两个 Promise 都会标记为已处理，通过该函数处理故障时，应用无需同时监听两个 Promise。
* 监听失败阶段对应的 Promise。握手期间失败对应 `session.opened`，握手后失败对应 `session.closed`。握手期间，`session.closed` 仍会拒绝，但会标记为已处理，因此等待 `session.opened` 即可。

否则，拒绝会按 [`--unhandled-rejections`][] 模式报告为未处理，默认会终止进程。`node:quic` 会将这些 Promise 的每次拒绝都视为已处理。`node:dtls` 会继续上报应用没有处理的故障。

如果应用在握手完成前关闭会话，`session.opened` 会以 `ERR_INVALID_STATE` 拒绝，但会标记为已处理，不属于会话故障。情形包括 [`session.close()`][]、[`endpoint.close()`][]，以及不带错误调用 [`session.destroy()`][] 或 [`endpoint.destroy()`][]。

服务端会话可能因对端告警、证书或身份验证失败、握手中断等原因出错。请在 [`dtls.listen()`][] 回调返回前为每个会话设置 `onerror`，或监听 `session.opened`，并在握手成功后监听 `session.closed`，以免未处理的拒绝导致进程退出。

端点也遵循相同原则。`endpoint.closed` 会以传给 [`endpoint.destroy()`][] 的错误拒绝，将 [`endpoint.onerror`][] 设为函数可标记为已处理。

```mjs
import { connect, listen } from 'node:dtls';
import { readFileSync } from 'node:fs';

const endpoint = listen((session) => {
  // Marks session.opened and session.closed as handled.
  session.onerror = (error) => {
    console.error('Session from', session.remoteAddress, 'failed:', error);
  };
}, {
  cert: readFileSync('server-cert.pem'),
  key: readFileSync('server-key.pem'),
  port: 4433,
});

const session = connect('127.0.0.1', 4433, {
  ca: [readFileSync('ca-cert.pem')],
});
try {
  await session.opened;
  // ...
  await session.close();
} catch (error) {
  // A failed handshake rejects opened, and this handles it. Once opened has
  // resolved, a failure rejects closed instead, and close() returns closed.
  console.error('Connection failed:', error);
}
```

<a id="protocol-versions"></a>

## 协议版本

支持 DTLS 1.2（[RFC 6347][]）和 DTLS 1.3（[RFC 9147][]）。[RFC 8996][] 已弃用 DTLS 1.0，且该版本没有 AEAD 密码套件，因此不再支持。两端各自提供从 `minVersion` 到 `maxVersion` 的版本范围，并协商双方都支持的最高版本。若无可用版本，握手会发出 `protocol_version` 告警并失败。默认启用两个受支持的版本。

DTLS 1.3 需要 OpenSSL 4.1.1 或更高版本，其中修复了 `node:dtls` 所依赖的 DTLS 1.3 功能的缺陷。Node.js 自带的 OpenSSL 符合要求。链接较旧的共享 OpenSSL 时，默认只提供 DTLS 1.2，把 `minVersion` 或 `maxVersion` 设为 `'DTLSv1.3'` 会抛出 [`ERR_INVALID_ARG_VALUE`][]。可通过 `process.versions.openssl` 查看实际使用的 OpenSSL。

```mjs
import { connect, listen } from 'node:dtls';

const endpoint = listen(onsession, { cert, key, port: 5684 });

const session = connect('192.0.2.1', 5684, { ca });
session.onerror = console.error;
const { protocol } = await session.opened;   // 'DTLSv1.3'

// A peer that only speaks DTLS 1.2 is still served; to offer only that:
const legacy = connect('192.0.2.2', 5684, { ca, maxVersion: 'DTLSv1.2' });
legacy.onerror = console.error;
```

DTLS 1.3 中的变化：

* 服务器改用 HelloRetryRequest 中的 Cookie 验证对端地址。参见[拒绝服务][Denial of service]。
* 服务器根据首个 ClientHello 选择密码套件，并将选择写入 HelloRetryRequest。此时尚未完成对端地址验证。如果没有共同的密码套件，或客户端提供了未知的预共享密钥身份，服务器会发送告警，不会为其创建会话。如果没有证书的服务器在这一阶段执行 `psk` 回调时抛出异常，则会通过 [`endpoint.onerror`][] 报告。参见[预共享密钥][Pre-shared keys]。
* 服务器在握手结束后签发会话恢复票据，因此 `undefined` 兑现或拒绝时，[`session.session`][] 仍为 `session.opened`。请使用 [`session.onsessionticket`][]，参见[会话恢复][Session resumption]。
* 缺少客户端证书时会发送 `certificate_required`，不再发送 `handshake_failure`。服务器在客户端完成自身握手步骤后发送该告警。DTLS 1.3 客户端仍在等待服务器确认本轮消息，因此它的 `session.opened` 会拒绝。
* 预共享密钥错误会立即收到 `decrypt_error` 告警。参见[预共享密钥][Pre-shared keys]。协议没有身份提示，客户端的 `psk` 回调会在生成首个 ClientHello 时调用，也就是 `dtls.connect()` 返回后的下一个时机。因此，在同一时机为返回的会话设置的 `onerror` 可接收回调抛出的错误，`session.opened` 也会以该错误拒绝。
* [`session.send()`][] 最多接受 16,383 字节，[`session.exportKeyingMaterial()`][] 最多导出 255 倍哈希长度的数据。发送上限比协议规定少 1 字节，参见[已知问题][Known issues]。
* DTLS 1.3 有自己的密码套件，命名与 TLS 1.3 相同。与 `node:tls` 一样，`ciphers` 中以 `TLS_` 开头的名称用于配置 DTLS 1.3，其余配置 DTLS 1.2。字符串没有 `TLS_` 名称时，会保留 DTLS 1.3 的默认套件，不限制其握手。只有 `TLS_` 名称时，DTLS 1.2 没有可协商的套件，因此会将 `minVersion` 提升到 `'DTLSv1.3'`。如果未启用 DTLS 1.3，则会抛出错误。

## 服务器名称指示

通过为 `listen()` 提供 `sni` 映射或函数，端点可以服务多个身份。映射的每个键都是主机名，每个值可以是使用 `isServer: true` 创建的
[`DTLSSecureContext`][]，也可以是与 [`dtls.createSecureContext()`][] 接受的选项相同的普通对象：

```mjs
import { createSecureContext, listen } from 'node:dtls';
import { readFileSync } from 'node:fs';

const endpoint = listen(onsession, {
  cert: readFileSync('default-cert.pem'),
  key: readFileSync('default-key.pem'),
  port: 5684,
  sni: {
    'api.example.com': {
      cert: readFileSync('api-cert.pem'),
      key: readFileSync('api-key.pem'),
    },
    'www.example.com': createSecureContext({
      cert: readFileSync('www-cert.pem'),
      key: readFileSync('www-key.pem'),
      isServer: true,
    }),
    '*': {
      cert: readFileSync('default-cert.pem'),
      key: readFileSync('default-key.pem'),
    },
  },
});
```

`'*'` 键是回退项，在客户端名称不匹配任何项或客户端完全未发送名称时使用。**如果没有该项，不匹配的名称会因 `unrecognized_name` 警报而被拒绝**，而不会回退到端点自身的 `cert` 和 `key`；提供 `sni` 映射意味着只服务其中列出的名称。[`tls.createServer()`][] 在此处有所不同：其 `SNICallback` 会静默回退到默认身份。

验证会遵循所选身份，因此带有自身 `ca` 的条目只接受由该 CA 签发的客户端证书。`requestCert` 和 `rejectUnauthorized` 不针对单个身份设置：它们属于端点，并适用于端点服务的每个名称。

对于通过选择而非枚举来确定的身份，可以用函数代替映射：

```mjs
listen(onsession, {
  port: 5684,
  cert,
  key,
  sni: (servername) => contexts.get(servername),
});
```

调用时会传入客户端请求的名称；如果客户端未发送 SNI 扩展，则传入 `undefined`。函数返回的内容与映射条目的内容相同：[`dtls.createSecureContext()`][] 的结果，或用于创建上下文的选项。返回空值表示拒绝该名称，处理方式与没有 `'*'` 条目的映射中不匹配的名称完全相同，而不会回退到端点自身的证书。

该函数会在握手期间运行，且必须同步返回，因此不能查询数据库。返回已准备好的上下文很有价值：根据选项创建上下文会在每次握手时重新解析证书。

函数抛出的异常会导致该次握手失败，并像其他握手失败一样报告给会话的错误处理程序。它不会作为未捕获异常传递到进程。

证书和密码套件列表都会遵循所选上下文。预共享密钥则不会。OpenSSL 会在连接创建时安装 PSK 回调，此时尚不知道名称；选择身份不会替换这些回调，因此服务器接受的密钥始终是端点自身的密钥。SNI 身份上提供的 `psk` 永远不会被查询，并且不能只通过 PSK 来服务某个身份。

`sni` 属于安全上下文而非端点，因此可以传给 [`dtls.createSecureContext()`][]，并且不能与已有的 `secureContext` 组合使用。将其应用于已准备好的上下文会为共享该上下文的每个端点重新配置上下文，而服务器服务的身份也是其上下文的一部分。

因无法识别名称而被拒绝的连接仍会到达 `listen()` 回调：客户端地址通过验证后会话即已存在，而此步骤发生在检查名称之前。随后它会像其他握手失败一样失败。

<a id="denial-of-service"></a>

## 拒绝服务

在对端从其声明的地址返回 Cookie 前，服务器不会确认握手或公布会话。仅启用 DTLS 1.2 时，Cookie 往返前不保存对端状态。启用 DTLS 1.3 时，服务器会暂存少量握手状态，因为 ClientHello 可能横跨多个数据报，验证第二条 ClientHello 需要这些状态。待处理的握手对 JavaScript 不可见，也不占用 `maxSessions`。最多保存 1,024 项，较旧的项目优先淘汰，每项在 10 秒后过期。地址验证前，服务器只响应已收到的数据报，且响应比收到的数据报更小。

Cookie 交换可以证明对端能够在其声称的地址接收数据，但不会限制该对端随后可以建立多少个会话；而每个会话都会占用一个 TLS 状态机、两个缓冲区和一个计时器。`maxSessions` 限制总数；`maxSessionsPerHost` 则用于防止单个对端占满全部配额。因任一上限而被拒绝的对端会收到静默响应而非警报，因为向尚未完成 cookie 交换的地址回复会造成放大攻击向量；合法客户端会重传，并在有可用空间时获准接入。拒绝次数会计入
[`endpointStats.serverRefusedCount`][]。

为许多位于同一 NAT 后面的客户端提供服务时，部署可能需要提高
`maxSessionsPerHost`。

<a id="handshake-timeout"></a>

## 握手超时

未能完成的握手会在 `handshakeTimeout` 毫秒后被放弃，其会话错误为 `DTLS handshake timeout`。

OpenSSL 本身也会放弃握手，但要经过十二次重传，重传间隔按倍数递增且上限为 60 秒——总计约八分钟。在此期间，会话会占用 `maxSessions` 配额中的位置（参见[拒绝服务][]），因此，启动后又被放弃的握手会以启动它们所需的成本占用端点资源。这不需要伪造数据包：对端完成 cookie 交换后只需停止通信即可。

这两个限制会同时生效，先触发的限制会结束握手。重传计划本身不会改变，这是有意为之——若压缩该计划以强制更早失败，会在 DTLS 专为应对的丢包链路上造成无谓的重传。

此超时也适用于恢复会话和 PSK 握手，并会在握手完成后停止生效；它不是空闲超时。

握手可能在任何一方都没有察觉的情况下停滞。DTLS 会丢弃无法认证的记录（RFC 6347 第 4.1.2.1 节）。因此 DTLS 1.2 下，预共享密钥不匹配或没有共同的套件时，握手可能一直等到超时。

<a id="pre-shared-keys"></a>

## 预共享密钥

DTLS 可以使用双方已持有的密钥进行身份认证，而不使用证书（RFC 4279）。这通常是将 DTLS 部署到资源受限设备上的方式，因为这类设备往往根本没有证书。

服务器给出其接受的身份标识；客户端给出自身的身份标识。双方都不需要证书：

```mjs
import { connect, listen } from 'node:dtls';

const endpoint = listen(onsession, {
  port: 5684,
  psk: { 'device-42': deviceKey },
});

const client = connect('192.0.2.1', 5684, {
  psk: { identity: 'device-42', key: deviceKey },
});
```

如果密钥需要查询或派生，两端均可提供函数。服务器函数接收客户端提供的身份，返回密钥，或不返回值以拒绝该身份。客户端函数接收服务器发出的身份提示（若有），返回 `{ identity, key }`，也可以包含 `hash`，参见 [PSK 哈希][PSK hash]。DTLS 1.3 客户端在首条消息中提供密钥，当时服务器尚未响应，所以每次发送 ClientHello 都会在没有提示的情况下调用该回调：

```mjs
listen(onsession, {
  port: 5684,
  psk: (identity) => deriveKey(masterSecret, identity),
});
```

回调会在握手期间运行，并且必须同步返回，因此无法查询数据库。如果两者都已提供，则会先检查映射；只有映射没有匹配结果时才会调用回调——只使用映射的配置在握手期间不会运行 JavaScript。

在 DTLS 1.3 中，服务器回调每次握手调用一次，其调用时机取决于服务器是否提供证书。客户端在第一条 ClientHello 中提供密钥，服务器则用 Cookie 验证客户端地址，参见[拒绝服务][Denial of service]。服务端在地址验证前收到的握手输入不可视为可信。

* 服务器有证书时，通常可以直接回复 Cookie，等验证客户端能在该地址接收数据后，再为返回 Cookie 的 ClientHello 调用回调。如果客户端没有提供证书支持的签名算法，例如只使用预共享密钥，服务器需要比照无证书情形，在第一条 ClientHello 时查询密钥。
* 服务器没有证书时，需要先查询密钥才能响应首个 ClientHello，因此回调可能在验证客户端地址之前运行，查询结果会保留给第二个 ClientHello。只查询首个非恢复票据的身份。建议使回调保持低开销，或改用映射。

回调抛出异常时，握手失败，异常会由会话的错误处理程序接收，不会成为进程的未捕获异常。服务端回调返回的对象如果没有可用的 `key` 或 `hash`，也会按相同方式报告 `TypeError`。返回 `undefined` 等其他非密钥值时，服务器会拒绝该身份。

<a id="psk-hash"></a>

### PSK 哈希

DTLS 1.3 预共享密钥绑定一个哈希，只能与使用该哈希的密码套件搭配使用（RFC 8446 第 4.2.11 节）。按 RFC 8446 的规定，未指定哈希的外部密钥默认绑定 SHA-256。若用 SHA-384，必须显式指定，且双方的配置必须一致：

```mjs
listen(onsession, {
  port: 5684,
  psk: { 'device-42': { key: deviceKey, hash: 'sha384' } },
});

connect('192.0.2.1', 5684, {
  psk: { identity: 'device-42', key: deviceKey, hash: 'sha384' },
});
```

服务端映射可直接使用密钥或 `{ key, hash }`，服务端回调也可返回其中任一形式。客户端可以在选项或回调返回值中，将 `hash` 与 `identity`、`key` 放在同一个对象内。`hash` 可设为 `'sha256'` 或 `'sha384'`，对应 DTLS 1.3 密码套件使用的两种哈希。

服务器通常先查找客户端的身份，再选择密码套件。找到密钥后，会从客户端提供的套件中选择与该密钥使用相同哈希的项。启用证书和回调的服务器在此时尚未查询到密钥，参见[预共享密钥][Pre-shared keys]，因此按客户端发送的密钥证明所使用的哈希选择，该哈希与客户端的密钥绑定。如果客户端未提供匹配该哈希的套件，该密钥不会用于握手。有证书的服务器仍可使用证书完成握手。

双方对同一密钥绑定了不同哈希时，不能使用该密钥。如果客户端提供了与服务器所配置哈希匹配的套件，服务器会按该哈希核验客户端的密钥证明。即使有证书，证明不匹配也会以 `decode_error` 告警结束握手。如果没有匹配的套件，或有证书的服务器通过回调查询密钥，则会按上述规则忽略该密钥。

DTLS 1.2 的 PSK 密码套件各自指定哈希，无需将哈希绑定到密钥。该版本接受但忽略密钥的哈希配置，因此两种版本可以共用一套配置。

### 密码套件

DTLS 1.2 的默认密码列表不包含 PSK，所以提供 `psk` 且未设置 `ciphers` 时，会启用 PSK 套件。DTLS 1.3 无须为 PSK 使用专用套件，但密钥必须与套件的哈希匹配，参见 [PSK 哈希][PSK hash]。提供 `psk` 而未设置 `ciphers` 时，客户端只提供匹配的套件。SHA-256 密钥对应 `TLS_AES_128_GCM_SHA256` 和 `TLS_CHACHA20_POLY1305_SHA256`，SHA-384 密钥对应 `TLS_AES_256_GCM_SHA384`。若使用 `psk` 回调，发送套件时还不知道哈希，客户端会提供三种套件，并将 SHA-256 套件放在前面。显式指定 `ciphers` 时，只会使用指定的套件。

服务器根据客户端密钥绑定的哈希选择密码套件，不受客户端列表顺序影响，因此即使另一个实现的客户端优先列出 SHA-384 套件，也仍可使用 SHA-256 密钥。其他实现的服务器可能在 HelloRetryRequest 中提前选中客户端的首个套件。客户端不会在第二个 ClientHello 中改用绑定另一种哈希的密钥，服务器可能转为证书握手。连接这类服务器时，客户端回调可直接使用 SHA-256 密钥。若需使用 SHA-384 密钥，请配置匹配的 `ciphers`。

服务器也会保留证书套件，因为它可能在一个端口上同时为两类客户端提供服务。客户端则不会：配置了预共享密钥且没有 CA 的客户端需要使用该密钥；如果保留证书套件启用状态，服务器就可能选择其中一个，导致客户端在验证自己本不打算依赖的证书时握手失败。

相同强度下，优先使用具有前向保密性的 PSK 密钥交换，而不是普通 PSK。普通 PSK 仅根据共享密钥派生密钥，因此日后任何获得该密钥的人都能解密其先前录制的流量。`RSA-PSK` 不包含在内：它需要证书，且不提供前向保密性。

CoAP 要求使用 `TLS_PSK_WITH_AES_128_CCM_8`（RFC 7252），其 64 位身份验证标签会被安全级别 1 及以上的 OpenSSL 拒绝。Node.js 的默认级别高于该级别，因此必须显式指定此套件并降低安全级别：

```mjs
listen(onsession, { port: 5684, psk, ciphers: 'PSK-AES128-CCM8@SECLEVEL=0' });
```

### 失败模式

DTLS 1.3 客户端在 ClientHello 中证明自己持有密钥。密钥错误时，握手会立即以 `decrypt_error` 告警失败。下文描述的是 DTLS 1.2 的行为。

密钥错误不会产生错误。身份标识仅用于指定密钥，因此握手会继续进行，双方会派生出不同的密钥；之后，首个身份验证失败的记录会被丢弃，而不会收到响应，因为 DTLS 会丢弃无效记录，而不是回复它们（RFC 6347 第 4.1.2.1 节）。双方都不会收到通知，并会继续重传。

没有共同密码套件的密码列表也会产生相同的行为，这就是上面的 `CCM8` 情况会表现为卡住而不是被拒绝的原因。两种情况都会在 [`handshakeTimeout`][] 后结束，默认超时时间为 60 秒。

服务器不识别的身份标识会被直接拒绝，客户端会看到握手失败。

<a id="session-resumption"></a>

## 会话恢复

恢复握手会跳过服务器证书，这一点在这里比在 TCP 上更重要：`Certificate` 消息序列会拆分到多个数据报中，丢失其中任何一个都会导致重传超时。在回环接口上测得，完整握手中服务器发送 1850 字节，分为 4 个数据包；恢复握手则发送 280 字节，分为 3 个数据包。

客户端会在会话打开后读取 [`session.session`][]，并将其传递给之后的 [`dtls.connect()`][]：

```mjs
import { connect } from 'node:dtls';

const first = connect('192.0.2.1', 5684, { ca, servername: 'device.example' });
first.onerror = console.error;
await first.opened;
const ticket = first.session;        // Buffer.
await first.close();

const second = connect('192.0.2.1', 5684, {
  ca,
  servername: 'device.example',
  session: ticket,
});
second.onerror = console.error;
await second.opened;
console.log(second.reused);          // True.
```

DTLS 1.3 服务器在握手完成后发送票据，`opened` 兑现时可能没有可恢复的会话。设置 [`session.onsessionticket`][] 可在收到每一张票据时调用，两种协议版本都支持：

```mjs
const first = connect('192.0.2.1', 5684, {
  ca, servername: 'device.example', maxVersion: 'DTLSv1.3',
});
first.onerror = console.error;
first.onsessionticket = (ticket) => saveForLater(ticket);
await first.opened;
```

服务器不接受的会话——例如已过期或由其他端点签发的会话——不会导致错误。握手只会完整进行，而 [`session.reused`][] 为 `false`。

恢复握手仍会进行 Cookie 交换，因此会话恢复不能绕过[拒绝服务][]中所述的地址验证。

### 绑定到经过身份验证的主机

会话只能针对其经过身份验证的身份恢复——即 `servername`，如果没有该值，则为主机。将其用于其他任何对象都会抛出异常。

这不是一项便利性检查。恢复握手不会重新发送或重新验证对端证书，而是继承原始会话经过身份验证的身份。因此，将会话重放到其他主机上会跳过验证，却看起来像是成功了。出于同样的原因，未通过 [`session.session`][] 获得的 `session` 会被直接拒绝：没有任何信息记录它属于哪个身份，因此无法进行检查。

### 在 `rejectUnauthorized` 下恢复会话

会话会携带建立会话时的验证结果，因此，使用 `rejectUnauthorized: false` 建立的会话，无法由要求验证对端的连接恢复。握手会失败：

```mjs
import { connect } from 'node:dtls';

// Connected without verifying anything.
const first = connect('192.0.2.1', 5684, { rejectUnauthorized: false });
first.onerror = console.error;
await first.opened;
console.log(first.authorized);         // False.
const ticket = first.session;
await first.close();

const second = connect('192.0.2.1', 5684, {
  rejectUnauthorized: true,
  session: ticket,
});
second.onerror = console.error;
await second.opened;                   // Rejects: verification failed.
```

两者使用的是同一主机，因此仅将会话绑定到经过身份验证的身份并不能涵盖这种情况；不同之处在于调用方是否要求验证对端。由于恢复握手本身不会执行验证，因此握手完成后会重新检查记录的结果；如果需要验证，则会拒绝对端从未通过验证的会话。无论哪种情况，[`session.authorized`][] 和 [`session.authorizationError`][] 都会报告恢复会话上记录的结果。

### 票据密钥

用于加密会话票据的密钥会为每个上下文随机生成，因此默认情况下，票据只能用于签发它的端点，并且只在进程重启前有效。为每个端点提供相同的 `ticketKeys`，即可让票据在进程重启或集群中恢复：

```mjs
import { listen } from 'node:dtls';
import { randomBytes } from 'node:crypto';

const ticketKeys = randomBytes(80);    // Share this between processes.
const endpoint = listen(onsession, { cert, key, port: 5684, ticketKeys });
```

长度遵循 OpenSSL 的要求：由密钥名称、HMAC 密钥和 AES 密钥组成。它不同于 [`tls.createServer()`][] 使用的 48 字节格式；`node:tls` 为自身定义了该格式。提供错误的长度会抛出异常并报告预期长度。

票据密钥是长期有效的机密。持有这些密钥的任何人都可以解密票据并恢复其保护的会话，因此应将它们视为密钥材料并定期轮换。

<a id="known-issues"></a>

## 已知问题

Node.js 附带的 OpenSSL 4.1 对 DTLS 的支持存在一些缺陷和限制，会影响 `node:dtls`。下文说明 Node.js 的处理方式及应用能观察到的行为。

### DTLS 1.3 的记录大小限制

[RFC 8446][] 第 5.4 节规定了记录载荷和编码开销。OpenSSL 计算 DTLS 1.3 记录的接收上限时会计入部分编码开销，因此合法的最大长度载荷仍可能被拒绝，并以 `record_overflow` 告警结束会话。

因此，[`session.send()`][] 在 DTLS 1.3 中最多接受 16,383 字节，在 DTLS 1.2 中最多接受 16,384 字节。与其他实现交互时，若记录超出 OpenSSL 可接收的范围，[`session.onerror`][] 会接收到消息包含 `record layer failure` 的错误，`session.closed` 会以同一错误拒绝，对端会收到 `record_overflow` 告警。

### 连接 ID

OpenSSL 4.1 不支持连接 ID（DTLS 1.2 参见 [RFC 9146][]，DTLS 1.3 参见 [RFC 9147][] 第 9 节），`node:dtls` 也不支持。客户端不会提供连接 ID，服务器会忽略对端提供的连接 ID，继续建立会话。

没有连接 ID 时，端点按对端的来源地址和端口把数据报分配给会话。如果因 NAT 为空闲流重新分配端口，或客户端切换网络，导致对端地址改变，旧会话不会收到新地址的数据报，发送的数据也仍会发往旧地址。双方不会收到通知，只会观察到会话停止收到数据。服务器会丢弃来自新地址的数据报并计入 [`endpointStats.serverRejectedCount`][]。旧会话在关闭或销毁前仍占用 `maxSessions` 名额。

客户端需要重新连接，[会话恢复][Session resumption]可减少开销。在会话空闲时，以短于 NAT 绑定超时的间隔发送流量，可维持原有绑定和地址。

<a id="class-dtlssecurecontext"></a>

## 类：`DTLSSecureContext`

<!-- YAML
added: v26.10.0
-->

由 [`dtls.createSecureContext`][] 创建的不透明、可重复使用的凭据和 TLS 设置集合。不能直接构造。

### `secureContext.isServer`

* 返回值：{boolean} 如果上下文是为服务器创建的，则为 `true`。

<a id="class-dtlsendpoint"></a>

## 类：`DTLSEndpoint`

<!-- YAML
added: v26.9.0
-->

管理一个 UDP 套接字并对 DTLS 会话进行多路复用。

### `endpoint.address`

* 返回：{Object} `{ address, family, port }`

该端点绑定到的本地地址。

### `endpoint.stats`

<!-- YAML
added: v26.9.0
-->

* 类型：{DTLSEndpoint.Stats}

为此端点收集的统计信息。只读。该统计对象是实时的，并随着数据流经端点而更新。

### `endpoint.busy`

* {boolean}

当为 `true` 时，端点会拒绝新的传入连接。可用于实现背压。

### `endpoint.close()`

* 返回：{Promise} 在端点完全关闭时解析。

正常关闭端点。在释放 UDP 套接字前，用 `close_notify` 告警关闭所有活动会话。尚未完成握手的会话会以 `ERR_INVALID_STATE` 拒绝 `session.opened`，并被标记为已处理。参见[会话失败][Session failures]。

### `endpoint.destroy([error])`

* `error` {Error}

直接销毁端点，不发送 `close_notify` 告警。其所有会话也会随之销毁。若传入 `error`，则 `endpoint.closed`、各会话的 `closed` 以及尚未完成握手的会话的 `opened` 都会以该错误拒绝。对会话而言，只有握手未完成时的 `opened` 或握手已完成时的 `closed` 会被报告为未处理的拒绝，除非设置了 [`session.onerror`][] 或该 Promise 已被处理。除非设置 [`endpoint.onerror`][] 或监听了 `endpoint.closed`，端点的拒绝会被报告。参见[会话失败][Session failures]。

### `endpoint.destroyed`

* {boolean} 端点销毁后为 True。

### `endpoint.closed`

<!-- YAML
added: v26.9.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68039
    description: A rejection is no longer always treated as handled; setting
                 `endpoint.onerror` marks it as handled.
-->

* {Promise} 端点完全关闭时兑现，如有传给 [`endpoint.destroy()`][] 的错误则以该错误拒绝。

如果未设置 [`endpoint.onerror`][]，也未等待或捕获拒绝，就会被视为未处理的拒绝。参见[会话失败][Session failures]。

### `endpoint[Symbol.asyncDispose]()`

等同于调用 `endpoint.close()`。

### `endpoint.onerror`

<!-- YAML
added: v27.0.0-alpha.0.3.0
-->

* {Function}
  * `error` {Error}

设置此处理程序可接收属于端点而非单个会话的错误。以下错误均不会关闭端点：

* UDP 套接字在接收时报告的错误。
* 如果无证书的服务器在处理 DTLS 1.3 握手时从 `psk` 回调收到异常，且此时客户端地址尚未验证，会在尚未创建会话的阶段将异常原样报告给此处理程序，并拒绝该客户端。详情见[预共享密钥][Pre-shared keys]。由于这条路径可能先于地址验证，处理程序应保持低开销。

未设置处理程序时，会丢弃这些错误。

将处理程序设置为函数，还会将 [`endpoint.closed`][] 标记为已处理。因此 [`endpoint.destroy()`][] 导致的拒绝即使无人处理，也不会报告为未处理。之后移除处理程序，不会取消已处理标记。

## 类：`DTLSEndpoint.Stats`

<!-- YAML
added: v26.9.0
-->

端点收集到的统计信息视图。

### `endpointStats.createdAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示端点创建时间的时间戳。只读。

### `endpointStats.destroyedAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示端点销毁时间的时间戳。只读。

### `endpointStats.bytesReceived`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 此端点接收的字节总数。只读。

### `endpointStats.bytesSent`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 此端点发送的字节总数。只读。

### `endpointStats.packetsReceived`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 此端点接收的 UDP 数据包总数。只读。

### `endpointStats.packetsSent`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 此端点发送的 UDP 数据包总数。只读。

### `endpointStats.serverSessions`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 此端点接受的由对端发起的会话总数。只读。

### `endpointStats.clientSessions`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 由此端点发起的会话总数。只读。

### `endpointStats.serverBusyCount`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 因端点被标记为忙碌而被拒绝的传入连接总数。只读。

### `endpointStats.serverRejectedCount`

<!-- YAML
added: v26.10.0
-->

* 类型：{bigint} 因数据报不可能是 ClientHello 而在尝试握手前被丢弃的数量。只读。

到达监听端点、且不匹配现有会话的数据报，会先按 DTLS ClientHello 记录的格式进行筛查，然后才会为其分配任何状态。该值持续上升表明存在垃圾流量或扫描流量，而不是握手失败的客户端；后者会计入未能完成的会话。

### `endpointStats.serverRefusedCount`

<!-- YAML
added: v26.10.0
-->

* 类型：{bigint} 因端点达到 `maxSessions` 或对端达到 `maxSessionsPerHost`，而被拒绝的其他有效握手尝试数量。只读。

### `endpointStats.isConnected`

<!-- YAML
added: v26.9.0
-->

* 类型：{boolean}

如果统计对象仍连接到底层端点，则为 `true`。
一旦端点被销毁，统计信息就会变为过时快照。

## 类：`DTLSSession`

<!-- YAML
added: v26.9.0
-->

表示与单个远程对端的 DTLS 关联。

### `session.send(data)`

* `data` {string|Buffer|TypedArray|DataView} 要发送的数据，最多 16,384 字节，DTLS 1.3 下最多 16,383 字节。视图只发送覆盖的字节，因此带偏移的视图或子数组不会发送整个底层缓冲区。
* 返回值：{number} 写入 DTLS 层的字节数。

向对端发送应用数据。数据在通过 UDP 发送之前会由 DTLS 加密。
只能在握手完成后调用（`session.opened` 已解析）。

DTLS 每个数据报只能通过一条记录承载应用数据，不会在 DTLS 层分片，因此 `data` 必须能放进一条记录，超限会抛出 `ERR_OUT_OF_RANGE`。记录上限与 `mtu` 选项无关。大于路径 MTU 的记录仍会发送，由 IP 层分片。为兼容使用 OpenSSL 的接收方，DTLS 1.3 的发送上限比协议规定少 1 字节。参见[已知问题][Known issues]。

如果握手尚未完成，或者会话已关闭或销毁，则会抛出 `ERR_INVALID_STATE`。

成功返回表示数据已交给 DTLS 层并写入套接字，而不是表示对端已收到数据。DTLS 运行于 UDP 之上，因此应用数据仍可能在传输途中丢失。

### `session.close()`

* 返回：{Promise} `session.closed`。

发送 `close_notify` 告警，启动正常的 DTLS 关闭流程。已经失败或销毁的会话不会再执行关闭操作，返回当时的 `session.closed`。如果会话已失败，它会是拒绝状态。

### `session.destroy([error])`

立即销毁会话，不发送 `close_notify`。

### `session.destroyed`

* {boolean} 会话销毁后为 True，无论是通过 [`session.destroy()`][]、关闭操作，还是端点关闭导致的销毁。

### `session.endpoint`

* {DTLSEndpoint} 承载此会话的端点。对于来自 [`dtls.listen()`][] 的会话，这是监听端点，与该端点上的其他会话共享；对于来自 [`dtls.connect()`][] 的会话，这是专门用于承载该会话而创建的端点。

### `session.servername`

* {string|undefined} 此会话的服务器名称：客户端在 SNI 扩展中发送的名称，可在连接的任一侧读取。如果未发送名称，则为 `undefined`。参见[服务器名称指示][]。

### `session.opened`

<!-- YAML
added: v26.9.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68039
    description: A rejection is no longer always treated as handled; setting
                 `session.onerror` marks it as handled.
-->

* {Promise} DTLS 握手完成时解析，并返回 `{ protocol }`。

如果握手失败，或者会话在握手完成前关闭或销毁，则会拒绝——在后一种情况下，错误为 `ERR_INVALID_STATE`；如果向 [`session.destroy()`][] 传入了错误，则为该错误。该 Promise 一定会完成，因此等待它不会一直挂起。

除非设置了 [`session.onerror`][]，否则未等待或未捕获的拒绝会被视为未处理。应用主动关闭会话或端点，或不带错误销毁二者之一时例外。参见[会话失败][Session failures]。

### `session.closed`

<!-- YAML
added: v26.9.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68039
    description: Rejects with the session's error when the session fails,
                 where it used to resolve. A rejection is no longer always
                 treated as handled; setting `session.onerror` marks it as
                 handled.
-->

* {Promise} 会话完全关闭时确定状态。会话正常结束时兑现，包括调用 [`session.close()`][]、接收对端的 `close_notify`、端点关闭，或不带错误调用 [`session.destroy()`][]。无论在握手期间还是之后失败，都以会话错误拒绝。带错误调用 [`session.destroy()`][] 或 [`endpoint.destroy()`][] 销毁时，也以传入的错误拒绝。Promise 总会确定状态，等待它不会无限挂起。

握手阶段的失败会将此处的拒绝标记为已处理，因为 [`session.opened`][] 会以同一个错误拒绝，并负责报告。握手之后发生失败时，除非设置 [`session.onerror`][]，否则无人等待或捕获的拒绝会被视为未处理。参见[会话失败][Session failures]。

### `session.remoteAddress`

* 返回：{Object} `{ address, family, port }`

### `session.protocol`

* 返回：{string} 协商得到的 DTLS 协议版本
  （例如，`'DTLSv1.2'`）。

### `session.cipher`

* 返回：{Object} `{ name, standardName, version }`

### `session.peerCertificate`

* 返回值：{string|undefined} 对端的 PEM 格式证书；如果对端未发送证书，则为 `undefined`。

这仅包含叶证书的 PEM 文本，不包含其他内容。要获取颁发者证书链和已解析的字段，请使用 [`session.peerX509Certificate`][]；其 `toString()` 返回相同的 PEM。请使用 [`session.authorized`][] 和 [`session.authorizationError`][] 获取验证结果，而不是自行解析证书。

### `session.peerX509Certificate`

<!-- YAML
added: v26.10.0
-->

* 返回值：{X509Certificate|undefined} 对端的证书；如果对端未发送证书，则为 `undefined`。

对端叶证书对应的 [`X509Certificate`][]。可以通过其 `issuerCertificate` 属性访问颁发者证书链；已解析的字段——`subject`、`issuer`、`validFrom`、`validTo`、`fingerprint256`、`serialNumber` 等——都是该对象的属性。

[`tls.TLSSocket.getPeerCertificate()`][] 返回一个普通字典，其中包含 `valid_from`、`valid_to` 以及通过 `issuerCertificate` 遍历的证书链；而此处返回的是与 [`tls.TLSSocket.getPeerX509Certificate()`][] 相同的 `X509Certificate` 类。调用其 `toLegacyObject()` 可获取字典形式。

对端证书可用后，每次访问都会返回同一个对象。

### `session.session`

<!-- YAML
added: v26.10.0
-->

* 返回：{Buffer|undefined} 用于之后恢复连接的不透明会话数据。如果是服务器会话、握手尚未完成，或在 DTLS 1.3 中还没收到服务器的第一张票据，则返回 `undefined`。

将其作为 `session` 选项传递给之后的 [`dtls.connect()`][]。它绑定到此连接进行身份验证时所针对的主机，在其他位置使用时会被拒绝；参见[会话恢复][]。

服务器会话返回 `undefined`：服务器没有可用于绑定该值的身份，而在多个连接之间携带会话的是客户端。

### `session.reused`

<!-- YAML
added: v26.10.0
-->

* 返回值：{boolean} 如果此连接恢复了之前的会话，而不是执行完整握手，则为 `true`。

与 [`session.authorized`][] 一样，会话关闭后此属性会返回 `false`。

### `session.authorized`

<!-- YAML
added: v26.10.0
-->

* 返回值：{boolean} 如果对端提供的证书链通过了针对已配置证书颁发机构的验证，并且对于客户端而言与请求的身份匹配，则为 `true`。握手完成前为 `false`。

### `session.authorizationError`

<!-- YAML
added: v26.10.0
-->

* 返回值：{string|undefined} 简短的 X509 验证错误代码，例如 `'CERT_HAS_EXPIRED'` 或 `'HOSTNAME_MISMATCH'`；如果对端的证书链通过验证，则为 `undefined`。

完全未提供证书的对端会报告 `'UNABLE_TO_GET_ISSUER_CERT'`，因此可利用此属性区分“没有证书”和“证书验证失败”。

即使 `rejectUnauthorized` 为 `false`，证书链仍会经过验证；只是不会强制执行验证结果。因此，可以通过这两个属性实现自定义授权策略：

```mjs
import { connect } from 'node:dtls';

const session = connect('192.0.2.1', 4433, {
  ca: [caCert],
  servername: 'example.com',
  rejectUnauthorized: false,
});
session.onerror = console.error;

await session.opened;

if (!session.authorized && session.authorizationError !== 'CERT_HAS_EXPIRED') {
  await session.close();
}
```

### `session.alpnProtocol`

* 返回值：{string|undefined} 协商得到的 ALPN 协议；如果未使用 ALPN，则为 `undefined`。

如果服务器配置了 `alpn`，而客户端仅提供服务器不支持的协议，服务器会发送致命的 `no_application_protocol` 警报，并导致握手失败，符合 [RFC 7301][] 第 3.2 节的要求。如果服务器未配置 `alpn`，则会拒绝该扩展，握手会在没有协商出协议的情况下完成。

### `session.srtpProfile`

* 返回：{string|undefined} 协商得到的 SRTP 保护配置文件名称。

### `session.stats`

<!-- YAML
added: v26.9.0
-->

* 类型：{DTLSSession.Stats}

为此会话收集的统计信息。只读。该统计对象是实时的，并随着数据流经会话而更新。

### `session.exportKeyingMaterial(length, label[, context])`

* `length` {number} 要导出的字节数。必须是介于 `1` 和 `65536` 之间的整数。
* `label` {string} 导出的密钥材料所用的标签。
* `context` {Buffer} 可选的上下文值。
* 返回值：{Buffer}

按照 [RFC 5705][] 的定义，从 DTLS 会话导出密钥材料。
通常与 DTLS-SRTP 一起使用，为媒体流派生加密密钥。

如果 `length` 超出可接受范围，则会抛出 `ERR_OUT_OF_RANGE`。此上限并非 [RFC 5705][] 所规定；设置该上限是为了防止调用方请求任意大的内存分配，而且其值远高于任何已定义的导出器所需长度（DTLS-SRTP 使用 60 字节）。

DTLS 1.3 的导出器基于 HKDF，输出不能超过密码套件哈希长度的 255 倍。SHA-256 套件最多 8,160 字节，SHA-384 最多 12,240 字节。较大的 `length` 会抛出 `ERR_OUT_OF_RANGE`。

### 回调属性

#### `session.onmessage`

* {Function}
  * `data` {Buffer}

设置后可接收来自对端的应用数据。

#### `session.onerror`

<!-- YAML
added: v26.9.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68039
    description: Setting a handler marks `session.opened` and
                 `session.closed` as handled. Without one, an unobserved
                 failure is an unhandled rejection.
-->

* {Function}
  * `error` {Error}

设置后，会话在握手期间或握手结束后发生故障时均会通知此处理程序。处理程序返回后，会话会被销毁，`session.closed`，以及握手未完成时的 `session.opened`，会以同一错误拒绝。

将处理程序设置为函数时，还会把 [`session.opened`][] 和 [`session.closed`][] 标记为已处理。即使没人监听，也不会报告为未处理的拒绝。之后移除处理程序不会取消该标记。服务器应为每个会话设置此处理程序或监听相应的 Promise，参见[会话失败][Session failures]。

#### `session.onhandshake`

* {Function}
  * `protocol` {string}

设置后可接收握手完成通知。

#### `session.onkeylog`

* {Function}
  * `line` {string}

设置后可接收 TLS 密钥日志行（用于使用 Wireshark 调试）。

#### `session.onsessionticket`

<!-- YAML
added: v27.0.0-alpha.0.3.0
-->

* {Function}
  * `ticket` {Buffer} 与 [`session.session`][] 返回的值相同。

在客户端会话上设置此处理程序，每当获得供以后恢复连接的数据时便会收到通知。DTLS 1.2 在握手完成时调用一次。DTLS 1.3 会对服务器握手后发送的每张票据调用一次，默认两次。请在等待 `session.opened` 之前设置。服务器会话不会调用此处理程序。

### `session[Symbol.asyncDispose]()`

等同于调用 `session.close()`。

## 类：`DTLSSession.Stats`

<!-- YAML
added: v26.9.0
-->

会话收集到的统计信息视图。

### `sessionStats.createdAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示会话创建时间的时间戳。只读。

### `sessionStats.destroyedAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示会话销毁时间的时间戳。只读。

### `sessionStats.closingAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示调用 `close()` 时间的时间戳。只读。

### `sessionStats.handshakeCompletedAt`

<!-- YAML
added: v26.9.0
-->

* 类型：{bigint} 指示 DTLS 握手完成时间的时间戳。只读。

### `sessionStats.bytesReceived`

<!-- YAML
added: v26.9.0
-->

* Type: {bigint} 已接收的应用程序数据字节总数。只读。

### `sessionStats.bytesSent`

<!-- YAML
added: v26.9.0
-->

* Type: {bigint} 已发送的应用程序数据字节总数。只读。

### `sessionStats.messagesReceived`

<!-- YAML
added: v26.9.0
-->

* Type: {bigint} 已接收的应用程序消息总数。只读。

### `sessionStats.messagesSent`

<!-- YAML
added: v26.9.0
-->

* Type: {bigint} 已发送的应用程序消息总数。只读。

### `sessionStats.retransmitCount`

<!-- YAML
added: v26.9.0
-->

* Type: {bigint} DTLS 握手重传总数。只读。

### `sessionStats.isConnected`

<!-- YAML
added: v26.9.0
-->

* Type: {boolean}

如果 stats 对象仍连接到底层会话，则为 `true`。
会话销毁后，stats 将成为过时的快照。

## DTLS-SRTP 示例

DTLS-SRTP 被 WebRTC 用于媒体加密。DTLS 握手会协商 SRTP 保护配置文件并提供密钥材料。

```mjs
import { listen, connect } from 'node:dtls';
import { readFileSync } from 'node:fs';

// Server with SRTP
const server = listen((session) => {
  session.onerror = console.error;
  session.onhandshake = () => {
    console.log('SRTP profile:', session.srtpProfile);
    const keys = session.exportKeyingMaterial(
      60,
      'EXTRACTOR-dtls_srtp',
    );
    console.log('SRTP keying material:', keys);
  };
}, {
  cert: readFileSync('server-cert.pem'),
  key: readFileSync('server-key.pem'),
  port: 5004,
  srtp: 'SRTP_AES128_CM_SHA1_80:SRTP_AEAD_AES_128_GCM',
});

// Client with SRTP
const session = connect('127.0.0.1', 5004, {
  rejectUnauthorized: false,
  srtp: 'SRTP_AEAD_AES_128_GCM:SRTP_AES128_CM_SHA1_80',
});
session.onerror = console.error;

await session.opened;
console.log('Negotiated SRTP:', session.srtpProfile);
const keys = session.exportKeyingMaterial(60, 'EXTRACTOR-dtls_srtp');
```

## MTU 注意事项

由于 libuv 当前不支持路径 MTU 发现，DTLS 模块使用保守的默认 MTU 1200 字节。这个值适用于几乎所有网络路径，但在本地网络中可能并非最优。

这限制的是 UDP 负载，而不是应用程序负载：计入标头和 MAC 后，记录可承载的内容会略少。该值在创建端点时固定，之后无法更改。它不限制 [`session.send()`][]，后者受 DTLS 记录大小限制。

可通过 `mtu` 选项配置 MTU：

```mjs
// 用于你已知路径 MTU 的本地网络
const endpoint = listen(callback, {
  // ...
  mtu: 1400,
});
```

允许的最小 MTU 为 256 字节。最大值为 65535。

[Denial of service]: #denial-of-service
[Handshake timeout]: #handshake-timeout
[Known issues]: #known-issues
[PSK hash]: #psk-hash
[Permission Model]: permissions.md#permission-model
[Pre-shared keys]: #pre-shared-keys
[Protocol versions]: #protocol-versions
[RFC 5705]: https://www.rfc-editor.org/rfc/rfc5705
[RFC 6347]: https://www.rfc-editor.org/rfc/rfc6347
[RFC 7301]: https://www.rfc-editor.org/rfc/rfc7301
[RFC 8446]: https://www.rfc-editor.org/rfc/rfc8446
[RFC 8996]: https://www.rfc-editor.org/rfc/rfc8996
[RFC 9146]: https://www.rfc-editor.org/rfc/rfc9146
[RFC 9147]: https://www.rfc-editor.org/rfc/rfc9147
[Server Name Indication]: #server-name-indication
[Session failures]: #session-failures
[Session resumption]: #session-resumption
[`--unhandled-rejections`]: cli.md#--unhandled-rejectionsmode
[`DTLSEndpoint`]: #class-dtlsendpoint
[`DTLSSecureContext`]: #class-dtlssecurecontext
[`ERR_INVALID_ARG_VALUE`]: errors.md#err_invalid_arg_value
[`X509Certificate`]: crypto.md#class-x509certificate
[`dtls.connect()`]: #dtlsconnecthost-port-options
[`dtls.createSecureContext()`]: #dtlscreatesecurecontextoptions
[`dtls.listen()`]: #dtlslistencallback-options
[`endpoint.close()`]: #endpointclose
[`endpoint.closed`]: #endpointclosed
[`endpoint.destroy()`]: #endpointdestroyerror
[`endpoint.onerror`]: #endpointonerror
[`endpointStats.serverRefusedCount`]: #endpointstatsserverrefusedcount
[`endpointStats.serverRejectedCount`]: #endpointstatsserverrejectedcount
[`handshakeTimeout`]: #handshake-timeout
[`session.authorizationError`]: #sessionauthorizationerror
[`session.authorized`]: #sessionauthorized
[`session.close()`]: #sessionclose
[`session.closed`]: #sessionclosed
[`session.destroy()`]: #sessiondestroyerror
[`session.exportKeyingMaterial()`]: #sessionexportkeyingmateriallength-label-context
[`session.onerror`]: #sessiononerror
[`session.onsessionticket`]: #sessiononsessionticket
[`session.opened`]: #sessionopened
[`session.peerX509Certificate`]: #sessionpeerx509certificate
[`session.reused`]: #sessionreused
[`session.send()`]: #sessionsenddata
[`session.session`]: #sessionsession
[`tls.TLSSocket.getPeerCertificate()`]: tls.md#tlssocketgetpeercertificatedetailed
[`tls.TLSSocket.getPeerX509Certificate()`]: tls.md#tlssocketgetpeerx509certificate
[`tls.createSecureContext()`]: tls.md#tlscreatesecurecontextoptions
[`tls.createServer()`]: tls.md#tlscreateserveroptions-secureconnectionlistener
