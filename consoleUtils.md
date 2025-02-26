# consoleUtils

## Functions

### cyan()

> **cyan**(`text`): `string`

Defined in: [src/consoleUtils.mts:17](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L17)

Format the text so it appears cyan.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears cyan.

***

### dim()

> **dim**(`text`): `string`

Defined in: [src/consoleUtils.mts:26](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L26)

Format the text so it appears dim.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears dim.

***

### getPerformanceLabel()

> **getPerformanceLabel**(...`parameters`): `string`

Defined in: [src/consoleUtils.mts:73](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L73)

Get a text label showing the elapsed time between the provided start time parameter and the time
the function is called. Optionally a minimum time unit can be chosen (set to `ms` by default) or
a specific time unit can be enforced. Also, formatting locale can be overridden.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`parameters` | \[`number`, [`FormatOptions`](../wiki/timeUtils#formatoptions)\] | The same parameters as [getElapsedTimeFormatted](../wiki/timeUtils#getelapsedtimeformatted). |

#### Returns

`string`

Localized text label showing elapsed time with units.

***

### green()

> **green**(`text`): `string`

Defined in: [src/consoleUtils.mts:35](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L35)

Format the text so it appears green.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears green.

***

### printError()

> **printError**(`message`): `void`

Defined in: [src/consoleUtils.mts:82](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L82)

Print an error message to the console in red.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

***

### printInfo()

> **printInfo**(`message`): `void`

Defined in: [src/consoleUtils.mts:90](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L90)

Print an informational message to the console in cyan.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

***

### printSuccess()

> **printSuccess**(`message`): `void`

Defined in: [src/consoleUtils.mts:98](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L98)

Print a success message to the console in green.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

***

### printWarning()

> **printWarning**(`message`): `void`

Defined in: [src/consoleUtils.mts:106](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L106)

Print a warning message to the console in yellow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

***

### red()

> **red**(`text`): `string`

Defined in: [src/consoleUtils.mts:44](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L44)

Format the text so it appears red.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears red.

***

### white()

> **white**(`text`): `string`

Defined in: [src/consoleUtils.mts:53](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L53)

Format the text so it appears white.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears white.

***

### yellow()

> **yellow**(`text`): `string`

Defined in: [src/consoleUtils.mts:62](https://github.com/mangs/bun-utils/blob/4ba727d154f29d5500b370d498e073160823aeea/src/consoleUtils.mts#L62)

Format the text so it appears yellow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears yellow.
