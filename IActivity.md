# Interface: IActivity<T, TModel\>

The interface for all activity implementations.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | The type of the value returned by the activity. |
| `TModel` | `any` | The type of the object which owns this activity. |

## Implemented by

- [`BaseActivity`](../wiki/BaseActivity)

## Table of contents

### Properties

- [activityId](../wiki/IActivity#activityid)
- [label](../wiki/IActivity#label)
- [model](../wiki/IActivity#model)
- [abortSignal](../wiki/IActivity#abortsignal)
- [promise](../wiki/IActivity#promise)
- [status](../wiki/IActivity#status)
- [result](../wiki/IActivity#result)
- [value](../wiki/IActivity#value)
- [error](../wiki/IActivity#error)
- [isIdle](../wiki/IActivity#isidle)
- [isStarted](../wiki/IActivity#isstarted)
- [isCompleted](../wiki/IActivity#iscompleted)
- [isError](../wiki/IActivity#iserror)
- [isCanceled](../wiki/IActivity#iscanceled)
- [isSettled](../wiki/IActivity#issettled)
- [isAborted](../wiki/IActivity#isaborted)

### Methods

- [start](../wiki/IActivity#start)

## Properties

### activityId

• **activityId**: `string`

Gets a locally unique identifier for the activity.

#### Defined in

[src/activities/activitySchema.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L47)

___

### label

• **label**: ``null`` \| `string`

Gets the user-defined label for the activity.

#### Defined in

[src/activities/activitySchema.ts:52](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L52)

___

### model

• **model**: `TModel`

The model which owns this activity.

#### Defined in

[src/activities/activitySchema.ts:57](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L57)

___

### abortSignal

• **abortSignal**: ``null`` \| `AbortSignal`

Gets the abort signal the activity has been initialized with.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the activity will not be abortable.

#### Defined in

[src/activities/activitySchema.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L64)

___

### promise

• **promise**: [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the activity, once the activity settles.

**`Remark`**

The `Promise` never rejects, since the error will be contained in the [result](../wiki/Exports#result) if it occurs.

#### Defined in

[src/activities/activitySchema.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L71)

___

### status

• **status**: [`ActivityStatus`](../wiki/ActivityStatus)

Gets the status of the activity.

#### Defined in

[src/activities/activitySchema.ts:76](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L76)

___

### result

• **result**: ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the activity settled with.

#### Defined in

[src/activities/activitySchema.ts:81](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L81)

___

### value

• **value**: ``null`` \| `T`

Gets the value part of the result, or `null` if the activity hasn't settled or it failed with an error.

#### Defined in

[src/activities/activitySchema.ts:86](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L86)

___

### error

• **error**: ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the activity hasn't settled or it completed successfully.

#### Defined in

[src/activities/activitySchema.ts:91](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L91)

___

### isIdle

• **isIdle**: `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Idle](../wiki/ActivityStatus#idle).

#### Defined in

[src/activities/activitySchema.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L96)

___

### isStarted

• **isStarted**: `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Started](../wiki/ActivityStatus#started).

#### Defined in

[src/activities/activitySchema.ts:101](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L101)

___

### isCompleted

• **isCompleted**: `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Completed](../wiki/ActivityStatus#completed).

#### Defined in

[src/activities/activitySchema.ts:106](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L106)

___

### isError

• **isError**: `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Error](../wiki/ActivityStatus#error).

#### Defined in

[src/activities/activitySchema.ts:111](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L111)

___

### isCanceled

• **isCanceled**: `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Canceled](../wiki/ActivityStatus#canceled).

#### Defined in

[src/activities/activitySchema.ts:116](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L116)

___

### isSettled

• **isSettled**: `boolean`

Returns `true` if either [isCompleted](../wiki/IActivity#iscompleted) or [isError](../wiki/IActivity#iserror) is `true`.

#### Defined in

[src/activities/activitySchema.ts:121](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L121)

___

### isAborted

• **isAborted**: `boolean`

Returns `true` if the activity has settled with an error and the error itself has the `Aborted` code.

#### Defined in

[src/activities/activitySchema.ts:126](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L126)

## Methods

### start

▸ **start**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Starts the activity.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

A Promise that gets resolved with the activity result once the activity settles.

#### Defined in

[src/activities/activitySchema.ts:132](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L132)
