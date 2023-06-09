# Class: ServiceLoader

Manages loading and retrieving of services.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`ServiceLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/ServiceLoader#constructor)

### Properties

- [kernel](../wiki/ServiceLoader#kernel)
- [nodeId](../wiki/ServiceLoader#nodeid)

### Methods

- [get](../wiki/ServiceLoader#get)
- [load](../wiki/ServiceLoader#load)

## Constructors

### constructor

• **new ServiceLoader**(`kernel`)

Creates a new instance of [ServiceLoader](../wiki/ServiceLoader).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/serviceLoader.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceLoader.ts#L19)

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

## Methods

### get

▸ **get**<`T`\>(`name`): ``null`` \| [`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]

Gets a service by name or `null` if the service is dynamically loaded and hasn't been loaded yet.
For dynamically loaded services use [load](../wiki/ServiceLoader#load) 
if you want to get a `Promise` that resolves when the service has been loaded.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ServiceName`](../wiki/ServiceName) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `T` | The qualified name of the service you want to get. |

#### Returns

``null`` \| [`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]

#### Defined in

[src/services/serviceLoader.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceLoader.ts#L33)

___

### load

▸ **load**<`T`\>(`name`): `Promise`<[`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]\>

Loads a service if it hasn't been loaded yet.
If the service is already being loaded or it has been already loaded, the returned
Promise will resolve when the primary call resolves.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ServiceName`](../wiki/ServiceName) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `T` | The qualified name of the service you want to load. |

#### Returns

`Promise`<[`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]\>

#### Defined in

[src/services/serviceLoader.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceLoader.ts#L44)
