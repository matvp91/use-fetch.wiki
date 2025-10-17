## Interfaces

### Options

Defined in: [types.ts:29](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L29)

Options.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="fetchonmount"></a> `fetchOnMount?` | `boolean` | When initialData is defined, the first render is skipped since the data is already available. If you prefer not to skip the initial render, enable this option. When initialData is undefined, this setting has no effect. | [types.ts:41](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L41) |
| <a id="initialdata"></a> `initialData?` | `T` | Initial data. When provided, the data will no longer be nullable and will use this value instead. This is especially useful when passing data from the server to the client (eg; with RSC or SSR) to prepopulate the hook. | [types.ts:35](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L35) |
| <a id="refetchinterval"></a> `refetchInterval?` | `number` | Refetches the data periodically, using the given interval in seconds. | [types.ts:45](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L45) |

#### Methods

##### onError()?

> `optional` **onError**(`error`): `void`

Defined in: [types.ts:50](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L50)

Callback when an error occurs.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `error` | `unknown` |  |

###### Returns

`void`

##### onLoading()?

> `optional` **onLoading**(): `void`

Defined in: [types.ts:59](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L59)

Called when the fetcher starts loading data.

###### Returns

`void`

##### onSuccess()?

> `optional` **onSuccess**(`data`): `void`

Defined in: [types.ts:55](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L55)

Callback triggered when the fetcher completes successfully.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `T` |  |

###### Returns

`void`

***

### UseFetchReturn

Defined in: [types.ts:85](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L85)

Return value for useFetch.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="data"></a> `data` | `T` | The last result of the fetcher. | [types.ts:89](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L89) |
| <a id="error"></a> `error` | `unknown` | An error occured, will be cleared when the fetcher runs a second time. | [types.ts:94](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L94) |
| <a id="isloading"></a> `isLoading` | `boolean` | Whether the fetcher is executing. | [types.ts:98](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L98) |

#### Methods

##### refetch()

> **refetch**(): `void`

Defined in: [types.ts:102](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L102)

In case you'd like to manually refetch the data.

###### Returns

`void`

## Type Aliases

### Fetcher()

> **Fetcher**\<`T`, `K`\> = (`ctx`) => `Promise`\<`T`\>

Defined in: [types.ts:4](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L4)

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

Defined in: [types.ts:9](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L9)

Context given to each fetcher call.

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `K` *extends* [`Key`](#key-1) | [`Key`](#key-1) |

#### Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="key"></a> `key` | `K` | The currently active key. | [types.ts:13](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L13) |
| <a id="signal"></a> `signal` | `AbortSignal` | You can use the signal to implement abort logic in your fetcher. A pending fetcher call will be aborted when new data is about to be fetched. | [types.ts:18](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L18) |

***

### Key

> **Key** = `string` \| readonly \[`any`, `...unknown[]`\] \| `Record`\<`any`, `any`\>

Defined in: [types.ts:24](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L24)

Key identifier.

***

### OptionsWithDebounce

> **OptionsWithDebounce**\<`T`\> = [`Options`](#options)\<`T`\> & `object`

Defined in: [types.ts:75](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L75)

Options, for debounce purposes.

#### Type Declaration

| Name | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `debounceDelay` | `number` | The debounce delay, in seconds. | [types.ts:79](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L79) |

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

***

### OptionsWithInitialData

> **OptionsWithInitialData**\<`T`\> = [`Options`](#options)\<`T`\> & `object`

Defined in: [types.ts:65](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L65)

Options, with initial data defined.

#### Type Declaration

| Name | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `initialData` | `T` | Mandatory initial data. | [types.ts:69](https://github.com/matvp91/use-fetch/blob/main/src/types.ts#L69) |

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

## Functions

### useFetch()

**`Internal`**

#### Call Signature

> **useFetch**\<`T`, `K`\>(`fetcher`, `key`, `options`): [`UseFetchReturn`](#usefetchreturn)\<`T`\>

Defined in: [use-fetch.tsx:21](https://github.com/matvp91/use-fetch/blob/main/src/use-fetch.tsx#L21)

useFetch with initial data provided.

##### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of the data to fetch. |
| `K` *extends* [`Key`](#key-1) | Type of the key used for fetching. |

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetcher` | [`Fetcher`](#fetcher)\<`T`, `K`\> | Function that fetches the data. |
| `key` | `K` | The key associated with the fetch request. |
| `options` | [`OptionsWithInitialData`](#optionswithinitialdata)\<`T`\> | Options including initial data. |

##### Returns

[`UseFetchReturn`](#usefetchreturn)\<`T`\>

The fetch result with guaranteed data type T.

#### Call Signature

> **useFetch**\<`T`, `K`\>(`fetcher`, `key`, `options?`): [`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

Defined in: [use-fetch.tsx:37](https://github.com/matvp91/use-fetch/blob/main/src/use-fetch.tsx#L37)

useFetch without initial data.

##### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of the data to fetch. |
| `K` *extends* [`Key`](#key-1) | Type of the key used for fetching. |

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetcher` | [`Fetcher`](#fetcher)\<`T`, `K`\> | Function that fetches the data. |
| `key` | `K` | The key associated with the fetch request. |
| `options?` | [`Options`](#options)\<`T`\> | Optional fetch options. |

##### Returns

[`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

The fetch result with type T or null if data is not yet loaded.

***

### useFetchDebounced()

> **useFetchDebounced**\<`T`, `K`\>(`fetcher`, `key`, `options`): [`UseFetchReturn`](#usefetchreturn)\<`T` \| `null`\>

Defined in: [use-fetch-debounced.ts:13](https://github.com/matvp91/use-fetch/blob/main/src/use-fetch-debounced.ts#L13)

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
