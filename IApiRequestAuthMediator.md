# Interface: IApiRequestAuthMediator

Represents an object that can be implemented by various auth providers 
which can then be passed an used by API requests to handle authorization.

## Implemented by

- [`AuthStateMediator`](../wiki/AuthStateMediator)

## Table of contents

### Methods

- [getState](../wiki/IApiRequestAuthMediator#getstate)
- [getContext](../wiki/IApiRequestAuthMediator#getcontext)
- [waitForNextState](../wiki/IApiRequestAuthMediator#waitfornextstate)
- [reauthorize](../wiki/IApiRequestAuthMediator#reauthorize)

## Methods

### getState

▸ **getState**(): [`AuthState`](../wiki/AuthState)

Gets the current `AuthState` of the mediated environment.

#### Returns

[`AuthState`](../wiki/AuthState)

#### Defined in

[src/services/api/apiInteropSchema.ts:15](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L15)

___

### getContext

▸ **getContext**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Gets the current `AuthContext` of the mediated context, or `null` if
the current environment is not an `Authorized` one.

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Defined in

[src/services/api/apiInteropSchema.ts:21](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L21)

___

### waitForNextState

▸ **waitForNextState**(`typeFilter?`): `Promise`<[`AuthState`](../wiki/AuthState)\>

Returns a Promise that will resolve once a new `AuthState` 
is pushed to the current mediated environment.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeFilter?` | ``null`` \| `Iterable`<[`AuthStateType`](../wiki/AuthStateType)\> | A filter which will make the Promise resolve only for states that match the specified [AuthStateType](../wiki/AuthStateType) |

#### Returns

`Promise`<[`AuthState`](../wiki/AuthState)\>

#### Defined in

[src/services/api/apiInteropSchema.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L29)

___

### reauthorize

▸ **reauthorize**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthState`](../wiki/AuthState)\>

Requests to the mediator to trigger a reauthorization and returns the new `AuthState`
once the operation is completed. The new `AuthState` can have any type, including
the `Unauthorized` one, if the reauthorization failed.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthState`](../wiki/AuthState)\>

#### Defined in

[src/services/api/apiInteropSchema.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L36)
