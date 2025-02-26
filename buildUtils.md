# buildUtils

## Interfaces

### BuildConfiguration

#### Extends

- `BuildConfig`

#### Properties

| Property | Type | Description | Overrides | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| `banner?` | `string` | Add a banner to the bundled code such as "use client"; | - | `BuildConfig.banner` | node\_modules/bun-types/bun.d.ts:1653 |
| `bytecode?` | `boolean` | Generate bytecode for the output. This can dramatically improve cold start times, but will make the final output larger and slightly increase memory usage. Bytecode is currently only supported for CommonJS (`format: "cjs"`). Must be `target: "bun"` **Default** `false` | - | `BuildConfig.bytecode` | node\_modules/bun-types/bun.d.ts:1649 |
| `conditions?` | `string` \| `string`[] | package.json `exports` conditions used when resolving imports Equivalent to `--conditions` in `bun build` or `bun run`. https://nodejs.org/api/packages.html#exports | - | `BuildConfig.conditions` | node\_modules/bun-types/bun.d.ts:1606 |
| `define?` | `Record`\<`string`, `string`\> | - | - | `BuildConfig.define` | node\_modules/bun-types/bun.d.ts:1595 |
| `drop?` | `string`[] | Drop function calls to matching property accesses. | - | `BuildConfig.drop` | node\_modules/bun-types/bun.d.ts:1671 |
| `emitDCEAnnotations?` | `boolean` | Force emitting @__PURE__ annotations even if minify.whitespace is true. | - | `BuildConfig.emitDCEAnnotations` | node\_modules/bun-types/bun.d.ts:1623 |
| `entrypoints` | `string`[] | - | - | `BuildConfig.entrypoints` | node\_modules/bun-types/bun.d.ts:1553 |
| `experimentalCss?` | `boolean` | **Experimental** Enable CSS support. | - | `BuildConfig.experimentalCss` | node\_modules/bun-types/bun.d.ts:1666 |
| `external?` | `string`[] | - | - | `BuildConfig.external` | node\_modules/bun-types/bun.d.ts:1592 |
| `footer?` | `string` | Add a footer to the bundled code such as a comment block like `// made with bun!` | - | `BuildConfig.footer` | node\_modules/bun-types/bun.d.ts:1659 |
| `format?` | `"esm"` \| `"cjs"` \| `"iife"` | Output module format. Top-level await is only supported for `"esm"`. Can be: - `"esm"` - `"cjs"` (**experimental**) - `"iife"` (**experimental**) **Default** `"esm"` | - | `BuildConfig.format` | node\_modules/bun-types/bun.d.ts:1566 |
| `ignoreDCEAnnotations?` | `boolean` | Ignore dead code elimination/tree-shaking annotations such as @__PURE__ and package.json "sideEffects" fields. This should only be used as a temporary workaround for incorrect annotations in libraries. | - | `BuildConfig.ignoreDCEAnnotations` | node\_modules/bun-types/bun.d.ts:1619 |
| `loader?` | `object` | - | - | `BuildConfig.loader` | node\_modules/bun-types/bun.d.ts:1597 |
| `minify?` | `boolean` \| \{`identifiers`: `boolean`;`syntax`: `boolean`;`whitespace`: `boolean`; \} | - | - | `BuildConfig.minify` | node\_modules/bun-types/bun.d.ts:1607 |
| `naming?` | `string` \| \{`asset`: `string`;`chunk`: `string`;`entry`: `string`; \} | - | - | `BuildConfig.naming` | node\_modules/bun-types/bun.d.ts:1581 |
| `outdir` | `string` | Output directory. | `BuildConfig.outdir` | - | [src/buildUtils.mts:30](https://github.com/mangs/bun-utils/blob/9e4fe4b5618d1593eb0ba4dfedb91461711b7db4/src/buildUtils.mts#L30) |
| `packages?` | `"bundle"` \| `"external"` | - | - | `BuildConfig.packages` | node\_modules/bun-types/bun.d.ts:1593 |
| `plugins?` | `BunPlugin`[] | - | - | `BuildConfig.plugins` | node\_modules/bun-types/bun.d.ts:1590 |
| `publicPath?` | `string` | - | - | `BuildConfig.publicPath` | node\_modules/bun-types/bun.d.ts:1594 |
| `root?` | `string` | - | - | `BuildConfig.root` | node\_modules/bun-types/bun.d.ts:1588 |
| `sourcemap?` | `"external"` \| `"none"` \| `"linked"` \| `"inline"` | - | - | `BuildConfig.sourcemap` | node\_modules/bun-types/bun.d.ts:1598 |
| `splitting?` | `boolean` | - | - | `BuildConfig.splitting` | node\_modules/bun-types/bun.d.ts:1589 |
| `target?` | `Target` | - | - | `BuildConfig.target` | node\_modules/bun-types/bun.d.ts:1555 |

***

### BuildOutput

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| `logs` | (`BuildMessage` \| `ResolveMessage`)[] | node\_modules/bun-types/bun.d.ts:1905 |
| `outputs` | `BuildArtifact`[] | node\_modules/bun-types/bun.d.ts:1903 |
| `success` | `boolean` | node\_modules/bun-types/bun.d.ts:1904 |

## Functions

### buildAndShowMetadata()

> **buildAndShowMetadata**(`buildConfiguration`, `muteMetadata`): `Promise`\<`0` \| `1`\>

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

#### Defined in

[src/buildUtils.mts:52](https://github.com/mangs/bun-utils/blob/9e4fe4b5618d1593eb0ba4dfedb91461711b7db4/src/buildUtils.mts#L52)

***

### printBuildMetadata()

> **printBuildMetadata**(`buildOutput`, `buildOutputDirectory`): `void`

Format and print to the command line the provided build metadata.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `buildOutput` | [`BuildOutput`](../wiki/buildUtils#buildoutput) | The return value of [`Bun.build()`](https://bun.sh/docs/bundler). |
| `buildOutputDirectory` | `string` | The output directory when building. |

#### Returns

`void`

#### Defined in

[src/buildUtils.mts:81](https://github.com/mangs/bun-utils/blob/9e4fe4b5618d1593eb0ba4dfedb91461711b7db4/src/buildUtils.mts#L81)
