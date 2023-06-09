# prototype

## Table of contents

### Enumerations

- [ActivityStatus](../wiki/ActivityStatus)
- [ComponentColor](../wiki/ComponentColor)
- [ComponentSize](../wiki/ComponentSize)
- [ComponentVariant](../wiki/ComponentVariant)
- [ComponentState](../wiki/ComponentState)
- [FormAction](../wiki/FormAction)
- [InputStatus](../wiki/InputStatus)
- [InputAction](../wiki/InputAction)
- [InputRole](../wiki/InputRole)
- [MemoType](../wiki/MemoType)
- [ErrorCode](../wiki/ErrorCode)
- [RouteType](../wiki/RouteType)
- [RouteAction](../wiki/RouteAction)
- [AuthContextType](../wiki/AuthContextType)
- [AuthStateType](../wiki/AuthStateType)
- [AuthFlowName](../wiki/AuthFlowName)
- [AuthFlowResponseType](../wiki/AuthFlowResponseType)
- [NotificationType](../wiki/NotificationType)
- [LoadResourceInjectPoint](../wiki/LoadResourceInjectPoint)
- [ServiceName](../wiki/ServiceName)
- [TaskStatus](../wiki/TaskStatus)

### Classes

- [ActivityDelegate](../wiki/ActivityDelegate)
- [BaseActivity](../wiki/BaseActivity)
- [FieldState](../wiki/FieldState)
- [FormState](../wiki/FormState)
- [InputState](../wiki/InputState)
- [LabelState](../wiki/LabelState)
- [AsyncIterableRelay](../wiki/AsyncIterableRelay)
- [PromiseRelay](../wiki/PromiseRelay)
- [EventManager](../wiki/EventManager)
- [ManagedEvent](../wiki/ManagedEvent)
- [PropManager](../wiki/PropManager)
- [Error](../wiki/Error)
- [ErrorGroup](../wiki/ErrorGroup)
- [Kernel](../wiki/Kernel)
- [Node](../wiki/Node)
- [BasePageState](../wiki/BasePageState)
- [AuthRouteLoadTask](../wiki/AuthRouteLoadTask)
- [AuthRouteState](../wiki/AuthRouteState)
- [BaseRouteLoadTask](../wiki/BaseRouteLoadTask)
- [BaseRouteState](../wiki/BaseRouteState)
- [PrivateRouteLoadTask](../wiki/PrivateRouteLoadTask)
- [PrivateRouteState](../wiki/PrivateRouteState)
- [PublicRouteLoadTask](../wiki/PublicRouteLoadTask)
- [PublicRouteState](../wiki/PublicRouteState)
- [ApiService](../wiki/ApiService)
- [GraphQlMutationTask](../wiki/GraphQlMutationTask)
- [GraphQlQueryTask](../wiki/GraphQlQueryTask)
- [GraphQlSubscription](../wiki/GraphQlSubscription)
- [UploadRequestTask](../wiki/UploadRequestTask)
- [AuthContext](../wiki/AuthContext)
- [AuthOrchestrator](../wiki/AuthOrchestrator)
- [AuthPermit](../wiki/AuthPermit)
- [AuthService](../wiki/AuthService)
- [AuthState](../wiki/AuthState)
- [AuthStateManager](../wiki/AuthStateManager)
- [AuthStateMediator](../wiki/AuthStateMediator)
- [AuthRouteFlow](../wiki/AuthRouteFlow)
- [BaseAuthFlow](../wiki/BaseAuthFlow)
- [LoginFlow](../wiki/LoginFlow)
- [LogoutFlow](../wiki/LogoutFlow)
- [PrivateRouteFlow](../wiki/PrivateRouteFlow)
- [PublicRouteFlow](../wiki/PublicRouteFlow)
- [RefreshContextFlow](../wiki/RefreshContextFlow)
- [UserIdentity](../wiki/UserIdentity)
- [ComponentService](../wiki/ComponentService)
- [DiagnosticsService](../wiki/DiagnosticsService)
- [ErrorService](../wiki/ErrorService)
- [EventService](../wiki/EventService)
- [NetworkService](../wiki/NetworkService)
- [Notification](../wiki/Notification)
- [NotificationService](../wiki/NotificationService)
- [ResourceService](../wiki/ResourceService)
- [HistoryManager](../wiki/HistoryManager)
- [RoutingService](../wiki/RoutingService)
- [StorageManager](../wiki/StorageManager)
- [ServiceBase](../wiki/ServiceBase)
- [ServiceLoader](../wiki/ServiceLoader)
- [TaskService](../wiki/TaskService)
- [UiService](../wiki/UiService)
- [VendorService](../wiki/VendorService)
- [BaseTask](../wiki/BaseTask)
- [TaskDelegate](../wiki/TaskDelegate)

