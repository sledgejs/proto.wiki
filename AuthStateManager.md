# Class: AuthStateManager

Stores the current [AuthState](../wiki/AuthState) of the application and exposes
methods for pushing new states and listening for updates on the state
through various means.
There should always be an [AuthState](../wiki/AuthState) set.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`AuthStateManager`**

## Table of contents

### Constructors

- [constructor](../wiki/AuthStateManager#constructor)

### Properties

- [kernel](../wiki/AuthStateManager#kernel)
- [nodeId](../wiki/AuthStateManager#nodeid)
- [state](../wiki/AuthStateManager#state)

### Accessors

- [context](../wiki/AuthStateManager#context)
- [stateIterable](../wiki/AuthStateManager#stateiterable)

### Methods

- [getContext](../wiki/AuthStateManager#getcontext)
- [pushAuthorizedState](../wiki/AuthStateManager#pushauthorizedstate)
- [pushUnauthorizedState](../wiki/AuthStateManager#pushunauthorizedstate)
- [pushAuthorizingState](../wiki/AuthStateManager#pushauthorizingstate)
- [waitForNextState](../wiki/AuthStateManager#waitfornextstate)

## Constructors

### constructor

• **new AuthStateManager**(`kernel`)

Creates a new instance of the [AuthStateManager](../wiki/AuthStateManager) class.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/auth/authStateManager.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L25)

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

### state

• **state**: [`AuthState`](../wiki/AuthState)

The current [AuthState](../wiki/AuthState) set for the application.

#### Defined in

[src/services/auth/authStateManager.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L40)

## Accessors

### context

• `get` **context**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Shortcut for accessing the current [AuthContext](../wiki/AuthContext) 
using [AuthState.context](../wiki/AuthState#context).

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Defined in

[src/services/auth/authStateManager.ts:46](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L46)

___

### stateIterable

• `get` **stateIterable**(): `AsyncIterable`<[`AuthState`](../wiki/AuthState)\>

An AsyncIterable instance which yields a new [AuthState](../wiki/AuthState) 
each time one is pushed to the application.

#### Returns

`AsyncIterable`<[`AuthState`](../wiki/AuthState)\>

#### Defined in

[src/services/auth/authStateManager.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L56)

## Methods

### getContext

▸ **getContext**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Gets the current [AuthContext](../wiki/AuthContext).
Identical to [context](../wiki/AuthStateManager#context), but traces the call in development mode.

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Defined in

[src/services/auth/authStateManager.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L64)

___

### pushAuthorizedState

▸ **pushAuthorizedState**(`context`): `void`

Pushes a new [AuthState](../wiki/AuthState) of the [Authorized](../wiki/AuthStateType#authorized) type.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `context` | [`AuthContext`](../wiki/AuthContext) | The [AuthContext](../wiki/AuthContext) to be set on the new instance. |

#### Returns

`void`

#### Defined in

[src/services/auth/authStateManager.ts:73](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L73)

___

### pushUnauthorizedState

▸ **pushUnauthorizedState**(): `void`

Pushes a new [AuthState](../wiki/AuthState) of the [Unauthorized](../wiki/AuthStateType#unauthorized) type.

#### Returns

`void`

#### Defined in

[src/services/auth/authStateManager.ts:83](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L83)

___

### pushAuthorizingState

▸ **pushAuthorizingState**(`transientPermit?`): `void`

Pushes a new [AuthState](../wiki/AuthState) of the [Authorizing](../wiki/AuthStateType#authorizing) type.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `transientPermit` | ``null`` \| [`AuthPermit`](../wiki/AuthPermit) | `null` | The [AuthPermit](../wiki/AuthPermit) to be set as the transient permit on the new instance, which will probably be used to fetch the [UserIdentity](../wiki/UserIdentity) from the API. |

#### Returns

`void`

#### Defined in

[src/services/auth/authStateManager.ts:95](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L95)

___

### waitForNextState

▸ **waitForNextState**(`typeFilter?`): `Promise`<[`AuthState`](../wiki/AuthState)\>

Returns a Promise that will resolve once a new [AuthState](../wiki/AuthState) 
is pushed to the current application.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `typeFilter` | ``null`` \| `Iterable`<[`AuthStateType`](../wiki/AuthStateType)\> | `null` | A filter which will make the Promise resolve only for states that match the specified [AuthStateType](../wiki/AuthStateType) |

#### Returns

`Promise`<[`AuthState`](../wiki/AuthState)\>

#### Defined in

[src/services/auth/authStateManager.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateManager.ts#L108)
