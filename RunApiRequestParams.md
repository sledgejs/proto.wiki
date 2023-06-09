# Interface: RunApiRequestParams<T\>

The parameters to be passed to [runApiRequest](../wiki/Exports#runapirequest).

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the data returned by the request. |

## Table of contents

### Properties

- [abortSignal](../wiki/RunApiRequestParams#abortsignal)
- [executor](../wiki/RunApiRequestParams#executor)
- [mediator](../wiki/RunApiRequestParams#mediator)
- [authMode](../wiki/RunApiRequestParams#authmode)

## Properties

### abortSignal

• `Optional` **abortSignal**: ``null`` \| `AbortSignal`

The abort signal that will cause the async operation to be aborted, if triggered.
If no abort signal is provided then the operation cannot be aborted.

#### Defined in

[src/core/types.ts:99](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L99)

___

### executor

• **executor**: [`ApiRequestExecutor`](../wiki/Exports#apirequestexecutor)<`T`\>

The actual code to execute the request, wait for the response and return the result.

**`See`**

[ApiRequestExecutor](../wiki/Exports#apirequestexecutor) for more details regarding how the executor should be written.

#### Defined in

[src/services/api/apiRequestHelpers.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiRequestHelpers.ts#L22)

___

### mediator

• **mediator**: [`IApiRequestAuthMediator`](../wiki/IApiRequestAuthMediator)

The authorization mediator to be used for authorization operations.

**`See`**

[IApiRequestAuthMediator](../wiki/IApiRequestAuthMediator) for more details regarding how to implement a mediator.

#### Defined in

[src/services/api/apiRequestHelpers.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiRequestHelpers.ts#L28)

___

### authMode

• **authMode**: `ApiRequestAuthMode`

The authorization mode to be used.

**`See`**

ApiRequestAuthMode for more details regarding how to set this option.

#### Defined in

[src/services/api/apiRequestHelpers.ts:34](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiRequestHelpers.ts#L34)
