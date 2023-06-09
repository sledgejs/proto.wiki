# Class: ErrorService

Service which manages errors which occur inside the application.

**`Remark`**

Not implemented yet.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`ErrorService`**

## Table of contents

### Constructors

- [constructor](../wiki/ErrorService#constructor)

### Properties

- [kernel](../wiki/ErrorService#kernel)
- [nodeId](../wiki/ErrorService#nodeid)
- [serviceName](../wiki/ErrorService#servicename)

## Constructors

### constructor

• **new ErrorService**(`kernel`)

Base constructor for [ServiceBase](../wiki/ServiceBase) which should be
invoked by derived classes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/serviceBase.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceBase.ts#L16)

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

• `Readonly` **serviceName**: [`Error`](../wiki/ServiceName#error) = `ServiceName.Error`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/error/errorService.ts:14](https://github.com/sledgejs/proto/blob/45a90d4/src/services/error/errorService.ts#L14)
