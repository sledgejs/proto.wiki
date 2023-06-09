# Class: AsyncIterableRelay<T\>

Exposes an `AsyncIterable` object and also methods to control it programatically.

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the iteration value. |

## Table of contents

### Constructors

- [constructor](../wiki/AsyncIterableRelay#constructor)

### Properties

- [iterationTimeout](../wiki/AsyncIterableRelay#iterationtimeout)
- [iterable](../wiki/AsyncIterableRelay#iterable)

### Methods

- [next](../wiki/AsyncIterableRelay#next)
- [done](../wiki/AsyncIterableRelay#done)

## Constructors

### constructor

• **new AsyncIterableRelay**<`T`\>(`props?`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `props` | `AsyncIterableRelayProps` | `AsyncIterableRelayDefaultProps` |

#### Defined in

[src/core/async/asyncIterableRelay.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/asyncIterableRelay.ts#L34)

## Properties

### iterationTimeout

• `Readonly` **iterationTimeout**: ``null`` \| `number`

The time in milliseconds after which the iterable will return a Timeout error.

#### Defined in

[src/core/async/asyncIterableRelay.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/asyncIterableRelay.ts#L49)

___

### iterable

• `Readonly` **iterable**: `AsyncIterable`<`T`\>

The iterable which is being controlled.

#### Defined in

[src/core/async/asyncIterableRelay.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/asyncIterableRelay.ts#L54)

## Methods

### next

▸ **next**(`val`): `void`

Instructs the iterable to yield a new value.

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `T` |

#### Returns

`void`

#### Defined in

[src/core/async/asyncIterableRelay.ts:61](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/asyncIterableRelay.ts#L61)

___

### done

▸ **done**(`val`): `void`

Instructs the iterable to complete.

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `T` |

#### Returns

`void`

#### Defined in

[src/core/async/asyncIterableRelay.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/asyncIterableRelay.ts#L71)
