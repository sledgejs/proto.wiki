# Class: ComponentService

Service which manages component states for the application.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`ComponentService`**

## Table of contents

### Constructors

- [constructor](../wiki/ComponentService#constructor)

### Properties

- [kernel](../wiki/ComponentService#kernel)
- [nodeId](../wiki/ComponentService#nodeid)
- [serviceName](../wiki/ComponentService#servicename)

### Methods

- [getPage](../wiki/ComponentService#getpage)
- [setPage](../wiki/ComponentService#setpage)
- [deletePage](../wiki/ComponentService#deletepage)
- [usePage](../wiki/ComponentService#usepage)

## Constructors

### constructor

• **new ComponentService**(`kernel`)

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

• `Readonly` **serviceName**: [`Component`](../wiki/ServiceName#component) = `ServiceName.Component`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/component/componentService.ts:15](https://github.com/sledgejs/proto/blob/45a90d4/src/services/component/componentService.ts#L15)

## Methods

### getPage

▸ **getPage**<`T`\>(`name`): ``null`` \| `PageState`[`T`]

Gets a page state for the specified page name if one 
has been previously been defined, or `null` otherwise.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Login` | The type of the qualified name of the page based on which the correct type of the page state will be returned. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |

#### Returns

``null`` \| `PageState`[`T`]

#### Defined in

[src/services/component/componentService.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/services/component/componentService.ts#L26)

___

### setPage

▸ **setPage**<`T`\>(`name`, `model`): `void`

Sets a page state for the specified page name.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Login` | The type of the qualified name of the page based on which the correct type of the input page state will be set. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |
| `model` | `PageState`[`T`] |

#### Returns

`void`

#### Defined in

[src/services/component/componentService.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/services/component/componentService.ts#L36)

___

### deletePage

▸ **deletePage**<`T`\>(`name`): `void`

Deletes the page state for the specified page name.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Login` | The type of the qualified name of the page. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |

#### Returns

`void`

#### Defined in

[src/services/component/componentService.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/services/component/componentService.ts#L45)

___

### usePage

▸ **usePage**<`T`\>(`name`, `initFunc`): (`kernel`: [`Kernel`](../wiki/Kernel)) => `PageState`[`T`]

Returns a React hook which creates and reuses a page state
for the specified page name.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `Login` | The type of the qualified name of the page based on which the correct type of the input page state will be set. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |
| `initFunc` | `UseModelFunc`<`PageState`[`T`]\> |

#### Returns

`fn`

▸ (`kernel`): `PageState`[`T`]

##### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

##### Returns

`PageState`[`T`]

#### Defined in

[src/services/component/componentService.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/services/component/componentService.ts#L56)
