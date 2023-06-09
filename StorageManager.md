# Class: StorageManager

Manages the routing storage for the [RoutingService](../wiki/RoutingService).

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`StorageManager`**

## Table of contents

### Constructors

- [constructor](../wiki/StorageManager#constructor)

### Properties

- [kernel](../wiki/StorageManager#kernel)
- [nodeId](../wiki/StorageManager#nodeid)
- [lastPrivatePath](../wiki/StorageManager#lastprivatepath)

### Methods

- [setLastPrivatePath](../wiki/StorageManager#setlastprivatepath)
- [clearLastPrivateRoute](../wiki/StorageManager#clearlastprivateroute)
- [clear](../wiki/StorageManager#clear)

## Constructors

### constructor

• **new StorageManager**(`kernel`)

Creates a new instance of [StorageManager](../wiki/StorageManager).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/routing/storageManager.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/storageManager.ts#L20)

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

### lastPrivatePath

• **lastPrivatePath**: ``null`` \| `string` = `null`

Stores the last private path that was visited by the user.

#### Defined in

[src/services/routing/storageManager.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/storageManager.ts#L28)

## Methods

### setLastPrivatePath

▸ **setLastPrivatePath**(`path`): `void`

Sets the last private path that was visited by the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |

#### Returns

`void`

#### Defined in

[src/services/routing/storageManager.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/storageManager.ts#L33)

___

### clearLastPrivateRoute

▸ **clearLastPrivateRoute**(`path`): `void`

Clears the last private path that was visited by the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |

#### Returns

`void`

#### Defined in

[src/services/routing/storageManager.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/storageManager.ts#L41)

___

### clear

▸ **clear**(): `void`

Clears all values from storage.

#### Returns

`void`

#### Defined in

[src/services/routing/storageManager.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/storageManager.ts#L49)
