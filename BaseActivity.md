# Class: BaseActivity<T, TModel\>

Base implementation for an [IActivity](../wiki/IActivity) which can be
used by all activity implementations in the application.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `DefaultActivityValueType` |
| `TModel` | `any` |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`BaseActivity`**

## Implements

- [`IActivity`](../wiki/IActivity)<`T`\>

## Table of contents

### Constructors

- [constructor](../wiki/BaseActivity#constructor)

### Properties

- [delegate](../wiki/BaseActivity#delegate)
- [activityId](../wiki/BaseActivity#activityid)
- [label](../wiki/BaseActivity#label)
- [kernel](../wiki/BaseActivity#kernel)
- [nodeId](../wiki/BaseActivity#nodeid)

### Accessors

- [model](../wiki/BaseActivity#model)
- [abortSignal](../wiki/BaseActivity#abortsignal)
- [promise](../wiki/BaseActivity#promise)
- [status](../wiki/BaseActivity#status)
- [result](../wiki/BaseActivity#result)
- [value](../wiki/BaseActivity#value)
- [error](../wiki/BaseActivity#error)
- [isIdle](../wiki/BaseActivity#isidle)
- [isStarted](../wiki/BaseActivity#isstarted)
- [isCompleted](../wiki/BaseActivity#iscompleted)
- [isError](../wiki/BaseActivity#iserror)
- [isCanceled](../wiki/BaseActivity#iscanceled)
- [isSettled](../wiki/BaseActivity#issettled)
- [isAborted](../wiki/BaseActivity#isaborted)

### Methods

- [start](../wiki/BaseActivity#start)
- [executor](../wiki/BaseActivity#executor)
- [setError](../wiki/BaseActivity#seterror)
- [setCompleted](../wiki/BaseActivity#setcompleted)

## Constructors

### constructor

• **new BaseActivity**<`T`, `TModel`\>(`kernel`, `props?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | ``true`` |
| `TModel` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `Props`<``true``, `any`\> |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/activities/baseActivity.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L26)

## Properties

### delegate

• `Readonly` **delegate**: [`ActivityDelegate`](../wiki/ActivityDelegate)<`T`, `TModel`\>

Delegate which manages all the logic for the activity.

#### Defined in

[src/activities/baseActivity.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L36)

___

### activityId

• `Readonly` **activityId**: `string`

Gets a locally unique identifier for the activity.

#### Implementation of

[IActivity](../wiki/IActivity).[activityId](../wiki/IActivity#activityid)

#### Defined in

[src/activities/baseActivity.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L39)

___

### label

• `Readonly` **label**: ``null`` \| `string` = `null`

Gets the user-defined label for the activity.

#### Implementation of

[IActivity](../wiki/IActivity).[label](../wiki/IActivity#label)

#### Defined in

[src/activities/baseActivity.ts:42](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L42)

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

### model

• `get` **model**(): ``null`` \| `TModel`

The model which owns this activity.

#### Returns

``null`` \| `TModel`

#### Implementation of

[IActivity](../wiki/IActivity).[model](../wiki/IActivity#model)

#### Defined in

[src/activities/baseActivity.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L45)

___

### abortSignal

• `get` **abortSignal**(): ``null`` \| `AbortSignal`

Gets the abort signal the activity has been initialized with.
If an abort signal was provided in the constructor, it will be returned.
Otherwise `null` will be returned and the activity will not be abortable.

#### Returns

``null`` \| `AbortSignal`

#### Implementation of

[IActivity](../wiki/IActivity).[abortSignal](../wiki/IActivity#abortsignal)

#### Defined in

[src/activities/baseActivity.ts:50](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L50)

___

### promise

• `get` **promise**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Gets a promise that resolves with the result of the activity, once the activity settles.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Implementation of

[IActivity](../wiki/IActivity).[promise](../wiki/IActivity#promise)

#### Defined in

[src/activities/baseActivity.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L55)

___

### status

• `get` **status**(): [`ActivityStatus`](../wiki/ActivityStatus)

Gets the status of the activity.

#### Returns

[`ActivityStatus`](../wiki/ActivityStatus)

#### Implementation of

[IActivity](../wiki/IActivity).[status](../wiki/IActivity#status)

#### Defined in

[src/activities/baseActivity.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L60)

___

### result

• `get` **result**(): ``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

Gets the result the activity settled with.

#### Returns

``null`` \| [`Result`](../wiki/Exports#result)<`T`\>

#### Implementation of

[IActivity](../wiki/IActivity).[result](../wiki/IActivity#result)

#### Defined in

[src/activities/baseActivity.ts:66](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L66)

___

### value

• `get` **value**(): ``null`` \| `T`

Gets the value part of the result, or `null` if the activity hasn't settled or it failed with an error.

#### Returns

``null`` \| `T`

#### Implementation of

[IActivity](../wiki/IActivity).[value](../wiki/IActivity#value)

#### Defined in

[src/activities/baseActivity.ts:72](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L72)

___

### error

• `get` **error**(): ``null`` \| [`Error`](../wiki/Error)

Gets the error part of the result, or `null` if the activity hasn't settled or it completed successfully.

#### Returns

``null`` \| [`Error`](../wiki/Error)

#### Implementation of

[IActivity](../wiki/IActivity).[error](../wiki/IActivity#error)

#### Defined in

[src/activities/baseActivity.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L78)

___

### isIdle

• `get` **isIdle**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Idle](../wiki/ActivityStatus#idle).

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isIdle](../wiki/IActivity#isidle)

#### Defined in

[src/activities/baseActivity.ts:84](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L84)

___

### isStarted

• `get` **isStarted**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Started](../wiki/ActivityStatus#started).

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isStarted](../wiki/IActivity#isstarted)

#### Defined in

[src/activities/baseActivity.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L90)

___

### isCompleted

• `get` **isCompleted**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Completed](../wiki/ActivityStatus#completed).

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isCompleted](../wiki/IActivity#iscompleted)

#### Defined in

[src/activities/baseActivity.ts:96](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L96)

___

### isError

• `get` **isError**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Error](../wiki/ActivityStatus#error).

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isError](../wiki/IActivity#iserror)

#### Defined in

[src/activities/baseActivity.ts:102](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L102)

___

### isCanceled

• `get` **isCanceled**(): `boolean`

Returns `true` if [status](../wiki/IActivity#status) is set to [Error](../wiki/ActivityStatus#error).

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isCanceled](../wiki/IActivity#iscanceled)

#### Defined in

[src/activities/baseActivity.ts:108](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L108)

___

### isSettled

• `get` **isSettled**(): `boolean`

Returns `true` if either [isCompleted](../wiki/IActivity#iscompleted) or [isError](../wiki/IActivity#iserror) is `true`.

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isSettled](../wiki/IActivity#issettled)

#### Defined in

[src/activities/baseActivity.ts:114](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L114)

___

### isAborted

• `get` **isAborted**(): `boolean`

Returns `true` if the activity has settled with an error and the error itself has the `Aborted` code.

#### Returns

`boolean`

#### Implementation of

[IActivity](../wiki/IActivity).[isAborted](../wiki/IActivity#isaborted)

#### Defined in

[src/activities/baseActivity.ts:120](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L120)

## Methods

### start

▸ **start**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Starts the activity.

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

A Promise that gets resolved with the activity result once the activity settles.

#### Implementation of

[IActivity](../wiki/IActivity).[start](../wiki/IActivity#start)

#### Defined in

[src/activities/baseActivity.ts:126](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L126)

___

### executor

▸ `Protected` `Abstract` **executor**(): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/activities/baseActivity.ts:142](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L142)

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

[src/activities/baseActivity.ts:144](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L144)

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

[src/activities/baseActivity.ts:148](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/baseActivity.ts#L148)
