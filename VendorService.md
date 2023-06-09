# Class: VendorService

Service which manages loading, instancing and managing of
3rd party SDKs and frameworks.

**`Remark`**

Implementation is highly specific for each application.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`VendorService`**

## Table of contents

### Constructors

- [constructor](../wiki/VendorService#constructor)

### Properties

- [kernel](../wiki/VendorService#kernel)
- [nodeId](../wiki/VendorService#nodeid)
- [serviceName](../wiki/VendorService#servicename)

## Constructors

### constructor

• **new VendorService**(`kernel`)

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

• `Readonly` **serviceName**: [`Vendor`](../wiki/ServiceName#vendor) = `ServiceName.Vendor`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/vendor/vendorService.ts:15](https://github.com/sledgejs/proto/blob/45a90d4/src/services/vendor/vendorService.ts#L15)
