# networkUtils

## Interfaces

### FetchRetryOptions

Defined in: [src/networkUtils.mts:20](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L20)

#### Extends

- `BunFetchRequestInit`

#### Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="body"></a> `body?` | `null` \| `BodyInit` | A BodyInit object or null to set request's body. | `BunFetchRequestInit.body` | node\_modules/typescript/lib/lib.dom.d.ts:1922 |
| <a id="cache"></a> `cache?` | `RequestCache` | A string indicating how the request will interact with the browser's cache to set request's cache. | `BunFetchRequestInit.cache` | node\_modules/typescript/lib/lib.dom.d.ts:1924 |
| <a id="credentials"></a> `credentials?` | `RequestCredentials` | A string indicating whether credentials will be sent with the request always, never, or only when sent to a same-origin URL. Sets request's credentials. | `BunFetchRequestInit.credentials` | node\_modules/typescript/lib/lib.dom.d.ts:1926 |
| <a id="decompress"></a> `decompress?` | `boolean` | Control automatic decompression of the response body. When set to `false`, the response body will not be automatically decompressed, and the `Content-Encoding` header will be preserved. This can improve performance when you need to handle compressed data manually or forward it as-is. This is a custom property that is not part of the Fetch API specification. **Default** `true` **Example** `// Disable automatic decompression for a proxy server const response = await fetch("https://example.com/api", { decompress: false }); // response.headers.get('content-encoding') might be 'gzip' or 'br'` | `BunFetchRequestInit.decompress` | node\_modules/bun-types/globals.d.ts:2008 |
| <a id="headers"></a> `headers?` | `HeadersInit` | A Headers object, an object literal, or an array of two-item arrays to set request's headers. | `BunFetchRequestInit.headers` | node\_modules/typescript/lib/lib.dom.d.ts:1928 |
| <a id="integrity"></a> `integrity?` | `string` | A cryptographic hash of the resource to be fetched by request. Sets request's integrity. | `BunFetchRequestInit.integrity` | node\_modules/typescript/lib/lib.dom.d.ts:1930 |
| <a id="keepalive"></a> `keepalive?` | `boolean` | A boolean to set request's keepalive. | `BunFetchRequestInit.keepalive` | node\_modules/typescript/lib/lib.dom.d.ts:1932 |
| <a id="method"></a> `method?` | `string` | A string to set request's method. | `BunFetchRequestInit.method` | node\_modules/typescript/lib/lib.dom.d.ts:1934 |
| <a id="mode"></a> `mode?` | `RequestMode` | A string to indicate whether the request will use CORS, or will be restricted to same-origin URLs. Sets request's mode. | `BunFetchRequestInit.mode` | node\_modules/typescript/lib/lib.dom.d.ts:1936 |
| <a id="onbypassretry"></a> `onBypassRetry?` | (`statusCode`) => `boolean` | Function allowing arbitrary status codes to bypass the retry process. **Example** `fetchWithRetry(url, { onBypassRetry: (statusCode) => statusCode === 404 });` | - | [src/networkUtils.mts:30](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L30) |
| <a id="onchangeretrydelay"></a> `onChangeRetryDelay?` | (`delay`) => `number` | Function describing how `retryDelay` changes with each retry iteration. | - | [src/networkUtils.mts:36](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L36) |
| <a id="priority"></a> `priority?` | `RequestPriority` | - | `BunFetchRequestInit.priority` | node\_modules/typescript/lib/lib.dom.d.ts:1937 |
| <a id="proxy"></a> `proxy?` | `string` \| \{ `headers?`: `HeadersInit`; `url`: `string`; \} | Override http_proxy or HTTPS_PROXY This is a custom property that is not part of the Fetch API specification. Can be a string URL or an object with `url` and optional `headers`. **Example** `// String format const response = await fetch("http://example.com", { proxy: "https://username:password@127.0.0.1:8080" }); // Object format with custom headers sent to the proxy const response = await fetch("http://example.com", { proxy: { url: "https://127.0.0.1:8080", headers: { "Proxy-Authorization": "Bearer token", "X-Custom-Proxy-Header": "value" } } });` If a `Proxy-Authorization` header is provided in `proxy.headers`, it takes precedence over credentials parsed from the proxy URL. | `BunFetchRequestInit.proxy` | node\_modules/bun-types/globals.d.ts:1950 |
| <a id="redirect"></a> `redirect?` | `RequestRedirect` | A string indicating whether request follows redirects, results in an error upon encountering a redirect, or returns the redirect (in an opaque fashion). Sets request's redirect. | `BunFetchRequestInit.redirect` | node\_modules/typescript/lib/lib.dom.d.ts:1939 |
| <a id="referrer"></a> `referrer?` | `string` | A string whose value is a same-origin URL, "about:client", or the empty string, to set request's referrer. | `BunFetchRequestInit.referrer` | node\_modules/typescript/lib/lib.dom.d.ts:1941 |
| <a id="referrerpolicy"></a> `referrerPolicy?` | `ReferrerPolicy` | A referrer policy to set request's referrerPolicy. | `BunFetchRequestInit.referrerPolicy` | node\_modules/typescript/lib/lib.dom.d.ts:1943 |
| <a id="retries"></a> `retries?` | `number` | Maximum number of retries before an error is thrown. | - | [src/networkUtils.mts:40](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L40) |
| <a id="retrydelay"></a> `retryDelay?` | `number` | Delay between retries; `onChangeRetryDelay` affects how it changes between retry iterations. | - | [src/networkUtils.mts:44](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L44) |
| <a id="s3"></a> `s3?` | `S3Options` | Override the default S3 options **Example** `const response = await fetch("s3://bucket/key", { s3: { accessKeyId: "AKIAIOSFODNN7EXAMPLE", secretAccessKey: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY", region: "us-east-1", } });` | `BunFetchRequestInit.s3` | node\_modules/bun-types/globals.d.ts:1979 |
| <a id="signal"></a> `signal?` | `null` \| `AbortSignal` | An AbortSignal to set request's signal. | `BunFetchRequestInit.signal` | node\_modules/typescript/lib/lib.dom.d.ts:1945 |
| <a id="timeout"></a> `timeout?` | `number` | Time until the `fetch` request times out; can alternatively be overridden by passing an `AbortSignal` value to the `options.signal` parameter member. | - | [src/networkUtils.mts:48](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L48) |
| <a id="tls"></a> `tls?` | `BunFetchRequestInitTLS` | Override the default TLS options | `BunFetchRequestInit.tls` | node\_modules/bun-types/globals.d.ts:1912 |
| <a id="unix"></a> `unix?` | `string` | Make the request over a Unix socket **Example** `const response = await fetch("http://example.com", { unix: "/path/to/socket" });` | `BunFetchRequestInit.unix` | node\_modules/bun-types/globals.d.ts:1989 |
| <a id="verbose"></a> `verbose?` | `boolean` | Log the raw HTTP request & response to stdout. This API may be removed in a future version of Bun without notice. This is a custom property that is not part of the Fetch API specification. It exists mostly as a debugging tool | `BunFetchRequestInit.verbose` | node\_modules/bun-types/globals.d.ts:1920 |
| <a id="window"></a> `window?` | `null` | Can only be null. Used to disassociate request from any Window. | `BunFetchRequestInit.window` | node\_modules/typescript/lib/lib.dom.d.ts:1947 |

