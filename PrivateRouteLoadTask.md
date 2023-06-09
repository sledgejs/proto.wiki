# Class: PrivateRouteLoadTask

Represents the load task for a [PrivateRouteState](../wiki/PrivateRouteState).
Uses the [PrivateRouteFlow](../wiki/PrivateRouteFlow) under the hood.

## Hierarchy

- [`BaseRouteLoadTask`](../wiki/BaseRouteLoadTask)

  ↳ **`PrivateRouteLoadTask`**

## Table of contents

### Constructors

- [constructor](../wiki/PrivateRouteLoadTask#constructor)

### Properties

- [kernel](../wiki/PrivateRouteLoadTask#kernel)
- [nodeId](../wiki/PrivateRouteLoadTask#nodeid)
- [flow](../wiki/PrivateRouteLoadTask#flow)
- [delegate](../wiki/PrivateRouteLoadTask#delegate)
- [taskId](../wiki/PrivateRouteLoadTask#taskid)
- [label](../wiki/PrivateRouteLoadTask#label)

### Accessors

- [flowResponse](../wiki/PrivateRouteLoadTask#flowresponse)
- [abortSignal](../wiki/PrivateRouteLoadTask#abortsignal)
- [promise](../wiki/PrivateRouteLoadTask#promise)
- [status](../wiki/PrivateRouteLoadTask#status)
- [result](../wiki/PrivateRouteLoadTask#result)
- [value](../wiki/PrivateRouteLoadTask#value)
- [error](../wiki/PrivateRouteLoadTask#error)
- [isIdle](../wiki/PrivateRouteLoadTask#isidle)
- [isRunning](../wiki/PrivateRouteLoadTask#isrunning)
- [isCompleted](../wiki/PrivateRouteLoadTask#iscompleted)
- [isError](../wiki/PrivateRouteLoadTask#iserror)
- [isSettled](../wiki/PrivateRouteLoadTask#issettled)
- [isAborted](../wiki/PrivateRouteLoadTask#isaborted)

### Methods

- [setFlowResponse](../wiki/PrivateRouteLoadTask#setflowresponse)
- [setError](../wiki/PrivateRouteLoadTask#seterror)
- [executor](../wiki/PrivateRouteLoadTask#executor)
- [run](../wiki/PrivateRouteLoadTask#run)
- [setCompleted](../wiki/PrivateRouteLoadTask#setcompleted)

## Constructors

### constructor

• **new PrivateRouteLoadTask**(`kernel`, `props?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[constructor](../wiki/BaseRouteLoadTask#constructor)

#### Defined in

[src/routes/baseRouteLoadTask.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L22)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[kernel](../wiki/BaseRouteLoadTask#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[nodeId](../wiki/BaseRouteLoadTask#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### flow

• `Readonly` **flow**: [`PrivateRouteFlow`](../wiki/PrivateRouteFlow)

#### Overrides

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[flow](../wiki/BaseRouteLoadTask#flow)

#### Defined in

[src/routes/private/privateRouteLoadTask.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteLoadTask.ts#L16)

___

### delegate

• `Readonly` **delegate**: [`TaskDelegate`](../wiki/TaskDelegate)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Delegate which manages all the logic for the task.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[delegate](../wiki/BaseRouteLoadTask#delegate)

#### Defined in

[src/tasks/baseTask.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L35)

___

### taskId

• `Readonly` **taskId**: `string`

Gets a locally unique identifier for the task.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[taskId](../wiki/BaseRouteLoadTask#taskid)

#### Defined in

[src/tasks/baseTask.ts:38](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L38)

___

### label

• `Readonly` **label**: ``null`` \| `string` = `null`

Gets the user-defined label for the task.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[label](../wiki/BaseRouteLoadTask#label)

#### Defined in

[src/tasks/baseTask.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L41)

## Accessors

### flowResponse

• `get` **flowResponse**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Gets the resulting flow response if the task has settled.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

#### Inherited from

BaseRouteLoadTask.flowResponse

#### Defined in

[src/routes/baseRouteLoadTask.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L36)

___

### abortSignal

• `get` **abortSignal**(): ``null`` \| `AbortSignal`

Gets the abort signal that was provided when the instance was created.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the task will not be abortable.

#### Returns

``null`` \| `AbortSignal`

#### Inherited from

BaseRouteLoadTask.abortSignal

#### Defined in

[src/tasks/baseTask.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L44)

___

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the task, once the task settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Inherited from

BaseRouteLoadTask.promise

#### Defined in

[src/tasks/baseTask.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L49)

___

### status

• `get` **status**(): [`TaskStatus`](../wiki/TaskStatus)

Gets the status of the task.

#### Returns

[`TaskStatus`](../wiki/TaskStatus)

#### Inherited from

BaseRouteLoadTask.status

#### Defined in

[src/tasks/baseTask.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L54)

___

### result

• `get` **result**(): ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the task settled with.

#### Returns

``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

#### Inherited from

BaseRouteLoadTask.result

#### Defined in

[src/tasks/baseTask.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L60)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the Task hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Inherited from

BaseRouteLoadTask.value

#### Defined in

[src/tasks/baseTask.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L66)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the Task hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Inherited from

BaseRouteLoadTask.error

#### Defined in

[src/tasks/baseTask.ts:72](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L72)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Idle](../wiki/TaskStatus#idle).

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isIdle

#### Defined in

[src/tasks/baseTask.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L78)

___

### isRunning

• `get` **isRunning**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Running](../wiki/TaskStatus#running).

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isRunning

#### Defined in

[src/tasks/baseTask.ts:84](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L84)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Completed](../wiki/TaskStatus#completed).

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isCompleted

#### Defined in

[src/tasks/baseTask.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L90)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Error](../wiki/TaskStatus#error).

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isError

#### Defined in

[src/tasks/baseTask.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L96)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/ITask#iscompleted) or [isError](../wiki/ITask#iserror) is `true`.

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isSettled

#### Defined in

[src/tasks/baseTask.ts:102](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L102)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the Task has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Inherited from

BaseRouteLoadTask.isAborted

#### Defined in

[src/tasks/baseTask.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L108)

## Methods

### setFlowResponse

▸ `Protected` **setFlowResponse**(`res`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`AuthFlowResponse`](../wiki/Exports#authflowresponse) |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[setFlowResponse](../wiki/BaseRouteLoadTask#setflowresponse)

#### Defined in

[src/routes/baseRouteLoadTask.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L45)

___

### setError

▸ `Protected` **setError**(`err`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[setError](../wiki/BaseRouteLoadTask#seterror)

#### Defined in

[src/routes/baseRouteLoadTask.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L50)

___

### executor

▸ **executor**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

The actual task implementation function used by the base task logic.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Overrides

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[executor](../wiki/BaseRouteLoadTask#executor)

#### Defined in

[src/routes/private/privateRouteLoadTask.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRouteLoadTask.ts#L20)

___

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Starts the task.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

A Promise that gets resolved with the task result once the task settles.

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[run](../wiki/BaseRouteLoadTask#run)

#### Defined in

[src/tasks/baseTask.ts:114](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L114)

___

### setCompleted

▸ `Protected` **setCompleted**(`res`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`AuthFlowResponse`](../wiki/Exports#authflowresponse) |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Inherited from

[BaseRouteLoadTask](../wiki/BaseRouteLoadTask).[setCompleted](../wiki/BaseRouteLoadTask#setcompleted)

#### Defined in

[src/tasks/baseTask.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L136)
