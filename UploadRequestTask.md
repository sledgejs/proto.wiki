# Class: UploadRequestTask

Wrapper for an upload task on a provided url.
Exposes upload progress information.
Uses axios behind the scenes because it was too complicated for the people
writing the fetch spec to include progress information.

## Hierarchy

- [`BaseTask`](../wiki/BaseTask)

  ↳ **`UploadRequestTask`**

## Table of contents

### Constructors

- [constructor](../wiki/UploadRequestTask#constructor)

### Properties

- [kernel](../wiki/UploadRequestTask#kernel)
- [nodeId](../wiki/UploadRequestTask#nodeid)
- [url](../wiki/UploadRequestTask#url)
- [file](../wiki/UploadRequestTask#file)
- [data](../wiki/UploadRequestTask#data)
- [totalBytes](../wiki/UploadRequestTask#totalbytes)
- [loadedBytes](../wiki/UploadRequestTask#loadedbytes)
- [delegate](../wiki/UploadRequestTask#delegate)
- [taskId](../wiki/UploadRequestTask#taskid)
- [label](../wiki/UploadRequestTask#label)

### Accessors

- [progressRatio](../wiki/UploadRequestTask#progressratio)
- [abortSignal](../wiki/UploadRequestTask#abortsignal)
- [promise](../wiki/UploadRequestTask#promise)
- [status](../wiki/UploadRequestTask#status)
- [result](../wiki/UploadRequestTask#result)
- [value](../wiki/UploadRequestTask#value)
- [error](../wiki/UploadRequestTask#error)
- [isIdle](../wiki/UploadRequestTask#isidle)
- [isRunning](../wiki/UploadRequestTask#isrunning)
- [isCompleted](../wiki/UploadRequestTask#iscompleted)
- [isError](../wiki/UploadRequestTask#iserror)
- [isSettled](../wiki/UploadRequestTask#issettled)
- [isAborted](../wiki/UploadRequestTask#isaborted)

### Methods

- [executor](../wiki/UploadRequestTask#executor)
- [run](../wiki/UploadRequestTask#run)
- [setError](../wiki/UploadRequestTask#seterror)
- [setCompleted](../wiki/UploadRequestTask#setcompleted)

## Constructors

### constructor

• **new UploadRequestTask**(`kernel`, `props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `Props` |

#### Overrides

[BaseTask](../wiki/BaseTask).[constructor](../wiki/BaseTask#constructor)

#### Defined in

[src/services/api/uploadRequestTask.ts:32](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L32)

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

### url

• `Readonly` **url**: `string`

The URL to which to upload the file.

#### Defined in

[src/services/api/uploadRequestTask.ts:51](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L51)

___

### file

• `Readonly` **file**: `File`

The file to upload.

#### Defined in

[src/services/api/uploadRequestTask.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L56)

___

### data

• `Optional` `Readonly` **data**: `UploadRequestFormField`[]

Collection of form fields to send in the multipart request.

#### Defined in

[src/services/api/uploadRequestTask.ts:61](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L61)

___

### totalBytes

• **totalBytes**: `number` = `0`

The number of total bytes that need to be transferred once
this information becomes available.

#### Defined in

[src/services/api/uploadRequestTask.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L69)

___

### loadedBytes

• **loadedBytes**: `number` = `0`

The number of bytes that has already been transferred.

#### Defined in

[src/services/api/uploadRequestTask.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L74)

___

### delegate

• `Readonly` **delegate**: [`TaskDelegate`](../wiki/TaskDelegate)<``true``\>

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

### progressRatio

• `get` **progressRatio**(): `number`

The ratio of uploaded to total bytes.

#### Returns

`number`

#### Defined in

[src/services/api/uploadRequestTask.ts:79](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L79)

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

▸ `Protected` **executor**(): [`AsyncResult`](../wiki/Exports#asyncresult)

Implementation of [executor](../wiki/BaseTask#executor) which runs the actual request.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)

#### Overrides

[BaseTask](../wiki/BaseTask).[executor](../wiki/BaseTask#executor)

#### Defined in

[src/services/api/uploadRequestTask.ts:87](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/uploadRequestTask.ts#L87)

___

### run

▸ **run**(): [`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

Starts the task.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<``true``\>

A Promise that gets resolved with the task result once the task settles.

#### Inherited from

[BaseTask](../wiki/BaseTask).[run](../wiki/BaseTask#run)

#### Defined in

[src/tasks/baseTask.ts:114](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L114)

___

### setError

▸ `Protected` **setError**(`err`): [`Result`](../wiki/Exports#result)<``true``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) |

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Inherited from

[BaseTask](../wiki/BaseTask).[setError](../wiki/BaseTask#seterror)

#### Defined in

[src/tasks/baseTask.ts:132](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L132)

___

### setCompleted

▸ `Protected` **setCompleted**(`res`): [`Result`](../wiki/Exports#result)<``true``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | ``true`` |

#### Returns

[`Result`](../wiki/Exports#result)<``true``\>

#### Inherited from

[BaseTask](../wiki/BaseTask).[setCompleted](../wiki/BaseTask#setcompleted)

#### Defined in

[src/tasks/baseTask.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/baseTask.ts#L136)
