# Class: BaseRouteState

Base class for all route state implementations.
Abstracts away the abort logic on detachment and some
helper getters based on the [loadTask](../wiki/BaseRouteState#loadtask).

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`BaseRouteState`**

  ↳↳ [`AuthRouteState`](../wiki/AuthRouteState)

  ↳↳ [`PrivateRouteState`](../wiki/PrivateRouteState)

  ↳↳ [`PublicRouteState`](../wiki/PublicRouteState)

## Table of contents

### Constructors

- [constructor](../wiki/BaseRouteState#constructor)

### Properties

- [kernel](../wiki/BaseRouteState#kernel)
- [nodeId](../wiki/BaseRouteState#nodeid)

### Accessors

- [routeType](../wiki/BaseRouteState#routetype)
- [loadTask](../wiki/BaseRouteState#loadtask)
- [flowResponse](../wiki/BaseRouteState#flowresponse)
- [isLoading](../wiki/BaseRouteState#isloading)
- [error](../wiki/BaseRouteState#error)
- [abortSignal](../wiki/BaseRouteState#abortsignal)

### Methods

- [attached](../wiki/BaseRouteState#attached)
- [detached](../wiki/BaseRouteState#detached)

## Constructors

### constructor

• **new BaseRouteState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/routes/baseRouteState.ts:18](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L18)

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

## Accessors

### routeType

• `Abstract` `get` **routeType**(): [`RouteType`](../wiki/RouteType)

The qualified route type of this route state.

#### Returns

[`RouteType`](../wiki/RouteType)

#### Defined in

[src/routes/baseRouteState.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L29)

___

### loadTask

• `Abstract` `get` **loadTask**(): `any`

Gets or sets the load task for this current instance.

#### Returns

`any`

#### Defined in

[src/routes/baseRouteState.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L34)

• `Abstract` `set` **loadTask**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |

#### Returns

`void`

#### Defined in

[src/routes/baseRouteState.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L35)

___

### flowResponse

• `get` **flowResponse**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Gets the resulting flow response from the load task, if the task has settled.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

#### Defined in

[src/routes/baseRouteState.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L40)

___

### isLoading

• `get` **isLoading**(): `boolean`

Returns `true` if the load task is running.

#### Returns

`boolean`

#### Defined in

[src/routes/baseRouteState.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L47)

___

### error

• `get` **error**(): [`Error`](../wiki/Error)

Returns the error which occured on the load task if the task failed.

#### Returns

[`Error`](../wiki/Error)

#### Defined in

[src/routes/baseRouteState.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L54)

___

### abortSignal

• `get` **abortSignal**(): `AbortSignal`

Master abort signal for everything happening inside the route. 
Should be passed down to all inner async operations.

#### Returns

`AbortSignal`

#### Defined in

[src/routes/baseRouteState.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L64)

## Methods

### attached

▸ `Abstract` **attached**(): `void` \| `Promise`<`void`\>

Handler for when the React component is attached to the state.

#### Returns

`void` \| `Promise`<`void`\>

#### Defined in

[src/routes/baseRouteState.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L71)

___

### detached

▸ **detached**(): `void`

Handler for when the React component is detached from the state.

#### Returns

`void`

#### Defined in

[src/routes/baseRouteState.ts:76](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteState.ts#L76)
