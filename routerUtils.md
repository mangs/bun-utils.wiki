# routerUtils

## Classes

### Router

Defined in: [src/routerUtils.mts:51](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L51)

Simple router that handles both eager- and lazy-loaded route handlers to keep your bundle sizes
small. Both default and named module exports are supported with a concise syntax. Appends
`Server-Timing` values for route loading duration to the request headers; can be disabled via the
constructor.

Path matches follow glob rules by using `Bun.Glob`; see the
[documentation for `Bun.Glob`](https://bun.sh/docs/api/glob) for details.

#### Example

```ts
import { Router } from '@mangs/bun-utils/router';

const router = new Router();
router
  .get('/*', { default: () => import('./routes/pageRoute.mts') })                  // Lazy-loaded, default module export route handler
  .post('/submit', { submitRoute: () => import('./routes/submitRoute.mts') })      // Lazy-loaded, named module export route handler
  .get('/**', () => new Response('404 page', { status: 404 }))                     // Eagerly-loaded route handler
  .all('/**', () => new Response('', { headers: { allow: 'GET' }, status: 405 })); // Eagerly-loaded route handler
```

#### Constructors

##### new Router()

> **new Router**(`usesServerTiming`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:66](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L66)

Constructor that creates an empty array for route definitions.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `usesServerTiming` | `boolean` | `true` | Boolean indicating if `Server-Timing` headers are appended to the request object. |

###### Returns

[`Router`](../wiki/routerUtils#router)

#### Methods

##### all()

> **all**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:110](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L110)

Register a route handler that matches all HTTP request methods.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.all('/**', () => new Response('', { headers: { allow: 'GET' }, status: 405 }));
```

##### delete()

> **delete**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:124](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L124)

Register a route handler that matches the `DELETE` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.delete('/item', { deleteItemRoute: () => import('./routes/deleteItemRoute.mts') })
```

##### get()

> **get**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:138](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L138)

Register a route handler that matches the `GET` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.get('/*', { pageRoute: () => import('./routes/pageRoute.mts') })
```

##### getOrHead()

> **getOrHead**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:152](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L152)

Register a route handler that matches the `GET` or `HEAD` HTTP request methods.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.getOrHead('/*', { pageRoute: () => import('./routes/pageRoute.mts') })
```

##### handleRequest()

> **handleRequest**(`request`): `Promise`\<`Response`\>

Defined in: [src/routerUtils.mts:161](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L161)

Handles the incoming request after all route definitions have been made.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | `Request` | The `Request` object for the incoming request. |

###### Returns

`Promise`\<`Response`\>

A `Response` object to build the response sent to the requester.

##### head()

> **head**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:211](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L211)

Register a route handler that matches the `HEAD` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.head('/*', { pageRoute: () => import('./routes/pageRoute.mts') })
```

##### options()

> **options**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:225](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L225)

Register a route handler that matches the `OPTIONS` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.options('/item', { deleteItemRoute: () => import('./routes/deleteItemRoute.mts') })
```

##### patch()

> **patch**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:239](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L239)

Register a route handler that matches the `PATCH` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.patch('/item', { patchItemRoute: () => import('./routes/patchItemRoute.mts') })
```

##### post()

> **post**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:253](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L253)

Register a route handler that matches the `POST` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.post('/item', { postItemRoute: () => import('./routes/postItemRoute.mts') })
```

##### put()

> **put**(`path`, `routeHandler`): [`Router`](../wiki/routerUtils#router)

Defined in: [src/routerUtils.mts:267](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L267)

Register a route handler that matches the `PUT` HTTP request method.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | A path-like string that will be used to match against the incoming request's path. |
| `routeHandler` | [`RouteHandler`](../wiki/routerUtils#routehandler) | The function that will execute if this route handler is matched. Eagerly-loaded route handlers pass functions in directly; lazy-loaded ones pass in an object whose key corresponds to a module's named export or `'default'` for default export. |

###### Returns

[`Router`](../wiki/routerUtils#router)

A reference to the instantiated instance (`this`) so route handler definitions can be chained.

###### Example

```ts
router.put('/item', { putItemRoute: () => import('./routes/putItemRoute.mts') })
```

## Type Aliases

### HttpRequestMethod

> **HttpRequestMethod**: *typeof* [`httpRequestMethods`](../wiki/routerUtils#httprequestmethods)\[`number`\]

Defined in: [src/routerUtils.mts:8](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L8)

***

### RouteEntry

> **RouteEntry**: `Parameters`\<`InstanceType`\<*typeof* [`Router`](../wiki/routerUtils#router)\>\[`"get"`\]\>

Defined in: [src/routerUtils.mts:12](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L12)

***

### RouteHandler

> **RouteHandler**: [`RouteHandlerFunction`](../wiki/routerUtils#routehandlerfunction) \| [`RouteHandlerLazyLoaded`](../wiki/routerUtils#routehandlerlazyloaded)

Defined in: [src/routerUtils.mts:11](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L11)

***

### RouteHandlerFunction()

> **RouteHandlerFunction**: (`request`) => `Promise`\<`Response`\> \| `Response`

Defined in: [src/routerUtils.mts:9](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L9)

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | `Request` |

#### Returns

`Promise`\<`Response`\> \| `Response`

***

### RouteHandlerLazyLoaded

> **RouteHandlerLazyLoaded**: `Record`\<`string`, () => `Promise`\<`Record`\<`string`, [`RouteHandlerFunction`](../wiki/routerUtils#routehandlerfunction)\>\>\>

Defined in: [src/routerUtils.mts:10](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L10)

***

### Routes

> **Routes**: \[[`HttpRequestMethod`](../wiki/routerUtils#httprequestmethod), [`RouteEntry`](../wiki/routerUtils#routeentry)\][]

Defined in: [src/routerUtils.mts:13](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L13)

## Variables

### httpRequestMethods

> `const` **httpRequestMethods**: readonly \[`"ALL"`, `"DELETE"`, `"GET"`, `"HEAD"`, `"OPTIONS"`, `"PATCH"`, `"POST"`, `"PUT"`\]

Defined in: [src/routerUtils.mts:16](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/routerUtils.mts#L16)
