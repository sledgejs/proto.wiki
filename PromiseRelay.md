# Class: PromiseRelay<T, TError\>

Exposes a `Promise` object and also methods to control it programatically.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | The type of the value the Promise will resolve to. |
| `TError` | `any` | The type of the error the Promise will reject to. |

## Table of contents

### Constructors

- [constructor](../wiki/PromiseRelay#constructor)

### Properties

- [promise](../wiki/PromiseRelay#promise)
- [isResolved](../wiki/PromiseRelay#isresolved)
- [isRejected](../wiki/PromiseRelay#isrejected)
- [timeout](../wiki/PromiseRelay#timeout)
- [autoStart](../wiki/PromiseRelay#autostart)

### Accessors

- [isSettled](../wiki/PromiseRelay#issettled)

### Methods

- [start](../wiki/PromiseRelay#start)
- [resolve](../wiki/PromiseRelay#resolve)
- [reject](../wiki/PromiseRelay#reject)

## Constructors

### constructor

• **new PromiseRelay**<`T`, `TError`\>(`props?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TError` | `any` |

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `props` | `PromiseRelayProps` | `PromiseRelayDefaultProps` |

#### Defined in

[src/core/async/promiseRelay.ts:24](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L24)

## Properties

### promise

• **promise**: `Promise`<`T`\>

Returns the Promise that is being controlled.

#### Defined in

[src/core/async/promiseRelay.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L45)

___

### isResolved

• **isResolved**: `boolean` = `false`

Returns true if the Promise has been resolved.

#### Defined in

[src/core/async/promiseRelay.ts:53](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L53)

___

### isRejected

• **isRejected**: `boolean` = `false`

Returns true if the Promise has been rejected.

#### Defined in

[src/core/async/promiseRelay.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L58)

___

### timeout

• `Readonly` **timeout**: ``null`` \| `number` = `null`

Returns the value of the `timeout` property as it has been specified in the constructor props.

#### Defined in

[src/core/async/promiseRelay.ts:70](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L70)

___

### autoStart

• `Readonly` **autoStart**: ``null`` \| `boolean` = `null`

Returns the value of the `autoStart` property as it has been specified in the constructor props.

#### Defined in

[src/core/async/promiseRelay.ts:75](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L75)

## Accessors

### isSettled

• `get` **isSettled**(): `boolean`

Returns true if the Promise has been either resolved or rejected.

#### Returns

`boolean`

#### Defined in

[src/core/async/promiseRelay.ts:63](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L63)

## Methods

### start

▸ **start**(): `void`

Starts the timeout clock, if a PromiseRelayProps.timeout | timeout has been provided.

#### Returns

`void`

#### Defined in

[src/core/async/promiseRelay.ts:82](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L82)

___

### resolve

▸ **resolve**(`val?`): `void`

Resolves the Promise using the provided value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `val?` | `T` | The value with which to resolve the Promise. |

#### Returns

`void`

#### Defined in

[src/core/async/promiseRelay.ts:93](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L93)

___

### reject

▸ **reject**(`err?`): `void`

Rejects the Promise using the provided error.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `err?` | [`Error`](../wiki/Error) \| `TError` | The error with which to reject the Promise. |

#### Returns

`void`

#### Defined in

[src/core/async/promiseRelay.ts:107](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/promiseRelay.ts#L107)
