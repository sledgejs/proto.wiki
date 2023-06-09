# Class: Notification

Data container for a UI notification.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`Notification`**

## Table of contents

### Constructors

- [constructor](../wiki/Notification#constructor)

### Properties

- [kernel](../wiki/Notification#kernel)
- [nodeId](../wiki/Notification#nodeid)
- [id](../wiki/Notification#id)
- [duration](../wiki/Notification#duration)
- [title](../wiki/Notification#title)
- [content](../wiki/Notification#content)
- [type](../wiki/Notification#type)

## Constructors

### constructor

• **new Notification**(`kernel`, `props`)

Creates a new instance of [Notification](../wiki/Notification)
using the provided arguments.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `NotificationProps` |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/notification/notification.ts:42](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L42)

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

### id

• `Readonly` **id**: `string`

The locally unique identifier of the notification.

#### Defined in

[src/services/notification/notification.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L56)

___

### duration

• `Readonly` **duration**: ``null`` \| `number`

The duration after which the notification should disappear.

#### Defined in

[src/services/notification/notification.ts:61](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L61)

___

### title

• `Readonly` **title**: ``null`` \| `string`

The title of the notification box.

#### Defined in

[src/services/notification/notification.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L66)

___

### content

• `Readonly` **content**: ``null`` \| `string`

The content to display in the notification box.

#### Defined in

[src/services/notification/notification.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L71)

___

### type

• `Readonly` **type**: ``null`` \| [`NotificationType`](../wiki/NotificationType)

The type of the notification to display.

#### Defined in

[src/services/notification/notification.ts:76](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notification.ts#L76)
