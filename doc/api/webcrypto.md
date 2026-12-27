# Web Crypto API

<!-- YAML
changes:
  - version:
    - v26.10.0
    - v24.22.0
    pr-url: https://github.com/nodejs/node/pull/65759
    description: 现已支持混合 KEM 算法。
  - version:
     - v25.9.0
     - v24.18.0
    pr-url: https://github.com/nodejs/node/pull/62183
    description: 现已支持 TurboSHAKE 和 KangarooTwelve 算法。
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: 现已支持 KMAC 算法。
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59544
    description: 现已支持 Argon2 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59539
    description: 现已支持 AES-OCB 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59569
    description: 现已支持 ML-KEM 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 SHA-3 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 SHAKE 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
  - version:
    - v23.5.0
    - v22.13.0
    - v20.19.3
    pr-url: https://github.com/nodejs/node/pull/56142
    description: "算法 `Ed25519` 和 `X25519` 现已稳定。"
  - version:
    - v20.0.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/46067
    description: 参数现在根据 WebIDL 定义进行强制转换和验证，
      与其他 Web Crypto API 实现一样。
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/44897
    description: "不再处于实验阶段，但 `Ed25519`、`Ed448`、`X25519` 和 `X448` 算法除外。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/43310
    description: "移除了专有的 `'node.keyObject'` 导入/导出格式。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/43310
    description: "移除了专有的 `'NODE-DSA'`、`'NODE-DH'`、和 `'NODE-SCRYPT'` 算法。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "添加了 `'Ed25519'`、`'Ed448'`、`'X25519'` 和 `'X448'`算法。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "移除了专有的 `'NODE-ED25519'` 和 `'NODE-ED448'`算法。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "从 `'ECDH'` 算法中移除了专有的 `'NODE-X25519'` 和 `'NODE-X448'` 命名曲线。"
-->

<!-- introduced_in=v15.0.0 -->

> 稳定性：2 - 稳定

Node.js 提供了 [Web Crypto API][] 标准的实现。

使用 `globalThis.crypto` 或 `require('node:crypto').webcrypto` 来访问此
模块。

```mjs
const { subtle } = globalThis.crypto;
const key = await subtle.generateKey(
  { name: 'AES-GCM', length: 256 },
  false,
  ['encrypt', 'decrypt'],
);

console.log(key.type);
// secret
```

## 运行时支持

算法是否可用取决于 Node.js 版本、构建选项和加密提供程序。可用 [`SubtleCrypto.supports()`][] 检查特定操作是否支持指定算法及参数：

```mjs
console.log(SubtleCrypto.supports('generateKey', { name: 'AES-GCM', length: 256 }));
```

参见[检查运行时算法支持][Checking for runtime algorithm support]中的完整示例。

<a id="algorithm-support"></a>

## 算法支持

<a id="key-management-apis"></a> <a id="crypto-operation-apis"></a>

下文列出可接受的算法名称、支持的方法、参数字典、密钥用途和密钥格式。具体可用性取决于运行时支持，参见[检查运行时算法支持][Checking for runtime algorithm support]。

参数表链接到[算法参数](#algorithm-parameters)[Algorithm parameters]。{Algorithm} 表示不需要其他算法专用字段。导出格式适用于可提取密钥。格式名称见[密钥格式][Key formats]。

对于 [`subtle.wrapKey()`][] 和 [`subtle.unwrapKey()`][]，操作表描述封装算法，待封装或解封的密钥使用自身算法的格式表。密钥封装操作的 `sharedKeyAlgorithm` 使用目标算法的导入参数。

<a id="encryption-and-key-wrapping"></a>

### 加密与密钥封装

<a id="aes-ciphers"></a>

#### AES 密码

| 名称                       | 加密、解密、封装及解封参数 |
| -------------------------- | --------------------------------------------- |
| `'AES-CBC'`                | {AesCbcParams}                                |
| `'AES-CTR'`                | {AesCtrParams}                                |
| `'AES-GCM'`                | {AeadParams}                                  |
| `'AES-OCB'`[^modern-algos] | {AeadParams}                                  |

| 方法                                                                                           | 算法参数      |
| ------------------------------------------------------------------------------------------------ | ------------------------ |
| [`subtle.generateKey()`][]                                                                       | {AesKeyGenParams}        |
| [`subtle.importKey()`][]                                                                         | {Algorithm}              |
| [`subtle.exportKey()`][]                                                                         | 无需算法参数    |
| [`subtle.encrypt()`][], [`subtle.decrypt()`][], [`subtle.wrapKey()`][], [`subtle.unwrapKey()`][] | 参见上方名称表 |
| `derivedKeyType` in [`subtle.deriveKey()`][]                                                     | {AesDerivedKeyParams}    |

| 密钥类型                | 导入格式                   | 导出格式                   | 密钥用途                                           |
| ----------------------- | -------------------------------- | -------------------------------- | ---------------------------------------------------- |
| `'secret'`, CBC/CTR/GCM | `'jwk'`, `'raw'`, `'raw-secret'` | `'jwk'`, `'raw'`, `'raw-secret'` | `'encrypt'`, `'decrypt'`, `'wrapKey'`, `'unwrapKey'` |
| `'secret'`, OCB         | `'jwk'`, `'raw-secret'`          | `'jwk'`, `'raw-secret'`          | `'encrypt'`, `'decrypt'`, `'wrapKey'`, `'unwrapKey'` |

#### AES-KW

名称：`'AES-KW'`.

| 方法                                                                     | 算法参数   |
| -------------------------------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                                                 | {AesKeyGenParams}     |
| [`subtle.importKey()`][], [`subtle.wrapKey()`][], [`subtle.unwrapKey()`][] | {Algorithm}           |
| [`subtle.exportKey()`][]                                                   | 无需算法参数 |
| `derivedKeyType` in [`subtle.deriveKey()`][]                               | {AesDerivedKeyParams} |

| 密钥类型   | 导入格式                   | 导出格式                   | 密钥用途                 |
| ---------- | -------------------------------- | -------------------------------- | -------------------------- |
| `'secret'` | `'jwk'`, `'raw'`, `'raw-secret'` | `'jwk'`, `'raw'`, `'raw-secret'` | `'wrapKey'`, `'unwrapKey'` |

#### ChaCha20-Poly1305

名称：`'ChaCha20-Poly1305'`[^modern-algos].

| 方法                                                                                           | 算法参数   |
| ------------------------------------------------------------------------------------------------ | --------------------- |
| [`subtle.generateKey()`][], [`subtle.importKey()`][]                                             | {Algorithm}           |
| [`subtle.exportKey()`][]                                                                         | 无需算法参数 |
| [`subtle.encrypt()`][], [`subtle.decrypt()`][], [`subtle.wrapKey()`][], [`subtle.unwrapKey()`][] | {AeadParams}          |
| `derivedKeyType` in [`subtle.deriveKey()`][]                                                     | {Algorithm}           |

| 密钥类型   | 导入格式          | 导出格式          | 密钥用途                                           |
| ---------- | ----------------------- | ----------------------- | ---------------------------------------------------- |
| `'secret'` | `'jwk'`, `'raw-secret'` | `'jwk'`, `'raw-secret'` | `'encrypt'`, `'decrypt'`, `'wrapKey'`, `'unwrapKey'` |

#### RSA-OAEP

名称：`'RSA-OAEP'`.

| 方法                                                                                           | 算法参数     |
| ------------------------------------------------------------------------------------------------ | ----------------------- |
| [`subtle.generateKey()`][]                                                                       | {RsaHashedKeyGenParams} |
| [`subtle.importKey()`][]                                                                         | {RsaHashedImportParams} |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][]                                            | 无需算法参数   |
| [`subtle.encrypt()`][], [`subtle.decrypt()`][], [`subtle.wrapKey()`][], [`subtle.unwrapKey()`][] | {RsaOaepParams}         |

| 密钥类型    | 导入格式     | 导出格式     | 密钥用途                 |
| ----------- | ------------------ | ------------------ | -------------------------- |
| `'public'`  | `'spki'`, `'jwk'`  | `'spki'`, `'jwk'`  | `'encrypt'`, `'wrapKey'`   |
| `'private'` | `'pkcs8'`, `'jwk'` | `'pkcs8'`, `'jwk'` | `'decrypt'`, `'unwrapKey'` |

<a id="signatures-and-message-authentication"></a>

### 签名与消息认证

<a id="rsa-signatures"></a>

#### RSA 签名

| 名称                  | 签名和验证参数 |
| --------------------- | -------------------------- |
| `'RSA-PSS'`           | {RsaPssParams}             |
| `'RSASSA-PKCS1-v1_5'` | {Algorithm}                |

| 方法                                                | 算法参数      |
| ----------------------------------------------------- | ------------------------ |
| [`subtle.generateKey()`][]                            | {RsaHashedKeyGenParams}  |
| [`subtle.importKey()`][]                              | {RsaHashedImportParams}  |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数    |
| [`subtle.sign()`][], [`subtle.verify()`][]            | 参见上方名称表 |

| 密钥类型    | 导入格式     | 导出格式     | 密钥用途 |
| ----------- | ------------------ | ------------------ | ---------- |
| `'public'`  | `'spki'`, `'jwk'`  | `'spki'`, `'jwk'`  | `'verify'` |
| `'private'` | `'pkcs8'`, `'jwk'` | `'pkcs8'`, `'jwk'` | `'sign'`   |

#### ECDSA

名称：`'ECDSA'`.

