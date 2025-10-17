Welcome to the use-fetch wiki!
[**@matvp91/use-fetch**](README.md)

***

## Interfaces

### Options

Defined in: [types.ts:22](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L22)

Options.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| <a id="fetchonmount"></a> `fetchOnMount?` | `boolean` | [types.ts:24](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L24) |
| <a id="initialdata"></a> `initialData?` | `T` | [types.ts:23](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L23) |
| <a id="refetchinterval"></a> `refetchInterval?` | `number` | [types.ts:25](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L25) |

#### Methods

##### onError()?

> `optional` **onError**(`error`): `void`

Defined in: [types.ts:26](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L26)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `error` | `unknown` |

###### Returns

`void`

##### onLoading()?

> `optional` **onLoading**(): `void`

Defined in: [types.ts:28](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L28)

###### Returns

`void`

##### onSuccess()?

> `optional` **onSuccess**(`data`): `void`

Defined in: [types.ts:27](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L27)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `data` | `T` |

###### Returns

`void`

***

### UseFetchReturn

Defined in: [types.ts:44](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L44)

Return value for useFetch.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| <a id="data"></a> `data` | `T` | [types.ts:45](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L45) |
| <a id="error"></a> `error` | `unknown` | [types.ts:46](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L46) |
| <a id="isloading"></a> `isLoading` | `boolean` | [types.ts:47](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L47) |

#### Methods

##### refetch()

> **refetch**(): `void`

Defined in: [types.ts:48](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L48)

###### Returns

`void`

## Type Aliases

### Fetcher()

> **Fetcher**\<`T`, `K`\> = (`ctx`) => `Promise`\<`T`\>

Defined in: [types.ts:4](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L4)

Fetcher, an async function that resolves or rejects into data.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |
| `K` *extends* [`Key`](#key-1) |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | [`FetcherContext`](#fetchercontext)\<`K`\> |

#### Returns

`Promise`\<`T`\>

***

### FetcherContext

> **FetcherContext**\<`K`\> = `object`

Defined in: [types.ts:9](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L9)

Context given to each fetcher call.

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `K` *extends* [`Key`](#key-1) | [`Key`](#key-1) |

#### Properties

| Property | Type | Defined in |
| ------ | ------ | ------ |
| <a id="key"></a> `key` | `K` | [types.ts:10](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L10) |
| <a id="signal"></a> `signal` | `AbortSignal` | [types.ts:11](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L11) |

***

### Key

> **Key** = `string` \| readonly \[`any`, `...unknown[]`\] \| `Record`\<`any`, `any`\>

Defined in: [types.ts:17](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L17)

Key identifier.

***

### OptionsWithDebounce

> **OptionsWithDebounce**\<`T`\> = [`Options`](#options)\<`T`\> & `object`

Defined in: [types.ts:39](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L39)

Options, for debounce purposes.

#### Type Declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `debounceDelay` | `number` | [types.ts:39](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L39) |

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

***

### OptionsWithInitialData

> **OptionsWithInitialData**\<`T`\> = [`Options`](#options)\<`T`\> & `object`

Defined in: [types.ts:34](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L34)

Options, with initial data defined.

#### Type Declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `initialData` | `T` | [types.ts:34](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/types.ts#L34) |

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

## Functions

### useFetch()

#### Call Signature

> **useFetch**\<`T`, `K`\>(`fetcher`, `key`, `options`): [`UseFetchReturn`](#usefetchreturn)\<`T`\>

Defined in: [use-fetch.tsx:27](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/use-fetch.tsx#L27)

Fetch.

##### Type Parameters

| Type Parameter |
| ------ |
| `T` |
| `K` *extends* [`Key`](#key-1) |

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetcher` | [`Fetcher`](#fetcher)\<`T`, `K`\> |  |
| `key` | `K` |  |
| `options` | [`OptionsWithInitialData`](#optionswithinitialdata)\<`T`\> |  |

##### Returns

[`UseFetchReturn`](#usefetchreturn)\<`T`\>

#### Call Signature

> **useFetch**\<`T`, `K`\>(`fetcher`, `key`, `options?`): [`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

Defined in: [use-fetch.tsx:32](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/use-fetch.tsx#L32)

Fetch.

##### Type Parameters

| Type Parameter |
| ------ |
| `T` |
| `K` *extends* [`Key`](#key-1) |

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetcher` | [`Fetcher`](#fetcher)\<`T`, `K`\> |  |
| `key` | `K` |  |
| `options?` | [`Options`](#options)\<`T`\> |  |

##### Returns

[`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

***

### useFetchDebounced()

> **useFetchDebounced**\<`T`, `K`\>(`fetcher`, `key`, `options`): [`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

Defined in: [use-fetch-debounced.ts:13](https://github.com/matvp91/use-fetch/blob/4a8afada2b48a7eeefba7885566e551c17333a00/src/use-fetch-debounced.ts#L13)

Debounced fetch data.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |
| `K` *extends* [`Key`](#key-1) |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetcher` | [`Fetcher`](#fetcher)\<`T`, `K`\> |  |
| `key` | `K` |  |
| `options` | [`OptionsWithDebounce`](#optionswithdebounce)\<`T`\> |  |

#### Returns

[`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>
