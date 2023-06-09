# Class: AuthService

Service which manages authentication and authorization for the application.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`AuthService`**

## Table of contents

### Constructors

- [constructor](../wiki/AuthService#constructor)

### Properties

- [kernel](../wiki/AuthService#kernel)
- [nodeId](../wiki/AuthService#nodeid)
- [serviceName](../wiki/AuthService#servicename)
- [stateManager](../wiki/AuthService#statemanager)
- [initialFlow](../wiki/AuthService#initialflow)
- [currentFlow](../wiki/AuthService#currentflow)

### Accessors

- [context](../wiki/AuthService#context)
- [permit](../wiki/AuthService#permit)
- [identity](../wiki/AuthService#identity)
- [canRunFlow](../wiki/AuthService#canrunflow)

### Methods

- [enterFlow](../wiki/AuthService#enterflow)
- [exitFlow](../wiki/AuthService#exitflow)

## Constructors

### constructor

• **new AuthService**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/auth/authService.ts:18](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L18)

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

• `Readonly` **serviceName**: [`Auth`](../wiki/ServiceName#auth) = `ServiceName.Auth`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/auth/authService.ts:24](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L24)

___

### stateManager

• `Readonly` **stateManager**: [`AuthStateManager`](../wiki/AuthStateManager)

Reference to the object which manages the authentication and authorization state.

#### Defined in

[src/services/auth/authService.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L29)

___

### initialFlow

• **initialFlow**: ``null`` \| [`IAuthFlow`](../wiki/IAuthFlow) = `null`

A reference to the first auth flow that was run on this service.

#### Defined in

[src/services/auth/authService.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L55)

___

### currentFlow

• **currentFlow**: ``null`` \| [`IAuthFlow`](../wiki/IAuthFlow) = `null`

A reference to the current auth flow that is currently running on this service.

#### Defined in

[src/services/auth/authService.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L60)

## Accessors

### context

• `get` **context**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Gets the current `AuthContext` if there is one set on `AuthStateManager`, or `null` otherwise.

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Defined in

[src/services/auth/authService.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L34)

___

### permit

• `get` **permit**(): ``null`` \| [`AuthPermit`](../wiki/AuthPermit)

Gets the current `AuthPermit` if there is one set on `AuthStateManager`, or `null` otherwise.

#### Returns

``null`` \| [`AuthPermit`](../wiki/AuthPermit)

#### Defined in

[src/services/auth/authService.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L41)

___

### identity

• `get` **identity**(): ``null`` \| [`UserIdentity`](../wiki/UserIdentity)

Gets the current `UserIdentity` if there is one set on `AuthStateManager`, or `null` otherwise.

#### Returns

``null`` \| [`UserIdentity`](../wiki/UserIdentity)

#### Defined in

[src/services/auth/authService.ts:48](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L48)

___

### canRunFlow

• `get` **canRunFlow**(): `boolean`

Returns `true` if a flow can be currently started on this service.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authService.ts:65](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L65)

## Methods

### enterFlow

▸ **enterFlow**(`flow`): `void`

Registers a flow into this service, marks it as running and
registers a reference to it.

#### Parameters

| Name | Type |
| :------ | :------ |
| `flow` | [`IAuthFlow`](../wiki/IAuthFlow) |

#### Returns

`void`

#### Defined in

[src/services/auth/authService.ts:73](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L73)

___

### exitFlow

▸ **exitFlow**(): `void`

Marks the current flow that was registered on this service as settled
and removes the reference to it.

#### Returns

`void`

#### Defined in

[src/services/auth/authService.ts:87](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authService.ts#L87)
