# Class: BaseTask<T\>

Base implementation for an [ITask](../wiki/ITask) which can be
used by all task implementations in the application.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `DefaultTaskType` |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`BaseTask`**

  ↳↳ [`GraphQlQueryTask`](../wiki/GraphQlQueryTask)

  ↳↳ [`GraphQlMutationTask`](../wiki/GraphQlMutationTask)

  ↳↳ [`UploadRequestTask`](../wiki/UploadRequestTask)

  ↳↳ [`BaseRouteLoadTask`](../wiki/BaseRouteLoadTask)

## Implements

- [`ITask`](../wiki/ITask)<`T`\>

## Table of contents

### Constructors

- [constructor](../wiki/BaseTask#constructor)

### Properties

- [kernel](../wiki/BaseTask#kernel)
- [nodeId](../wiki/BaseTask#nodeid)
- [delegate](../wiki/BaseTask#delegate)
- [taskId](../wiki/BaseTask#taskid)
- [label](../wiki/BaseTask#label)

### Accessors

- [abortSignal](../wiki/BaseTask#abortsignal)
- [promise](../wiki/BaseTask#promise)
- [status](../wiki/BaseTask#status)
- [result](../wiki/BaseTask#result)
- [value](../wiki/BaseTask#value)
- [error](../wiki/BaseTask#error)
- [isIdle](../wiki/BaseTask#isidle)
- [isRunning](../wiki/BaseTask#isrunning)
- [isCompleted](../wiki/BaseTask#iscompleted)
- [isError](../wiki/BaseTask#iserror)
- [isSettled](../wiki/BaseTask#issettled)
- [isAborted](../wiki/BaseTask#isaborted)

### Methods

- [run](../wiki/BaseTask#run)
- [executor](../wiki/BaseTask#executor)
- [setError](../wiki/BaseTask#seterror)
- [setCompleted](../wiki/BaseTask#setcompleted)

## Constructors

### constructor

• **new BaseTask**<`T`\>(`kernel`, `props?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | ``true`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/tasks/baseTask.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L25)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Implementation of

[ITask](../wiki/ITask).[kernel](../wiki/ITask#kernel)

#### Inherited from

[Node](../wiki/Node).[kernel](../wiki/Node#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Implementation of

[ITask](../wiki/ITask).[nodeId](../wiki/ITask#nodeid)

#### Inherited from

[Node](../wiki/Node).[nodeId](../wiki/Node#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### delegate

• `Readonly` **delegate**: [`TaskDelegate`](../wiki/TaskDelegate)<`T`\>

Delegate which manages all the logic for the task.

#### Defined in

[src/tasks/baseTask.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L35)

___

### taskId

• `Readonly` **taskId**: `string`

Gets a locally unique identifier for the task.

#### Implementation of

[ITask](../wiki/ITask).[taskId](../wiki/ITask#taskid)

#### Defined in

[src/tasks/baseTask.ts:38](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L38)

___

### label

• `Readonly` **label**: ``null`` \| `string` = `null`

Gets the user-defined label for the task.

#### Implementation of

[ITask](../wiki/ITask).[label](../wiki/ITask#label)

#### Defined in

[src/tasks/baseTask.ts:41](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L41)

## Accessors

### abortSignal

• `get` **abortSignal**(): ``null`` \| `AbortSignal`

Gets the abort signal that was provided when the instance was created.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the task will not be abortable.

#### Returns

``null`` \| `AbortSignal`

#### Implementation of

[ITask](../wiki/ITask).[abortSignal](../wiki/ITask#abortsignal)

#### Defined in

[src/tasks/baseTask.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L44)

___

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the task, once the task settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Implementation of

[ITask](../wiki/ITask).[promise](../wiki/ITask#promise)

#### Defined in

[src/tasks/baseTask.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L49)

___

### status

• `get` **status**(): [`TaskStatus`](../wiki/TaskStatus)

Gets the status of the task.

#### Returns

[`TaskStatus`](../wiki/TaskStatus)

#### Implementation of

[ITask](../wiki/ITask).[status](../wiki/ITask#status)

#### Defined in

[src/tasks/baseTask.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L54)

___

### result

• `get` **result**(): ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the task settled with.

#### Returns

``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

#### Implementation of

[ITask](../wiki/ITask).[result](../wiki/ITask#result)

#### Defined in

[src/tasks/baseTask.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L60)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the Task hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Implementation of

[ITask](../wiki/ITask).[value](../wiki/ITask#value)

#### Defined in

[src/tasks/baseTask.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L66)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the Task hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Implementation of

[ITask](../wiki/ITask).[error](../wiki/ITask#error)

#### Defined in

[src/tasks/baseTask.ts:72](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L72)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Idle](../wiki/TaskStatus#idle).

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isIdle](../wiki/ITask#isidle)

#### Defined in

[src/tasks/baseTask.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L78)

___

### isRunning

• `get` **isRunning**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Running](../wiki/TaskStatus#running).

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isRunning](../wiki/ITask#isrunning)

#### Defined in

[src/tasks/baseTask.ts:84](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L84)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Completed](../wiki/TaskStatus#completed).

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isCompleted](../wiki/ITask#iscompleted)

#### Defined in

[src/tasks/baseTask.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L90)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Error](../wiki/TaskStatus#error).

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isError](../wiki/ITask#iserror)

#### Defined in

[src/tasks/baseTask.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L96)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/ITask#iscompleted) or [isError](../wiki/ITask#iserror) is `true`.

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isSettled](../wiki/ITask#issettled)

#### Defined in

[src/tasks/baseTask.ts:102](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L102)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the Task has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Implementation of

[ITask](../wiki/ITask).[isAborted](../wiki/ITask#isaborted)

#### Defined in

[src/tasks/baseTask.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L108)

## Methods

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Starts the task.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

A Promise that gets resolved with the task result once the task settles.

#### Implementation of

[ITask](../wiki/ITask).[run](../wiki/ITask#run)

#### Defined in

[src/tasks/baseTask.ts:114](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L114)

___

### executor

▸ `Protected` `Abstract` **executor**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/tasks/baseTask.ts:130](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L130)

___

### setError

▸ `Protected` **setError**(`err`): [`Result`](../wiki/Exports#result)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/tasks/baseTask.ts:132](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L132)

___

### setCompleted

▸ `Protected` **setCompleted**(`res`): [`Result`](../wiki/Exports#result)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | `T` |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/tasks/baseTask.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L136)
