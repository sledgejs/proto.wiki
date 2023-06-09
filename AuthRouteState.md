# Class: AuthRouteState

Represents the model for the [AuthRoute](../wiki/Exports#authroute) component.
Loads using [AuthRouteLoadTask](../wiki/AuthRouteLoadTask).

## Hierarchy

- [`BaseRouteState`](../wiki/BaseRouteState)

  ↳ **`AuthRouteState`**

## Table of contents

### Constructors

- [constructor](../wiki/AuthRouteState#constructor)

### Properties

- [kernel](../wiki/AuthRouteState#kernel)
- [nodeId](../wiki/AuthRouteState#nodeid)
- [routeType](../wiki/AuthRouteState#routetype)
- [loadTask](../wiki/AuthRouteState#loadtask)

### Accessors

- [flowResponse](../wiki/AuthRouteState#flowresponse)
- [isLoading](../wiki/AuthRouteState#isloading)
- [error](../wiki/AuthRouteState#error)
- [abortSignal](../wiki/AuthRouteState#abortsignal)

### Methods

- [attached](../wiki/AuthRouteState#attached)
- [detached](../wiki/AuthRouteState#detached)

## Constructors

### constructor

• **new AuthRouteState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[constructor](../wiki/BaseRouteState#constructor)

#### Defined in

[src/routes/auth/authRouteState.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/auth/authRouteState.ts#L16)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[BaseRouteState](../wiki/BaseRouteState).[kernel](../wiki/BaseRouteState#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[BaseRouteState](../wiki/BaseRouteState).[nodeId](../wiki/BaseRouteState#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### routeType

• `Readonly` **routeType**: [`Auth`](../wiki/RouteType#auth) = `RouteType.Auth`

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[routeType](../wiki/BaseRouteState#routetype)

#### Defined in

[src/routes/auth/authRouteState.ts:21](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/auth/authRouteState.ts#L21)

___

### loadTask

• **loadTask**: ``null`` \| [`AuthRouteLoadTask`](../wiki/AuthRouteLoadTask) = `null`

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[loadTask](../wiki/BaseRouteState#loadtask)

#### Defined in

[src/routes/auth/authRouteState.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/auth/authRouteState.ts#L23)

## Accessors

### flowResponse

• `get` **flowResponse**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Gets the resulting flow response from the load task, if the task has settled.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

#### Inherited from

BaseRouteState.flowResponse

#### Defined in

[src/routes/baseRouteState.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L40)

___

### isLoading

• `get` **isLoading**(): `boolean`

Returns `true` if the load task is running.

#### Returns

`boolean`

#### Inherited from

BaseRouteState.isLoading

#### Defined in

[src/routes/baseRouteState.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L47)

___

### error

• `get` **error**(): [`Error`](../wiki/Error)

Returns the error which occured on the load task if the task failed.

#### Returns

[`Error`](../wiki/Error)

#### Inherited from

BaseRouteState.error

#### Defined in

[src/routes/baseRouteState.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L54)

___

### abortSignal

• `get` **abortSignal**(): `AbortSignal`

Master abort signal for everything happening inside the route. 
Should be passed down to all inner async operations.

#### Returns

`AbortSignal`

#### Inherited from

BaseRouteState.abortSignal

#### Defined in

[src/routes/baseRouteState.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L64)

## Methods

### attached

▸ **attached**(): `Promise`<`void`\>

Handler for when the React component is attached to the state.

#### Returns

`Promise`<`void`\>

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[attached](../wiki/BaseRouteState#attached)

#### Defined in

[src/routes/auth/authRouteState.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/auth/authRouteState.ts#L25)

___

### detached

▸ **detached**(): `void`

Handler for when the React component is detached from the state.

#### Returns

`void`

#### Inherited from

[BaseRouteState](../wiki/BaseRouteState).[detached](../wiki/BaseRouteState#detached)

#### Defined in

[src/routes/baseRouteState.ts:76](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L76)
