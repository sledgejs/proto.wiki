# Class: TaskDelegate<T\>

Delegate object which handles all task related logic.
Ideally this should only be used by [BaseTask](../wiki/BaseTask) but this class
exists in order to allow for other types of tasks to be easily implemented.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | ``true`` |

## Hierarchy

- `DevAnnotatedObject`

- [`Node`](../wiki/Node)

  ↳ **`TaskDelegate`**

## Table of contents

### Constructors

- [constructor](../wiki/TaskDelegate#constructor)

### Properties

- [kernel](../wiki/TaskDelegate#kernel)
- [nodeId](../wiki/TaskDelegate#nodeid)
- [abortSignal](../wiki/TaskDelegate#abortsignal)
- [status](../wiki/TaskDelegate#status)
- [result](../wiki/TaskDelegate#result)

### Accessors

- [promise](../wiki/TaskDelegate#promise)
- [value](../wiki/TaskDelegate#value)
- [error](../wiki/TaskDelegate#error)
- [isIdle](../wiki/TaskDelegate#isidle)
- [isRunning](../wiki/TaskDelegate#isrunning)
- [isCompleted](../wiki/TaskDelegate#iscompleted)
- [isError](../wiki/TaskDelegate#iserror)
- [isSettled](../wiki/TaskDelegate#issettled)
- [isAborted](../wiki/TaskDelegate#isaborted)

### Methods

- [setRunning](../wiki/TaskDelegate#setrunning)
- [setResult](../wiki/TaskDelegate#setresult)
- [setCompleted](../wiki/TaskDelegate#setcompleted)
- [setError](../wiki/TaskDelegate#seterror)

## Constructors

### constructor

• **new TaskDelegate**<`T`\>(`kernel`, `props?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | ``true`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | [`AbortableProps`](../wiki/Exports#abortableprops) |

#### Inherited from

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/tasks/taskDelegate.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L26)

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

Gets the abort signal that was provided when the instance was created.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the task will not be abortable.

#### Defined in

[src/tasks/taskDelegate.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L34)

___

### status

• **status**: [`TaskStatus`](../wiki/TaskStatus) = `TaskStatus.Idle`

Gets the status of the task.

#### Defined in

[src/tasks/taskDelegate.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L44)

___

### result

• **result**: ``null`` \| [`Result`](../wiki/Exports#result)<`T`\> = `null`

Gets the result the task settled with.

#### Defined in

[src/tasks/taskDelegate.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L47)

## Accessors

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the task, once the task settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/tasks/taskDelegate.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L39)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the Task hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Defined in

[src/tasks/taskDelegate.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L50)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the Task hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Defined in

[src/tasks/taskDelegate.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L56)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Idle](../wiki/TaskStatus#idle).

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L62)

___

### isRunning

• `get` **isRunning**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Running](../wiki/TaskStatus#running).

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:68](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L68)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Completed](../wiki/TaskStatus#completed).

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L74)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/ITask#status) is set to [Error](../wiki/TaskStatus#error).

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:80](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L80)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/ITask#iscompleted) or [isError](../wiki/ITask#iserror) is `true`.

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:86](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L86)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the Task has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Defined in

[src/tasks/taskDelegate.ts:92](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L92)

## Methods

### setRunning

▸ **setRunning**(): [`Result`](../wiki/Exports#result)<`unknown`\>

Sets the status of the task delegate to [Running](../wiki/TaskStatus#running)
Returns an error if the task cannot be set to running.

#### Returns

[`Result`](../wiki/Exports#result)<`unknown`\>

#### Defined in

[src/tasks/taskDelegate.ts:101](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L101)

___

### setResult

▸ **setResult**(`res`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the result on the task delegate and sets the appropriate
[Error](../wiki/TaskStatus#error) or [Completed](../wiki/TaskStatus#completed) status
depending on the provided result.

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`Result`](../wiki/Exports#result)<`T`\> |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/tasks/taskDelegate.ts:118](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L118)

___

### setCompleted

▸ **setCompleted**(`val`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the status of the task delegate to [Completed](../wiki/TaskStatus#completed)
and sets the result based on the provided value.

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `T` |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/tasks/taskDelegate.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L136)

___

### setError

▸ **setError**(`err`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the status of the task delegate to [Error](../wiki/TaskStatus#error)
and sets the result based on the provided error.

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) \| [`ErrorCode`](../wiki/ErrorCode) |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/tasks/taskDelegate.ts:146](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskDelegate.ts#L146)
