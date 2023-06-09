# Class: Kernel

The central part of any application is the Kernel. It contains references to the application configuration, loaders, all services and indirectly it might contain references to some or all component states, but this is not required.

All objects in the application except core utilities or some lightweight data objects should keep a reference to the Kernel.
This should be done through the [Node](../wiki/Node) base class.

The Kernel serves the following purposes:

- It is a central hub through which all objects can communicate and get references to other objects, either directly or through message passing
- It acts as a place to store data and logic not directly related to specific pages or components. This should be done mostly through Services
- It can be exposed in testing and development mode for debugging and mocking

## Hierarchy

- [`Node`](../wiki/Node)

- `DevAnnotatedObject`

  ↳ **`Kernel`**

## Implements

- [`Node`](../wiki/Node)
- `DevAnnotatedObject`

## Table of contents

### Constructors

- [constructor](../wiki/Kernel#constructor)

### Properties

- [kernelId](../wiki/Kernel#kernelid)
- [kernel](../wiki/Kernel#kernel)
- [config](../wiki/Kernel#config)
- [serviceLoader](../wiki/Kernel#serviceloader)
- [apiService](../wiki/Kernel#apiservice)
- [authService](../wiki/Kernel#authservice)
- [routingService](../wiki/Kernel#routingservice)
- [eventService](../wiki/Kernel#eventservice)
- [uiService](../wiki/Kernel#uiservice)
- [componentService](../wiki/Kernel#componentservice)
- [notificationService](../wiki/Kernel#notificationservice)
- [nodeId](../wiki/Kernel#nodeid)

### Accessors

- [vendorService](../wiki/Kernel#vendorservice)

### Methods

- [getService](../wiki/Kernel#getservice)
- [loadService](../wiki/Kernel#loadservice)
- [dispose](../wiki/Kernel#dispose)

## Constructors

### constructor

• **new Kernel**()

#### Inherited from

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/kernel/kernel.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L45)

## Properties

### kernelId

• `Readonly` **kernelId**: `string`

The locally unique ID of this Kernel instance.
Mostly used for debugging and diagnostics.

#### Defined in

[src/kernel/kernel.ts:65](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L65)

___

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

Self reference such that the Kernel can also implement the Node interface.

#### Implementation of

[Node](../wiki/Node).[kernel](../wiki/Node#kernel)

#### Inherited from

[Node](../wiki/Node).[kernel](../wiki/Node#kernel)

#### Defined in

[src/kernel/kernel.ts:70](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L70)

___

### config

• `Readonly` **config**: `ConfigSchema` = `Config`

Reference to the global configuration object of the application.

#### Defined in

[src/kernel/kernel.ts:75](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L75)

___

### serviceLoader

• `Readonly` **serviceLoader**: [`ServiceLoader`](../wiki/ServiceLoader)

Reference to the current [ServiceLoader](../wiki/ServiceLoader) instance.

#### Defined in

[src/kernel/kernel.ts:80](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L80)

___

### apiService

• `Readonly` **apiService**: [`ApiService`](../wiki/ApiService)

Reference to the current [ApiService](../wiki/ApiService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:86](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L86)

___

### authService

• `Readonly` **authService**: [`AuthService`](../wiki/AuthService)

Reference to the current [AuthService](../wiki/AuthService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:92](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L92)

___

### routingService

• `Readonly` **routingService**: [`RoutingService`](../wiki/RoutingService)

Reference to the current [RoutingService](../wiki/RoutingService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:98](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L98)

___

### eventService

• `Readonly` **eventService**: [`EventService`](../wiki/EventService)

Reference to the current [EventService](../wiki/EventService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:104](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L104)

___

### uiService

• `Readonly` **uiService**: [`UiService`](../wiki/UiService)

Reference to the current [UiService](../wiki/UiService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:110](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L110)

___

### componentService

• `Readonly` **componentService**: [`ComponentService`](../wiki/ComponentService)

Reference to the current [ComponentService](../wiki/ComponentService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:116](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L116)

___

### notificationService

• `Readonly` **notificationService**: [`NotificationService`](../wiki/NotificationService)

Reference to the current [NotificationService](../wiki/NotificationService) instance.
This service is loaded statically.

#### Defined in

[src/kernel/kernel.ts:122](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L122)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Implementation of

[Node](../wiki/Node).[nodeId](../wiki/Node#nodeid)

#### Inherited from

[Node](../wiki/Node).[nodeId](../wiki/Node#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

## Accessors

### vendorService

• `get` **vendorService**(): ``null`` \| [`VendorService`](../wiki/VendorService)

Reference to the current [VendorService](../wiki/VendorService) instance.
This service is loaded dynamically, so it can return `null` if the service
has not been loaded yet.

#### Returns

``null`` \| [`VendorService`](../wiki/VendorService)

#### Defined in

[src/kernel/kernel.ts:129](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L129)

## Methods

### getService

▸ **getService**<`T`\>(`name`): ``null`` \| [`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]

Shortcut for ServiceLoader.name.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ServiceName`](../wiki/ServiceName) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |

#### Returns

``null`` \| [`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]

#### Defined in

[src/kernel/kernel.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L136)

___

### loadService

▸ **loadService**<`T`\>(`name`): `Promise`<[`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]\>

Shortcut for ServiceLoader.name.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ServiceName`](../wiki/ServiceName) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |

#### Returns

`Promise`<[`ServiceLookup`](../wiki/Exports#servicelookup)[`T`]\>

#### Defined in

[src/kernel/kernel.ts:143](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L143)

___

### dispose

▸ **dispose**(): `void`

Stops all running operations and cleans up all the associated resources.
Should not be used in actual applications but might be useful for testing.

#### Returns

`void`

#### Defined in

[src/kernel/kernel.ts:151](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/kernel.ts#L151)
