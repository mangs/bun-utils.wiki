# buildUtils

## Interfaces

### BuildConfiguration

Defined in: [src/buildUtils.mts:22](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/buildUtils.mts#L22)

#### Extends

- `BuildConfig`

#### Properties

| Property | Type | Description | Overrides | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="banner"></a> `banner?` | `string` | Add a banner to the bundled code such as "use client"; | - | `BuildConfig.banner` | node\_modules/bun-types/bun.d.ts:1653 |
| <a id="bytecode"></a> `bytecode?` | `boolean` | Generate bytecode for the output. This can dramatically improve cold start times, but will make the final output larger and slightly increase memory usage. Bytecode is currently only supported for CommonJS (`format: "cjs"`). Must be `target: "bun"` **Default** `false` | - | `BuildConfig.bytecode` | node\_modules/bun-types/bun.d.ts:1649 |
| <a id="conditions"></a> `conditions?` | `string` \| `string`[] | package.json `exports` conditions used when resolving imports Equivalent to `--conditions` in `bun build` or `bun run`. https://nodejs.org/api/packages.html#exports | - | `BuildConfig.conditions` | node\_modules/bun-types/bun.d.ts:1606 |
| <a id="define"></a> `define?` | `Record`\<`string`, `string`\> | - | - | `BuildConfig.define` | node\_modules/bun-types/bun.d.ts:1595 |
| <a id="drop"></a> `drop?` | `string`[] | Drop function calls to matching property accesses. | - | `BuildConfig.drop` | node\_modules/bun-types/bun.d.ts:1671 |
| <a id="emitdceannotations"></a> `emitDCEAnnotations?` | `boolean` | Force emitting @__PURE__ annotations even if minify.whitespace is true. | - | `BuildConfig.emitDCEAnnotations` | node\_modules/bun-types/bun.d.ts:1623 |
| <a id="entrypoints"></a> `entrypoints` | `string`[] | - | - | `BuildConfig.entrypoints` | node\_modules/bun-types/bun.d.ts:1553 |
| <a id="experimentalcss"></a> `experimentalCss?` | `boolean` | **Experimental** Enable CSS support. | - | `BuildConfig.experimentalCss` | node\_modules/bun-types/bun.d.ts:1666 |
| <a id="external"></a> `external?` | `string`[] | - | - | `BuildConfig.external` | node\_modules/bun-types/bun.d.ts:1592 |
| <a id="footer"></a> `footer?` | `string` | Add a footer to the bundled code such as a comment block like `// made with bun!` | - | `BuildConfig.footer` | node\_modules/bun-types/bun.d.ts:1659 |
| <a id="format"></a> `format?` | `"esm"` \| `"cjs"` \| `"iife"` | Output module format. Top-level await is only supported for `"esm"`. Can be: - `"esm"` - `"cjs"` (**experimental**) - `"iife"` (**experimental**) **Default** `"esm"` | - | `BuildConfig.format` | node\_modules/bun-types/bun.d.ts:1566 |
| <a id="ignoredceannotations"></a> `ignoreDCEAnnotations?` | `boolean` | Ignore dead code elimination/tree-shaking annotations such as @__PURE__ and package.json "sideEffects" fields. This should only be used as a temporary workaround for incorrect annotations in libraries. | - | `BuildConfig.ignoreDCEAnnotations` | node\_modules/bun-types/bun.d.ts:1619 |
| <a id="loader"></a> `loader?` | `object` | - | - | `BuildConfig.loader` | node\_modules/bun-types/bun.d.ts:1597 |
| <a id="minify"></a> `minify?` | `boolean` \| \{ `identifiers`: `boolean`; `syntax`: `boolean`; `whitespace`: `boolean`; \} | - | - | `BuildConfig.minify` | node\_modules/bun-types/bun.d.ts:1607 |
| <a id="naming"></a> `naming?` | `string` \| \{ `asset`: `string`; `chunk`: `string`; `entry`: `string`; \} | - | - | `BuildConfig.naming` | node\_modules/bun-types/bun.d.ts:1581 |
| <a id="outdir"></a> `outdir` | `string` | Output directory. | `BuildConfig.outdir` | - | [src/buildUtils.mts:26](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/buildUtils.mts#L26) |
| <a id="packages"></a> `packages?` | `"bundle"` \| `"external"` | - | - | `BuildConfig.packages` | node\_modules/bun-types/bun.d.ts:1593 |
| <a id="plugins"></a> `plugins?` | `BunPlugin`[] | - | - | `BuildConfig.plugins` | node\_modules/bun-types/bun.d.ts:1590 |
| <a id="publicpath"></a> `publicPath?` | `string` | - | - | `BuildConfig.publicPath` | node\_modules/bun-types/bun.d.ts:1594 |
| <a id="root"></a> `root?` | `string` | - | - | `BuildConfig.root` | node\_modules/bun-types/bun.d.ts:1588 |
| <a id="sourcemap"></a> `sourcemap?` | `"external"` \| `"none"` \| `"linked"` \| `"inline"` | - | - | `BuildConfig.sourcemap` | node\_modules/bun-types/bun.d.ts:1598 |
| <a id="splitting"></a> `splitting?` | `boolean` | - | - | `BuildConfig.splitting` | node\_modules/bun-types/bun.d.ts:1589 |
| <a id="target"></a> `target?` | `Target` | - | - | `BuildConfig.target` | node\_modules/bun-types/bun.d.ts:1555 |

***

### BuildOutput

Defined in: node\_modules/bun-types/bun.d.ts:1902

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| <a id="logs"></a> `logs` | (`BuildMessage` \| `ResolveMessage`)[] | node\_modules/bun-types/bun.d.ts:1905 |
| <a id="outputs"></a> `outputs` | `BuildArtifact`[] | node\_modules/bun-types/bun.d.ts:1903 |
| <a id="success"></a> `success` | `boolean` | node\_modules/bun-types/bun.d.ts:1904 |

## Functions

### buildAndShowMetadata()

> **buildAndShowMetadata**(`buildConfiguration`, `muteMetadata`): `Promise`\<`0` \| `1`\>

Defined in: [src/buildUtils.mts:48](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/buildUtils.mts#L48)

Build code using `Bun.build()` and a provided build configuration object.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `buildConfiguration` | [`BuildConfiguration`](../wiki/buildUtils#buildconfiguration) | `undefined` | Configuration object used to build the code. |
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

### printBuildMetadata()

> **printBuildMetadata**(`buildOutput`, `buildOutputDirectory`): `void`

Defined in: [src/buildUtils.mts:77](https://github.com/mangs/bun-utils/blob/647d36ae898132bf17c45096b0cc143c429e9fec/src/buildUtils.mts#L77)

Format and print to the command line the provided build metadata.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `buildOutput` | [`BuildOutput`](../wiki/buildUtils#buildoutput) | The return value of [`Bun.build()`](https://bun.sh/docs/bundler). |
| `buildOutputDirectory` | `string` | The output directory when building. |

#### Returns

`void`
