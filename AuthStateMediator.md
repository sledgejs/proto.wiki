# Class: AuthStateMediator

Implementation of [IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator) that uses 
[AuthService](../wiki/AuthService) and the objects associated with it.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`AuthStateMediator`**

## Implements

- [`IApiRequestAuthMediator`](../wiki/IApiRequestAuthMediator)

## Table of contents

### Constructors

- [constructor](../wiki/AuthStateMediator#constructor)

### Properties

- [kernel](../wiki/AuthStateMediator#kernel)
- [nodeId](../wiki/AuthStateMediator#nodeid)

### Methods

- [getContext](../wiki/AuthStateMediator#getcontext)
- [getState](../wiki/AuthStateMediator#getstate)
- [reauthorize](../wiki/AuthStateMediator#reauthorize)
- [waitForNextState](../wiki/AuthStateMediator#waitfornextstate)

## Constructors

### constructor

• **new AuthStateMediator**(`kernel`)

Creates a new instance of the [AuthStateMediator](../wiki/AuthStateMediator) class.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/auth/authStateMediator.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateMediator.ts#L27)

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

## Methods

### getContext

▸ **getContext**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Gets the current [AuthContext](../wiki/AuthContext) of the application.

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Implementation of

[IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator).[getContext](../wiki/IApiRequestAuthMediator#getcontext)

#### Defined in

[src/services/auth/authStateMediator.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateMediator.ts#L41)

___

### getState

▸ **getState**(): [`AuthState`](../wiki/AuthState)

Gets the current [AuthState](../wiki/AuthState) of the application.

#### Returns

[`AuthState`](../wiki/AuthState)

#### Implementation of

[IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator).[getState](../wiki/IApiRequestAuthMediator#getstate)

#### Defined in

[src/services/auth/authStateMediator.ts:48](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateMediator.ts#L48)

___

### reauthorize

▸ **reauthorize**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthState`](../wiki/AuthState)\>

Runs a [RefreshContextFlow](../wiki/RefreshContextFlow) and depending on the result,
returns the corresponding [AuthState](../wiki/AuthState).
If the flow succeeds then an [Authorized](../wiki/AuthStateType#authorized) [AuthState](../wiki/AuthState) is returned.
Otherwise a redirect will happen to the appropriate auth page.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthState`](../wiki/AuthState)\>

#### Implementation of

[IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator).[reauthorize](../wiki/IApiRequestAuthMediator#reauthorize)

#### Defined in

[src/services/auth/authStateMediator.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateMediator.ts#L58)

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

#### Implementation of

[IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator).[waitForNextState](../wiki/IApiRequestAuthMediator#waitfornextstate)

#### Defined in

[src/services/auth/authStateMediator.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authStateMediator.ts#L108)
