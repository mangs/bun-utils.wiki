# networkUtils

## Interfaces

### FetchRetryOptions

Defined in: [src/networkUtils.mts:20](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L20)

#### Extends

- `FetchRequestInit`

#### Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="body"></a> `body?` | `null` \| `BodyInit` | A BodyInit object or null to set request's body. | `FetchRequestInit.body` | node\_modules/typescript/lib/lib.dom.d.ts:1861 |
| <a id="cache"></a> `cache?` | `RequestCache` | A string indicating how the request will interact with the browser's cache to set request's cache. | `FetchRequestInit.cache` | node\_modules/typescript/lib/lib.dom.d.ts:1863 |
| <a id="credentials"></a> `credentials?` | `RequestCredentials` | A string indicating whether credentials will be sent with the request always, never, or only when sent to a same-origin URL. Sets request's credentials. | `FetchRequestInit.credentials` | node\_modules/typescript/lib/lib.dom.d.ts:1865 |
| <a id="headers"></a> `headers?` | `HeadersInit` | A Headers object, an object literal, or an array of two-item arrays to set request's headers. | `FetchRequestInit.headers` | node\_modules/typescript/lib/lib.dom.d.ts:1867 |
| <a id="integrity"></a> `integrity?` | `string` | A cryptographic hash of the resource to be fetched by request. Sets request's integrity. | `FetchRequestInit.integrity` | node\_modules/typescript/lib/lib.dom.d.ts:1869 |
| <a id="keepalive"></a> `keepalive?` | `boolean` | A boolean to set request's keepalive. | `FetchRequestInit.keepalive` | node\_modules/typescript/lib/lib.dom.d.ts:1871 |
| <a id="method"></a> `method?` | `string` | A string to set request's method. | `FetchRequestInit.method` | node\_modules/typescript/lib/lib.dom.d.ts:1873 |
| <a id="mode"></a> `mode?` | `RequestMode` | A string to indicate whether the request will use CORS, or will be restricted to same-origin URLs. Sets request's mode. | `FetchRequestInit.mode` | node\_modules/typescript/lib/lib.dom.d.ts:1875 |
| <a id="onbypassretry"></a> `onBypassRetry?` | (`statusCode`: `number`) => `boolean` | Function allowing arbitrary status codes to bypass the retry process. **Example** `fetchWithRetry(url, { onBypassRetry: (statusCode) => statusCode === 404 });` | - | [src/networkUtils.mts:30](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L30) |
| <a id="onchangeretrydelay"></a> `onChangeRetryDelay?` | (`delay`: `number`) => `number` | Function describing how `retryDelay` changes with each retry iteration. | - | [src/networkUtils.mts:36](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L36) |
| <a id="priority"></a> `priority?` | `RequestPriority` | - | `FetchRequestInit.priority` | node\_modules/typescript/lib/lib.dom.d.ts:1876 |
| <a id="proxy"></a> `proxy?` | `string` | Override http_proxy or HTTPS_PROXY This is a custom property that is not part of the Fetch API specification. | `FetchRequestInit.proxy` | node\_modules/bun-types/globals.d.ts:902 |
| <a id="redirect"></a> `redirect?` | `RequestRedirect` | A string indicating whether request follows redirects, results in an error upon encountering a redirect, or returns the redirect (in an opaque fashion). Sets request's redirect. | `FetchRequestInit.redirect` | node\_modules/typescript/lib/lib.dom.d.ts:1878 |
| <a id="referrer"></a> `referrer?` | `string` | A string whose value is a same-origin URL, "about:client", or the empty string, to set request's referrer. | `FetchRequestInit.referrer` | node\_modules/typescript/lib/lib.dom.d.ts:1880 |
| <a id="referrerpolicy"></a> `referrerPolicy?` | `ReferrerPolicy` | A referrer policy to set request's referrerPolicy. | `FetchRequestInit.referrerPolicy` | node\_modules/typescript/lib/lib.dom.d.ts:1882 |
| <a id="retries"></a> `retries?` | `number` | Maximum number of retries before an error is thrown. | - | [src/networkUtils.mts:40](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L40) |
| <a id="retrydelay"></a> `retryDelay?` | `number` | Delay between retries; `onChangeRetryDelay` affects how it changes between retry iterations. | - | [src/networkUtils.mts:44](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L44) |
| <a id="signal"></a> `signal?` | `null` \| `AbortSignal` | An AbortSignal to set request's signal. | `FetchRequestInit.signal` | node\_modules/typescript/lib/lib.dom.d.ts:1884 |
| <a id="timeout"></a> `timeout?` | `number` | Time until the `fetch` request times out; can alternatively be overridden by passing an `AbortSignal` value to the `options.signal` parameter member. | - | [src/networkUtils.mts:48](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L48) |
| <a id="tls"></a> `tls?` | `object` | Override the default TLS options | `FetchRequestInit.tls` | node\_modules/bun-types/globals.d.ts:907 |
| `tls.checkServerIdentity?` | `any` | - | - | node\_modules/bun-types/globals.d.ts:909 |
| `tls.rejectUnauthorized?` | `boolean` | - | - | node\_modules/bun-types/globals.d.ts:908 |
| <a id="verbose"></a> `verbose?` | `boolean` | Log the raw HTTP request & response to stdout. This API may be removed in a future version of Bun without notice. This is a custom property that is not part of the Fetch API specification. It exists mostly as a debugging tool | `FetchRequestInit.verbose` | node\_modules/bun-types/globals.d.ts:897 |
| <a id="window"></a> `window?` | `null` | Can only be null. Used to disassociate request from any Window. | `FetchRequestInit.window` | node\_modules/typescript/lib/lib.dom.d.ts:1886 |

