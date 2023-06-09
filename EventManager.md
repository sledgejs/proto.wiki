# Class: EventManager<TEvents, TSource\>

Simple event manager for emitting events and registering listeners.

## Type parameters

| Name | Type |
| :------ | :------ |
| `TEvents` | extends `EventDictionary` = `EventDictionary` |
| `TSource` | `any` |

## Table of contents

### Constructors

- [constructor](../wiki/EventManager#constructor)

### Methods

- [emit](../wiki/EventManager#emit)
- [listen](../wiki/EventManager#listen)
- [unlisten](../wiki/EventManager#unlisten)
- [on](../wiki/EventManager#on)
- [off](../wiki/EventManager#off)

## Constructors

### constructor

• **new EventManager**<`TEvents`, `TSource`\>(`source`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvents` | extends `EventDictionary` = `EventDictionary` |
| `TSource` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `TSource` |

#### Defined in

[src/core/events/eventManager.ts:9](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L9)

## Methods

### emit

▸ **emit**<`T`\>(`type`, `payload`): `void`

Emits an event using the provided type and payload.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |
| `payload` | `TEvents`[`T`] |

#### Returns

`void`

#### Defined in

[src/core/events/eventManager.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L20)

___

### listen

▸ **listen**(`listener`): `void`

Registers an event listener to this manager.

#### Parameters

| Name | Type |
| :------ | :------ |
| `listener` | `ManagedEventHandler`<`TEvents`, keyof `TEvents`, `TSource`\> |

#### Returns

`void`

#### Defined in

[src/core/events/eventManager.ts:37](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L37)

___

### unlisten

▸ **unlisten**(`listener`): `void`

Removes an event listener from this manager.

#### Parameters

| Name | Type |
| :------ | :------ |
| `listener` | `ManagedEventHandler`<`TEvents`, keyof `TEvents`, `TSource`\> |

#### Returns

`void`

#### Defined in

[src/core/events/eventManager.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L44)

___

### on

▸ **on**<`T`\>(`type`, `handler`): `boolean`

Registers an event handler for a particular event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |
| `handler` | `ManagedEventHandler`<`TEvents`, `T`, `TSource`\> |

#### Returns

`boolean`

#### Defined in

[src/core/events/eventManager.ts:51](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L51)

___

### off

▸ **off**<`T`\>(`type`, `handler?`): `boolean`

Removes an event handler for a particular event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |
| `handler?` | `ManagedEventHandler`<`TEvents`, `T`, `TSource`\> |

#### Returns

`boolean`

#### Defined in

[src/core/events/eventManager.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/core/events/eventManager.ts#L66)
