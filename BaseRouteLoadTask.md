# Class: BaseRouteLoadTask

Base class for all route load task implementations.
Abstracts away all the backing task logic and some helpers
to set the result using the resulting flow response.

## Hierarchy

- [`BaseTask`](../wiki/BaseTask)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

  ↳ **`BaseRouteLoadTask`**

  ↳↳ [`AuthRouteLoadTask`](../wiki/AuthRouteLoadTask)

  ↳↳ [`PrivateRouteLoadTask`](../wiki/PrivateRouteLoadTask)

  ↳↳ [`PublicRouteLoadTask`](../wiki/PublicRouteLoadTask)

## Table of contents

### Constructors

- [constructor](../wiki/BaseRouteLoadTask#constructor)

### Properties

- [kernel](../wiki/BaseRouteLoadTask#kernel)
- [nodeId](../wiki/BaseRouteLoadTask#nodeid)
- [delegate](../wiki/BaseRouteLoadTask#delegate)
- [taskId](../wiki/BaseRouteLoadTask#taskid)
- [label](../wiki/BaseRouteLoadTask#label)

### Accessors

- [flow](../wiki/BaseRouteLoadTask#flow)
- [flowResponse](../wiki/BaseRouteLoadTask#flowresponse)
- [abortSignal](../wiki/BaseRouteLoadTask#abortsignal)
- [promise](../wiki/BaseRouteLoadTask#promise)
- [status](../wiki/BaseRouteLoadTask#status)
- [result](../wiki/BaseRouteLoadTask#result)
- [value](../wiki/BaseRouteLoadTask#value)
- [error](../wiki/BaseRouteLoadTask#error)
- [isIdle](../wiki/BaseRouteLoadTask#isidle)
- [isRunning](../wiki/BaseRouteLoadTask#isrunning)
- [isCompleted](../wiki/BaseRouteLoadTask#iscompleted)
- [isError](../wiki/BaseRouteLoadTask#iserror)
- [isSettled](../wiki/BaseRouteLoadTask#issettled)
- [isAborted](../wiki/BaseRouteLoadTask#isaborted)

### Methods

- [executor](../wiki/BaseRouteLoadTask#executor)
- [setFlowResponse](../wiki/BaseRouteLoadTask#setflowresponse)
- [setError](../wiki/BaseRouteLoadTask#seterror)
- [run](../wiki/BaseRouteLoadTask#run)
- [setCompleted](../wiki/BaseRouteLoadTask#setcompleted)

## Constructors

### constructor

• **new BaseRouteLoadTask**(`kernel`, `props?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Overrides

[BaseTask](../wiki/BaseTask).[constructor](../wiki/BaseTask#constructor)

#### Defined in

[src/routes/baseRouteLoadTask.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L22)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[BaseTask](../wiki/BaseTask).[kernel](../wiki/BaseTask#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[BaseTask](../wiki/BaseTask).[nodeId](../wiki/BaseTask#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### delegate

• `Readonly` **delegate**: [`TaskDelegate`](../wiki/TaskDelegate)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Delegate which manages all the logic for the task.

#### Inherited from

[BaseTask](../wiki/BaseTask).[delegate](../wiki/BaseTask#delegate)

#### Defined in

[src/tasks/baseTask.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L35)

___

### taskId

• `Readonly` **taskId**: `string`

Gets a locally unique identifier for the task.

#### Inherited from

[BaseTask](../wiki/BaseTask).[taskId](../wiki/BaseTask#taskid)

#### Defined in

[src/tasks/baseTask.ts:38](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L38)

___

### label

• `Readonly` **label**: ``null`` \| `string` = `null`

Gets the user-defined label for the task.

#### Inherited from

[BaseTask](../wiki/BaseTask).[label](../wiki/BaseTask#label)

#### Defined in

[src/tasks/baseTask.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L41)

## Accessors

### flow

• `Abstract` `get` **flow**(): [`IAuthFlow`](../wiki/IAuthFlow)

The flow which will be executed by the task.
Must be initialized when initializing the task.

#### Returns

[`IAuthFlow`](../wiki/IAuthFlow)

#### Defined in

[src/routes/baseRouteLoadTask.ts:31](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L31)

___

### flowResponse

• `get` **flowResponse**(): ``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

Gets the resulting flow response if the task has settled.

#### Returns

``null`` \| [`AuthFlowResponse`](../wiki/Exports#authflowresponse)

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

BaseTask.abortSignal

#### Defined in

[src/tasks/baseTask.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L44)

___

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the task, once the task settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Inherited from

BaseTask.promise

#### Defined in

[src/tasks/baseTask.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L49)

___

### status

• `get` **status**(): [`TaskStatus`](../wiki/TaskStatus)

Gets the status of the task.

#### Returns

[`TaskStatus`](../wiki/TaskStatus)

#### Inherited from

BaseTask.status

#### Defined in

[src/tasks/baseTask.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L54)

___

### result

• `get` **result**(): ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the task settled with.

#### Returns

``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

#### Inherited from

BaseTask.result

#### Defined in

[src/tasks/baseTask.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L60)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the Task hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Inherited from

BaseTask.value

#### Defined in

[src/tasks/baseTask.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L66)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the Task hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Inherited from

BaseTask.error

#### Defined in

[src/tasks/baseTask.ts:72](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L72)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Idle](../wiki/TaskStatus#idle).

#### Returns

`boolean`

#### Inherited from

BaseTask.isIdle

#### Defined in

[src/tasks/baseTask.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L78)

___

### isRunning

• `get` **isRunning**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Running](../wiki/TaskStatus#running).

#### Returns

`boolean`

#### Inherited from

BaseTask.isRunning

#### Defined in

[src/tasks/baseTask.ts:84](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L84)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Completed](../wiki/TaskStatus#completed).

#### Returns

`boolean`

#### Inherited from

BaseTask.isCompleted

#### Defined in

[src/tasks/baseTask.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L90)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Error](../wiki/TaskStatus#error).

#### Returns

`boolean`

#### Inherited from

BaseTask.isError

#### Defined in

[src/tasks/baseTask.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L96)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/ITask#iscompleted) or [isError](../wiki/ITask#iserror) is `true`.

#### Returns

`boolean`

#### Inherited from

BaseTask.isSettled

#### Defined in

[src/tasks/baseTask.ts:102](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L102)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the Task has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Inherited from

BaseTask.isAborted

#### Defined in

[src/tasks/baseTask.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L108)

## Methods

### executor

▸ `Abstract` **executor**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

The actual task implementation function used by the base task logic.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Overrides

[BaseTask](../wiki/BaseTask).[executor](../wiki/BaseTask#executor)

#### Defined in

[src/routes/baseRouteLoadTask.ts:43](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L43)

___

### setFlowResponse

▸ `Protected` **setFlowResponse**(`res`): [`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`AuthFlowResponse`](../wiki/Exports#authflowresponse) |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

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

#### Overrides

[BaseTask](../wiki/BaseTask).[setError](../wiki/BaseTask#seterror)

#### Defined in

[src/routes/baseRouteLoadTask.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/baseRouteLoadTask.ts#L50)

___

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

Starts the task.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<[`AuthFlowResponse`](../wiki/Exports#authflowresponse)\>

A Promise that gets resolved with the task result once the task settles.

#### Inherited from

[BaseTask](../wiki/BaseTask).[run](../wiki/BaseTask#run)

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

[BaseTask](../wiki/BaseTask).[setCompleted](../wiki/BaseTask#setcompleted)

#### Defined in

[src/tasks/baseTask.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L136)
