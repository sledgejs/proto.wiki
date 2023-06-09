# Class: PrivateRouteState

Represents the model for the [PrivateRoute](../wiki/Exports#privateroute) component.
Loads using [PrivateRouteLoadTask](../wiki/PrivateRouteLoadTask).

## Hierarchy

- [`BaseRouteState`](../wiki/BaseRouteState)

  ↳ **`PrivateRouteState`**

## Table of contents

### Constructors

- [constructor](../wiki/PrivateRouteState#constructor)

### Properties

- [kernel](../wiki/PrivateRouteState#kernel)
- [nodeId](../wiki/PrivateRouteState#nodeid)
- [routeType](../wiki/PrivateRouteState#routetype)
- [loadTask](../wiki/PrivateRouteState#loadtask)

### Accessors

- [flowResponse](../wiki/PrivateRouteState#flowresponse)
- [isLoading](../wiki/PrivateRouteState#isloading)
- [error](../wiki/PrivateRouteState#error)
- [abortSignal](../wiki/PrivateRouteState#abortsignal)

### Methods

- [detached](../wiki/PrivateRouteState#detached)
- [attached](../wiki/PrivateRouteState#attached)

## Constructors

### constructor

• **new PrivateRouteState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[constructor](../wiki/BaseRouteState#constructor)

#### Defined in

[src/routes/private/privateRouteState.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteState.ts#L16)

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

• `Readonly` **routeType**: [`Private`](../wiki/RouteType#private) = `RouteType.Private`

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[routeType](../wiki/BaseRouteState#routetype)

#### Defined in

[src/routes/private/privateRouteState.ts:21](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteState.ts#L21)

___

### loadTask

• **loadTask**: ``null`` \| [`PrivateRouteLoadTask`](../wiki/PrivateRouteLoadTask) = `null`

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[loadTask](../wiki/BaseRouteState#loadtask)

#### Defined in

[src/routes/private/privateRouteState.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteState.ts#L23)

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

### detached

▸ **detached**(): `void`

Handler for when the React component is detached from the state.

#### Returns

`void`

#### Inherited from

[BaseRouteState](../wiki/BaseRouteState).[detached](../wiki/BaseRouteState#detached)

#### Defined in

[src/routes/baseRouteState.ts:76](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L76)

___

### attached

▸ **attached**(): `Promise`<`void`\>

Handler for when the React component is attached to the state.

#### Returns

`Promise`<`void`\>

#### Overrides

[BaseRouteState](../wiki/BaseRouteState).[attached](../wiki/BaseRouteState#attached)

#### Defined in

[src/routes/private/privateRouteState.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteState.ts#L25)
