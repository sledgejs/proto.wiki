# Class: ServiceBase

Base class for all services.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`ServiceBase`**

  ↳↳ [`ApiService`](../wiki/ApiService)

  ↳↳ [`AuthService`](../wiki/AuthService)

  ↳↳ [`ComponentService`](../wiki/ComponentService)

  ↳↳ [`DiagnosticsService`](../wiki/DiagnosticsService)

  ↳↳ [`ErrorService`](../wiki/ErrorService)

  ↳↳ [`EventService`](../wiki/EventService)

  ↳↳ [`NetworkService`](../wiki/NetworkService)

  ↳↳ [`NotificationService`](../wiki/NotificationService)

  ↳↳ [`ResourceService`](../wiki/ResourceService)

  ↳↳ [`RoutingService`](../wiki/RoutingService)

  ↳↳ [`TaskService`](../wiki/TaskService)

  ↳↳ [`UiService`](../wiki/UiService)

  ↳↳ [`VendorService`](../wiki/VendorService)

## Implements

- [`IService`](../wiki/IService)

## Table of contents

### Constructors

- [constructor](../wiki/ServiceBase#constructor)

### Properties

- [kernel](../wiki/ServiceBase#kernel)
- [nodeId](../wiki/ServiceBase#nodeid)

### Accessors

- [serviceName](../wiki/ServiceBase#servicename)

## Constructors

### constructor

• **new ServiceBase**(`kernel`)

Base constructor for [ServiceBase](../wiki/ServiceBase) which should be
invoked by derived classes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/serviceBase.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceBase.ts#L16)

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

## Accessors

### serviceName

• `Abstract` `get` **serviceName**(): [`ServiceName`](../wiki/ServiceName)

The qualified service name.

#### Returns

[`ServiceName`](../wiki/ServiceName)

#### Implementation of

[IService](../wiki/IService).[serviceName](../wiki/IService#servicename)

#### Defined in

[src/services/serviceBase.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceBase.ts#L23)
