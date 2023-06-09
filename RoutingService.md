# Class: RoutingService

Service which manages routing-related operations for the application.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`RoutingService`**

## Table of contents

### Constructors

- [constructor](../wiki/RoutingService#constructor)

### Properties

- [kernel](../wiki/RoutingService#kernel)
- [nodeId](../wiki/RoutingService#nodeid)
- [serviceName](../wiki/RoutingService#servicename)
- [storage](../wiki/RoutingService#storage)
- [history](../wiki/RoutingService#history)

### Accessors

- [lastDirectRoute](../wiki/RoutingService#lastdirectroute)
- [lastAuthRoute](../wiki/RoutingService#lastauthroute)
- [lastPrivateRoute](../wiki/RoutingService#lastprivateroute)
- [lastPublicRoute](../wiki/RoutingService#lastpublicroute)
- [lastContentRoute](../wiki/RoutingService#lastcontentroute)

### Methods

- [registerVisit](../wiki/RoutingService#registervisit)
- [getRedirectRouteFromAuthFlowResponse](../wiki/RoutingService#getredirectroutefromauthflowresponse)
- [executeAuthFlowResponse](../wiki/RoutingService#executeauthflowresponse)
- [navigate](../wiki/RoutingService#navigate)
- [clearStorage](../wiki/RoutingService#clearstorage)

## Constructors

### constructor

• **new RoutingService**(`kernel`)

Creates a new instance of [RoutingService](../wiki/RoutingService).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/routing/routingService.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L27)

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

• `Readonly` **serviceName**: [`Routing`](../wiki/ServiceName#routing) = `ServiceName.Routing`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/routing/routingService.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L35)

___

### storage

• `Readonly` **storage**: [`StorageManager`](../wiki/StorageManager)

Reference to the [StorageManager](../wiki/StorageManager) set on the current instance.

#### Defined in

[src/services/routing/routingService.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L40)

___

### history

• `Readonly` **history**: [`HistoryManager`](../wiki/HistoryManager)

Reference to the [HistoryManager](../wiki/HistoryManager) set on the current instance.

#### Defined in

[src/services/routing/routingService.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L45)

## Accessors

### lastDirectRoute

• `get` **lastDirectRoute**(): ``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

Returns the last [RouteContext](../wiki/Exports#routecontext) in the history which is for a 
[Direct](../wiki/RouteType#direct) route or `null` if none exists.

#### Returns

``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/routingService.ts:51](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L51)

___

### lastAuthRoute

• `get` **lastAuthRoute**(): ``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

Returns the last [RouteContext](../wiki/Exports#routecontext) in the history which is for a 
[Auth](../wiki/RouteType#auth) route or `null` if none exists.

#### Returns

``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/routingService.ts:59](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L59)

___

### lastPrivateRoute

• `get` **lastPrivateRoute**(): ``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

Returns the last [RouteContext](../wiki/Exports#routecontext) in the history which is for a 
[Private](../wiki/RouteType#private) route or `null` if none exists.

#### Returns

``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/routingService.ts:67](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L67)

___

### lastPublicRoute

• `get` **lastPublicRoute**(): ``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

Returns the last [RouteContext](../wiki/Exports#routecontext) in the history which is for a 
[Public](../wiki/RouteType#public) route or `null` if none exists.

#### Returns

``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/routingService.ts:75](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L75)

___

### lastContentRoute

• `get` **lastContentRoute**(): ``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

Returns the last [RouteContext](../wiki/Exports#routecontext) in the history which is for a 
[Public](../wiki/RouteType#public) or [Private](../wiki/RouteType#private) route or `null` if none exists.

#### Returns

``null`` \| [`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/routingService.ts:83](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L83)

## Methods

### registerVisit

▸ **registerVisit**(`location`, `action`): `void`

Registers a new visit to the history.

**`See`**

[registerVisit](../wiki/HistoryManager#registervisit)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | `Location` |
| `action` | [`RouteAction`](../wiki/RouteAction) |

#### Returns

`void`

#### Defined in

[src/services/routing/routingService.ts:97](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L97)

___

### getRedirectRouteFromAuthFlowResponse

▸ **getRedirectRouteFromAuthFlowResponse**(`response`): ``null`` \| `string`

Interprets an [AuthFlowResponse](../wiki/Exports#authflowresponse) and returns the route to redirect to,
or `null` if the response does not require a redirect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | [`AuthFlowResponse`](../wiki/Exports#authflowresponse) | The response to interpret. |

#### Returns

``null`` \| `string`

#### Defined in

[src/services/routing/routingService.ts:107](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L107)

___

### executeAuthFlowResponse

▸ **executeAuthFlowResponse**(`response`): `void`

Interprets an [AuthFlowResponse](../wiki/Exports#authflowresponse) and redirects the page to the 
resulting route if the response requires a redirect.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `response` | [`AuthFlowResponse`](../wiki/Exports#authflowresponse) | The response to interpret. |

#### Returns

`void`

#### Defined in

[src/services/routing/routingService.ts:146](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L146)

___

### navigate

▸ **navigate**(`route`, `data?`): `void`

Navigates to a new route programatically.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `route` | `string` | `undefined` |
| `data` | `any` | `null` |

#### Returns

`void`

#### Defined in

[src/services/routing/routingService.ts:157](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L157)

___

### clearStorage

▸ **clearStorage**(): `void`

Clears the storage associated with routing.

**`See`**

[clear](../wiki/StorageManager#clear)

#### Returns

`void`

#### Defined in

[src/services/routing/routingService.ts:165](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/routingService.ts#L165)
