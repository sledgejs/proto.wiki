# Class: ResourceService

Manages dynamic loading of scripts, stylesheets and other types of resources.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`ResourceService`**

## Table of contents

### Constructors

- [constructor](../wiki/ResourceService#constructor)

### Properties

- [kernel](../wiki/ResourceService#kernel)
- [nodeId](../wiki/ResourceService#nodeid)
- [serviceName](../wiki/ResourceService#servicename)

### Methods

- [loadScript](../wiki/ResourceService#loadscript)

## Constructors

### constructor

• **new ResourceService**(`kernel`)

Creates a new instance of [ResourceService](../wiki/ResourceService).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/resource/resourceService.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceService.ts#L20)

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

• `Readonly` **serviceName**: [`Resource`](../wiki/ServiceName#resource) = `ServiceName.Resource`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/resource/resourceService.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceService.ts#L28)

## Methods

### loadScript

▸ **loadScript**(`url`, `opts?`): [`AsyncResult`](../wiki/Exports#asyncresult)<`HTMLScriptElement`\>

Loads and injects a script into the web page.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `url` | `string` | `undefined` |
| `opts` | [`LoadResourceOptions`](../wiki/Exports#loadresourceoptions) | `DefaultLoadResourceOptions` |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`HTMLScriptElement`\>

#### Defined in

[src/services/resource/resourceService.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceService.ts#L33)
