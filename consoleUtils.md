# consoleUtils

## Functions

### cyan()

> **cyan**(`text`): `string`

Format the text so it appears cyan.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears cyan.

#### Defined in

[src/consoleUtils.mts:18](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L18)

***

### dim()

> **dim**(`text`): `string`

Format the text so it appears dim.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears dim.

#### Defined in

[src/consoleUtils.mts:27](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L27)

***

### getPerformanceLabel()

> **getPerformanceLabel**(...`parameters`): `string`

Get a text label showing the elapsed time between the provided start time parameter and the time
the function is called. Optionally a minimum time unit can be chosen (set to `ms` by default) or
a specific time unit can be enforced. Also, formatting locale can be overridden.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`parameters` | [`number`, [`FormatOptions`](../wiki/timeUtils#formatoptions)] | The same parameters as [getElapsedTimeFormatted](../wiki/timeUtils#getelapsedtimeformatted). |

#### Returns

`string`

Localized text label showing elapsed time with units.

#### Defined in

[src/consoleUtils.mts:74](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L74)

***

### green()

> **green**(`text`): `string`

Format the text so it appears green.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears green.

#### Defined in

[src/consoleUtils.mts:36](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L36)

***

### printError()

> **printError**(`message`): `void`

Print an error message to the console in red.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

#### Defined in

[src/consoleUtils.mts:83](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L83)

***

### printInfo()

> **printInfo**(`message`): `void`

Print an informational message to the console in cyan.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

#### Defined in

[src/consoleUtils.mts:91](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L91)

***

### printSuccess()

> **printSuccess**(`message`): `void`

Print a success message to the console in green.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

#### Defined in

[src/consoleUtils.mts:99](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L99)

***

### printWarning()

> **printWarning**(`message`): `void`

Print a warning message to the console in yellow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | A message to print to the console. |

#### Returns

`void`

#### Defined in

[src/consoleUtils.mts:107](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L107)

***

### red()

> **red**(`text`): `string`

Format the text so it appears red.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears red.

#### Defined in

[src/consoleUtils.mts:45](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L45)

***

### white()

> **white**(`text`): `string`

Format the text so it appears white.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears white.

#### Defined in

[src/consoleUtils.mts:54](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L54)

***

### yellow()

> **yellow**(`text`): `string`

Format the text so it appears yellow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The text to format. |

#### Returns

`string`

Text formatted so it appears yellow.

#### Defined in

[src/consoleUtils.mts:63](https://github.com/mangs/bun-utils/blob/6e9dd23c7b01a654c23e12891a029c71422f7521/src/consoleUtils.mts#L63)
