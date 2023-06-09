# Interface: ApiRequestExecutorParams

The resolved parameters that will be passed to the [ApiRequestExecutor](../wiki/Exports#apirequestexecutor)
once it is executed by the API request functions.

## Table of contents

### Properties

- [abortSignal](../wiki/ApiRequestExecutorParams#abortsignal)
- [token](../wiki/ApiRequestExecutorParams#token)

## Properties

### abortSignal

• `Optional` **abortSignal**: ``null`` \| `AbortSignal`

The abort signal that will cause the async operation to be aborted, if triggered.
If no abort signal is provided then the operation cannot be aborted.

#### Defined in

[src/core/types.ts:99](https://github.com/sledgejs/proto/blob/45a90d4/src/core/types.ts#L99)

___

### token

• **token**: ``null`` \| `string`

The resolved token that should be sent to the server, 
or `null` if the current context is an `Anonymous` one.

#### Defined in

[src/services/api/apiInteropSchema.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiInteropSchema.ts#L58)