***

### HttpsOptions

Defined in: [src/networkUtils.mts:51](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L51)

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="certificateauthoritypath"></a> `certificateAuthorityPath?` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.ca` option but only the path. | [src/networkUtils.mts:55](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L55) |
| <a id="certificatepath"></a> `certificatePath` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.cert` option but only the path. | [src/networkUtils.mts:59](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L59) |
| <a id="diffiehellmanparameterspath"></a> `diffieHellmanParametersPath?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.dhParamsFile` option. | [src/networkUtils.mts:63](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L63) |
| <a id="lowmemorymode"></a> `lowMemoryMode?` | `boolean` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.lowMemoryMode` option. | [src/networkUtils.mts:67](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L67) |
| <a id="passphrase"></a> `passphrase?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.passphrase` option. | [src/networkUtils.mts:71](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L71) |
| <a id="privatekeypath"></a> `privateKeyPath` | `string` \| `string`[] | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.key` option but only the path. | [src/networkUtils.mts:75](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L75) |
| <a id="servername"></a> `serverName?` | `string` | Maps to [`Bun.serve()`](https://bun.sh/docs/api/http#tls)'s `tls.serverName` option. | [src/networkUtils.mts:79](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L79) |

***

### ServerConfiguration

Defined in: [src/networkUtils.mts:82](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L82)

#### Extends

- `Pick`\<`Serve.Options`\<`undefined`\>, `"error"` \| `"hostname"` \| `"port"`\>

#### Properties

| Property | Type | Description | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| <a id="error"></a> `error?` | (`this`, `error`) => `void` \| `Promise`\<`void`\> \| `Response` \| `Promise`\<`Response`\> | Callback called when an error is thrown during request handling **Example** `error: (error) => { return new Response("Internal Server Error", { status: 500 }); }` | `Pick.error` | node\_modules/bun-types/serve.d.ts:698 |
| <a id="hostname"></a> `hostname?` | `"0.0.0.0"` \| `"127.0.0.1"` \| `"localhost"` \| `string` & `object` | What hostname should the server listen on? **Default** `"0.0.0.0" // listen on all interfaces` **Examples** `"127.0.0.1" // Only listen locally` `"remix.run" // Only listen on remix.run`` note: hostname should not include a {@link port} | `Pick.hostname` | node\_modules/bun-types/serve.d.ts:737 |
| <a id="httpsoptions-1"></a> `httpsOptions?` | [`HttpsOptions`](../wiki/#httpsoptions) | Options for customizing HTTPS functionality. | - | [src/networkUtils.mts:87](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L87) |
| <a id="onlogrequestbody"></a> `onLogRequestBody?` | (`request`, `response`) => `boolean` | Choose whether incoming request body contents should be logged | - | [src/networkUtils.mts:91](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L91) |
| <a id="port"></a> `port?` | `string` \| `number` | What port should the server listen on? **Default** `process.env.PORT || "3000"` | `Pick.port` | node\_modules/bun-types/serve.d.ts:743 |

## Functions

### fetchWithRetry()

> **fetchWithRetry**(`url`, `options`): `Promise`\<`Response`\>

Defined in: [src/networkUtils.mts:105](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L105)

`fetch` with auto-retry and auto-timeout support. Follows an exponential backoff strategy by
default starting with a delay of 1 second. Times out after 10 seconds by default. Client error
response codes (`400`s) and below bypass retries by default whereas server error response codes
(`500`s) do not; use option `onBypassRetry` to customize this behavior. Setting environment
variable `DEBUG` to a truthy value logs caught and ignored retry errors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `url` | `string` \| `Request` \| `URL` | URL from which to fetch data. |
| `options` | [`FetchRetryOptions`](../wiki/#fetchretryoptions) | Options object that combines `fetch`'s 2nd parameter with custom options. |

#### Returns

`Promise`\<`Response`\>

Data returned by `fetch`.

***

### startDevelopmentServer()

> **startDevelopmentServer**(`entrypointFunction`, `serverConfiguration`): `Promise`\<`Server`\<`undefined`\>\>

Defined in: [src/networkUtils.mts:200](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/networkUtils.mts#L200)

Start a development server with the provided entrypoint function; uses `Bun.serve()` as a web
server. The exact configuration options used are logged to the console if the `DEBUG` environment
variable is set to a truthy value. Optionally specify a configuration object to customize
functionality.
**NOTE:** multiple server instances can be started simultaneously with unique port values.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `entrypointFunction` | `NonNullable`\<`undefined` \| (`this`, `req`, `server`) => `MaybePromise`\<`Response`\> \| (`this`, `req`, `server`) => `MaybePromise`\<`Response`\> \| (`this`, `req`, `server`) => `MaybePromise`\<`undefined` \| `void` \| `Response`\> \| (`this`, `req`, `server`) => `MaybePromise`\<`undefined` \| `void` \| `Response`\>\> | The function used to start running the server. |
| `serverConfiguration` | [`ServerConfiguration`](../wiki/#serverconfiguration) | An optional configuration object. |

#### Returns

`Promise`\<`Server`\<`undefined`\>\>

`Promise` resolving to the return value of `Bun.serve()`.
