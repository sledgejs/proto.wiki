# Interface: ITask<T\>

The interface for all Task implementations.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | [`DefaultTaskValueType`](../wiki/Exports#defaulttaskvaluetype) | The type of the value returned by the task. |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`ITask`**

## Implemented by

- [`BaseTask`](../wiki/BaseTask)

## Table of contents

### Properties

- [kernel](../wiki/ITask#kernel)
- [nodeId](../wiki/ITask#nodeid)
- [taskId](../wiki/ITask#taskid)
- [label](../wiki/ITask#label)
- [abortSignal](../wiki/ITask#abortsignal)
- [promise](../wiki/ITask#promise)
- [status](../wiki/ITask#status)
- [result](../wiki/ITask#result)
- [value](../wiki/ITask#value)
- [error](../wiki/ITask#error)
- [isIdle](../wiki/ITask#isidle)
- [isRunning](../wiki/ITask#isrunning)
- [isCompleted](../wiki/ITask#iscompleted)
- [isError](../wiki/ITask#iserror)
- [isSettled](../wiki/ITask#issettled)
- [isAborted](../wiki/ITask#isaborted)

### Methods

- [run](../wiki/ITask#run)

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

### taskId

• **taskId**: `string`

Gets a locally unique identifier for the task.

#### Defined in

[src/tasks/taskSchema.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L50)

___

### label

• **label**: ``null`` \| `string`

Gets the user-defined label for the task.

#### Defined in

[src/tasks/taskSchema.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L55)

___

### abortSignal

• **abortSignal**: ``null`` \| `AbortSignal`

Gets the abort signal that was provided when the instance was created.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the task will not be abortable.

#### Defined in

[src/tasks/taskSchema.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L62)

___

### promise

• **promise**: [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the task, once the task settles.

**`Remark`**

The `Promise` never rejects, since the error will be contained in the [result](../wiki/Exports#result) if it occurs.

#### Defined in

[src/tasks/taskSchema.ts:68](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L68)

___

### status

• **status**: [`TaskStatus`](../wiki/TaskStatus)

Gets the status of the task.

#### Defined in

[src/tasks/taskSchema.ts:73](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L73)

___

### result

• **result**: ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the task settled with.

#### Defined in

[src/tasks/taskSchema.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L78)

___

### value

• **value**: ``null`` \| `T`

Gets the value part of the result, or `null` if the Task hasn't settled or it failed with an error.

#### Defined in

[src/tasks/taskSchema.ts:83](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L83)

___

### error

• **error**: ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the Task hasn't settled or it completed successfully.

#### Defined in

[src/tasks/taskSchema.ts:88](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L88)

___

### isIdle

• **isIdle**: `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Idle](../wiki/TaskStatus#idle).

#### Defined in

[src/tasks/taskSchema.ts:93](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L93)

___

### isRunning

• **isRunning**: `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Running](../wiki/TaskStatus#running).

#### Defined in

[src/tasks/taskSchema.ts:98](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L98)

___

### isCompleted

• **isCompleted**: `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Completed](../wiki/TaskStatus#completed).

#### Defined in

[src/tasks/taskSchema.ts:103](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L103)

___

### isError

• **isError**: `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Error](../wiki/TaskStatus#error).

#### Defined in

[src/tasks/taskSchema.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L108)

___

### isSettled

• **isSettled**: `boolean`

Returns `true` if either [isCompleted](../wiki/ITask#iscompleted) or [isError](../wiki/ITask#iserror) is `true`.

#### Defined in

[src/tasks/taskSchema.ts:113](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L113)

___

### isAborted

• **isAborted**: `boolean`

Returns `true` if the Task has settled with an error and the error itself has the `Aborted` code.

#### Defined in

[src/tasks/taskSchema.ts:118](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L118)

## Methods

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Starts the task.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

A Promise that gets resolved with the task result once the task settles.

#### Defined in

[src/tasks/taskSchema.ts:124](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L124)
