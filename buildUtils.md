# buildUtils

## Bundler

### BuildOutput

Defined in: node\_modules/bun-types/bun.d.ts:3615

The output of a build

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="logs"></a> `logs` | (`BuildMessage` \| `ResolveMessage`)[] | - | node\_modules/bun-types/bun.d.ts:3618 |
| <a id="metafile-1"></a> `metafile?` | `BuildMetafile` | Metadata about the build including inputs, outputs, and their relationships. Only present when [BuildConfig.metafile](../wiki/#metafile) is `true`. The metafile contains detailed information about: - **inputs**: All source files that were bundled, their byte sizes, imports, and format - **outputs**: All generated output files, their byte sizes, which inputs contributed to each output, imports between chunks, and exports This can be used for: - Bundle size analysis and visualization - Detecting unused code or dependencies - Understanding the dependency graph - Integration with bundle analyzer tools **Example** `const result = await Bun.build({ entrypoints: ['./src/index.ts'], outdir: './dist', metafile: true, }); if (result.metafile) { // Analyze input files for (const [path, input] of Object.entries(result.metafile.inputs)) { console.log(`${path}: ${input.bytes} bytes, ${input.imports.length} imports`); } // Analyze output files for (const [path, output] of Object.entries(result.metafile.outputs)) { console.log(`${path}: ${output.bytes} bytes`); for (const [inputPath, info] of Object.entries(output.inputs)) { console.log(` - ${inputPath}: ${info.bytesInOutput} bytes`); } } // Write to disk for external analysis tools await Bun.write('./dist/meta.json', JSON.stringify(result.metafile)); }` | node\_modules/bun-types/bun.d.ts:3661 |
| <a id="outputs"></a> `outputs` | `BuildArtifact`[] | - | node\_modules/bun-types/bun.d.ts:3616 |
| <a id="success"></a> `success` | `boolean` | - | node\_modules/bun-types/bun.d.ts:3617 |

## Other

### buildAndShowMetadata()

> **buildAndShowMetadata**(`buildConfiguration`, `muteMetadata`): `Promise`\<`0` \| `1`\>

Defined in: [src/buildUtils.mts:48](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/buildUtils.mts#L48)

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

Defined in: [src/buildUtils.mts:22](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/buildUtils.mts#L22)

#### Extends

- `BuildConfig`

#### Properties

| Property | Type | Description | Overrides | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="allowunresolved"></a> `allowUnresolved?` | `string`[] | Control whether dynamic `import()`, `require()`, or `require.resolve()` specifiers (non-literal arguments like `` `./locales/${lang}.json` ``) are allowed to pass through to runtime without being bundled. - `["*"]` (default) — allow all dynamic specifiers - `[]` — fail the build on any dynamic specifier - `["./locales/*.json", ...]` — allow only specifiers whose static template parts match one of these glob patterns Add `""` to the list to allow fully opaque specifiers like `import(fn())`. **Default** `["*"]` | - | `BuildConfig.allowUnresolved` | node\_modules/bun-types/bun.d.ts:2677 |
| <a id="banner"></a> `banner?` | `string` | Add a banner to the bundled code such as "use client"; | - | `BuildConfig.banner` | node\_modules/bun-types/bun.d.ts:2794 |
| <a id="bytecode"></a> `bytecode?` | `boolean` | Generate bytecode for the output. This can dramatically improve cold start times, but will make the final output larger and slightly increase memory usage. - CommonJS: works with or without `compile: true` - ESM: requires `compile: true` Without an explicit `format`, defaults to CommonJS. Must be `target: "bun"` **Default** `false` | - | `BuildConfig.bytecode` | node\_modules/bun-types/bun.d.ts:2789 |
| <a id="compile"></a> `compile?` | `boolean` \| `CompileTarget` \| `CompileBuildOptions` | Create a standalone executable or self-contained HTML. When `true`, creates an executable for the current platform. When a target string, creates an executable for that platform. When used with `target: "browser"`, produces self-contained HTML files with all scripts, styles, and assets inlined. All `<script>` tags become inline `<script>` with bundled code, all `<link rel="stylesheet">` tags become inline `<style>` tags, and all asset references become `data:` URIs. All entrypoints must be HTML files. Cannot be used with `splitting`. **Example** `// Create executable for current platform await Bun.build({ entrypoints: ['./app.js'], compile: { target: 'linux-x64', }, outfile: './my-app' }); // Cross-compile for Linux x64 await Bun.build({ entrypoints: ['./app.js'], compile: 'linux-x64', outfile: './my-app' }); // Produce self-contained HTML await Bun.build({ entrypoints: ['./index.html'], target: 'browser', compile: true, });` | - | `BuildConfig.compile` | node\_modules/bun-types/bun.d.ts:3019 |
| <a id="conditions"></a> `conditions?` | `string` \| `string`[] | package.json `exports` conditions used when resolving imports Equivalent to `--conditions` in `bun build` or `bun run`. https://nodejs.org/api/packages.html#exports | - | `BuildConfig.conditions` | node\_modules/bun-types/bun.d.ts:2710 |
| <a id="define"></a> `define?` | `Record`\<`string`, `string`\> | - | - | `BuildConfig.define` | node\_modules/bun-types/bun.d.ts:2680 |
| <a id="drop"></a> `drop?` | `string`[] | Drop function calls to matching property accesses. | - | `BuildConfig.drop` | node\_modules/bun-types/bun.d.ts:2806 |
| <a id="emitdceannotations"></a> `emitDCEAnnotations?` | `boolean` | Force emitting @__PURE__ annotations even if minify.whitespace is true. | - | `BuildConfig.emitDCEAnnotations` | node\_modules/bun-types/bun.d.ts:2759 |
| <a id="entrypoints"></a> `entrypoints` | `string`[] | List of entrypoints, usually file paths | - | `BuildConfig.entrypoints` | node\_modules/bun-types/bun.d.ts:2621 |
| <a id="env"></a> `env?` | `"disable"` \| `` `${string}*` `` \| `"inline"` | Controls how environment variables are handled during bundling. Can be one of: - `"inline"`: Injects environment variables into the bundled output by converting `process.env.FOO` references to string literals containing the actual environment variable values - `"disable"`: Disables environment variable injection entirely - A string ending in `*`: Inlines environment variables that match the given prefix. For example, `"MY_PUBLIC_*"` will only include env vars starting with "MY_PUBLIC_" **Example** `Bun.build({ env: "MY_PUBLIC_*", entrypoints: ["src/index.ts"], })` | - | `BuildConfig.env` | node\_modules/bun-types/bun.d.ts:2730 |
| <a id="external"></a> `external?` | `string`[] | - | - | `BuildConfig.external` | node\_modules/bun-types/bun.d.ts:2662 |
| <a id="features"></a> `features?` | `string`[] | Enable feature flags for dead-code elimination via `import { feature } from "bun:bundle"`. When `feature("FLAG_NAME")` is called, it returns `true` if FLAG_NAME is in this array, or `false` otherwise. This enables static dead-code elimination at bundle time. Equivalent to the CLI `--feature` flag. **Example** `await Bun.build({ entrypoints: ['./src/index.ts'], features: ['FEATURE_A', 'FEATURE_B'], });` | - | `BuildConfig.features` | node\_modules/bun-types/bun.d.ts:2824 |
| <a id="files"></a> `files?` | `Record`\<`string`, `string` \| `Blob` \| `ArrayBufferLike` \| `TypedArray`\<`ArrayBufferLike`\>\> | A map of file paths to their contents for in-memory bundling. This allows you to bundle virtual files that don't exist on disk, or override the contents of files that do exist on disk. The keys are file paths (which should match how they're imported) and the values are the file contents. File contents can be provided as: - `string` - The source code as a string - `Blob` - A Blob containing the source code - `NodeJS.TypedArray` - A typed array (e.g., `Uint8Array`) containing the source code - `ArrayBufferLike` - An ArrayBuffer containing the source code **Examples** `// Bundle entirely from memory (no files on disk needed) await Bun.build({ entrypoints: ["/app/index.ts"], files: { "/app/index.ts": ` import { helper } from "./helper.ts"; console.log(helper()); `, "/app/helper.ts": ` export function helper() { return "Hello from memory!"; } `, }, });` `// Override a file on disk with in-memory contents await Bun.build({ entrypoints: ["./src/index.ts"], files: { // This will be used instead of the actual ./src/config.ts file "./src/config.ts": `export const API_URL = "https://production.api.com";`, }, });` `// Mix disk files with in-memory files // Entry point is on disk, but imports a virtual file await Bun.build({ entrypoints: ["./src/index.ts"], // Real file on disk files: { // Virtual file that ./src/index.ts can import via "./generated.ts" "./src/generated.ts": `export const BUILD_TIME = ${Date.now()};`, }, });` | - | `BuildConfig.files` | node\_modules/bun-types/bun.d.ts:2945 |
| <a id="footer"></a> `footer?` | `string` | Add a footer to the bundled code such as a comment block like `// made with bun!` | - | `BuildConfig.footer` | node\_modules/bun-types/bun.d.ts:2801 |
| <a id="format"></a> `format?` | `"esm"` \| `"cjs"` \| `"iife"` | Output module format. Top-level await is only supported for `"esm"`. Can be: - `"esm"` - `"cjs"` (**experimental**) - `"iife"` (**experimental**) **Default** `"esm"` | - | `BuildConfig.format` | node\_modules/bun-types/bun.d.ts:2638 |
| <a id="ignoredceannotations"></a> `ignoreDCEAnnotations?` | `boolean` | Ignore dead code elimination/tree-shaking annotations such as @__PURE__ and package.json "sideEffects" fields. This should only be used as a temporary workaround for incorrect annotations in libraries. | - | `BuildConfig.ignoreDCEAnnotations` | node\_modules/bun-types/bun.d.ts:2754 |
| <a id="jsx"></a> `jsx?` | `object` | JSX configuration options | - | `BuildConfig.jsx` | node\_modules/bun-types/bun.d.ts:2869 |
| `jsx.development?` | `boolean` | - | - | - | node\_modules/bun-types/bun.d.ts:2875 |
| `jsx.factory?` | `string` | - | - | - | node\_modules/bun-types/bun.d.ts:2872 |
| `jsx.fragment?` | `string` | - | - | - | node\_modules/bun-types/bun.d.ts:2873 |
| `jsx.importSource?` | `string` | - | - | - | node\_modules/bun-types/bun.d.ts:2871 |
| `jsx.runtime?` | `"automatic"` \| `"classic"` | - | - | - | node\_modules/bun-types/bun.d.ts:2870 |
| `jsx.sideEffects?` | `boolean` | - | - | - | node\_modules/bun-types/bun.d.ts:2874 |
| <a id="loader"></a> `loader?` | `object` | - | - | `BuildConfig.loader` | node\_modules/bun-types/bun.d.ts:2682 |
| <a id="metafile"></a> `metafile?` | `boolean` | Generate a JSON file containing metadata about the build. The metafile contains information about inputs, outputs, imports, and exports which can be used for bundle analysis, visualization, or integration with other tools. When `true`, the metafile JSON string is included in the [BuildOutput.metafile](../wiki/#metafile-1) property. **Default** `false` **Example** `const result = await Bun.build({ entrypoints: ['./src/index.ts'], outdir: './dist', metafile: true, }); // Write metafile to disk for analysis if (result.metafile) { await Bun.write('./dist/meta.json', result.metafile); } // Parse and analyze the metafile const meta = JSON.parse(result.metafile!); console.log('Input files:', Object.keys(meta.inputs)); console.log('Output files:', Object.keys(meta.outputs));` | - | `BuildConfig.metafile` | node\_modules/bun-types/bun.d.ts:2977 |
| <a id="minify"></a> `minify?` | `boolean` \| \{ `identifiers?`: `boolean`; `keepNames?`: `boolean`; `syntax?`: `boolean`; `whitespace?`: `boolean`; \} | Whether to enable minification. Use `true`/`false` to enable/disable all minification options. Alternatively, you can pass an object for granular control over certain minifications. **Default** `false` | - | `BuildConfig.minify` | node\_modules/bun-types/bun.d.ts:2740 |
| <a id="naming"></a> `naming?` | `string` \| \{ `asset?`: `string`; `chunk?`: `string`; `entry?`: `string`; \} | - | - | `BuildConfig.naming` | node\_modules/bun-types/bun.d.ts:2652 |
| <a id="optimizeimports"></a> `optimizeImports?` | `string`[] | List of package names whose barrel files (re-export index files) should be optimized. When a named import comes from one of these packages, only the submodules actually used are parsed — unused re-exports are skipped entirely. This is also enabled automatically for any package with `"sideEffects": false` in its `package.json`. **Example** `await Bun.build({ entrypoints: ['./app.ts'], optimizeImports: ['antd', '@mui/material', 'lodash-es'], });` | - | `BuildConfig.optimizeImports` | node\_modules/bun-types/bun.d.ts:2843 |
| <a id="outdir"></a> `outdir` | `string` | Output directory. | `BuildConfig.outdir` | - | [src/buildUtils.mts:26](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/buildUtils.mts#L26) |
| <a id="packages"></a> `packages?` | `"bundle"` \| `"external"` | - | - | `BuildConfig.packages` | node\_modules/bun-types/bun.d.ts:2678 |
| <a id="plugins"></a> `plugins?` | `BunPlugin`[] | - | - | `BuildConfig.plugins` | node\_modules/bun-types/bun.d.ts:2660 |
| <a id="publicpath"></a> `publicPath?` | `string` | - | - | `BuildConfig.publicPath` | node\_modules/bun-types/bun.d.ts:2679 |
| <a id="reactfastrefresh"></a> `reactFastRefresh?` | `boolean` | Enable React Fast Refresh transform. This adds the necessary code transformations for React Fast Refresh (hot module replacement for React components), but does not emit hot-module code itself. **Default** `false` | - | `BuildConfig.reactFastRefresh` | node\_modules/bun-types/bun.d.ts:2886 |
| <a id="root"></a> `root?` | `string` | - | - | `BuildConfig.root` | node\_modules/bun-types/bun.d.ts:2659 |
| <a id="sourcemap"></a> `sourcemap?` | `boolean` \| `"external"` \| `"none"` \| `"linked"` \| `"inline"` | Specifies if and how to generate source maps. - `"none"` - No source maps are generated - `"linked"` - A separate `*.ext.map` file is generated alongside each `*.ext` file. A `//# sourceMappingURL` comment is added to the output file to link the two. Requires `outdir` to be set. - `"inline"` - an inline source map is appended to the output file. - `"external"` - Generate a separate source map file for each input file. No `//# sourceMappingURL` comment is added to the output file. `true` and `false` are aliases for `"inline"` and `"none"`, respectively. **Default** `"none"` **See** - [outdir](../wiki/#outdir) required for `"linked"` maps - [publicPath](../wiki/#publicpath) to customize the base url of linked source maps | - | `BuildConfig.sourcemap` | node\_modules/bun-types/bun.d.ts:2701 |
| <a id="splitting"></a> `splitting?` | `boolean` | Enable code splitting | - | `BuildConfig.splitting` | node\_modules/bun-types/bun.d.ts:2616 |
| <a id="target"></a> `target?` | `Target` | **Default** `"browser"` | - | `BuildConfig.target` | node\_modules/bun-types/bun.d.ts:2626 |
| <a id="throw"></a> `throw?` | `boolean` | - When set to `true`, the returned promise rejects with an AggregateError when a build failure happens. - When set to `false`, returns a [BuildOutput](../wiki/#buildoutput) with `{success: false}` **Default** `true` | - | `BuildConfig.throw` | node\_modules/bun-types/bun.d.ts:2851 |
| <a id="tsconfig"></a> `tsconfig?` | `string` | Custom tsconfig.json file path to use for path resolution. Equivalent to `--tsconfig-override` in the CLI. **Example** `await Bun.build({ entrypoints: ['./src/index.ts'], tsconfig: './custom-tsconfig.json' });` | - | `BuildConfig.tsconfig` | node\_modules/bun-types/bun.d.ts:2864 |

***

### printBuildMetadata()

> **printBuildMetadata**(`buildOutput`, `buildOutputDirectory`): `void`

Defined in: [src/buildUtils.mts:76](https://github.com/mangs/bun-utils/blob/2e8604bbf33f7722cb125c99dbba9d39a46a92f9/src/buildUtils.mts#L76)

Format and print to the command line the provided build metadata.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `buildOutput` | [`BuildOutput`](../wiki/#buildoutput) | The return value of [`Bun.build()`](https://bun.sh/docs/bundler). |
| `buildOutputDirectory` | `string` | The output directory when building. |

#### Returns

`void`
