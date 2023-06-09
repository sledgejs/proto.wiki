# Class: GraphQlSubscription<TData, TVars\>

Wraps a GraphQL subscription in an object similar to a task.

## Type parameters

| Name | Type |
| :------ | :------ |
| `TData` | `any` |
| `TVars` | extends `OperationVariables` = `OperationVariables` |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`GraphQlSubscription`**

## Table of contents

### Constructors

- [constructor](../wiki/GraphQlSubscription#constructor)

### Properties

- [kernel](../wiki/GraphQlSubscription#kernel)
- [nodeId](../wiki/GraphQlSubscription#nodeid)
- [observable](../wiki/GraphQlSubscription#observable)

### Accessors

- [query](../wiki/GraphQlSubscription#query)
- [variables](../wiki/GraphQlSubscription#variables)
- [operationName](../wiki/GraphQlSubscription#operationname)
- [iterable](../wiki/GraphQlSubscription#iterable)

### Methods

- [start](../wiki/GraphQlSubscription#start)
- [stop](../wiki/GraphQlSubscription#stop)

## Constructors

### constructor

• **new GraphQlSubscription**<`TData`, `TVars`\>(`kernel`, `props`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TData` | `any` |
| `TVars` | extends `OperationVariables` = `OperationVariables` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `Props`<`TData`, `TVars`\> |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/api/graphQlSubscription.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L28)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[Node](../wiki/Node).[kernel](../wiki/Node#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[Node](../wiki/Node).[nodeId](../wiki/Node#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### observable

• **observable**: ``null`` \| `Observable`<`TData`\> = `null`

Reference to an `Observable` instance which emits
the events received by the subscription.

#### Defined in

[src/services/api/graphQlSubscription.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L69)

## Accessors

### query

• `get` **query**(): `DocumentNode` \| `TypedDocumentNode`<`TData`, `TVars`\>

Returns the query document of this subscription.

#### Returns

`DocumentNode` \| `TypedDocumentNode`<`TData`, `TVars`\>

#### Defined in

[src/services/api/graphQlSubscription.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L47)

___

### variables

• `get` **variables**(): ``null`` \| `TVars`

Returns the query variables of this subscription.

#### Returns

``null`` \| `TVars`

#### Defined in

[src/services/api/graphQlSubscription.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L54)

___

### operationName

• `get` **operationName**(): ``null`` \| `string`

Returns the operation name of this request.

#### Returns

``null`` \| `string`

#### Defined in

[src/services/api/graphQlSubscription.ts:61](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L61)

___

### iterable

• `get` **iterable**(): `AsyncIterable`<`TData`\>

Async iterable which yields each event emitted by the observable.

#### Returns

`AsyncIterable`<`TData`\>

#### Defined in

[src/services/api/graphQlSubscription.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L78)

## Methods

### start

▸ **start**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

Starts the subscription and subscribes to its events.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

#### Defined in

[src/services/api/graphQlSubscription.ts:85](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L85)

___

### stop

▸ **stop**(): `void`

Stops the subscription and disposes of the associated resources.

#### Returns

`void`

#### Defined in

[src/services/api/graphQlSubscription.ts:104](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSubscription.ts#L104)
