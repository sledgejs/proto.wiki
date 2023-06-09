# Class: ApiService

Handles API connectivity and communicates with the `AuthService` to obtain tokens and refresh the AuthContext if it expires. 
The current implementation is for GraphQL and supports queries, mutations and subscription. 
There is also support for file uploads with progress monitoring.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`ApiService`**

## Table of contents

### Constructors

- [constructor](../wiki/ApiService#constructor)

### Properties

- [kernel](../wiki/ApiService#kernel)
- [nodeId](../wiki/ApiService#nodeid)
- [serviceName](../wiki/ApiService#servicename)
- [cache](../wiki/ApiService#cache)
- [client](../wiki/ApiService#client)

### Accessors

- [canUseSubscriptions](../wiki/ApiService#canusesubscriptions)

### Methods

- [query](../wiki/ApiService#query)
- [runQuery](../wiki/ApiService#runquery)
- [mutation](../wiki/ApiService#mutation)
- [runMutation](../wiki/ApiService#runmutation)
- [subscription](../wiki/ApiService#subscription)
- [startSubscription](../wiki/ApiService#startsubscription)
- [evictCache](../wiki/ApiService#evictcache)
- [syncClient](../wiki/ApiService#syncclient)

## Constructors

### constructor

• **new ApiService**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/api/apiService.ts:30](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L30)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[kernel](../wiki/ServiceBase#kernel)

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[nodeId](../wiki/ServiceBase#nodeid)

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)

___

### serviceName

• `Readonly` **serviceName**: [`Api`](../wiki/ServiceName#api) = `ServiceName.Api`

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/api/apiService.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L28)

___

### cache

• **cache**: `InMemoryCache`

Reference to the Apollo cache instance.

#### Defined in

[src/services/api/apiService.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L44)

___

### client

• **client**: `ApolloClient`<`NormalizedCacheObject`\>

Reference to the Apollo client instance.

#### Defined in

[src/services/api/apiService.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L49)

## Accessors

### canUseSubscriptions

• `get` **canUseSubscriptions**(): `boolean`

Returns true if subscriptions can be used.
In the current implementation this means that the service is authorized
and a token has been set.

#### Returns

`boolean`

#### Defined in

[src/services/api/apiService.ts:56](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L56)

## Methods

### query

▸ **query**<`TData`, `TVars`\>(`options`): [`GraphQlQueryTask`](../wiki/GraphQlQueryTask)<`TData`, `TVars`\>

Creates a GraphQL query task using the provided options.
This method does not run the task, it only returns it.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the query. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the query. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlQueryParams`](../wiki/Exports#graphqlqueryparams)<`TData`, `TVars`\> |

#### Returns

[`GraphQlQueryTask`](../wiki/GraphQlQueryTask)<`TData`, `TVars`\>

#### Defined in

[src/services/api/apiService.ts:155](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L155)

___

### runQuery

▸ **runQuery**<`TData`, `TVars`\>(`options`): [`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

Creates a GraphQL query task using the provided options, 
runs it and returns its result.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the query. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the query. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlQueryParams`](../wiki/Exports#graphqlqueryparams)<`TData`, `TVars`\> |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

#### Defined in

[src/services/api/apiService.ts:174](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L174)

___

### mutation

▸ **mutation**<`TData`, `TVars`\>(`options`): [`GraphQlMutationTask`](../wiki/GraphQlMutationTask)<`TData`, `TVars`\>

Creates a GraphQL mutation task using the provided options.
This method does not run the mutation, it only returns it.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the mutation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the mutation. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlMutationParams`](../wiki/Exports#graphqlmutationparams)<`TData`, `TVars`\> |

#### Returns

[`GraphQlMutationTask`](../wiki/GraphQlMutationTask)<`TData`, `TVars`\>

#### Defined in

[src/services/api/apiService.ts:188](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L188)

___

### runMutation

▸ **runMutation**<`TData`, `TVars`\>(`options`): [`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

Creates a GraphQL mutation task using the provided options, 
runs it and returns its result.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data returned by the mutation. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the mutation. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlMutationParams`](../wiki/Exports#graphqlmutationparams)<`TData`, `TVars`\> |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`TData`\>

#### Defined in

[src/services/api/apiService.ts:207](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L207)

___

### subscription

▸ **subscription**<`TData`, `TVars`\>(`options`): [`GraphQlSubscription`](../wiki/GraphQlSubscription)<`TData`, `TVars`\>

Creates a GraphQL subscription object using the provided options.
This method does not start the subscription, it only returns it.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data emitted by the subscription. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the subscription. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlSubscriptionParams`](../wiki/Exports#graphqlsubscriptionparams)<`TData`, `TVars`\> |

#### Returns

[`GraphQlSubscription`](../wiki/GraphQlSubscription)<`TData`, `TVars`\>

#### Defined in

[src/services/api/apiService.ts:222](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L222)

___

### startSubscription

▸ **startSubscription**<`TData`, `TVars`\>(`options`): [`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

Creates a GraphQL subscription object using the provided options, 
starts it and returns the `Observable` associated with the subscription.

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TData` | `any` | The type of the data emitted by the subscription. |
| `TVars` | extends `OperationVariables` = `OperationVariables` | The type of the variables passed to the subscription. |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GraphQlSubscriptionParams`](../wiki/Exports#graphqlsubscriptionparams)<`TData`, `TVars`\> |

#### Returns

[`AsyncResult`](../wiki/Exports#asyncresult)<`Observable`<`TData`\>\>

#### Defined in

[src/services/api/apiService.ts:241](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L241)

___

### evictCache

▸ **evictCache**(): `void`

Evicts the Apollo cache.

#### Returns

`void`

#### Defined in

[src/services/api/apiService.ts:252](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L252)

___

### syncClient

▸ **syncClient**(): `void`

Recreates the Apollo client in order to keep it synchronized
with the authentication state.

#### Returns

`void`

#### Defined in

[src/services/api/apiService.ts:260](https://github.com/sledgejs/proto/blob/45a90d4/src/services/api/apiService.ts#L260)