| 方法                                                | 算法参数   |
| ----------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                            | {EcKeyGenParams}      |
| [`subtle.importKey()`][]                              | {EcKeyImportParams}   |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数 |
| [`subtle.sign()`][], [`subtle.verify()`][]            | {EcdsaParams}         |

| 密钥类型    | 导入格式                             | 导出格式                             | 密钥用途 |
| ----------- | ------------------------------------------ | ------------------------------------------ | ---------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'verify'` |
| `'private'` | `'pkcs8'`, `'jwk'`                         | `'pkcs8'`, `'jwk'`                         | `'sign'`   |

#### EdDSA

| 名称                      | 签名和验证参数 |
| ------------------------- | -------------------------- |
| `'Ed25519'`               | {Algorithm}                |
| `'Ed448'`[^secure-curves] | {ContextParams}            |

| 方法                                                | 算法参数      |
| ----------------------------------------------------- | ------------------------ |
| [`subtle.generateKey()`][]                            | {Algorithm}              |
| [`subtle.importKey()`][]                              | {Algorithm}              |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数    |
| [`subtle.sign()`][], [`subtle.verify()`][]            | 参见上方名称表 |

| 密钥类型    | 导入格式                             | 导出格式                             | 密钥用途 |
| ----------- | ------------------------------------------ | ------------------------------------------ | ---------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'verify'` |
| `'private'` | `'pkcs8'`, `'jwk'`                         | `'pkcs8'`, `'jwk'`                         | `'sign'`   |

#### HMAC

名称：`'HMAC'`.

| 方法                                       | 算法参数   |
| -------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                   | {HmacKeyGenParams}    |
| [`subtle.importKey()`][]                     | {HmacImportParams}    |
| [`subtle.exportKey()`][]                     | 无需算法参数 |
| [`subtle.sign()`][], [`subtle.verify()`][]   | {Algorithm}           |
| `derivedKeyType` in [`subtle.deriveKey()`][] | {HmacImportParams}    |

| 密钥类型   | 导入格式                   | 导出格式                   | 密钥用途           |
| ---------- | -------------------------------- | -------------------------------- | -------------------- |
| `'secret'` | `'jwk'`, `'raw'`, `'raw-secret'` | `'jwk'`, `'raw'`, `'raw-secret'` | `'sign'`, `'verify'` |

#### KMAC

名称：`'KMAC128'`, `'KMAC256'`[^modern-algos].

| 方法                                       | 算法参数   |
| -------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                   | {KmacKeyGenParams}    |
| [`subtle.importKey()`][]                     | {KmacImportParams}    |
| [`subtle.exportKey()`][]                     | 无需算法参数 |
| [`subtle.sign()`][], [`subtle.verify()`][]   | {KmacParams}          |
| `derivedKeyType` in [`subtle.deriveKey()`][] | {KmacImportParams}    |

| 密钥类型   | 导入格式          | 导出格式          | 密钥用途           |
| ---------- | ----------------------- | ----------------------- | -------------------- |
| `'secret'` | `'jwk'`, `'raw-secret'` | `'jwk'`, `'raw-secret'` | `'sign'`, `'verify'` |

#### ML-DSA

名称：`'ML-DSA-44'`, `'ML-DSA-65'`, `'ML-DSA-87'`[^modern-algos].

| 方法                                                | 算法参数   |
| ----------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                            | {Algorithm}           |
| [`subtle.importKey()`][]                              | {Algorithm}           |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数 |
| [`subtle.sign()`][], [`subtle.verify()`][]            | {ContextParams}       |

| 密钥类型    | 导入格式                    | 导出格式                    | 密钥用途 |
| ----------- | --------------------------------- | --------------------------------- | ---------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw-public'` | `'verify'` |
| `'private'` | `'pkcs8'`, `'jwk'`, `'raw-seed'`  | `'pkcs8'`, `'jwk'`, `'raw-seed'`  | `'sign'`   |

<a id="key-agreement-and-encapsulation"></a>

### 密钥协商与封装

#### ECDH

名称：`'ECDH'`.

| 方法                                                | 算法参数   |
| ----------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                            | {EcKeyGenParams}      |
| [`subtle.importKey()`][]                              | {EcKeyImportParams}   |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数 |
| [`subtle.deriveBits()`][], [`subtle.deriveKey()`][]   | {EcdhKeyDeriveParams} |

| 密钥类型    | 导入格式                             | 导出格式                             | 密钥用途                    |
| ----------- | ------------------------------------------ | ------------------------------------------ | ----------------------------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | 无                          |
| `'private'` | `'pkcs8'`, `'jwk'`                         | `'pkcs8'`, `'jwk'`                         | `'deriveBits'`, `'deriveKey'` |

<a id="x25519-and-x448"></a>

#### X25519 和 X448

名称：`'X25519'`, `'X448'`[^secure-curves].

| 方法                                                | 算法参数   |
| ----------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                            | {Algorithm}           |
| [`subtle.importKey()`][]                              | {Algorithm}           |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][] | 无需算法参数 |
| [`subtle.deriveBits()`][], [`subtle.deriveKey()`][]   | {EcdhKeyDeriveParams} |

| 密钥类型    | 导入格式                             | 导出格式                             | 密钥用途                    |
| ----------- | ------------------------------------------ | ------------------------------------------ | ----------------------------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw'`, `'raw-public'` | 无                          |
| `'private'` | `'pkcs8'`, `'jwk'`                         | `'pkcs8'`, `'jwk'`                         | `'deriveBits'`, `'deriveKey'` |

#### ML-KEM

名称：`'ML-KEM-512'`, `'ML-KEM-768'`, `'ML-KEM-1024'`[^modern-algos].

| 方法                                                        | 算法参数   |
| ------------------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                                    | {Algorithm}           |
| [`subtle.importKey()`][]                                      | {Algorithm}           |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][]         | 无需算法参数 |
| [`subtle.encapsulateBits()`][], [`subtle.encapsulateKey()`][] | {Algorithm}           |
| [`subtle.decapsulateBits()`][], [`subtle.decapsulateKey()`][] | {Algorithm}           |

| 密钥类型    | 导入格式                    | 导出格式                    | 密钥用途                              |
| ----------- | --------------------------------- | --------------------------------- | --------------------------------------- |
| `'public'`  | `'spki'`, `'jwk'`, `'raw-public'` | `'spki'`, `'jwk'`, `'raw-public'` | `'encapsulateBits'`, `'encapsulateKey'` |
| `'private'` | `'pkcs8'`, `'jwk'`, `'raw-seed'`  | `'pkcs8'`, `'jwk'`, `'raw-seed'`  | `'decapsulateBits'`, `'decapsulateKey'` |

#### 混合 KEM

名称：`'MLKEM768-P256'`, `'MLKEM768-X25519'`, `'MLKEM1024-P384'`[^modern-algos].

| 方法                                                        | 算法参数   |
| ------------------------------------------------------------- | --------------------- |
| [`subtle.generateKey()`][]                                    | {Algorithm}           |
| [`subtle.importKey()`][]                                      | {Algorithm}           |
| [`subtle.exportKey()`][], [`subtle.getPublicKey()`][]         | 无需算法参数 |
| [`subtle.encapsulateBits()`][], [`subtle.encapsulateKey()`][] | {Algorithm}           |
| [`subtle.decapsulateBits()`][], [`subtle.decapsulateKey()`][] | {Algorithm}           |

| 密钥类型    | 导入格式          | 导出格式          | 密钥用途                              |
| ----------- | ----------------------- | ----------------------- | --------------------------------------- |
| `'public'`  | `'jwk'`, `'raw-public'` | `'jwk'`, `'raw-public'` | `'encapsulateBits'`, `'encapsulateKey'` |
| `'private'` | `'jwk'`, `'raw-seed'`   | `'jwk'`, `'raw-seed'`   | `'decapsulateBits'`, `'decapsulateKey'` |

<a id="key-derivation"></a>

### 密钥派生

