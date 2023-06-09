# Class: UiService

Service which manages all UI related global tasks which
are not handled by other services.
Responsibilities of this service include global keyboard and pointer events,
fullscreen management, clipboard management, etc.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`UiService`**

## Table of contents

### Constructors

- [constructor](../wiki/UiService#constructor)

### Properties

- [kernel](../wiki/UiService#kernel)
- [nodeId](../wiki/UiService#nodeid)
- [serviceName](../wiki/UiService#servicename)
- [cursorDragX](../wiki/UiService#cursordragx)
- [cursorDragY](../wiki/UiService#cursordragy)
- [dragTarget](../wiki/UiService#dragtarget)
- [isDragging](../wiki/UiService#isdragging)

### Methods

- [init](../wiki/UiService#init)
- [dispose](../wiki/UiService#dispose)
- [handleRootPointerDown](../wiki/UiService#handlerootpointerdown)
- [handleRootPointerUp](../wiki/UiService#handlerootpointerup)
- [handleRootPointerCancel](../wiki/UiService#handlerootpointercancel)
- [handleRootDragStart](../wiki/UiService#handlerootdragstart)
- [handleRootDragEnd](../wiki/UiService#handlerootdragend)
- [handleRootDrop](../wiki/UiService#handlerootdrop)

## Constructors

### constructor

• **new UiService**(`kernel`)

Creates a new instance of [UiService](../wiki/UiService).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/ui/uiService.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L19)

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

• `Readonly` **serviceName**: [`UI`](../wiki/ServiceName#ui) = `ServiceName.UI`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/ui/uiService.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L27)

___

### cursorDragX

• **cursorDragX**: `number` = `0`

The current x-coordinate of the pointer while dragging.

#### Defined in

[src/services/ui/uiService.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L34)

___

### cursorDragY

• **cursorDragY**: `number` = `0`

The current y-coordinate of the pointer while dragging.

#### Defined in

[src/services/ui/uiService.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L39)

___

### dragTarget

• **dragTarget**: `any` = `null`

The current drag target of the pointer while dragging.

#### Defined in

[src/services/ui/uiService.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L44)

___

### isDragging

• **isDragging**: `boolean` = `false`

Gets the current drag status of the UI.

#### Defined in

[src/services/ui/uiService.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L49)

## Methods

### init

▸ `Protected` **init**(): `void`

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:51](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L51)

___

### dispose

▸ **dispose**(): `void`

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L62)

___

### handleRootPointerDown

▸ **handleRootPointerDown**(`evt`): `void`

Handler for the root `pointerdown` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `PointerEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:75](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L75)

___

### handleRootPointerUp

▸ **handleRootPointerUp**(`evt`): `void`

Handler for the root `pointerup` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `PointerEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:83](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L83)

___

### handleRootPointerCancel

▸ **handleRootPointerCancel**(`evt`): `void`

Handler for the root `pointercancel` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `PointerEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:91](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L91)

___

### handleRootDragStart

▸ **handleRootDragStart**(`evt`): `void`

Handler for the root `dragstart` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `DragEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:99](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L99)

___

### handleRootDragEnd

▸ **handleRootDragEnd**(`evt`): `void`

Handler for the root `dragend` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `DragEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:107](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L107)

___

### handleRootDrop

▸ **handleRootDrop**(`evt`): `void`

Handler for the root `drop` event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `DragEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/services/ui/uiService.ts:116](https://github.com/sledgejs/proto/blob/45a90d4/src/services/ui/uiService.ts#L116)