### Interfaces

- [IActivity](../wiki/IActivity)
- [IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator)
- [IApiRequestNetworkMediator](../wiki/IApiRequestNetworkMediator)
- [ApiRequestExecutorParams](../wiki/ApiRequestExecutorParams)
- [RunApiRequestParams](../wiki/RunApiRequestParams)
- [IAuthFlow](../wiki/IAuthFlow)
- [IService](../wiki/IService)
- [ITask](../wiki/ITask)

### Type Aliases

- [FormHookObject](../wiki/Exports#formhookobject)
- [FormHook](../wiki/Exports#formhook)
- [FormImperativeHook](../wiki/Exports#formimperativehook)
- [InputHookObject](../wiki/Exports#inputhookobject)
- [InputHook](../wiki/Exports#inputhook)
- [InputImperativeHook](../wiki/Exports#inputimperativehook)
- [MemoContent](../wiki/Exports#memocontent)
- [MemoInfo](../wiki/Exports#memoinfo)
- [BatchFunc](../wiki/Exports#batchfunc)
- [BatchFuncList](../wiki/Exports#batchfunclist)
- [Maybe](../wiki/Exports#maybe)
- [MaybePartial](../wiki/Exports#maybepartial)
- [MaybeProps](../wiki/Exports#maybeprops)
- [NullableProps](../wiki/Exports#nullableprops)
- [RequiredProps](../wiki/Exports#requiredprops)
- [ObjectLiteral](../wiki/Exports#objectliteral)
- [Enum](../wiki/Exports#enum)
- [Key](../wiki/Exports#key)
- [Constructor](../wiki/Exports#constructor)
- [Func](../wiki/Exports#func)
- [FilterFunc](../wiki/Exports#filterfunc)
- [Interval](../wiki/Exports#interval)
- [DateTimeInterval](../wiki/Exports#datetimeinterval)
- [NumberInterval](../wiki/Exports#numberinterval)
- [AbortableProps](../wiki/Exports#abortableprops)
- [AbortableParams](../wiki/Exports#abortableparams)
- [Result](../wiki/Exports#result)
- [AsyncResult](../wiki/Exports#asyncresult)
- [ErrorProps](../wiki/Exports#errorprops)
- [ErrorDescriptor](../wiki/Exports#errordescriptor)
- [RouteDescriptor](../wiki/Exports#routedescriptor)
- [RouteContext](../wiki/Exports#routecontext)
- [RouteVisit](../wiki/Exports#routevisit)
- [ApiRequestExecutor](../wiki/Exports#apirequestexecutor)
- [GraphQlOperationBaseParams](../wiki/Exports#graphqloperationbaseparams)
- [GraphQlQueryParams](../wiki/Exports#graphqlqueryparams)
- [GraphQlMutationParams](../wiki/Exports#graphqlmutationparams)
- [GraphQlSubscriptionParams](../wiki/Exports#graphqlsubscriptionparams)
- [GraphQlOperationParams](../wiki/Exports#graphqloperationparams)
- [AuthContextProps](../wiki/Exports#authcontextprops)
- [AuthFlowResponse](../wiki/Exports#authflowresponse)
- [LoadResourceOptions](../wiki/Exports#loadresourceoptions)
- [ServiceLookup](../wiki/Exports#servicelookup)
- [DefaultTaskValueType](../wiki/Exports#defaulttaskvaluetype)
- [TaskExecutor](../wiki/Exports#taskexecutor)

### Functions

- [AuthFlowResponseInterpreter](../wiki/Exports#authflowresponseinterpreter)
- [Memo](../wiki/Exports#memo)
- [RoutingInterceptor](../wiki/Exports#routinginterceptor)
- [batch](../wiki/Exports#batch)
- [init](../wiki/Exports#init)
- [AuthRoute](../wiki/Exports#authroute)
- [DirectRoute](../wiki/Exports#directroute)
- [PrivateRoute](../wiki/Exports#privateroute)
- [PublicRoute](../wiki/Exports#publicroute)
- [runApiRequest](../wiki/Exports#runapirequest)
- [runGraphQlQuery](../wiki/Exports#rungraphqlquery)
- [runGraphQlMutation](../wiki/Exports#rungraphqlmutation)
- [runGraphQlSubscription](../wiki/Exports#rungraphqlsubscription)

## Type Aliases

### FormHookObject

Ƭ **FormHookObject**: `Object`

Describes the changes to apply to a form state through a [FormHook](../wiki/Exports#formhook).

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error?` | `string` \| [`Error`](../wiki/Error) \| ``null`` |
| `success?` | `string` \| `boolean` \| ``null`` |
| `loading?` | `string` \| `boolean` \| ``null`` |
| `disabled?` | `boolean` \| ``null`` |
| `showMessage?` | `boolean` \| ``null`` |
| `showStatus?` | `boolean` \| ``null`` |

#### Defined in

[src/components/form/formSchema.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formSchema.ts#L20)

___

### FormHook

Ƭ **FormHook**: (`state`: [`FormState`](../wiki/FormState), `action`: [`FormAction`](../wiki/FormAction)) => `Partial`<[`FormHookObject`](../wiki/Exports#formhookobject)\> \| ``null`` \| `undefined`

#### Type declaration

▸ (`state`, `action`): `Partial`<[`FormHookObject`](../wiki/Exports#formhookobject)\> \| ``null`` \| `undefined`

A function which gets called each time the state of a form changes
and can return updates to be applied to the state.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`FormState`](../wiki/FormState) | The form state which was changed |
| `action` | [`FormAction`](../wiki/FormAction) | The type of action that caused the form state to change |

##### Returns

`Partial`<[`FormHookObject`](../wiki/Exports#formhookobject)\> \| ``null`` \| `undefined`

#### Defined in

[src/components/form/formSchema.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formSchema.ts#L36)

___

### FormImperativeHook

Ƭ **FormImperativeHook**: (`state`: [`FormState`](../wiki/FormState), `action`: [`FormAction`](../wiki/FormAction)) => `void`

#### Type declaration

▸ (`state`, `action`): `void`

A function which gets called each time the state of a form changes
in order to execute custom behavior and not update the state.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`FormState`](../wiki/FormState) | The form state which was changed |
| `action` | [`FormAction`](../wiki/FormAction) | The type of action that caused the form state to change |

##### Returns

`void`

#### Defined in

[src/components/form/formSchema.ts:46](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formSchema.ts#L46)

___

### InputHookObject

Ƭ **InputHookObject**: `Object`

Describes the changes to apply to an input state through an [InputHook](../wiki/Exports#inputhook).

#### Type declaration

| Name | Type |
| :------ | :------ |
| `label?` | `ReactNode` \| ``null`` |
| `error?` | `ReactNode` \| [`Error`](../wiki/Error) \| ``null`` |
| `success?` | `ReactNode` \| `boolean` \| ``null`` |
| `loading?` | `ReactNode` \| `boolean` \| ``null`` |
| `disabled?` | `boolean` \| ``null`` |
| `showStatus?` | `boolean` \| ``null`` |
| `showMessage?` | `boolean` \| ``null`` |

#### Defined in

[src/components/form/inputSchema.ts:65](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputSchema.ts#L65)

___

### InputHook

Ƭ **InputHook**: (`state`: [`InputState`](../wiki/InputState), `action`: [`InputAction`](../wiki/InputAction)) => `Partial`<[`InputHookObject`](../wiki/Exports#inputhookobject)\> \| ``null`` \| `undefined`

#### Type declaration

▸ (`state`, `action`): `Partial`<[`InputHookObject`](../wiki/Exports#inputhookobject)\> \| ``null`` \| `undefined`

A function which gets called each time the state of an input changes
and can return updates to be applied to the state.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`InputState`](../wiki/InputState) | The input state which was changed |
| `action` | [`InputAction`](../wiki/InputAction) | The type of action that caused the input state to change |

##### Returns

`Partial`<[`InputHookObject`](../wiki/Exports#inputhookobject)\> \| ``null`` \| `undefined`

#### Defined in

[src/components/form/inputSchema.ts:82](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputSchema.ts#L82)

___

### InputImperativeHook

Ƭ **InputImperativeHook**: (`state`: [`InputState`](../wiki/InputState), `action`: [`InputAction`](../wiki/InputAction)) => `void`

#### Type declaration

▸ (`state`, `action`): `void`

A function which gets called each time the state of an input changes
in order to execute custom behavior and not update the state.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`InputState`](../wiki/InputState) | The input state which was changed |
| `action` | [`InputAction`](../wiki/InputAction) | The type of action that caused the input state to change |

##### Returns

`void`

#### Defined in

[src/components/form/inputSchema.ts:92](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputSchema.ts#L92)

___

### MemoContent

Ƭ **MemoContent**: `ReactNode` \| [`Error`](../wiki/Error)

#### Defined in

[src/components/memo/memoSchema.ts:4](https://github.com/sledgejs/proto/blob/45a90d4/src/components/memo/memoSchema.ts#L4)

___

### MemoInfo

Ƭ **MemoInfo**: `Object`

The information to display in a [Memo](../wiki/Exports#memo) component.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`MemoType`](../wiki/MemoType) | The type of the message to display. |
| `content` | [`MemoContent`](../wiki/Exports#memocontent) | The content of the message to display. |

#### Defined in

[src/components/memo/memoSchema.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/components/memo/memoSchema.ts#L19)

___

### BatchFunc

Ƭ **BatchFunc**<`T`\>: (...`args`: `any`[]) => [`Result`](../wiki/Exports#result)<`T`\> \| [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`...args`): [`Result`](../wiki/Exports#result)<`T`\> \| [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Function which can be batched.

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

[`Result`](../wiki/Exports#result)<`T`\> \| [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/core/async/batch.ts:7](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/batch.ts#L7)

___

### BatchFuncList

Ƭ **BatchFuncList**<`T`\>: [...BatchFunc<any\>[], [`BatchFunc`](../wiki/Exports#batchfunc)<`T`\>]

List of functions which can be batched.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/async/batch.ts:12](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/batch.ts#L12)

___

### Maybe

Ƭ **Maybe**<`T`\>: `T` \| ``null`` \| `undefined`

Utility type to mark a type as possibly being `null` or `undefined`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/types.ts:7](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L7)

___

### MaybePartial

Ƭ **MaybePartial**<`T`\>: [`Maybe`](../wiki/Exports#maybe)<`Partial`<`T`\>\>

Utility type to mark a type as possibly being `null` or `undefined`
and also being a `Partial<T>` version of it.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/types.ts:13](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L13)

___

### MaybeProps

Ƭ **MaybeProps**<`T`\>: { [key in keyof T]?: Maybe<T[key]\> }

Utility type to mark a type as having all its fields possibly `null` or `undefined`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/types.ts:18](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L18)

___

### NullableProps

Ƭ **NullableProps**<`T`\>: { [key in keyof T]?: T[key] \| null }

Utility type to mark a type as having all its fields possibly `null`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/types.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L25)

___

### RequiredProps

Ƭ **RequiredProps**<`T`\>: { [P in keyof Required<T\>]: NonNullable<T[P]\> }

Utility type to mark a type as requiring all its fields to never be `null`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/core/types.ts:32](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L32)

___

### ObjectLiteral

Ƭ **ObjectLiteral**: `Record`<`string`, `any`\>

Utility type to represent all object literals.

#### Defined in

[src/core/types.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L39)

___

### Enum

Ƭ **Enum**: `Record`<`string`, `string` \| `number`\>

Utility type to represent native TS enums as objects.

#### Defined in

[src/core/types.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L44)

___

### Key

Ƭ **Key**: `string` \| `number` \| `symbol`

Utility type to represent a key in an object.

#### Defined in

[src/core/types.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L49)

___

### Constructor

Ƭ **Constructor**<`T`\>: (...`args`: `any`[]) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | {} |

#### Type declaration

• (`...args`)

Utility type to represent a constructor in a class.

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Defined in

[src/core/types.ts:54](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L54)

___

### Func

Ƭ **Func**<`T`, `TArgs`\>: (...`args`: `TArgs`) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TArgs` | extends `any`[] = `any`[] |

#### Type declaration

▸ (`...args`): `T`

Utility type to represent a callable function.

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `TArgs` |

##### Returns

`T`

#### Defined in

[src/core/types.ts:59](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L59)

___

### FilterFunc

Ƭ **FilterFunc**<`T`\>: (`element`: `T`, `index`: `number`, `array`: `T`[]) => `boolean`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`element`, `index`, `array`): `boolean`

Utility type to represent a predicate function to be used in filter-like functions.

##### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `T` |
| `index` | `number` |
| `array` | `T`[] |

##### Returns

`boolean`

#### Defined in

[src/core/types.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L64)

___

### Interval

Ƭ **Interval**<`T`\>: `Object`

Generic type for representing a (start, end) interval.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `start` | `T` |
| `end` | `T` |

#### Defined in

[src/core/types.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L69)

___

### DateTimeInterval

Ƭ **DateTimeInterval**: [`Interval`](../wiki/Exports#interval)<`Dayjs`\>

Specialized type for representing a DateTime interval, using Dayjs.

#### Defined in

[src/core/types.ts:77](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L77)

___

### NumberInterval

Ƭ **NumberInterval**: [`Interval`](../wiki/Exports#interval)<`number`\>

Specialized type for representing a number interval.

#### Defined in

[src/core/types.ts:82](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L82)

___

### AbortableProps

Ƭ **AbortableProps**: `Object`

Extendable type for initializing objects which support aborting.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `abortSignal?` | `AbortSignal` \| ``null`` |

#### Defined in

[src/core/types.ts:87](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L87)

___

### AbortableParams

Ƭ **AbortableParams**: `Object`

Extendable type for passing parameters to functions which support aborting.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `abortSignal?` | `AbortSignal` \| ``null`` | The abort signal that will cause the async operation to be aborted, if triggered. If no abort signal is provided then the operation cannot be aborted. |

#### Defined in

[src/core/types.ts:94](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L94)

___

### Result

Ƭ **Result**<`TResult`, `TError`\>: [`TResult`] \| [`TResult`, ``null``] \| [``null``, `TError`]

Represents a 2-tuple that is returned by synchronous operations which can fail.
See the documentation on Error handling for more details.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TResult` | ``true`` | Type of the return value, if the operation succeeds |
| `TError` | extends [`Error`](../wiki/Error) = [`Error`](../wiki/Error) | Type of the error, if the operation fails. In practice this should always be the managed [Error](../wiki/Error) class |

#### Defined in

[src/core/types.ts:110](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L110)

___

### AsyncResult

Ƭ **AsyncResult**<`TResult`, `TError`\>: `Promise`<[`Result`](../wiki/Exports#result)<`TResult`, `TError`\>\>

Represents a 2-tuple that is returned by asynchronous operations which can fail.
See the documentation on Error handling for more details.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TResult` | ``true`` | Type of the return value, if the operation succeeds |
| `TError` | extends [`Error`](../wiki/Error) = [`Error`](../wiki/Error) | Type of the error, if the operation fails. In practice this should always be the managed [Error](../wiki/Error) class |

#### Defined in

[src/core/types.ts:123](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L123)

___

### ErrorProps

Ƭ **ErrorProps**: `Object`

Properties object used to create an [Error](../wiki/Error).

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `source?` | `any` \| ``null`` | The object on which this Error will be based. Can be an API response object, a response string, a native Error instance, etc. If the source object is also an [Error](../wiki/Error) object, use [innerError](../wiki/Error#innererror) instead. |
| `innerError?` | [`Error`](../wiki/Error) \| ``null`` | Used when the [Error](../wiki/Error) to be instanced is based on another [Error](../wiki/Error) and you want to keep track of the original error. If the object on which this error is based is not an instance of [Error](../wiki/Error), but it is of another type, use [source](../wiki/Error#source) instead. |
| `message?` | `string` \| ``null`` | The message that should be shown to developers, in consoles, logs, etc. If, when initializing, no [displayMessage](../wiki/Error#displaymessage) has been set, then the display message will also be set to use this message. |
| `displayMessage?` | `string` \| ``null`` | The message that should be shown to users. If no value is provided then the value set for IError.message will be used. |
| `displayHeading?` | `string` \| ``null`` | The heading that should be shown to users in error components which show both a message and a heading. |

#### Defined in

[src/errors/error.ts:7](https://github.com/sledgejs/proto/blob/45a90d4/src/errors/error.ts#L7)

___

### ErrorDescriptor

Ƭ **ErrorDescriptor**: `Object`

Object used in error lookups to map a set of properties
to a specific [ErrorCode](../wiki/ErrorCode).

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `message?` | `string` \| ``null`` | The message that should be shown to developers, in consoles, logs, etc. If, when initializing, no [displayMessage](../wiki/Error#displaymessage) has been set, then the display message will also be set to use this message. |
| `displayMessage?` | `string` \| ``null`` | The message that should be shown to users. If no value is provided then the value set for IError.message will be used. |
| `displayHeading?` | `string` \| ``null`` | The heading that should be shown to users in error components which show both a message and a heading. |
| `canBeUserTriggered?` | `boolean` \| ``null`` | Flag that indicates if the error can be generated by User action. |

#### Defined in

[src/errors/errorSchema.ts:8](https://github.com/sledgejs/proto/blob/45a90d4/src/errors/errorSchema.ts#L8)

___

### RouteDescriptor

Ƭ **RouteDescriptor**<`TData`\>: `Object`

Object used in error lookups to map a set of properties to a specific route.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TData` | `any` |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path which the router should match. |
| `routeType` | [`RouteType`](../wiki/RouteType) | The type of the route. |
| `element` | `ReactElement` | The React element to render when the router matches this route. |
| `data?` | `TData` \| ``null`` | Additional data to include for the route. |

#### Defined in

[src/routes/routeSchema.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L39)

___

### RouteContext

Ƭ **RouteContext**: `Object`

The current state of the router, including the location and details
about the route it matched.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `location` | `Location` | The router location object, as it was matched. |
| `descriptor` | [`RouteDescriptor`](../wiki/Exports#routedescriptor) | The route descriptor object, as it was retrieved from the lookup. Will always be the same for the same match, regardless of the variations in the location. |

#### Defined in

[src/routes/routeSchema.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L74)

___

### RouteVisit

Ƭ **RouteVisit**: `Object`

Describes a visit in the application.
Visits are different from contexts because each time a change to the
router history happens, a new visit created, regardless of the type of
action which triggered the change.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `action` | [`RouteAction`](../wiki/RouteAction) | The router action which triggered the creation of the visit. |
| `context` | [`RouteContext`](../wiki/Exports#routecontext) | The route context as it was when the visit occurred. |
| `index` | `number` | The index of the visit in the always-growing visit history. |
| `historyIndex` | `number` | The index in the native router history. Differs from [index](../wiki/Exports#index) because the native router history grows and shrinks depending on the route actions. |

#### Defined in

[src/routes/routeSchema.ts:95](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L95)

___

### ApiRequestExecutor

Ƭ **ApiRequestExecutor**<`T`\>: (`params`: [`ApiRequestExecutorParams`](../wiki/ApiRequestExecutorParams)) => [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`params`): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

The callback which executes the custom implementation of the request.

##### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`ApiRequestExecutorParams`](../wiki/ApiRequestExecutorParams) |

##### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/services/api/apiInteropSchema.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L64)

___

### GraphQlOperationBaseParams

Ƭ **GraphQlOperationBaseParams**<`TData`, `TVars`\>: [`AbortableParams`](../wiki/Exports#abortableparams) & { `variables?`: `TVars` \| ``null`` ; `authMode?`: `ApiRequestAuthMode` \| ``null`` ; `token?`: `string` \| ``null``  }

Shared parameters for initializing and running all types of GraphQL operations.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the operation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the operation. |

#### Defined in

[src/services/api/graphQlSchema.ts:10](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSchema.ts#L10)

___

### GraphQlQueryParams

Ƭ **GraphQlQueryParams**<`TData`, `TVars`\>: [`GraphQlOperationBaseParams`](../wiki/Exports#graphqloperationbaseparams)<`TData`, `TVars`\> & { `query`: `DocumentNode` \| `TypedDocumentNode`<`TData`, `TVars`\> ; `clientOptions?`: `QueryOptions` \| ``null``  }

Parameters for initializing and running a GraphQL query.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the query. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the query. |

#### Defined in

[src/services/api/graphQlSchema.ts:25](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSchema.ts#L25)

___

### GraphQlMutationParams

Ƭ **GraphQlMutationParams**<`TData`, `TVars`\>: [`GraphQlOperationBaseParams`](../wiki/Exports#graphqloperationbaseparams)<`TData`, `TVars`\> & { `mutation`: `DocumentNode` \| `TypedDocumentNode`<`TData`, `TVars`\> ; `clientOptions?`: `MutationOptions` \| ``null``  }

Parameters for initializing and running a GraphQL mutation.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the mutation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the mutation. |

#### Defined in

[src/services/api/graphQlSchema.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSchema.ts#L39)

___

### GraphQlSubscriptionParams

Ƭ **GraphQlSubscriptionParams**<`TData`, `TVars`\>: [`GraphQlOperationBaseParams`](../wiki/Exports#graphqloperationbaseparams)<`TData`, `TVars`\> & { `query`: `DocumentNode` \| `TypedDocumentNode`<`TData`, `TVars`\> ; `clientOptions?`: `MutationOptions` \| ``null``  }

Parameters for initializing and running a GraphQL subscription.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the subscription. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the subscription. |

#### Defined in

[src/services/api/graphQlSchema.ts:53](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSchema.ts#L53)

___

### GraphQlOperationParams

Ƭ **GraphQlOperationParams**<`TData`, `TVars`\>: [`GraphQlQueryParams`](../wiki/Exports#graphqlqueryparams)<`TData`, `TVars`\> \| [`GraphQlMutationParams`](../wiki/Exports#graphqlmutationparams)<`TData`, `TVars`\> \| [`GraphQlSubscriptionParams`](../wiki/Exports#graphqlsubscriptionparams)<`TData`, `TVars`\>

Union type for representing all parameters for initializing and running a GraphQL operation.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the operation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the operation. |

#### Defined in

[src/services/api/graphQlSchema.ts:67](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlSchema.ts#L67)

___

### AuthContextProps

Ƭ **AuthContextProps**: { `type`: [`Authenticated`](../wiki/AuthContextType#authenticated) ; `permit`: [`AuthPermit`](../wiki/AuthPermit) ; `identity`: [`UserIdentity`](../wiki/UserIdentity)  } \| { `type`: [`Anonymous`](../wiki/AuthContextType#anonymous)  }

Contains the properties to use when creating a new [AuthContext](../wiki/AuthContext) instance.
- If `type` is [Authenticated](../wiki/AuthContextType#authenticated) then
you also need to provide a `permit` and an `identity`.
- Otherwise you only need to provide the [Anonymous](../wiki/AuthContextType#anonymous) `type`.

#### Defined in

[src/services/auth/authContext.ts:13](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L13)

___

### AuthFlowResponse

Ƭ **AuthFlowResponse**: `Object`

Represents the response returned by an auth flow.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `responseType` | [`AuthFlowResponseType`](../wiki/AuthFlowResponseType) | The response type which instructs the application what to do with this flow response. |
| `error?` | [`Error`](../wiki/Error) \| ``null`` | An additional non-fatal error object that can be a reason for a particular response type. This is not an unrecoverable error, because for that no response would be returned, but rather an actual error result (null, error) would be used. This error for example can be used to display a validation error in the login page if the response type is set to [RedirectToLoginPage](../wiki/AuthFlowResponseType#redirecttologinpage). |
| `state?` | [`ObjectLiteral`](../wiki/Exports#objectliteral) \| ``null`` | Additional routing state to pass between redirects. |

#### Defined in

[src/services/auth/authSchema.ts:114](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L114)

___

### LoadResourceOptions

Ƭ **LoadResourceOptions**<`T`\>: `Object`

Options to be used for [loadScript](../wiki/ResourceService#loadscript) and 
in the future for stylesheet loaders as well.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `injectPoint?` | [`LoadResourceInjectPoint`](../wiki/LoadResourceInjectPoint) | The place at which to inject the resource once it's loaded. |
| `callback?` | () => [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\> | The callback to execute once the resource is injected. |

#### Defined in

[src/services/resource/resourceSchema.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceSchema.ts#L36)

___

### ServiceLookup

Ƭ **ServiceLookup**: `Object`

Lookup table for a Service type based on its qualified name.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Api` | [`ApiService`](../wiki/ApiService) |
| `Auth` | [`AuthService`](../wiki/AuthService) |
| `Component` | [`ComponentService`](../wiki/ComponentService) |
| `Diagnostics` | [`DiagnosticsService`](../wiki/DiagnosticsService) |
| `Error` | [`ErrorService`](../wiki/ErrorService) |
| `Event` | [`EventService`](../wiki/EventService) |
| `Network` | [`NetworkService`](../wiki/NetworkService) |
| `Notification` | [`NotificationService`](../wiki/NotificationService) |
| `Resource` | [`ResourceService`](../wiki/ResourceService) |
| `Routing` | [`RoutingService`](../wiki/RoutingService) |
| `Task` | [`TaskService`](../wiki/TaskService) |
| `UI` | [`UiService`](../wiki/UiService) |
| `Vendor` | [`VendorService`](../wiki/VendorService) |

#### Defined in

[src/services/serviceSchema.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceSchema.ts#L44)

___

### DefaultTaskValueType

Ƭ **DefaultTaskValueType**: ``true``

#### Defined in

[src/tasks/taskSchema.ts:5](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L5)

___

### TaskExecutor

Ƭ **TaskExecutor**<`T`\>: () => [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | [`DefaultTaskValueType`](../wiki/Exports#defaulttaskvaluetype) | The type of the value returned by the task. |

#### Type declaration

▸ (): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

For tasks that derive from the [BaseTask](../wiki/BaseTask) class, this represents the function
that will be invoked by the task and contains the actual logic of the task.

##### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/tasks/taskSchema.ts:37](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L37)

## Functions

### AuthFlowResponseInterpreter

▸ **AuthFlowResponseInterpreter**(`«destructured»`): `Element`

Receives the response of an authentication flow
and applies the appropriate UI updates, including displaying errors,
loading masks, redirecting, etc.

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Props` |

#### Returns

`Element`

#### Defined in

[src/components/auth/authFlowResponseInterpreter.tsx:23](https://github.com/sledgejs/proto/blob/45a90d4/src/components/auth/authFlowResponseInterpreter.tsx#L23)

___

### Memo

▸ **Memo**(`«destructured»`): ``null`` \| `Element`

Displays a message customized with a [MemoType](../wiki/MemoType) status.
Useful for displaying info, success, error and warning messages
in all kinds of UI components.

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Props` |

#### Returns

``null`` \| `Element`

#### Defined in

[src/components/memo/memo.tsx:17](https://github.com/sledgejs/proto/blob/45a90d4/src/components/memo/memo.tsx#L17)

___

### RoutingInterceptor

▸ **RoutingInterceptor**(): ``null``

Intercepts routing updates because `react-router-dom` v5 does not expose
the history anymore. The updates are passed to the [RoutingService](../wiki/RoutingService)

#### Returns

``null``

#### Defined in

[src/components/routing/routingInterceptor.tsx:11](https://github.com/sledgejs/proto/blob/45a90d4/src/components/routing/routingInterceptor.tsx#L11)

___

### batch

▸ **batch**<`T`\>(`funcs`, `...args`): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Runs a list of async functions that return results sequentially, 
stopping if an error result is returned by any of the functions.
Returns the result of the last function call.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `funcs` | [`BatchFuncList`](../wiki/Exports#batchfunclist)<`T`\> |
| `...args` | `any`[] |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/core/async/batch.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/core/async/batch.ts#L22)

___

### init

▸ **init**(): `void`

Starts the application with the following steps:

1. Configure the vendors
2. Initialize the [Kernel](../wiki/Kernel)
3. Create the root DOM container
4. Render the root React component

#### Returns

`void`

#### Defined in

[src/integration/init.tsx:19](https://github.com/sledgejs/proto/blob/45a90d4/src/integration/init.tsx#L19)

___

### AuthRoute

▸ **AuthRoute**(`props`): `Element`

Adds to a page an authentication route behavior.

**`See`**

[AuthRouteFlow](../wiki/AuthRouteFlow) for more details about its behavior.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children?` | `ReactNode` |

#### Returns

`Element`

#### Defined in

[src/routes/auth/authRoute.tsx:17](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/auth/authRoute.tsx#L17)

___

### DirectRoute

▸ **DirectRoute**(`props`): `Element`

Adds to a page a direct route behavior.
The page will be rendered as is, without any kind of additional logic.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children?` | `ReactNode` |

#### Returns

`Element`

#### Defined in

[src/routes/direct/directRoute.tsx:10](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/direct/directRoute.tsx#L10)

___

### PrivateRoute

▸ **PrivateRoute**(`props`): `Element`

Adds to a page a private route behavior.

**`See`**

[PrivateRouteFlow](../wiki/PrivateRouteFlow) for more details about its behavior.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children?` | `ReactNode` |

#### Returns

`Element`

#### Defined in

[src/routes/private/privateRoute.tsx:17](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/private/privateRoute.tsx#L17)

___

### PublicRoute

▸ **PublicRoute**(`props`): `Element`

Adds to a page a public route behavior.

**`See`**

[PublicRouteFlow](../wiki/PublicRouteFlow) for more details about its behavior.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children?` | `ReactNode` |

#### Returns

`Element`

#### Defined in

[src/routes/public/publicRoute.tsx:17](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/public/publicRoute.tsx#L17)

___

### runApiRequest

▸ **runApiRequest**<`T`\>(`params`): [`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

Runs an API request using the provided parameters.
The purpose of this helper is to handle all shared operations regarding authorization,
network connectivity, parameters and result decoding, and only delegate to the 
[executor](../wiki/RunApiRequestParams#executor) function the actual custom logic of the request.

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the data returned by the request. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `params` | `Params`<`T`\> | The parameters to use for the request. |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`T`\>

#### Defined in

[src/services/api/apiRequestHelpers.ts:48](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiRequestHelpers.ts#L48)

___

### runGraphQlQuery

▸ **runGraphQlQuery**<`TData`, `TVars`\>(`target`, `client`, `params`): [`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

Executes a GraphQL query using the provided arguments.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the query. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the query. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`Node`](../wiki/Node) | The object which owns this method call. Used for diagnostics and to access the [Kernel](../wiki/Kernel). |
| `client` | `ApolloClient`<`NormalizedCacheObject`\> | The ApolloClient instance to use for executing the query. |
| `params` | [`GraphQlQueryParams`](../wiki/Exports#graphqlqueryparams)<`TData`, `TVars`\> | The parameters of the query. |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

#### Defined in

[src/services/api/graphQlHelpers.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlHelpers.ts#L27)

___

### runGraphQlMutation

▸ **runGraphQlMutation**<`TData`, `TVars`\>(`target`, `client`, `params`): [`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

Executes a GraphQL mutation using the provided arguments.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the mutation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the mutation. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`Node`](../wiki/Node) | The object which owns this method call. Used for diagnostics and to access the [Kernel](../wiki/Kernel). |
| `client` | `ApolloClient`<`NormalizedCacheObject`\> | The ApolloClient instance to use for executing the mutation. |
| `params` | [`GraphQlMutationParams`](../wiki/Exports#graphqlmutationparams)<`TData`, `TVars`\> | The parameters of the mutation. |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

#### Defined in

[src/services/api/graphQlHelpers.ts:62](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlHelpers.ts#L62)

___

### runGraphQlSubscription

▸ **runGraphQlSubscription**<`TData`, `TVars`\>(`target`, `client`, `params`): [`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

Starts a GraphQL subscription using the provided arguments and returns the
resulting `Observable` instance.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data emitted by the subscription. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the subscription. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | [`Node`](../wiki/Node) | The object which owns this method call. Used for diagnostics and to access the [Kernel](../wiki/Kernel). |
| `client` | `ApolloClient`<`NormalizedCacheObject`\> | The ApolloClient instance to use for creating the subscription. |
| `params` | [`GraphQlSubscriptionParams`](../wiki/Exports#graphqlsubscriptionparams)<`TData`, `TVars`\> | The parameters of the subscription. |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

#### Defined in

[src/services/api/graphQlHelpers.ts:110](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/graphQlHelpers.ts#L110)
