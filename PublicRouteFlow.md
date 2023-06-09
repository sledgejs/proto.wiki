# Class: PublicRouteFlow

Handles the authentication logic for [PublicRoute](../wiki/Exports#publicroute).
The flow has the following steps:

1. If the user is authorized and a valid [AuthContext](../wiki/AuthContext) exists,
then show the requested public route. Otherwise, go to step 2.

2. Attempt to refresh the session. If this operation succeeds, 
show the requested public route. Otherwise, go to step 3.

3. Create a new [Anonymous](../wiki/AuthContextType#anonymous) [AuthContext](../wiki/AuthContext),
Push the [Authorized](../wiki/AuthStateType#authorized) state to the application 
and show the requested public route.

## Hierarchy

- [`BaseAuthFlow`](../wiki/BaseAuthFlow)

  ↳ **`PublicRouteFlow`**

## Table of contents

### Constructors

- [constructor](../wiki/PublicRouteFlow#constructor)

### Properties

- [kernel](../wiki/PublicRouteFlow#kernel)
- [nodeId](../wiki/PublicRouteFlow#nodeid)
- [abortSignal](../wiki/PublicRouteFlow#abortsignal)
- [orchestrator](../wiki/PublicRouteFlow#orchestrator)
- [flowName](../wiki/PublicRouteFlow#flowname)

### Accessors

- [response](../wiki/PublicRouteFlow#response)

### Methods

- [run](../wiki/PublicRouteFlow#run)

## Constructors

### constructor

• **new PublicRouteFlow**(`kernel`, `props?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Inherited from

[BaseAuthFlow](../wiki/BaseAuthFlow).[constructor](../wiki/BaseAuthFlow#constructor)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L22)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[BaseAuthFlow](../wiki/BaseAuthFlow).[kernel](../wiki/BaseAuthFlow#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[BaseAuthFlow](../wiki/BaseAuthFlow).[nodeId](../wiki/BaseAuthFlow#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### abortSignal

• `Readonly` **abortSignal**: ``null`` \| `AbortSignal` = `null`

The abort signal that was provided when the instance was created.

#### Inherited from

[BaseAuthFlow](../wiki/BaseAuthFlow).[abortSignal](../wiki/BaseAuthFlow#abortsignal)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L39)

___

### orchestrator

• `Readonly` **orchestrator**: [`AuthOrchestrator`](../wiki/AuthOrchestrator)

The backing auth orchestrator for this flow.

#### Inherited from

[BaseAuthFlow](../wiki/BaseAuthFlow).[orchestrator](../wiki/BaseAuthFlow#orchestrator)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L44)

___

### flowName

• `Readonly` **flowName**: [`PublicRoute`](../wiki/AuthFlowName#publicroute) = `AuthFlowName.PublicRoute`

The qualified name of the flow.

#### Overrides

[BaseAuthFlow](../wiki/BaseAuthFlow).[flowName](../wiki/BaseAuthFlow#flowname)

#### Defined in

[src/services/auth/flows/publicRouteFlow.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/publicRouteFlow.ts#L25)

## Accessors

### response

• `get` **response**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Returns the flow response from the orchestrator, once the flow completes.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

#### Inherited from

BaseAuthFlow.response

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L49)

## Methods

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Runs the flow using the provided arguments,
and returns an auth flow response once it completes.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Overrides

[BaseAuthFlow](../wiki/BaseAuthFlow).[run](../wiki/BaseAuthFlow#run)

#### Defined in

[src/services/auth/flows/publicRouteFlow.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/publicRouteFlow.ts#L27)
