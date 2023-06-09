# Interface: IAuthFlow

The interface for all auth flow implementations

## Implemented by

- [`AuthRouteFlow`](../wiki/AuthRouteFlow)
- [`BaseAuthFlow`](../wiki/BaseAuthFlow)
- [`LoginFlow`](../wiki/LoginFlow)
- [`LogoutFlow`](../wiki/LogoutFlow)
- [`PrivateRouteFlow`](../wiki/PrivateRouteFlow)

## Table of contents

### Properties

- [abortSignal](../wiki/IAuthFlow#abortsignal)
- [flowName](../wiki/IAuthFlow#flowname)

### Methods

- [run](../wiki/IAuthFlow#run)

## Properties

### abortSignal

• **abortSignal**: ``null`` \| `AbortSignal`

The abort signal that was provided when the instance was created.

#### Defined in

[src/services/auth/authSchema.ts:14](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L14)

___

### flowName

• **flowName**: [`AuthFlowName`](../wiki/AuthFlowName)

The qualified name of the flow.

#### Defined in

[src/services/auth/authSchema.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L19)

## Methods

### run

▸ **run**(`...args`): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Runs the flow using the provided arguments,
and returns an auth flow response once it completes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Defined in

[src/services/auth/authSchema.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L25)
