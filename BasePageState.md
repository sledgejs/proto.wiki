# Class: BasePageState

Base class for all page state implementations.
Abstracts away part of the load and abort logic which most pages have.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`BasePageState`**

## Table of contents

### Constructors

- [constructor](../wiki/BasePageState#constructor)

### Properties

- [kernel](../wiki/BasePageState#kernel)
- [nodeId](../wiki/BasePageState#nodeid)
- [abortController](../wiki/BasePageState#abortcontroller)

### Accessors

- [loadTask](../wiki/BasePageState#loadtask)
- [isLoading](../wiki/BasePageState#isloading)
- [error](../wiki/BasePageState#error)
- [abortSignal](../wiki/BasePageState#abortsignal)

### Methods

- [attached](../wiki/BasePageState#attached)
- [baseAttached](../wiki/BasePageState#baseattached)
- [detached](../wiki/BasePageState#detached)
- [baseDetached](../wiki/BasePageState#basedetached)

## Constructors

### constructor

• **new BasePageState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/pages/basePageState.ts:14](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L14)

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

### abortController

• `Protected` **abortController**: ``null`` \| `AbortController` = `null`

#### Defined in

[src/pages/basePageState.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L44)

## Accessors

### loadTask

• `Abstract` `get` **loadTask**(): `any`

Gets or sets the load task for this current instance.

#### Returns

`any`

#### Defined in

[src/pages/basePageState.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L25)

• `Abstract` `set` **loadTask**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |

#### Returns

`void`

#### Defined in

[src/pages/basePageState.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L26)

___

### isLoading

• `get` **isLoading**(): `any`

Returns `true` if the load task is running.

#### Returns

`any`

#### Defined in

[src/pages/basePageState.ts:31](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L31)

___

### error

• `get` **error**(): `any`

Returns the error which occured on the load task if the task failed.

#### Returns

`any`

#### Defined in

[src/pages/basePageState.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L39)

___

### abortSignal

• `get` **abortSignal**(): ``null`` \| `AbortSignal`

Master abort signal for everything happening inside the page. 
Should be passed down to all inner async operations.

#### Returns

``null`` \| `AbortSignal`

#### Defined in

[src/pages/basePageState.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L50)

## Methods

### attached

▸ `Abstract` **attached**(): `void` \| `Promise`<`void`\>

Handler for when the React component is attached to the state.

#### Returns

`void` \| `Promise`<`void`\>

#### Defined in

[src/pages/basePageState.ts:57](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L57)

___

### baseAttached

▸ `Protected` **baseAttached**(): `void`

Core logic to be invoked for custom `attached` implementations.

#### Returns

`void`

#### Defined in

[src/pages/basePageState.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L62)

___

### detached

▸ **detached**(): `void`

Handler for when the React component is detached from the state.

#### Returns

`void`

#### Defined in

[src/pages/basePageState.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L69)

___

### baseDetached

▸ `Protected` **baseDetached**(): `void`

Core logic to be invoked for custom `detached` implementations.

#### Returns

`void`

#### Defined in

[src/pages/basePageState.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/pages/basePageState.ts#L78)
