# Class: NetworkService

Service which manages low-level network related tasks.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`NetworkService`**

## Table of contents

### Constructors

- [constructor](../wiki/NetworkService#constructor)

### Properties

- [kernel](../wiki/NetworkService#kernel)
- [nodeId](../wiki/NetworkService#nodeid)
- [serviceName](../wiki/NetworkService#servicename)
- [isOnline](../wiki/NetworkService#isonline)

### Methods

- [init](../wiki/NetworkService#init)
- [dispose](../wiki/NetworkService#dispose)

## Constructors

### constructor

• **new NetworkService**(`kernel`)

Creates a new instance of [NetworkService](../wiki/NetworkService).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/network/networkService.ts:15](https://github.com/sledgejs/proto/blob/45a90d4/src/services/network/networkService.ts#L15)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[kernel](../wiki/ServiceBase#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[nodeId](../wiki/ServiceBase#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### serviceName

• `Readonly` **serviceName**: [`Network`](../wiki/ServiceName#network) = `ServiceName.Network`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/network/networkService.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/services/network/networkService.ts#L23)

___

### isOnline

• **isOnline**: `boolean` = `true`

The current network status of the web page.

#### Defined in

[src/services/network/networkService.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/network/networkService.ts#L28)

## Methods

### init

▸ **init**(): `void`

Registers global event listeners to monitor
for changes in the network status.

#### Returns

`void`

#### Defined in

[src/services/network/networkService.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/services/network/networkService.ts#L34)

___

### dispose

▸ **dispose**(): `void`

Cleans up all resources used by this service.

#### Returns

`void`

#### Defined in

[src/services/network/networkService.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/services/network/networkService.ts#L45)