***

### HttpsOptions

Defined in: [src/networkUtils.mts:51](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L51)

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="certificateauthoritypath"></a> `certificateAuthorityPath?` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.ca` option but only the path. | [src/networkUtils.mts:55](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L55) |
| <a id="certificatepath"></a> `certificatePath` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.cert` option but only the path. | [src/networkUtils.mts:59](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L59) |
| <a id="diffiehellmanparameterspath"></a> `diffieHellmanParametersPath?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.dhParamsFile` option. | [src/networkUtils.mts:63](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L63) |
| <a id="lowmemorymode"></a> `lowMemoryMode?` | `boolean` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.lowMemoryMode` option. | [src/networkUtils.mts:67](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L67) |
| <a id="passphrase"></a> `passphrase?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.passphrase` option. | [src/networkUtils.mts:71](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L71) |
| <a id="privatekeypath"></a> `privateKeyPath` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.key` option but only the path. | [src/networkUtils.mts:75](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L75) |
| <a id="servername"></a> `serverName?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.serverName` option. | [src/networkUtils.mts:79](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L79) |

***

### ServerConfiguration

Defined in: [src/networkUtils.mts:82](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L82)

#### Extends

- `Pick`\<`ServeOptions`, `"error"` \| `"hostname"` \| `"port"`\>

#### Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="error"></a> `error?` | (`this`: `Server`, `error`: `ErrorLike`) => `undefined` \| `Response` \| `Promise`\<`Response`\> \| `Promise`\<`undefined`\> | - | `Pick.error` | node\_modules/bun-types/bun.d.ts:2424 |
| <a id="hostname"></a> `hostname?` | `string` | What hostname should the server listen on? **Default** `"0.0.0.0" // listen on all interfaces` **Examples** `"127.0.0.1" // Only listen locally` `"remix.run" // Only listen on remix.run`` note: hostname should not include a {@link port} | `Pick.hostname` | node\_modules/bun-types/bun.d.ts:2499 |
| <a id="httpsoptions-1"></a> `httpsOptions?` | [`HttpsOptions`](../wiki/networkUtils#httpsoptions) | Options for customizing HTTPS functionality. | - | [src/networkUtils.mts:86](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L86) |
| <a id="onlogrequestbody"></a> `onLogRequestBody?` | (`request`: `Request`, `response`: `Response`) => `boolean` | Choose whether incoming request body contents should be logged | - | [src/networkUtils.mts:90](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L90) |
| <a id="port"></a> `port?` | `string` \| `number` | What port should the server listen on? **Default** `process.env.PORT || "3000"` | `Pick.port` | node\_modules/bun-types/bun.d.ts:2470 |

## Functions

### fetchWithRetry()

> **fetchWithRetry**(`url`, `options`): `Promise`\<`Response`\>

Defined in: [src/networkUtils.mts:104](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L104)

`fetch` with auto-retry and auto-timeout support. Follows an exponential backoff strategy by
default starting with a delay of 1 second. Times out after 10 seconds by default. Client error
response codes (`400`s) and below bypass retries by default whereas server error response codes
(`500`s) do not; use option `onBypassRetry` to customize this behavior. Setting environment
variable `DEBUG` to a truthy value logs caught and ignored retry errors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `url` | `string` \| `Request` \| `URL` | URL from which to fetch data. |
| `options` | [`FetchRetryOptions`](../wiki/networkUtils#fetchretryoptions) | Options object that combines `fetch`'s 2nd parameter with custom options. |

#### Returns

`Promise`\<`Response`\>

Data returned by `fetch`.

***

### startDevelopmentServer()

> **startDevelopmentServer**(`entrypointFunction`, `serverConfiguration`): `Promise`\<`Server`\>

Defined in: [src/networkUtils.mts:199](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/networkUtils.mts#L199)

Start a development server with the provided entrypoint function; uses `Bun.serve()` as a web
server. The exact configuration options used are logged to the console if the `DEBUG` environment
variable is set to a truthy value. Optionally specify a configuration object to customize
functionality.
**NOTE:** multiple server instances can be started simultaneously with unique port values.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `entrypointFunction` | (`this`, `request`, `server`) => `Response` \| `Promise`\<`Response`\> \| (`this`, `request`, `server`) => `Response` \| `Promise`\<`Response`\> \| (`this`, `request`, `server`) => `undefined` \| `void` \| `Response` \| `Promise`\<`undefined` \| `void` \| `Response`\> \| (`this`, `request`, `server`) => `undefined` \| `Response` \| `Promise`\<`undefined` \| `Response`\> | The function used to start running the server. |
| `serverConfiguration` | [`ServerConfiguration`](../wiki/networkUtils#serverconfiguration) | An optional configuration object. |

#### Returns

`Promise`\<`Server`\>

`Promise` resolving to the return value of `Bun.serve()`.
