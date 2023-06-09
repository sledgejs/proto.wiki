# Class: ActivityDelegate<T, TModel\>

An Activity describes user interactions like forms, dialogs, etc,
and instead of interacting with the state via events and callbacks,
an Activity reports the progress via promises (and in the future, generators).
This allows for opening, consuming the result, and closing the UI component
responsible for the interaction in the same method from the parent component.

## Type parameters

| Name |
| :------ |
| `T` |
| `TModel` |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`ActivityDelegate`**

## Table of contents

### Constructors

- [constructor](../wiki/ActivityDelegate#constructor)

### Properties

- [abortSignal](../wiki/ActivityDelegate#abortsignal)
- [model](../wiki/ActivityDelegate#model)
- [status](../wiki/ActivityDelegate#status)
- [result](../wiki/ActivityDelegate#result)
- [kernel](../wiki/ActivityDelegate#kernel)
- [nodeId](../wiki/ActivityDelegate#nodeid)

### Accessors

- [promise](../wiki/ActivityDelegate#promise)
- [value](../wiki/ActivityDelegate#value)
- [error](../wiki/ActivityDelegate#error)
- [isIdle](../wiki/ActivityDelegate#isidle)
- [isStarted](../wiki/ActivityDelegate#isstarted)
- [isCompleted](../wiki/ActivityDelegate#iscompleted)
- [isError](../wiki/ActivityDelegate#iserror)
- [isCanceled](../wiki/ActivityDelegate#iscanceled)
- [isSettled](../wiki/ActivityDelegate#issettled)
- [isAborted](../wiki/ActivityDelegate#isaborted)

### Methods

- [setStarted](../wiki/ActivityDelegate#setstarted)
- [setResult](../wiki/ActivityDelegate#setresult)
- [setCompleted](../wiki/ActivityDelegate#setcompleted)
- [setError](../wiki/ActivityDelegate#seterror)

## Constructors

### constructor

• **new ActivityDelegate**<`T`, `TModel`\>(`kernel`, `props`)

#### Type parameters

| Name |
| :------ |
| `T` |
| `TModel` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `Props`<`T`, `TModel`\> |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/activities/activityDelegate.ts:30](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L30)

## Properties

### abortSignal

• `Readonly` **abortSignal**: ``null`` \| `AbortSignal` = `null`

Gets the abort signal the activity has been initialized with.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the activity will not be abortable.

#### Defined in

[src/activities/activityDelegate.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L40)

___

### model

• `Readonly` **model**: ``null`` \| `TModel`

The model which owns this activity.

#### Defined in

[src/activities/activityDelegate.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L50)

___

### status

• **status**: [`ActivityStatus`](../wiki/ActivityStatus) = `ActivityStatus.Idle`

Gets the status of the activity.

#### Defined in

[src/activities/activityDelegate.ts:53](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L53)

___

### result

• **result**: ``null`` \| [`Result`](../wiki/Exports#result)<`T`\> = `null`

Gets the result the activity settled with.

#### Defined in

[src/activities/activityDelegate.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L56)

___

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

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the activity, once the activity settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/activities/activityDelegate.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L45)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the activity hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Defined in

[src/activities/activityDelegate.ts:59](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L59)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the activity hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Defined in

[src/activities/activityDelegate.ts:65](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L65)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Idle](../wiki/ActivityStatus#idle).

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L71)

___

### isStarted

• `get` **isStarted**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Started](../wiki/ActivityStatus#started).

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:77](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L77)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Completed](../wiki/ActivityStatus#completed).

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:83](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L83)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Error](../wiki/ActivityStatus#error).

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:89](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L89)

___

### isCanceled

• `get` **isCanceled**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Canceled](../wiki/ActivityStatus#canceled).

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:95](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L95)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/IActivity#iscompleted) or [isError](../wiki/IActivity#iserror) is `true`.

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:101](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L101)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the activity has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Defined in

[src/activities/activityDelegate.ts:107](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L107)

## Methods

### setStarted

▸ **setStarted**(): `void`

Sets the status of the activity delegate to [Started](../wiki/ActivityStatus#started)
Returns an error if the activity cannot be set to `Started`.

#### Returns

`void`

#### Defined in

[src/activities/activityDelegate.ts:116](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L116)

___

### setResult

▸ **setResult**(`res`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the result on the activity delegate and sets the appropriate
ActivtyStatus.Error or ActivtyStatus.Completed status
depending on the provided result.

#### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`Result`](../wiki/Exports#result)<`T`\> |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/activities/activityDelegate.ts:126](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L126)

___

### setCompleted

▸ **setCompleted**(`val`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the status of the activity delegate to [Completed](../wiki/ActivityStatus#completed)
and sets the result based on the provided value.

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `T` |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/activities/activityDelegate.ts:144](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L144)

___

### setError

▸ **setError**(`err`): [`Result`](../wiki/Exports#result)<`T`\>

Sets the status of the activity delegate to [Error](../wiki/ActivityStatus#error)
and sets the result based on the provided error.

#### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/Error) \| [`ErrorCode`](../wiki/ErrorCode) |

#### Returns

[`Result`](../wiki/Exports#result)<`T`\>

#### Defined in

[src/activities/activityDelegate.ts:154](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activityDelegate.ts#L154)
