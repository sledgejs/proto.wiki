# Class: BaseAuthFlow

Base class for all auth flow implementations.
Abstracts away the abort logic, the creation of the orchestrator
and exposes some shortcut getters.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`BaseAuthFlow`**

  ↳↳ [`AuthRouteFlow`](../wiki/AuthRouteFlow)

  ↳↳ [`PrivateRouteFlow`](../wiki/PrivateRouteFlow)

  ↳↳ [`PublicRouteFlow`](../wiki/PublicRouteFlow)

  ↳↳ [`LoginFlow`](../wiki/LoginFlow)

  ↳↳ [`LogoutFlow`](../wiki/LogoutFlow)

  ↳↳ [`RefreshContextFlow`](../wiki/RefreshContextFlow)

## Implements

- [`IAuthFlow`](../wiki/IAuthFlow)

## Table of contents

### Constructors

- [constructor](../wiki/BaseAuthFlow#constructor)

### Properties

- [kernel](../wiki/BaseAuthFlow#kernel)
- [nodeId](../wiki/BaseAuthFlow#nodeid)
- [abortSignal](../wiki/BaseAuthFlow#abortsignal)
- [orchestrator](../wiki/BaseAuthFlow#orchestrator)

### Accessors

- [flowName](../wiki/BaseAuthFlow#flowname)
- [response](../wiki/BaseAuthFlow#response)

### Methods

- [run](../wiki/BaseAuthFlow#run)

## Constructors

### constructor

• **new BaseAuthFlow**(`kernel`, `props?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L22)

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

#### Implementation of

[IAuthFlow](../wiki/IAuthFlow).[abortSignal](../wiki/IAuthFlow#abortsignal)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L39)

___

### orchestrator

• `Readonly` **orchestrator**: [`AuthOrchestrator`](../wiki/AuthOrchestrator)

The backing auth orchestrator for this flow.

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L44)

## Accessors

### flowName

• `Abstract` `get` **flowName**(): [`AuthFlowName`](../wiki/AuthFlowName)

The qualified name of the flow.

#### Returns

[`AuthFlowName`](../wiki/AuthFlowName)

#### Implementation of

[IAuthFlow](../wiki/IAuthFlow).[flowName](../wiki/IAuthFlow#flowname)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:37](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L37)

___

### response

• `get` **response**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Returns the flow response from the orchestrator, once the flow completes.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L49)

## Methods

### run

▸ `Abstract` **run**(`...args`): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Runs the flow using the provided arguments,
and returns an auth flow response once it completes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Implementation of

[IAuthFlow](../wiki/IAuthFlow).[run](../wiki/IAuthFlow#run)

#### Defined in

[src/services/auth/flows/baseAuthFlow.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/flows/baseAuthFlow.ts#L54)
