# Class: NotificationService

Manages UI notifications in the application.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`NotificationService`**

## Table of contents

### Constructors

- [constructor](../wiki/NotificationService#constructor)

### Properties

- [kernel](../wiki/NotificationService#kernel)
- [nodeId](../wiki/NotificationService#nodeid)
- [serviceName](../wiki/NotificationService#servicename)
- [notifications](../wiki/NotificationService#notifications)

### Methods

- [getNotificationById](../wiki/NotificationService#getnotificationbyid)
- [notify](../wiki/NotificationService#notify)
- [notifyError](../wiki/NotificationService#notifyerror)
- [notifySuccess](../wiki/NotificationService#notifysuccess)
- [notifyWarning](../wiki/NotificationService#notifywarning)
- [notifyInfo](../wiki/NotificationService#notifyinfo)

## Constructors

### constructor

• **new NotificationService**(`kernel`)

Creates a new instance of [NotificationService](../wiki/NotificationService).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/notification/notificationService.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L26)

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

• `Readonly` **serviceName**: [`Notification`](../wiki/ServiceName#notification) = `ServiceName.Notification`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/notification/notificationService.ts:32](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L32)

___

### notifications

• `Readonly` **notifications**: `IObservableArray`<[`Notification`](../wiki/Notification)\>

The list of active notifications that should be displayed in the UI.

#### Defined in

[src/services/notification/notificationService.ts:37](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L37)

## Methods

### getNotificationById

▸ **getNotificationById**(`id`): ``null`` \| [`Notification`](../wiki/Notification)

Gets a notification by ID.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The ID of the notification to return. |

#### Returns

``null`` \| [`Notification`](../wiki/Notification)

#### Defined in

[src/services/notification/notificationService.ts:43](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L43)

___

### notify

▸ **notify**(`content`, `title?`, `type?`, `replace?`): `void`

Creates a new notification using the provided arguments and shows it in the UI.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `content` | `string` | `undefined` | The content to display in the notification box. |
| `title?` | `string` | `undefined` | The title of the notification box. |
| `type` | [`NotificationType`](../wiki/NotificationType) | `NotificationType.Default` | The type of the notification to display. |
| `replace` | `boolean` | `false` | If true, replace any other notifications in the notification area. |

#### Returns

`void`

#### Defined in

[src/services/notification/notificationService.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L55)

___

### notifyError

▸ **notifyError**(`content`, `title?`, `replace?`): `void`

Shortcut for calling [notify](../wiki/NotificationService#notify) with the 
`type` set to [Error](../wiki/NotificationType#error).

**`See`**

[notify](../wiki/NotificationService#notify) for more details.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `content` | `string` | `undefined` |
| `title` | `string` | `'Error'` |
| `replace?` | `boolean` | `undefined` |

#### Returns

`void`

#### Defined in

[src/services/notification/notificationService.ts:82](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L82)

___

### notifySuccess

▸ **notifySuccess**(`content`, `title?`, `replace?`): `void`

Shortcut for calling [notify](../wiki/NotificationService#notify) with the 
`type` set to [Success](../wiki/NotificationType#success).

**`See`**

[notify](../wiki/NotificationService#notify) for more details.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `content` | `string` | `undefined` |
| `title` | `string` | `'Success'` |
| `replace?` | `boolean` | `undefined` |

#### Returns

`void`

#### Defined in

[src/services/notification/notificationService.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L96)

___

### notifyWarning

▸ **notifyWarning**(`content`, `title?`, `replace?`): `void`

Shortcut for calling [notify](../wiki/NotificationService#notify) with the 
`type` set to [Warning](../wiki/NotificationType#warning).

**`See`**

[notify](../wiki/NotificationService#notify) for more details.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `content` | `string` | `undefined` |
| `title` | `string` | `'Warning'` |
| `replace?` | `boolean` | `undefined` |

#### Returns

`void`

#### Defined in

[src/services/notification/notificationService.ts:110](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L110)

___

### notifyInfo

▸ **notifyInfo**(`content`, `title?`, `replace?`): `void`

Shortcut for calling [notify](../wiki/NotificationService#notify) with the 
`type` set to [Info](../wiki/NotificationType#info).

**`See`**

[notify](../wiki/NotificationService#notify) for more details.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `content` | `string` | `undefined` |
| `title` | `string` | `'Info'` |
| `replace?` | `boolean` | `undefined` |

#### Returns

`void`

#### Defined in

[src/services/notification/notificationService.ts:124](https://github.com/sledgejs/proto/blob/45a90d4/src/services/notification/notificationService.ts#L124)
