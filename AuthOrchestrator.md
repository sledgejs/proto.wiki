# Class: AuthOrchestrator

Enables composition of authentication flows from discrete steps.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`AuthOrchestrator`**

## Table of contents

### Constructors

- [constructor](../wiki/AuthOrchestrator#constructor)

### Properties

- [kernel](../wiki/AuthOrchestrator#kernel)
- [nodeId](../wiki/AuthOrchestrator#nodeid)
- [abortSignal](../wiki/AuthOrchestrator#abortsignal)
- [permit](../wiki/AuthOrchestrator#permit)
- [identity](../wiki/AuthOrchestrator#identity)
- [context](../wiki/AuthOrchestrator#context)
- [error](../wiki/AuthOrchestrator#error)
- [response](../wiki/AuthOrchestrator#response)
- [flow](../wiki/AuthOrchestrator#flow)

### Accessors

- [promise](../wiki/AuthOrchestrator#promise)

### Methods

- [start](../wiki/AuthOrchestrator#start)
- [getActiveContext](../wiki/AuthOrchestrator#getactivecontext)
- [isActiveContextValid](../wiki/AuthOrchestrator#isactivecontextvalid)
- [refreshPermit](../wiki/AuthOrchestrator#refreshpermit)
- [fetchIdentity](../wiki/AuthOrchestrator#fetchidentity)
- [createAuthenticatedContext](../wiki/AuthOrchestrator#createauthenticatedcontext)
- [createAnonymousContext](../wiki/AuthOrchestrator#createanonymouscontext)
- [login](../wiki/AuthOrchestrator#login)
- [logout](../wiki/AuthOrchestrator#logout)
- [pushAuthorizedState](../wiki/AuthOrchestrator#pushauthorizedstate)
- [pushAuthorizingState](../wiki/AuthOrchestrator#pushauthorizingstate)
- [pushUnauthorizedState](../wiki/AuthOrchestrator#pushunauthorizedstate)
- [invalidate](../wiki/AuthOrchestrator#invalidate)
- [loadContext](../wiki/AuthOrchestrator#loadcontext)
- [setError](../wiki/AuthOrchestrator#seterror)
- [setSuccess](../wiki/AuthOrchestrator#setsuccess)
- [setAuthorized](../wiki/AuthOrchestrator#setauthorized)
- [setRedirectAfterLogout](../wiki/AuthOrchestrator#setredirectafterlogout)
- [setRedirectToLoginPage](../wiki/AuthOrchestrator#setredirecttologinpage)
- [setRedirectToLastPrivateRoute](../wiki/AuthOrchestrator#setredirecttolastprivateroute)
- [setPassThroughAuthRoute](../wiki/AuthOrchestrator#setpassthroughauthroute)
- [setPassThroughPrivateRoute](../wiki/AuthOrchestrator#setpassthroughprivateroute)
- [setPassThroughPublicRoute](../wiki/AuthOrchestrator#setpassthroughpublicroute)
- [setAwaitRedirect](../wiki/AuthOrchestrator#setawaitredirect)
- [runBatch](../wiki/AuthOrchestrator#runbatch)
- [batchAuthorizeFromLogin](../wiki/AuthOrchestrator#batchauthorizefromlogin)
- [batchAuthorizeFromSession](../wiki/AuthOrchestrator#batchauthorizefromsession)

## Constructors

### constructor

• **new AuthOrchestrator**(`kernel`, `props?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/auth/authOrchestrator.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L34)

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

### abortSignal

• `Readonly` **abortSignal**: ``null`` \| `AbortSignal` = `null`

The abort signal that was provided when the instance was created.

#### Defined in

[src/services/auth/authOrchestrator.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L47)

___

### permit

• **permit**: ``null`` \| [`AuthPermit`](../wiki/AuthPermit) = `null`

The local auth permit if it was successfully set from a step.

#### Defined in

[src/services/auth/authOrchestrator.ts:52](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L52)

___

### identity

• **identity**: ``null`` \| [`UserIdentity`](../wiki/UserIdentity) = `null`

The local user identity if it was successfully set from a step.

#### Defined in

[src/services/auth/authOrchestrator.ts:57](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L57)

___

### context

• **context**: ``null`` \| [`AuthContext`](../wiki/AuthContext) = `null`

The local auth context if it was successfully set from a step.

#### Defined in

[src/services/auth/authOrchestrator.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L62)

___

### error

• **error**: ``null`` \| [`Error`](../wiki/Error) = `null`

The local error if the last step failed.

#### Defined in

[src/services/auth/authOrchestrator.ts:67](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L67)

___

### response

• **response**: ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse) = `null`

The local auth flow response if the flow completed successfully with a response.

#### Defined in

[src/services/auth/authOrchestrator.ts:72](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L72)

___

### flow

• **flow**: ``null`` \| [`IAuthFlow`](../wiki/IAuthFlow) = `null`

Reference to the flow which owns this instance of the orchestrator.

#### Defined in

[src/services/auth/authOrchestrator.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L90)

## Accessors

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Returns a Promise that will resolve once the flow completes.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:79](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L79)

## Methods

### start

▸ **start**(`flow`): [`Result`](../wiki/Exports#result)<``true``\>

Marks the flow controlled by this orchestrator as started and sets
the reference to the flow on this instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `flow` | [`IAuthFlow`](../wiki/IAuthFlow) |

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L96)

___

### getActiveContext

▸ **getActiveContext**(): ``null`` \| [`AuthContext`](../wiki/AuthContext)

Returns the context which is currently set on the [AuthStateManager](../wiki/AuthStateManager).

#### Returns

``null`` \| [`AuthContext`](../wiki/AuthContext)

#### Defined in

[src/services/auth/authOrchestrator.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L108)

___

### isActiveContextValid

▸ **isActiveContextValid**(): `boolean`

Returns `true` if the context set on the [AuthStateManager](../wiki/AuthStateManager) is valid.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authOrchestrator.ts:115](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L115)

___

### refreshPermit

▸ **refreshPermit**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthPermit`](../wiki/AuthPermit)\>

Refreshes the session using the backing auth provider
and sets a new permit on the orchestrator if the step succeeds.

**`Remark`**

In this boilerplate the implementation is a stub, 
since there is no backing auth provider.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthPermit`](../wiki/AuthPermit)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:127](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L127)

___

### fetchIdentity

▸ **fetchIdentity**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`UserIdentity`](../wiki/UserIdentity)\>

Executes a query using the token from the current AuthPermit,
returns and sets the new UserIdentity on the current orchestrator instance.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`UserIdentity`](../wiki/UserIdentity)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:182](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L182)

___

### createAuthenticatedContext

▸ **createAuthenticatedContext**(): [`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

Creates a new authenticated context using the existing permit and identity
and sets it on this orchestrator.
Emits an error if either requirement (permit or identity) is missing.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:221](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L221)

___

### createAnonymousContext

▸ **createAnonymousContext**(): [`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

Creates an anonymous context and sets it on this orchestrator.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:248](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L248)

___

### login

▸ **login**(`input`): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthPermit`](../wiki/AuthPermit)\>

Signs in the user with the provided credentials using the backing auth provider.

**`Remark`**

In this boilerplate the implementation is a stub, 
since there is no backing auth provider.

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `LoginInput` |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthPermit`](../wiki/AuthPermit)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:274](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L274)

___

### logout

▸ **logout**(): [`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

Signs out the user using the backing auth provider.

**`Remark`**

In this boilerplate the implementation is a stub, 
since there is no backing auth provider.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:307](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L307)

___

### pushAuthorizedState

▸ **pushAuthorizedState**(): [`Result`](../wiki/Exports#result)<``true``\>

Pushes a new authorized state on the state manager using the existing context.
The context must exist and must be valid, otherwise an error is emitted.

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:323](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L323)

___

### pushAuthorizingState

▸ **pushAuthorizingState**(): [`Result`](../wiki/Exports#result)<``true``\>

Pushes a new authorizing state on the state manager.

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:346](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L346)

___

### pushUnauthorizedState

▸ **pushUnauthorizedState**(): [`Result`](../wiki/Exports#result)<``true``\>

Pushes a new unauthorized state on the state manager.

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:359](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L359)

___

### invalidate

▸ **invalidate**(): [`Result`](../wiki/Exports#result)<`boolean`\>

Invalidates the auth state across the application, pushing
a new unauthorized state and clearing all data on the orchestrator.

#### Returns

[`Result`](../wiki/Exports#result)<`boolean`\>

#### Defined in

[src/services/auth/authOrchestrator.ts:373](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L373)

___

### loadContext

▸ **loadContext**(): [`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

Loads the current permit from the state manager into this orchestrator.
If no permit exists, an Error is returned.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthContext`](../wiki/AuthContext)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:389](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L389)

___

### setError

▸ **setError**(`err`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final result on the orchestrator as an error result
using the provided error.

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) \| [`ErrorCode`](../wiki/ErrorCode) |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:403](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L403)

___

### setSuccess

▸ **setSuccess**(): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[Success](../wiki/AuthFlowResponseType#success) type.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:445](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L445)

___

### setAuthorized

▸ **setAuthorized**(): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[Authorized](../wiki/AuthFlowResponseType#authorized) type.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:454](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L454)

___

### setRedirectAfterLogout

▸ **setRedirectAfterLogout**(): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[RedirectAfterLogout](../wiki/AuthFlowResponseType#redirectafterlogout) type.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:463](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L463)

___

### setRedirectToLoginPage

▸ **setRedirectToLoginPage**(`props?`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[RedirectToLoginPage](../wiki/AuthFlowResponseType#redirecttologinpage) type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `Partial`<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:472](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L472)

___

### setRedirectToLastPrivateRoute

▸ **setRedirectToLastPrivateRoute**(): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[RedirectToLastContentRoute](../wiki/AuthFlowResponseType#redirecttolastcontentroute) type.

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:481](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L481)

___

### setPassThroughAuthRoute

▸ **setPassThroughAuthRoute**(`props?`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[PassThroughAuthRoute](../wiki/AuthFlowResponseType#passthroughauthroute) type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `Partial`<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:490](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L490)

___

### setPassThroughPrivateRoute

▸ **setPassThroughPrivateRoute**(`props?`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[PassThroughPrivateRoute](../wiki/AuthFlowResponseType#passthroughprivateroute) type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `Partial`<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:499](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L499)

___

### setPassThroughPublicRoute

▸ **setPassThroughPublicRoute**(`props?`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[PassThroughPublicRoute](../wiki/AuthFlowResponseType#passthroughpublicroute) type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `Partial`<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:508](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L508)

___

### setAwaitRedirect

▸ **setAwaitRedirect**(`props?`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Sets the final response of the orchestrator as a response of the
[AwaitRedirect](../wiki/AuthFlowResponseType#awaitredirect) type.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `Partial`<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:517](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L517)

___

### runBatch

▸ **runBatch**(`funcs`, `errorFuncs?`): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Executes the provided actions serially, but the last action must return an AuthFlowResponse.

#### Parameters

| Name | Type |
| :------ | :------ |
| `funcs` | [`BatchFuncList`](../wiki/Exports#batchfunclist)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |
| `errorFuncs?` | [`BatchFuncList`](../wiki/Exports#batchfunclist)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\> |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authOrchestrator.ts:525](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L525)

___

### batchAuthorizeFromLogin

▸ **batchAuthorizeFromLogin**(`input`): [`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

Pre-composed batch of steps on this orchestrator which
authenticates the user with credentials.

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `LoginInput` |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:552](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L552)

___

### batchAuthorizeFromSession

▸ **batchAuthorizeFromSession**(): [`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

Pre-composed batch of steps on this orchestrator which
authenticates the user from an existing session.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

#### Defined in

[src/services/auth/authOrchestrator.ts:568](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authOrchestrator.ts#L568)
