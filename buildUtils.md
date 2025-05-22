# buildUtils

## Bundler

### BuildOutput

Defined in: node\_modules/bun-types/bun.d.ts:2557

The output of a build

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| <a id="logs"></a> `logs` | (`BuildMessage` \| `ResolveMessage`)[] | node\_modules/bun-types/bun.d.ts:2560 |
| <a id="outputs"></a> `outputs` | `BuildArtifact`[] | node\_modules/bun-types/bun.d.ts:2558 |
| <a id="success"></a> `success` | `boolean` | node\_modules/bun-types/bun.d.ts:2559 |

## Other

### buildAndShowMetadata()

> **buildAndShowMetadata**(`buildConfiguration`, `muteMetadata`): `Promise`\<`0` \| `1`\>

Defined in: [src/buildUtils.mts:48](https://github.com/mangs/bun-utils/blob/fa3faa11db7a95bcf98000e6b7691ae5103312ce/src/buildUtils.mts#L48)

Build code using `Bun.build()` and a provided build configuration object.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `buildConfiguration` | [`BuildConfiguration`](../wiki/#buildconfiguration) | `undefined` | Configuration object used to build the code. |
| `muteMetadata` | `boolean` | `false` | Boolean determining whether or not to print build metadata to the console. |

#### Returns

`Promise`\<`0` \| `1`\>

Number corresponding to the desired process exit code.

#### Example

```ts
import { buildAndShowMetadata } from '@mangs/bun-utils/build';
import type { BuildConfiguration } from '@mangs/bun-utils/build';

const buildConfiguration = {
  entrypoints: ['./src/index.mts'],
  minify: true,
  outdir: './dist',
} satisfies BuildConfiguration;
process.exitCode = await buildAndShowMetadata(buildConfiguration);
```

***

### BuildConfiguration

Defined in: [src/buildUtils.mts:22](https://github.com/mangs/bun-utils/blob/fa3faa11db7a95bcf98000e6b7691ae5103312ce/src/buildUtils.mts#L22)

#### Extends

- `BuildConfig`

#### Properties

| Property | Type | Description | Overrides | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="banner"></a> `banner?` | `string` | Add a banner to the bundled code such as "use client"; | - | `BuildConfig.banner` | node\_modules/bun-types/bun.d.ts:2279 |
| <a id="bytecode"></a> `bytecode?` | `boolean` | Generate bytecode for the output. This can dramatically improve cold start times, but will make the final output larger and slightly increase memory usage. Bytecode is currently only supported for CommonJS (`format: "cjs"`). Must be `target: "bun"` **Default** `false` | - | `BuildConfig.bytecode` | node\_modules/bun-types/bun.d.ts:2274 |
| <a id="conditions"></a> `conditions?` | `string` \| `string`[] | package.json `exports` conditions used when resolving imports Equivalent to `--conditions` in `bun build` or `bun run`. https://nodejs.org/api/packages.html#exports | - | `BuildConfig.conditions` | node\_modules/bun-types/bun.d.ts:2199 |
| <a id="define"></a> `define?` | `Record`\<`string`, `string`\> | - | - | `BuildConfig.define` | node\_modules/bun-types/bun.d.ts:2169 |
| <a id="drop"></a> `drop?` | `string`[] | Drop function calls to matching property accesses. | - | `BuildConfig.drop` | node\_modules/bun-types/bun.d.ts:2291 |
| <a id="emitdceannotations"></a> `emitDCEAnnotations?` | `boolean` | Force emitting @__PURE__ annotations even if minify.whitespace is true. | - | `BuildConfig.emitDCEAnnotations` | node\_modules/bun-types/bun.d.ts:2247 |
| <a id="entrypoints"></a> `entrypoints` | `string`[] | - | - | `BuildConfig.entrypoints` | node\_modules/bun-types/bun.d.ts:2124 |
| <a id="env"></a> `env?` | `"inline"` \| `"disable"` \| `` `${string}*` `` | Controls how environment variables are handled during bundling. Can be one of: - `"inline"`: Injects environment variables into the bundled output by converting `process.env.FOO` references to string literals containing the actual environment variable values - `"disable"`: Disables environment variable injection entirely - A string ending in `*`: Inlines environment variables that match the given prefix. For example, `"MY_PUBLIC_*"` will only include env vars starting with "MY_PUBLIC_" **Example** `Bun.build({ env: "MY_PUBLIC_*", entrypoints: ["src/index.ts"], })` | - | `BuildConfig.env` | node\_modules/bun-types/bun.d.ts:2219 |
| <a id="external"></a> `external?` | `string`[] | - | - | `BuildConfig.external` | node\_modules/bun-types/bun.d.ts:2166 |
| <a id="footer"></a> `footer?` | `string` | Add a footer to the bundled code such as a comment block like `// made with bun!` | - | `BuildConfig.footer` | node\_modules/bun-types/bun.d.ts:2286 |
| <a id="format"></a> `format?` | `"esm"` \| `"cjs"` \| `"iife"` | Output module format. Top-level await is only supported for `"esm"`. Can be: - `"esm"` - `"cjs"` (**experimental**) - `"iife"` (**experimental**) **Default** `"esm"` | - | `BuildConfig.format` | node\_modules/bun-types/bun.d.ts:2140 |
| <a id="ignoredceannotations"></a> `ignoreDCEAnnotations?` | `boolean` | Ignore dead code elimination/tree-shaking annotations such as @__PURE__ and package.json "sideEffects" fields. This should only be used as a temporary workaround for incorrect annotations in libraries. | - | `BuildConfig.ignoreDCEAnnotations` | node\_modules/bun-types/bun.d.ts:2242 |
| <a id="loader"></a> `loader?` | `object` | - | - | `BuildConfig.loader` | node\_modules/bun-types/bun.d.ts:2171 |
| <a id="minify"></a> `minify?` | `boolean` \| \{ `identifiers?`: `boolean`; `syntax?`: `boolean`; `whitespace?`: `boolean`; \} | Whether to enable minification. Use `true`/`false` to enable/disable all minification options. Alternatively, you can pass an object for granular control over certain minifications. **Default** `false` | - | `BuildConfig.minify` | node\_modules/bun-types/bun.d.ts:2229 |
| <a id="naming"></a> `naming?` | `string` \| \{ `asset?`: `string`; `chunk?`: `string`; `entry?`: `string`; \} | - | - | `BuildConfig.naming` | node\_modules/bun-types/bun.d.ts:2155 |
| <a id="outdir"></a> `outdir` | `string` | Output directory. | `BuildConfig.outdir` | - | [src/buildUtils.mts:26](https://github.com/mangs/bun-utils/blob/fa3faa11db7a95bcf98000e6b7691ae5103312ce/src/buildUtils.mts#L26) |
| <a id="packages"></a> `packages?` | `"external"` \| `"bundle"` | - | - | `BuildConfig.packages` | node\_modules/bun-types/bun.d.ts:2167 |
| <a id="plugins"></a> `plugins?` | `BunPlugin`[] | - | - | `BuildConfig.plugins` | node\_modules/bun-types/bun.d.ts:2164 |
| <a id="publicpath"></a> `publicPath?` | `string` | - | - | `BuildConfig.publicPath` | node\_modules/bun-types/bun.d.ts:2168 |
| <a id="root"></a> `root?` | `string` | - | - | `BuildConfig.root` | node\_modules/bun-types/bun.d.ts:2162 |
| <a id="sourcemap"></a> `sourcemap?` | `boolean` \| `"external"` \| `"none"` \| `"linked"` \| `"inline"` | Specifies if and how to generate source maps. - `"none"` - No source maps are generated - `"linked"` - A separate `*.ext.map` file is generated alongside each `*.ext` file. A `//# sourceMappingURL` comment is added to the output file to link the two. Requires `outdir` to be set. - `"inline"` - an inline source map is appended to the output file. - `"external"` - Generate a separate source map file for each input file. No `//# sourceMappingURL` comment is added to the output file. `true` and `false` are aliases for `"inline"` and `"none"`, respectively. **Default** `"none"` **See** - [outdir](../wiki/#outdir) required for `"linked"` maps - [publicPath](../wiki/#publicpath) to customize the base url of linked source maps | - | `BuildConfig.sourcemap` | node\_modules/bun-types/bun.d.ts:2190 |
| <a id="splitting"></a> `splitting?` | `boolean` | - | - | `BuildConfig.splitting` | node\_modules/bun-types/bun.d.ts:2163 |
| <a id="target"></a> `target?` | `Target` | **Default** `"browser"` | - | `BuildConfig.target` | node\_modules/bun-types/bun.d.ts:2129 |
| <a id="throw"></a> `throw?` | `boolean` | When set to `true`, the returned promise rejects with an AggregateError when a build failure happens. When set to `false`, the `success` property of the returned object will be `false` when a build failure happens. This defaults to `true`. | - | `BuildConfig.throw` | node\_modules/bun-types/bun.d.ts:2298 |

***

### printBuildMetadata()

> **printBuildMetadata**(`buildOutput`, `buildOutputDirectory`): `void`

Defined in: [src/buildUtils.mts:76](https://github.com/mangs/bun-utils/blob/fa3faa11db7a95bcf98000e6b7691ae5103312ce/src/buildUtils.mts#L76)

Format and print to the command line the provided build metadata.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `buildOutput` | [`BuildOutput`](../wiki/#buildoutput) | The return value of [`Bun.build()`](https://bun.sh/docs/bundler). |
| `buildOutputDirectory` | `string` | The output directory when building. |

#### Returns

`void`
