# Class: ManagedEvent<TEvents, T, TSource\>

Represents a custom event in the context of the application.

## Type parameters

| Name | Type |
| :------ | :------ |
| `TEvents` | extends `EventDictionary` = `EventDictionary` |
| `T` | extends keyof `TEvents` = `string` |
| `TSource` | `any` |

## Table of contents

### Constructors

- [constructor](../wiki/ManagedEvent#constructor)

### Properties

- [type](../wiki/ManagedEvent#type)
- [payload](../wiki/ManagedEvent#payload)
- [source](../wiki/ManagedEvent#source)
- [emittedAt](../wiki/ManagedEvent#emittedat)

## Constructors

### constructor

• **new ManagedEvent**<`TEvents`, `T`, `TSource`\>(`props`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvents` | extends `EventDictionary` = `EventDictionary` |
| `T` | extends `string` \| `number` \| `symbol` = `string` |
| `TSource` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Props`<`TEvents`, `T`, `TSource`\> |

#### Defined in

[src/core/events/managedEvent.ts:21](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/managedEvent.ts#L21)

## Properties

### type

• `Readonly` **type**: `T`

#### Defined in

[src/core/events/managedEvent.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/managedEvent.ts#L28)

___

### payload

• `Readonly` **payload**: `TEvents`[`T`]

#### Defined in

[src/core/events/managedEvent.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/managedEvent.ts#L29)

___

### source

• `Readonly` **source**: `TSource`

#### Defined in

[src/core/events/managedEvent.ts:30](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/managedEvent.ts#L30)

___

### emittedAt

• `Readonly` **emittedAt**: `Dayjs`

#### Defined in

[src/core/events/managedEvent.ts:31](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/managedEvent.ts#L31)