以下算法使用不可提取的对称密钥。也可以将这些算法作为 `derivedKeyType` 与 [ECDH](#ecdh) 或 [X25519 和 X448](#x25519-and-x448) 搭配使用，以导入完整的共享秘密。

#### HKDF

名称：`'HKDF'`.

| 方法                                              | 算法参数 |
| --------------------------------------------------- | ------------------- |
| [`subtle.importKey()`][]                            | {Algorithm}         |
| `derivedKeyType` in [`subtle.deriveKey()`][]        | {Algorithm}         |
| [`subtle.deriveBits()`][], [`subtle.deriveKey()`][] | {HkdfParams}        |

| 密钥类型   | 导入格式          | 导出格式 | 密钥用途                    |
| ---------- | ----------------------- | -------------- | ----------------------------- |
| `'secret'` | `'raw'`, `'raw-secret'` | 不支持  | `'deriveBits'`, `'deriveKey'` |

#### PBKDF2

名称：`'PBKDF2'`.

| 方法                                              | 算法参数 |
| --------------------------------------------------- | ------------------- |
| [`subtle.importKey()`][]                            | {Algorithm}         |
| `derivedKeyType` in [`subtle.deriveKey()`][]        | {Algorithm}         |
| [`subtle.deriveBits()`][], [`subtle.deriveKey()`][] | {Pbkdf2Params}      |

| 密钥类型   | 导入格式          | 导出格式 | 密钥用途                    |
| ---------- | ----------------------- | -------------- | ----------------------------- |
| `'secret'` | `'raw'`, `'raw-secret'` | 不支持  | `'deriveBits'`, `'deriveKey'` |

#### Argon2

名称：`'Argon2d'`, `'Argon2i'`, `'Argon2id'`[^modern-algos].

| 方法                                              | 算法参数 |
| --------------------------------------------------- | ------------------- |
| [`subtle.importKey()`][]                            | {Algorithm}         |
| `derivedKeyType` in [`subtle.deriveKey()`][]        | {Algorithm}         |
| [`subtle.deriveBits()`][], [`subtle.deriveKey()`][] | {Argon2Params}      |

| 密钥类型   | 导入格式 | 导出格式 | 密钥用途                    |
| ---------- | -------------- | -------------- | ----------------------------- |
| `'secret'` | `'raw-secret'` | 不支持  | `'deriveBits'`, `'deriveKey'` |

<a id="hash-algorithms"></a>

### 哈希算法

RSA、HMAC、ECDSA、HKDF 和 PBKDF2 参数字典中的 `hash` 字段接受 [SHA-1](#sha-1)、[SHA-2](#sha-2) 与 [SHA-3](#sha-3) 下列出的名称。下文其他摘要算法家族不能作为 `hash` 值。

<a id="digests"></a>

### 摘要

#### SHA-1

名称：`'SHA-1'`.

| 方法                | 算法参数 |
| --------------------- | ------------------- |
| [`subtle.digest()`][] | {Algorithm}         |

#### SHA-2

名称：`'SHA-256'`, `'SHA-384'`, `'SHA-512'`.

| 方法                | 算法参数 |
| --------------------- | ------------------- |
| [`subtle.digest()`][] | {Algorithm}         |

#### SHA-3

名称：`'SHA3-256'`, `'SHA3-384'`, `'SHA3-512'`[^modern-algos].

| 方法                | 算法参数 |
| --------------------- | ------------------- |
| [`subtle.digest()`][] | {Algorithm}         |

#### cSHAKE

名称：`'cSHAKE128'`, `'cSHAKE256'`[^modern-algos].

| 方法                | 算法参数 |
| --------------------- | ------------------- |
| [`subtle.digest()`][] | {CShakeParams}      |

#### KangarooTwelve

名称：`'KT128'`, `'KT256'`[^modern-algos].

| 方法                | 算法参数    |
| --------------------- | ---------------------- |
| [`subtle.digest()`][] | {KangarooTwelveParams} |

#### TurboSHAKE

名称：`'TurboSHAKE128'`, `'TurboSHAKE256'`[^modern-algos].

| 方法                | 算法参数 |
| --------------------- | ------------------- |
| [`subtle.digest()`][] | {TurboShakeParams}  |

<a id="key-formats"></a>

### 密钥格式

[`subtle.importKey()`][] 和 [`subtle.exportKey()`][] 使用下列格式名称。各算法家族的格式表说明适用的密钥类型和导入、导出方向。[`subtle.wrapKey()`][] 和 [`subtle.unwrapKey()`][] 分别使用相同的导出和导入格式。

| 格式                        | 表示方式                                                  |
| ----------------------------- | --------------------------------------------------------------- |
| `'jwk'`                       | 表示 [JSON Web Key][] 的 JavaScript 对象。            |
| `'spki'`                      | 采用 DER 编码的 SubjectPublicKeyInfo 公钥。                  |
| `'pkcs8'`                     | 采用 DER 编码的 PKCS#8 私钥。                               |
| `'raw-public'`[^modern-algos] | 未经格式化的公钥字节。                                   |
| `'raw-secret'`[^modern-algos] | 未经格式化的对称密钥字节。                                   |
| `'raw-seed'`[^modern-algos]   | 私钥种子字节。                                         |
| `'raw'`                       | 在列出此格式的算法中，它是原始公钥或对称密钥格式的别名。 |

<a id="class-crypto"></a>

## 类：`Crypto`

<!-- YAML
added: v15.0.0
-->

`globalThis.crypto` 是 `Crypto` 类的一个实例。`Crypto` 是一个单例，提供对其余 crypto API 的访问。

### `crypto.subtle`

<!-- YAML
added: v15.0.0
-->

* 类型：{SubtleCrypto}

提供对 `SubtleCrypto` API 的访问。

### `crypto.getRandomValues(typedArray)`

<!-- YAML
added: v15.0.0
-->

* `typedArray` {Buffer|TypedArray}
* 返回：{Buffer|TypedArray}

生成密码学安全的随机值。给定的 `typedArray` 将被填充随机值，并返回对 `typedArray` 的引用。

给定的 `typedArray` 必须是基于整数的 {TypedArray} 实例，即不接受 `Float32Array` 和 `Float64Array`。

如果给定的 `typedArray` 大于 65,536 字节，将抛出错误。

### `crypto.randomUUID()`

<!-- YAML
added: v16.7.0
-->

* 返回：{string}

生成一个随机的 [RFC 4122][] 版本 4 UUID。UUID 是使用密码学伪随机数生成器生成的。

<a id="class-cryptokey"></a>

## 类：`CryptoKey`

<!-- YAML
added: v15.0.0
-->

### `cryptoKey.algorithm`

<!-- YAML
added: v15.0.0
-->

<!--lint disable maximum-line-length remark-lint-->

* 类型：{KeyAlgorithm|RsaHashedKeyAlgorithm|EcKeyAlgorithm|AesKeyAlgorithm|HmacKeyAlgorithm|KmacKeyAlgorithm}

<!--lint enable maximum-line-length remark-lint-->

一个对象，详细说明密钥可用于哪种算法以及额外的算法特定参数。

只读。

### `cryptoKey.extractable`

<!-- YAML
added: v15.0.0
-->

* 类型：{boolean}

当为 `true` 时，{CryptoKey} 可以使用 [`subtle.exportKey()`][] 或 [`subtle.wrapKey()`][] 导出。

只读。

### `cryptoKey.type`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} `'secret'`、`'private'` 或 `'public'` 之一。

一个字符串，标识密钥是对称（`'secret'`）还是非对称（`'private'` 或 `'public'`）密钥。

### `cryptoKey.usages`

<!-- YAML
added: v15.0.0
-->

* 类型：{string\[]}

一个字符串数组，标识密钥可用于哪些操作。

可能的用途包括：

* `'encrypt'` - 启用密钥与 [`subtle.encrypt()`][] 一起使用
* `'decrypt'` - 启用密钥与 [`subtle.decrypt()`][] 一起使用
* `'sign'` - 启用密钥与 [`subtle.sign()`][] 一起使用
* `'verify'` - 启用密钥与 [`subtle.verify()`][] 一起使用
* `'deriveKey'` - 启用密钥与 [`subtle.deriveKey()`][] 一起使用
* `'deriveBits'` - 启用密钥与 [`subtle.deriveBits()`][] 一起使用
* `'encapsulateBits'` - 启用密钥与 [`subtle.encapsulateBits()`][] 一起使用
* `'decapsulateBits'` - 启用密钥与 [`subtle.decapsulateBits()`][] 一起使用
* `'encapsulateKey'` - 启用密钥与 [`subtle.encapsulateKey()`][] 一起使用
* `'decapsulateKey'` - 启用密钥与 [`subtle.decapsulateKey()`][] 一起使用
* `'wrapKey'` - 启用密钥与 [`subtle.wrapKey()`][] 一起使用
* `'unwrapKey'` - 启用密钥与 [`subtle.unwrapKey()`][] 一起使用

合法的密钥用途取决于由 `cryptoKey.algorithm.name` 标识的密钥算法。各算法支持的用途参见[算法支持][Algorithm support]。

<a id="class-cryptokeypair"></a>

## 类：`CryptoKeyPair`

<!-- YAML
added: v15.0.0
-->

`CryptoKeyPair` 是一个简单的字典对象，具有 `publicKey` 和 `privateKey` 属性，表示非对称密钥对。

### `cryptoKeyPair.privateKey`

<!-- YAML
added: v15.0.0
-->

* 类型：{CryptoKey} 一个 `type` 为 `'private'` 的 {CryptoKey}。

### `cryptoKeyPair.publicKey`

<!-- YAML
added: v15.0.0
-->

* 类型：{CryptoKey} 一个 `type` 为 `'public'` 的 {CryptoKey}。

<a id="class-subtlecrypto"></a>

## 类：`SubtleCrypto`

<!-- YAML
added: v15.0.0
-->

<a id="static-method-subtlecryptosupportsoperation-algorithm-lengthoradditionalalgorithm"></a>

### 静态方法：`SubtleCrypto.supports(operation, algorithm[, lengthOrAdditionalAlgorithm])`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

<!--lint disable maximum-line-length remark-lint-->

* `operation` {string} "encrypt"、"decrypt"、"sign"、"verify"、"digest"、"generateKey"、"deriveKey"、"deriveBits"、"importKey"、"exportKey"、"getPublicKey"、"wrapKey"、"unwrapKey"、"encapsulateBits" 或 "decapsulateBits" 或 "decapsulateKey"
* `algorithm` {string|Algorithm}
* `lengthOrAdditionalAlgorithm` {null|number|string|Algorithm|undefined} 取决于操作，这要么被忽略，要么是操作为 "deriveBits" 时的 length 参数值，要么是操作为 "deriveKey" 时要派生的密钥的算法，要么是操作为 "wrapKey" 时在包装前要导出的密钥的算法，要么是操作为 "unwrapKey" 时在解包后要导入的密钥的算法，要么是操作为 "encapsulateKey" 或 "decapsulateKey" 时在封装或解封装密钥后要导入的密钥的算法。**默认值：** 当操作为 "deriveBits" 时为 `null`，否则为 `undefined`。
* 返回：{boolean} 指示实现是否支持给定的操作

<!--lint enable maximum-line-length remark-lint-->

允许在 Web Crypto API 中进行功能检测，
可用于检测给定的算法标识符
（包括其参数）是否支持给定的操作。

如果操作使用的算法标识符中存在无法识别的字符串键自有属性，则返回 `false`。嵌套的哈希算法标识符同样适用。

参见 [检查运行时算法支持][] 以了解此方法的示例用法。

### `subtle.decapsulateBits(decapsulationAlgorithm, decapsulationKey, ciphertext)`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

* `decapsulationAlgorithm` {string|Algorithm}
* `decapsulationKey` {CryptoKey}
* `ciphertext` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

消息接收者使用他们的非对称私钥解密“封装密钥”（密文），从而恢复一个临时对称密钥（表示为 {ArrayBuffer}），然后用于解密消息。

支持的算法和参数参见[密钥协商与封装](#key-agreement-and-encapsulation)。

### `subtle.decapsulateKey(decapsulationAlgorithm, decapsulationKey, ciphertext, sharedKeyAlgorithm, extractable, keyUsages)`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

* `decapsulationAlgorithm` {string|Algorithm}
* `decapsulationKey` {CryptoKey}
* `ciphertext` {ArrayBuffer|TypedArray|DataView|Buffer}
* `sharedKeyAlgorithm` {string|Algorithm|HmacImportParams|AesDerivedKeyParams|KmacImportParams}
* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey}。

消息接收者使用他们的非对称私钥解密“封装密钥”（密文），从而恢复一个临时对称密钥（表示为 {CryptoKey}），然后用于解密消息。

支持的算法和参数参见[密钥协商与封装](#key-agreement-and-encapsulation)。

### `subtle.decrypt(algorithm, key, data)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59539
    description: AES-OCB 算法现已支持。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: ChaCha20-Poly1305 算法现已支持。
-->

* `algorithm` {RsaOaepParams|AesCtrParams|AesCbcParams|AeadParams}
* `key` {CryptoKey}
* `data` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

使用 `algorithm` 中指定的方法和参数以及 `key` 提供的密钥材料，此方法尝试解密提供的 `data`。如果成功，返回的 Promise 将解决为一个包含明文结果的 {ArrayBuffer}。

支持的算法参见[加密与密钥封装](#encryption-and-key-wrapping)。

### `subtle.deriveBits(algorithm, baseKey[, length])`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59544
    description: 现已支持 Argon2 算法。
  - version:
    - v22.5.0
    - v20.17.0
    - v18.20.5
    pr-url: https://github.com/nodejs/node/pull/53601
    description: "`'ECDH'`、`'X25519'` 和 `'X448'` 的 length 参数现在是可选的。"
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "新增 `'X25519'` 和 `'X448'` 算法。"
-->

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {EcdhKeyDeriveParams|HkdfParams|Pbkdf2Params|Argon2Params}
* `baseKey` {CryptoKey}
* `length` {number|null} **默认值：** `null`
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

<!--lint enable maximum-line-length remark-lint-->

使用 `algorithm` 中指定的方法和参数以及 `baseKey` 提供的密钥材料，此方法尝试生成 `length` 位。

未提供 `length` 或其值为 `null` 时，生成指定算法允许的最大位数。[ECDH](#ecdh) 和 [X25519 和 X448](#x25519-and-x448) 支持此行为。其他算法要求 `length` 为数字。

如果成功，返回的 Promise 将解决为一个包含生成数据的 {ArrayBuffer}。

支持的算法参见[密钥派生](#key-derivation)和[密钥协商与封装](#key-agreement-and-encapsulation)。

### `subtle.deriveKey(algorithm, baseKey, derivedKeyType, extractable, keyUsages)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59544
    description: 现已支持 Argon2 算法。
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "新增 `'X25519'` 和 `'X448'` 算法。"
-->

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {EcdhKeyDeriveParams|HkdfParams|Pbkdf2Params|Argon2Params}
* `baseKey` {CryptoKey}
* `derivedKeyType` {string|Algorithm|HmacImportParams|AesDerivedKeyParams|KmacImportParams}
* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey}。

<!--lint enable maximum-line-length remark-lint-->

使用 `algorithm` 中指定的方法和参数，以及 `baseKey` 提供的密钥材料，此方法尝试基于 `derivedKeyType` 中的方法和参数生成一个新的 {CryptoKey}。

调用此方法等同于先调用 [`subtle.deriveBits()`][] 生成原始密钥材料，然后使用 `derivedKeyType`、`extractable` 和 `keyUsages` 参数作为输入，将结果传递给 [`subtle.importKey()`][] 方法。

派生算法参见[密钥派生](#key-derivation)和[密钥协商与封装](#key-agreement-and-encapsulation)。`derivedKeyType` 的参数也在[算法支持][Algorithm support]中列出。

### `subtle.digest(algorithm, data)`

<!-- YAML
added: v15.0.0
changes:
  - version:
     - v25.9.0
     - v24.18.0
    pr-url: https://github.com/nodejs/node/pull/62183
    description: 现已支持 TurboSHAKE 和 KangarooTwelve 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 SHA-3 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 SHAKE 算法。
-->

* `algorithm` {string|Algorithm|CShakeParams|TurboShakeParams|KangarooTwelveParams}
* `data` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

使用 `algorithm` 标识的方法，此方法尝试生成 `data` 的摘要。如果成功，返回的 Promise 将兑现为一个包含计算摘要的 {ArrayBuffer}。

支持的算法和参数参见[摘要](#digests)。

### `subtle.encapsulateBits(encapsulationAlgorithm, encapsulationKey)`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

* `encapsulationAlgorithm` {string|Algorithm}
* `encapsulationKey` {CryptoKey}
* 返回：{Promise} 成功时兑现为 {EncapsulatedBits}。

使用消息接收者的非对称公钥加密临时对称密钥。此加密密钥是表示为 {EncapsulatedBits} 的“封装密钥”。

支持的算法和参数参见[密钥协商与封装](#key-agreement-and-encapsulation)。

<a id="subtleencapsulatekeyencapsulationkey-sharedkeyalgorithm-extractable-keyusages"></a>

### `subtle.encapsulateKey(encapsulationAlgorithm, encapsulationKey, sharedKeyAlgorithm, extractable, keyUsages)`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

* `encapsulationAlgorithm` {string|Algorithm}
* `encapsulationKey` {CryptoKey}
* `sharedKeyAlgorithm` {string|Algorithm|HmacImportParams|AesDerivedKeyParams|KmacImportParams}
* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {EncapsulatedKey}。

使用消息接收者的非对称公钥加密临时对称密钥。此加密密钥是表示为 {EncapsulatedKey} 的“封装密钥”。

支持的算法和参数参见[密钥协商与封装](#key-agreement-and-encapsulation)。

### `subtle.encrypt(algorithm, key, data)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59539
    description: 现已支持 AES-OCB 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
-->

* `algorithm` {RsaOaepParams|AesCtrParams|AesCbcParams|AeadParams}
* `key` {CryptoKey}
* `data` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

使用 `algorithm` 指定的方法和参数以及 `key` 提供的密钥材料，此方法尝试加密 `data`。如果成功，返回的 Promise 将解决为一个包含加密结果的 {ArrayBuffer}。

支持的算法参见[加密与密钥封装](#encryption-and-key-wrapping)。

### `subtle.exportKey(format, key)`

<!-- YAML
added: v15.0.0
changes:
  - version:
    - v26.10.0
    - v24.22.0
    pr-url: https://github.com/nodejs/node/pull/65759
    description: 现已支持混合 KEM 算法。
  - version:
    - v26.1.0
    - v24.18.0
    pr-url: https://github.com/nodejs/node/pull/62706
    description: 为 ML-KEM 密钥类型添加了 JWK 格式支持。
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: 现已支持 KMAC 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59569
    description: 现已支持 ML-KEM 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "添加了 `'Ed25519'`、`'Ed448'`、`'X25519'` 和 `'X448'`算法。"
  - version: v15.9.0
    pr-url: https://github.com/nodejs/node/pull/37203
    description: "移除了 `'NODE-DSA'` JWK 导出。"
-->

* `format` {string} 参见[密钥格式][Key formats]。
* `key` {CryptoKey}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer|Object}。

将给定的密钥导出为指定的格式（如果支持）。

如果 {CryptoKey} 不可导出，返回的 Promise 将被拒绝。

当 `format` 为 `'pkcs8'` 或 `'spki'` 且导出成功时，返回的 Promise 将解决为一个包含导出密钥数据的 {ArrayBuffer}。

当 `format` 为 `'jwk'` 且导出成功时，返回的 Promise 将解决为一个符合 [JSON Web 密钥][] 规范的 JavaScript 对象。

支持的算法及其密钥格式参见[算法支持][Algorithm support]。

### `subtle.getPublicKey(key, keyUsages)`

<!-- YAML
added: v24.7.0
-->

> 稳定性：1.1 - 积极开发中

* `key` {CryptoKey} 一个用于派生相应公钥的私钥。
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey}。

从给定的私钥派生公钥。

支持此方法的算法参见[算法支持][Algorithm support]。

### `subtle.generateKey(algorithm, extractable, keyUsages)`

<!-- YAML
added: v15.0.0
changes:
  - version:
    - v26.10.0
    - v24.22.0
    pr-url: https://github.com/nodejs/node/pull/65759
    description: 现已支持混合 KEM 算法。
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: KMAC 算法现已支持。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59569
    description: 现已支持 ML-KEM 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
-->

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {string|Algorithm|RsaHashedKeyGenParams|EcKeyGenParams|HmacKeyGenParams|AesKeyGenParams|KmacKeyGenParams}

<!--lint enable maximum-line-length remark-lint-->

* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey|CryptoKeyPair}。

使用 `algorithm` 中提供的参数，此方法尝试生成新的密钥材料。根据使用的算法，生成单个 {CryptoKey} 或 {CryptoKeyPair}。

支持的算法、参数和密钥用途参见[算法支持][Algorithm support]。

### `subtle.importKey(format, keyData, algorithm, extractable, keyUsages)`

<!-- YAML
added: v15.0.0
changes:
  - version:
    - v26.10.0
    - v24.22.0
    pr-url: https://github.com/nodejs/node/pull/65759
    description: 现已支持混合 KEM 算法。
  - version:
    - v26.1.0
    - v24.18.0
    pr-url: https://github.com/nodejs/node/pull/62706
    description: 为 ML-KEM 密钥类型添加了 JWK 格式支持。
  - version:
     - v25.9.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/62218
    description: 不再支持导入没有 seed 的 ML-DSA 和 ML-KEM PKCS#8 密钥。
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: KMAC 算法现已支持。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59569
    description: 现已支持 ML-KEM 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "添加了 `'Ed25519'`、`'Ed448'`、`'X25519'` 和 `'X448'` 算法。"
  - version: v15.9.0
    pr-url: https://github.com/nodejs/node/pull/37203
    description: "移除了 `'NODE-DSA'` JWK 导入。"
-->

* `format` {string} 参见[密钥格式][Key formats]。
* `keyData` {ArrayBuffer|TypedArray|DataView|Buffer|Object}

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {string|Algorithm|RsaHashedImportParams|EcKeyImportParams|HmacImportParams|KmacImportParams}

<!--lint enable maximum-line-length remark-lint-->

* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey}。

此方法尝试将提供的 `keyData` 解释为给定的 `format`，以使用提供的 `algorithm`、`extractable` 和 `keyUsages` 参数创建 {CryptoKey} 实例。如果导入成功，返回的 Promise 将解决为密钥材料的 {CryptoKey} 表示。

支持的算法及其密钥格式参见[算法支持][Algorithm support]。

### `subtle.sign(algorithm, key, data)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: KMAC 算法现已支持。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "添加了 `'Ed25519'` 和 `'Ed448'` 算法。"
-->

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {string|Algorithm|RsaPssParams|EcdsaParams|ContextParams|KmacParams}
* `key` {CryptoKey}
* `data` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

<!--lint enable maximum-line-length remark-lint-->

使用 `algorithm` 给出的方法和参数以及 `key` 提供的密钥材料，此方法尝试生成 `data` 的密码学签名。如果成功，返回的 Promise 将解决为一个包含生成签名的 {ArrayBuffer}。

支持的算法及参数参见[签名与消息认证](#signatures-and-message-authentication)。

### `subtle.unwrapKey(format, wrappedKey, unwrappingKey, unwrapAlgorithm, unwrappedKeyAlgorithm, extractable, keyUsages)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59539
    description: 现已支持 AES-OCB 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
-->

* `format` {string} 参见[密钥格式][Key formats]。
* `wrappedKey` {ArrayBuffer|TypedArray|DataView|Buffer}
* `unwrappingKey` {CryptoKey}

<!--lint disable maximum-line-length remark-lint-->

* `unwrapAlgorithm` {string|Algorithm|RsaOaepParams|AesCtrParams|AesCbcParams|AeadParams}
* `unwrappedKeyAlgorithm` {string|Algorithm|RsaHashedImportParams|EcKeyImportParams|HmacImportParams|KmacImportParams}

<!--lint enable maximum-line-length remark-lint-->

* `extractable` {boolean}
* `keyUsages` {string\[]} 参见 [密钥用途][]。
* 返回：{Promise} 成功时兑现为 {CryptoKey}。

在密码学中，“包装密钥”指的是导出然后加密密钥材料。此方法尝试解密一个已包装的密钥并创建一个 {CryptoKey} 实例。它等同于先对加密的密钥数据调用 [`subtle.decrypt()`][]（使用 `wrappedKey`、`unwrapAlgorithm` 和 `unwrappingKey` 作为输入），然后使用 `unwrappedKeyAlgorithm`、`extractable` 和 `keyUsages` 参数作为输入，将结果传递给 [`subtle.importKey()`][] 方法。如果成功，返回的 Promise 将以一个 {CryptoKey} 对象兑现。

密钥封装算法参见[加密与密钥封装](#encryption-and-key-wrapping)，待解封密钥的格式参见[算法支持][Algorithm support]。

### `subtle.verify(algorithm, key, signature, data)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59647
    description: KMAC 算法现已支持。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ML-DSA 算法。
  - version:
    - v18.4.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42507
    description: "添加了 `'Ed25519'` 和 `'Ed448'` 算法。"
-->

<!--lint disable maximum-line-length remark-lint-->

* `algorithm` {string|Algorithm|RsaPssParams|EcdsaParams|ContextParams|KmacParams}
* `key` {CryptoKey}
* `signature` {ArrayBuffer|TypedArray|DataView|Buffer}
* `data` {ArrayBuffer|TypedArray|DataView|Buffer}
* 返回：{Promise} 成功时兑现为 {boolean}。

<!--lint enable maximum-line-length remark-lint-->

使用 `algorithm` 中给出的方法和参数以及 `key` 提供的密钥材料，此方法尝试验证 `signature` 是否是 `data` 的有效密码学签名。返回的 Promise 将解决为 `true` 或 `false`。

支持的算法及参数参见[签名与消息认证](#signatures-and-message-authentication)。

### `subtle.wrapKey(format, key, wrappingKey, wrapAlgorithm)`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59539
    description: 现已支持 AES-OCB 算法。
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: 现已支持 ChaCha20-Poly1305 算法。
-->

<!--lint disable maximum-line-length remark-lint-->

* `format` {string} 参见[密钥格式][Key formats]。
* `key` {CryptoKey}
* `wrappingKey` {CryptoKey}
* `wrapAlgorithm` {string|Algorithm|RsaOaepParams|AesCtrParams|AesCbcParams|AeadParams}
* 返回：{Promise} 成功时兑现为 {ArrayBuffer}。

<!--lint enable maximum-line-length remark-lint-->

在密码学中，“包装密钥”指的是导出然后加密密钥材料。此方法会将密钥材料导出为 `format` 标识的格式，然后使用 `wrapAlgorithm` 指定的方法和参数以及 `wrappingKey` 提供的密钥材料对其进行加密。它等同于使用 `format` 和 `key` 作为参数调用 [`subtle.exportKey()`][]，然后将结果作为输入传递给 [`subtle.encrypt()`][] 方法，使用 `wrappingKey` 和 `wrapAlgorithm` 作为输入。如果成功，返回的 Promise 将以一个包含加密密钥数据的 {ArrayBuffer} 兑现。

密钥封装算法参见[加密与密钥封装](#encryption-and-key-wrapping)，待封装密钥的格式参见[算法支持][Algorithm support]。

<a id="algorithm-parameters"></a>

## 算法参数

算法标识符可为包含算法名称的 {string}，也可为 `name` 属性包含该名称的 {Algorithm} 字典。需要其他参数的操作使用下列字典。`hash` 字段也适用这些形式。

支持的名称和各操作使用的字典参见[算法目录][Algorithm catalog]。本文以“类”来描述这些字典，它们是普通的 JavaScript 字典对象。

<a id="class-algorithm"></a>

### 类：`Algorithm`

<!-- YAML
added: v15.0.0
-->

#### `Algorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} 算法名称。参见[算法目录][Algorithm catalog]。

<a id="class-aeadparams"></a>

### 类：`AeadParams`

<!-- YAML
added: v15.0.0
-->

#### `aeadParams.additionalData`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

额外的输入，不被加密但包含在数据的认证中。`additionalData` 的使用是可选的。

#### `aeadParams.iv`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

对于使用给定密钥的每次加密操作，初始化向量必须是唯一的。

#### `aeadParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} 使用该字典的算法名称。参见 [AES 密码](#aes-ciphers)和 [ChaCha20-Poly1305](#chacha20-poly1305)。

#### `aeadParams.tagLength`

<!-- YAML
added: v15.0.0
-->

* 类型：{number} 生成的认证标签的位数大小。

<a id="class-aesderivedkeyparams"></a>

### 类：`AesDerivedKeyParams`

<!-- YAML
added: v15.0.0
-->

#### `aesDerivedKeyParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [AES 密码](#aes-ciphers)或 [AES-KW](#aes-kw) 算法名称。

#### `aesDerivedKeyParams.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

要派生的 AES 密钥的长度。必须是 `128`、`192` 或 `256`。

<a id="class-aescbcparams"></a>

### 类：`AesCbcParams`

<!-- YAML
added: v15.0.0
-->

#### `aesCbcParams.iv`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

提供初始化向量。其长度必须恰好为 16 字节，并且应该是不可预测且密码学随机的。

#### `aesCbcParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [AES-CBC](#aes-ciphers) 算法名称。

<a id="class-aesctrparams"></a>

### 类：`AesCtrParams`

<!-- YAML
added: v15.0.0
-->

#### `aesCtrParams.counter`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

计数器块的初始值。其长度必须恰好为 16 字节。

`AES-CTR` 方法使用块的最右边 `length` 位作为计数器，其余位作为 nonce。

#### `aesCtrParams.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number} `aesCtrParams.counter` 中用作计数器的位数。

#### `aesCtrParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [AES-CTR](#aes-ciphers) 算法名称。

<a id="class-aeskeygenparams"></a>

### 类：`AesKeyGenParams`

<!-- YAML
added: v15.0.0
-->

#### `aesKeyGenParams.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

要生成的 AES 密钥的长度。必须是 `128`、`192` 或 `256`。

#### `aesKeyGenParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [AES 密码](#aes-ciphers)或 [AES-KW](#aes-kw) 算法名称。

<a id="class-argon2params"></a>

### 类：`Argon2Params`

<!-- YAML
added: v24.8.0
-->

#### `argon2Params.associatedData`

<!-- YAML
added: v24.8.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

表示可选的关联数据。

#### `argon2Params.memory`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

表示内存大小（kibibytes）。必须至少是并行度的 8 倍。

#### `argon2Params.name`

<!-- YAML
added: v24.8.0
-->

* 类型：{string} [Argon2](#argon2) 算法名称。

#### `argon2Params.nonce`

<!-- YAML
added: v24.8.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

表示 nonce，在密码哈希应用中作为盐。

#### `argon2Params.parallelism`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

表示并行度。

#### `argon2Params.passes`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

表示遍数。

#### `argon2Params.secretValue`

<!-- YAML
added: v24.8.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

表示可选的秘密值。

#### `argon2Params.version`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

表示 Argon2 版本号。默认且当前唯一定义的版本是 `19` (`0x13`)。

<a id="class-contextparams"></a>

### 类：`ContextParams`

<!-- YAML
added: v24.7.0
-->

#### `contextParams.name`

<!-- YAML
added: v24.7.0
-->

* 类型：{string} [Ed448](#eddsa) 或 [ML-DSA](#ml-dsa) 的算法名称。

#### `contextParams.context`

<!-- YAML
added: v24.7.0
changes:
  - version: v24.8.0
    pr-url: https://github.com/nodejs/node/pull/59570
    description: 现在支持非空上下文。
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

`context` 成员表示要与消息关联的可选上下文数据。

<a id="class-cshakeparams"></a>

### 类：`CShakeParams`

<!-- YAML
added: v24.7.0
changes:
  - version:
     - v25.9.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/61875
    description: "`cShakeParams.length` 重命名为 `cShakeParams.outputLength`。"
-->

当 `functionName` 和 `customization` 均为空或为 `undefined` 时，cSHAKE 等同于普通 SHAKE。

#### `cShakeParams.name`

<!-- YAML
added: v24.7.0
-->

* 类型：{string} [cSHAKE](#cshake) 算法名称。

#### `cShakeParams.outputLength`

<!-- YAML
added:
 - v25.9.0
 - v24.15.0
-->

* 类型：{number} 必填的输出位数。必须是 8 的倍数。

#### `cShakeParams.functionName`

<!-- YAML
added: v24.7.0
changes:
  - version:
     - v26.4.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63988
    description: 现在接受命名的 cSHAKE 变体。
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

可选的 `functionName` 成员表示 NIST 函数名字节串，用于对基于 cSHAKE 的函数进行域分离。默认为空字节串。接受下列值：

* 空值或 `undefined`
* ASCII 字节序列 `'KMAC'`
* ASCII 字节序列 `'TupleHash'`
* ASCII 字节序列 `'ParallelHash'`

#### `cShakeParams.customization`

<!-- YAML
added: v24.7.0
changes:
  - version:
     - v26.4.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63988
    description: 现在支持非空的自定义字符串。
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

可选的 `customization` 成员是一个最长 512 字节且不含空字节的字节串。默认为空字节串。

### Class: `EcdhKeyDeriveParams`

<!-- YAML
added: v15.0.0
-->

#### `ecdhKeyDeriveParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [ECDH](#ecdh) 算法名称或 [X25519、X448](#x25519-and-x448) 的算法名称。

#### `ecdhKeyDeriveParams.public`

<!-- YAML
added: v15.0.0
-->

* Type: {CryptoKey}

ECDH key derivation operates by taking as input one party's private key and
another party's public key -- using both to generate a common shared secret.
The `ecdhKeyDeriveParams.public` property is set to the other party's public
key.

### Class: `EcdsaParams`

<!-- YAML
added: v15.0.0
-->

#### `ecdsaParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `ecdsaParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [ECDSA](#ecdsa) 算法名称。

### Class: `EcKeyGenParams`

<!-- YAML
added: v15.0.0
-->

#### `ecKeyGenParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [ECDSA](#ecdsa) 或 [ECDH](#ecdh) 的算法名称。

#### `ecKeyGenParams.namedCurve`

<!-- YAML
added: v15.0.0
-->

* Type: {string} Must be one of `'P-256'`, `'P-384'`, `'P-521'`.

### Class: `EcKeyImportParams`

<!-- YAML
added: v15.0.0
-->

#### `ecKeyImportParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [ECDSA](#ecdsa) 或 [ECDH](#ecdh) 的算法名称。

#### `ecKeyImportParams.namedCurve`

<!-- YAML
added: v15.0.0
-->

* Type: {string} Must be one of `'P-256'`, `'P-384'`, `'P-521'`.

### Class: `HkdfParams`

<!-- YAML
added: v15.0.0
-->

#### `hkdfParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `hkdfParams.info`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

Provides application-specific contextual input to the HKDF algorithm.
This can be zero-length but must be provided.

#### `hkdfParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [HKDF](#hkdf) 算法名称。

#### `hkdfParams.salt`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

The salt value significantly improves the strength of the HKDF algorithm.
It should be random or pseudorandom and should be the same length as the
output of the digest function (for instance, if using `'SHA-256'` as the
digest, the salt should be 256-bits of random data).

### Class: `HmacImportParams`

<!-- YAML
added: v15.0.0
-->

#### `hmacImportParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `hmacImportParams.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

The optional number of bits in the HMAC key. This is optional and should
be omitted for most cases.

#### `hmacImportParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [HMAC](#hmac) 算法名称。

<a id="class-hmackeygenparams"></a>

### 类：`HmacKeyGenParams`

<!-- YAML
added: v15.0.0
-->

#### `hmacKeyGenParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `hmacKeyGenParams.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

要为 HMAC 密钥生成的位数。如果省略，长度将由所用的哈希算法确定。
这是可选的，在大多数情况下应省略。

#### `hmacKeyGenParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [HMAC](#hmac) 算法名称。

<a id="class-kangarootwelveparams"></a>

### 类：`KangarooTwelveParams`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

#### `kangarooTwelveParams.customization`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
changes:
  - version:
     - v26.6.0
     - v24.20.0
    pr-url: https://github.com/nodejs/node/pull/64557
    description: Limit customization to 512 bytes.
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

KangarooTwelve 的可选自定义字节串。长度不得超过 512 字节，默认为空字节串。

#### `kangarooTwelveParams.name`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

* 类型：{string} [KangarooTwelve](#kangarootwelve) 算法名称。

#### `kangarooTwelveParams.outputLength`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

* 类型：{number} 必填的输出位数。必须是 8 的非零倍数。

<a id="class-kmacimportparams"></a>

### 类：`KmacImportParams`

<!-- YAML
added: v24.8.0
-->

#### `kmacImportParams.length`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

KMAC 密钥中的可选位数。此项为可选，在大多数情况下应省略。密钥长度必须至少为 32 位，且必须是 8 的倍数。

#### `kmacImportParams.name`

<!-- YAML
added: v24.8.0
-->

* 类型：{string} [KMAC](#kmac) 算法名称。

<a id="class-kmackeygenparams"></a>

### 类：`KmacKeyGenParams`

<!-- YAML
added: v24.8.0
-->

#### `kmacKeyGenParams.length`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

要为 KMAC 密钥生成的位数。如果省略，长度将由所用的 KMAC 算法确定。
这是可选的，在大多数情况下应省略。必须至少为 32 位，且必须是 8 的倍数。

#### `kmacKeyGenParams.name`

<!-- YAML
added: v24.8.0
-->

* 类型：{string} [KMAC](#kmac) 算法名称。

<a id="class-kmacparams"></a>

### 类：`KmacParams`

<!-- YAML
added: v24.8.0
changes:
  - version:
     - v25.9.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/61875
    description: Renamed `kmacParams.length` to `kmacParams.outputLength`.
-->

#### `kmacParams.name`

<!-- YAML
added: v24.8.0
-->

* 类型：{string} [KMAC](#kmac) 算法名称。

#### `kmacParams.outputLength`

<!-- YAML
added:
 - v25.9.0
 - v24.15.0
-->

* 类型：{number} 必填的输出位数。必须是 8 的倍数。

#### `kmacParams.customization`

<!-- YAML
added: v24.8.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer|undefined}

可选的自定义字节串。默认为空字节串。

<a id="class-pbkdf2params"></a>

### 类：`Pbkdf2Params`

<!-- YAML
added: v15.0.0
-->

#### `pbkdf2Params.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `pbkdf2Params.iterations`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

PBKDF2 算法在派生位时应进行的迭代次数。

#### `pbkdf2Params.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [PBKDF2](#pbkdf2) 算法名称。

#### `pbkdf2Params.salt`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

应至少为 16 个随机或伪随机字节。

<a id="class-rsahashedimportparams"></a>

### 类：`RsaHashedImportParams`

<!-- YAML
added: v15.0.0
-->

#### `rsaHashedImportParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `rsaHashedImportParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [RSA 签名](#rsa-signatures)或 [RSA-OAEP](#rsa-oaep) 的算法名称。

<a id="class-rsahashedkeygenparams"></a>

### 类：`RsaHashedKeyGenParams`

<!-- YAML
added: v15.0.0
-->

#### `rsaHashedKeyGenParams.hash`

<!-- YAML
added: v15.0.0
changes:
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59365
    description: SHA-3 algorithms are now supported.
-->

* 类型：{string|Algorithm}

指定[哈希算法][Hash algorithms]之一。

#### `rsaHashedKeyGenParams.modulusLength`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

RSA 模数的长度（位）。作为最佳实践，这应至少为 `2048`。

#### `rsaHashedKeyGenParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [RSA 签名](#rsa-signatures)或 [RSA-OAEP](#rsa-oaep) 的算法名称。

#### `rsaHashedKeyGenParams.publicExponent`

<!-- YAML
added: v15.0.0
-->

* 类型：{Uint8Array}

RSA 公钥指数。这必须是一个 {Uint8Array}，包含一个大端无符号整数，该整数必须适合 32 位。{Uint8Array} 可能包含任意数量的前导零位。该值必须是质数。除非有理由使用不同的值，否则使用 `new Uint8Array([1, 0, 1])` (65537) 作为公钥指数。

<a id="class-rsaoaepparams"></a>

### 类：`RsaOaepParams`

<!-- YAML
added: v15.0.0
-->

#### `rsaOaepParams.label`

<!-- YAML
added: v15.0.0
-->

* 类型：{ArrayBuffer|TypedArray|DataView|Buffer}

额外的字节集合，不会被加密，但将绑定到生成的密文。

`rsaOaepParams.label` 参数是可选的。

#### `rsaOaepParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [RSA-OAEP](#rsa-oaep) 算法名称。

<a id="class-rsapssparams"></a>

### 类：`RsaPssParams`

<!-- YAML
added: v15.0.0
-->

#### `rsaPssParams.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [RSA-PSS](#rsa-signatures) 算法名称。

#### `rsaPssParams.saltLength`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

要使用的随机盐的长度（字节）。

<a id="class-turboshakeparams"></a>

### 类：`TurboShakeParams`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

#### `turboShakeParams.domainSeparation`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

* 类型：{number|undefined}

可选的域分离字节 (0x01-0x7f)。默认为 `0x1f`。

#### `turboShakeParams.name`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

* 类型：{string} [TurboSHAKE](#turboshake) 算法名称。

#### `turboShakeParams.outputLength`

<!-- YAML
added:
 - v25.9.0
 - v24.18.0
-->

* 类型：{number} 必填的输出位数。必须是 8 的非零倍数。

## 密钥算法字典

[`cryptoKey.algorithm`](#cryptokeyalgorithm) 属性使用下列字典来标识密钥的算法及其参数。这些是普通的 JavaScript 字典对象。

<a id="class-keyalgorithm"></a>

### 类：`KeyAlgorithm`

<!-- YAML
added: v15.0.0
-->

#### `keyAlgorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} 算法名称。参见[算法目录][Algorithm catalog]。

<a id="class-aeskeyalgorithm"></a>

### 类：`AesKeyAlgorithm`

<!-- YAML
added: v15.0.0
-->

#### `aesKeyAlgorithm.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

AES 密钥的长度（位）。

#### `aesKeyAlgorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [AES 密码](#aes-ciphers)或 [AES-KW](#aes-kw) 算法名称。

### Class: `EcKeyAlgorithm`

<!-- YAML
added: v15.0.0
-->

#### `ecKeyAlgorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [ECDSA](#ecdsa) 或 [ECDH](#ecdh) 的算法名称。

#### `ecKeyAlgorithm.namedCurve`

<!-- YAML
added: v15.0.0
-->

* 类型：{string}

### Class: `HmacKeyAlgorithm`

<!-- YAML
added: v15.0.0
-->

#### `hmacKeyAlgorithm.hash`

<!-- YAML
added: v15.0.0
-->

* 类型：{Algorithm}

#### `hmacKeyAlgorithm.length`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

The length of the HMAC key in bits.

#### `hmacKeyAlgorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [HMAC](#hmac) 算法名称。

<a id="class-kmackeyalgorithm"></a>

### 类：`KmacKeyAlgorithm`

<!-- YAML
added: v24.8.0
-->

#### `kmacKeyAlgorithm.length`

<!-- YAML
added: v24.8.0
-->

* 类型：{number}

KMAC 密钥的长度（位）。

#### `kmacKeyAlgorithm.name`

<!-- YAML
added: v24.8.0
-->

* 类型：{string} [KMAC](#kmac) 算法名称。

<a id="class-rsahashedkeyalgorithm"></a>

### 类：`RsaHashedKeyAlgorithm`

<!-- YAML
added: v15.0.0
-->

#### `rsaHashedKeyAlgorithm.hash`

<!-- YAML
added: v15.0.0
-->

* 类型：{Algorithm}

#### `rsaHashedKeyAlgorithm.modulusLength`

<!-- YAML
added: v15.0.0
-->

* 类型：{number}

RSA 模数的长度（位）。

#### `rsaHashedKeyAlgorithm.name`

<!-- YAML
added: v15.0.0
-->

* 类型：{string} [RSA 签名](#rsa-signatures)或 [RSA-OAEP](#rsa-oaep) 的算法名称。

#### `rsaHashedKeyAlgorithm.publicExponent`

<!-- YAML
added: v15.0.0
-->

* 类型：{Uint8Array}

RSA 公钥指数。

## 结果字典

密钥封装方法返回以下普通 JavaScript 字典对象。

### Class: `EncapsulatedBits`

<!-- YAML
added: v24.7.0
-->

A temporary symmetric secret key (represented as {ArrayBuffer}) for message encryption
and the ciphertext (that can be transmitted to the message recipient along with the
message) encrypted by this shared key. The recipient uses their private key to determine
what the shared key is which then allows them to decrypt the message.

#### `encapsulatedBits.ciphertext`

<!-- YAML
added: v24.7.0
-->

* Type: {ArrayBuffer}

#### `encapsulatedBits.sharedKey`

<!-- YAML
added: v24.7.0
-->

* Type: {ArrayBuffer}

### Class: `EncapsulatedKey`

<!-- YAML
added: v24.7.0
-->

A temporary symmetric secret key (represented as {CryptoKey}) for message encryption
and the ciphertext (that can be transmitted to the message recipient along with the
message) encrypted by this shared key. The recipient uses their private key to determine
what the shared key is which then allows them to decrypt the message.

#### `encapsulatedKey.ciphertext`

<!-- YAML
added: v24.7.0
-->

* Type: {ArrayBuffer}

#### `encapsulatedKey.sharedKey`

<!-- YAML
added: v24.7.0
-->

* Type: {CryptoKey}

## 示例

<a id="generating-keys"></a> <a id="aes-keys"></a> <a id="ecdsa-key-pairs"></a> <a id="ed25519x25519-key-pairs"></a> <a id="hmac-keys"></a> <a id="rsa-key-pairs"></a>

每个示例都可以独立运行，会自行生成或导入所用密钥。密钥生成参数和支持的算法参见 [`subtle.generateKey()`][] 和[算法支持][Algorithm support]。

### 摘要

对 UTF-8 字符串计算哈希，并将摘要编码为十六进制。

```mjs
const { subtle } = globalThis.crypto;
const data = new TextEncoder().encode('Hello, world!');
const digest = await subtle.digest('SHA-256', data);

console.log(new Uint8Array(digest).toHex());
// 315f5bdb76d078c43b8ac0064e4a0164612b1fce77c869345bfc94c75894edd3
```

#### 可扩展输出摘要

TurboSHAKE256 是一种可扩展输出函数（XOF）。通过 `outputLength` 以位为单位选择摘要长度。本示例请求 512 位（64 字节）。

<!-- eslint-disable @stylistic/js/max-len -->

```mjs
const { subtle } = globalThis.crypto;
const data = new TextEncoder().encode('Hello, world!');
const digest = await subtle.digest({
  name: 'TurboSHAKE256',
  outputLength: 512,
}, data);

console.log(new Uint8Array(digest).toHex());
// d803c703432cee0d62b5ff89af75bb4b6ed280f5db1bddcdf7d22f02b5c2e0875c8808ef6c21ee4f949f8875672a0ab1108cb5e022141f2f2b652654aa4b96fc
```

### 加密和解密

生成 AES-GCM 密钥，加密一条消息，再用相同密钥和初始化向量解密。

```mjs
const { subtle } = globalThis.crypto;
const key = await subtle.generateKey(
  { name: 'AES-GCM', length: 256 },
  false,
  ['encrypt', 'decrypt'],
);
const iv = crypto.getRandomValues(new Uint8Array(12));
const data = new TextEncoder().encode('Hello, world!');
const ciphertext = await subtle.encrypt({ name: 'AES-GCM', iv }, key, data);
const plaintext = await subtle.decrypt({ name: 'AES-GCM', iv }, key, ciphertext);

console.log(new TextDecoder().decode(plaintext));
// Hello, world!
```

### 签名和验证

生成 ML-DSA-65 密钥对，使用私钥签名，并使用公钥验证。

```mjs
const { subtle } = globalThis.crypto;
const { privateKey, publicKey } = await subtle.generateKey(
  'ML-DSA-65',
  false,
  ['sign', 'verify'],
);
const data = new TextEncoder().encode('Hello, world!');
const signature = await subtle.sign('ML-DSA-65', privateKey, data);
const verified = await subtle.verify('ML-DSA-65', publicKey, signature, data);

console.log(verified);
// true
```

### 导出和导入密钥

将公钥以 SPKI 格式导出，然后重新导入以执行验证。生成的私钥仍不可提取。

```mjs
const { subtle } = globalThis.crypto;
const { privateKey, publicKey } = await subtle.generateKey(
  'ML-DSA-65',
  false,
  ['sign', 'verify'],
);
const spki = await subtle.exportKey('spki', publicKey);
const importedKey = await subtle.importKey('spki', spki, 'ML-DSA-65', false, ['verify']);
const data = new TextEncoder().encode('Hello, world!');
const signature = await subtle.sign('ML-DSA-65', privateKey, data);

console.log(await subtle.verify('ML-DSA-65', importedKey, signature, data));
// true
```

### 包装和解包密钥

用 AES-KW 封装可提取的 AES 密钥，然后将其恢复为不可提取的密钥，并用它解密消息。

```mjs
const { subtle } = globalThis.crypto;
const key = await subtle.generateKey(
  { name: 'AES-GCM', length: 256 },
  true,
  ['encrypt', 'decrypt'],
);
const wrappingKey = await subtle.generateKey(
  { name: 'AES-KW', length: 256 },
  false,
  ['wrapKey', 'unwrapKey'],
);
const wrappedKey = await subtle.wrapKey('raw-secret', key, wrappingKey, 'AES-KW');
const unwrappedKey = await subtle.unwrapKey(
  'raw-secret',
  wrappedKey,
  wrappingKey,
  'AES-KW',
  { name: 'AES-GCM', length: 256 },
  false,
  ['encrypt', 'decrypt'],
);
const iv = crypto.getRandomValues(new Uint8Array(12));
const data = new TextEncoder().encode('Hello, world!');
const ciphertext = await subtle.encrypt({ name: 'AES-GCM', iv }, key, data);
const plaintext = await subtle.decrypt(
  { name: 'AES-GCM', iv },
  unwrappedKey,
  ciphertext,
);

console.log(new TextDecoder().decode(plaintext));
// Hello, world!
```

### 派生位和密钥

#### 派生位串

使用 HKDF 从随机密钥材料派生 256 位。

```mjs
const { subtle } = globalThis.crypto;
const keyMaterial = await subtle.importKey(
  'raw-secret',
  crypto.getRandomValues(new Uint8Array(32)),
  'HKDF',
  false,
  ['deriveBits'],
);
const bits = await subtle.deriveBits({
  name: 'HKDF',
  hash: 'SHA-256',
  salt: crypto.getRandomValues(new Uint8Array(16)),
  info: new TextEncoder().encode('example key derivation'),
}, keyMaterial, 256);

console.log(bits.byteLength);
// 32
```

#### 从密码派生密钥

使用 PBKDF2 从密码派生不可提取的 AES-GCM 密钥。

```mjs
const { subtle } = globalThis.crypto;
const passwordKey = await subtle.importKey(
  'raw-secret',
  new TextEncoder().encode('correct horse battery staple'),
  'PBKDF2',
  false,
  ['deriveKey'],
);
const key = await subtle.deriveKey({
  name: 'PBKDF2',
  hash: 'SHA-256',
  salt: crypto.getRandomValues(new Uint8Array(16)),
  iterations: 100_000,
}, passwordKey, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);

console.log(key.type, key.extractable);
// secret false
```

### 建立共享密钥

<a id="key-encapsulation"></a>

使用 ML-KEM-768 为发送方和接收方建立不可提取的 HKDF 密钥。用 HKDF-SHA384 派生 AES-GCM 密钥，再加密和解密消息。

```mjs
const { subtle } = globalThis.crypto;
const recipient = await subtle.generateKey(
  'ML-KEM-768', false, ['encapsulateKey', 'decapsulateKey'],
);
const { sharedKey: senderHkdfKey, ciphertext: encapsulatedKey } =
  await subtle.encapsulateKey(
    'ML-KEM-768', recipient.publicKey, 'HKDF', false, ['deriveKey'],
  );
const recipientHkdfKey = await subtle.decapsulateKey(
  'ML-KEM-768', recipient.privateKey, encapsulatedKey, 'HKDF', false, ['deriveKey'],
);
const hkdfParams = {
  name: 'HKDF',
  hash: 'SHA-384',
  salt: crypto.getRandomValues(new Uint8Array(48)),
  info: new TextEncoder().encode('example AES-GCM key'),
};
const senderKey = await subtle.deriveKey(
  hkdfParams, senderHkdfKey, { name: 'AES-GCM', length: 256 }, false, ['encrypt'],
);
const recipientKey = await subtle.deriveKey(
  hkdfParams, recipientHkdfKey, { name: 'AES-GCM', length: 256 }, false, ['decrypt'],
);
const iv = crypto.getRandomValues(new Uint8Array(12));
const data = new TextEncoder().encode('Hello, world!');
const ciphertext = await subtle.encrypt({ name: 'AES-GCM', iv }, senderKey, data);
const plaintext = await subtle.decrypt(
  { name: 'AES-GCM', iv },
  recipientKey,
  ciphertext,
);

console.log(new TextDecoder().decode(plaintext));
// Hello, world!
```

<a id="checking-for-runtime-algorithm-support"></a>

### 检查运行时算法支持

检查运行时是否支持生成 ML-DSA-65 密钥，以及是否支持在签名中使用上下文数据。

```mjs
const algorithm = {
  name: 'ML-DSA-65',
  context: new TextEncoder().encode('example signing context'),
};

console.log(SubtleCrypto.supports('generateKey', algorithm.name));
console.log(SubtleCrypto.supports('sign', algorithm));
```

## Web 加密 API 中的现代算法

> 稳定性：1.1 - 积极开发中

Node.js 实现了 WICG 提案 [Web Cryptography API 中的现代算法](https://wicg.github.io/webcrypto-modern-algos/)中的算法、方法和密钥格式。已实现的算法参见[算法支持][Algorithm support]，密钥表示参见[密钥格式][Key formats]。

<a id="secure-curves-in-the-web-cryptography-api"></a>

## Web 加密 API 中的安全曲线

> 稳定性：1.1 - 积极开发中

Node.js 实现了 WICG 提案 [Web Cryptography API 中的安全曲线](https://wicg.github.io/webcrypto-secure-curves/)中的其他曲线。支持详情参见 [EdDSA][] 和 [X25519 和 X448][X25519 and X448]。

[^secure-curves]: 参见 [Web Cryptography API 中的安全曲线][]

[^modern-algos]: 参见 [Web Cryptography API 中的现代算法][]

[Algorithm catalog]: #algorithm-support
[Algorithm support]: #algorithm-support
[Checking for runtime algorithm support]: #checking-for-runtime-algorithm-support
[EdDSA]: #eddsa
[Hash algorithms]: #hash-algorithms
[JSON Web Key]: https://tools.ietf.org/html/rfc7517
[Key formats]: #key-formats
[Key usages]: #cryptokeyusages
[Modern Algorithms in the Web Cryptography API]: #modern-algorithms-in-the-web-cryptography-api
[RFC 4122]: https://www.rfc-editor.org/rfc/rfc4122.txt
[Web Cryptography API 中的安全曲线]: #secure-curves-in-the-web-cryptography-api
[Web Crypto API]: https://www.w3.org/TR/WebCryptoAPI/
[X25519 and X448]: #x25519-and-x448
[`SubtleCrypto.supports()`]: #static-method-subtlecryptosupportsoperation-algorithm-lengthoradditionalalgorithm
[`subtle.decapsulateBits()`]: #subtledecapsulatebitsdecapsulationalgorithm-decapsulationkey-ciphertext
[`subtle.decapsulateKey()`]: #subtledecapsulatekeydecapsulationalgorithm-decapsulationkey-ciphertext-sharedkeyalgorithm-extractable-keyusages
[`subtle.decrypt()`]: #subtledecryptalgorithm-key-data
[`subtle.deriveBits()`]: #subtlederivebitsalgorithm-basekey-length
[`subtle.deriveKey()`]: #subtlederivekeyalgorithm-basekey-derivedkeytype-extractable-keyusages
[`subtle.digest()`]: #subtledigestalgorithm-data
[`subtle.encapsulateBits()`]: #subtleencapsulatebitsencapsulationalgorithm-encapsulationkey
[`subtle.encapsulateKey()`]: #subtleencapsulatekeyencapsulationkey-sharedkeyalgorithm-extractable-keyusages
[`subtle.encrypt()`]: #subtleencryptalgorithm-key-data
[`subtle.exportKey()`]: #subtleexportkeyformat-key
[`subtle.generateKey()`]: #subtlegeneratekeyalgorithm-extractable-keyusages
[`subtle.getPublicKey()`]: #subtlegetpublickeykey-keyusages
[`subtle.importKey()`]: #subtleimportkeyformat-keydata-algorithm-extractable-keyusages
[`subtle.sign()`]: #subtlesignalgorithm-key-data
[`subtle.unwrapKey()`]: #subtleunwrapkeyformat-wrappedkey-unwrappingkey-unwrapalgorithm-unwrappedkeyalgorithm-extractable-keyusages
[`subtle.verify()`]: #subtleverifyalgorithm-key-signature-data
[`subtle.wrapKey()`]: #subtlewrapkeyformat-key-wrappingkey-wrapalgorithm
