# Class: HistoryManager

Manages the routing history for the [RoutingService](../wiki/RoutingService).

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`HistoryManager`**

## Table of contents

### Constructors

- [constructor](../wiki/HistoryManager#constructor)

### Properties

- [kernel](../wiki/HistoryManager#kernel)
- [nodeId](../wiki/HistoryManager#nodeid)
- [contextHistory](../wiki/HistoryManager#contexthistory)
- [visitHistory](../wiki/HistoryManager#visithistory)
- [pageContext](../wiki/HistoryManager#pagecontext)

### Accessors

- [context](../wiki/HistoryManager#context)

### Methods

- [registerVisit](../wiki/HistoryManager#registervisit)

## Constructors

### constructor

• **new HistoryManager**(`kernel`)

Creates a new instance of [HistoryManager](../wiki/HistoryManager).

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/routing/historyManager.ts:20](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L20)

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

### contextHistory

• `Readonly` **contextHistory**: [`RouteContext`](../wiki/Exports#routecontext)[] = `[]`

The list of [RouteContext](../wiki/Exports#routecontext) objects, including the current one.
This list can be modified freely depending on the [RouteAction](../wiki/RouteAction)
used to register new visits.

#### Defined in

[src/services/routing/historyManager.ts:48](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L48)

___

### visitHistory

• `Readonly` **visitHistory**: [`RouteVisit`](../wiki/Exports#routevisit)[] = `[]`

The list of [RouteVisit](../wiki/Exports#routevisit) objects, including the current one.
This list is always growing, regardless of the [RouteAction](../wiki/RouteAction)
used to register new visits.

#### Defined in

[src/services/routing/historyManager.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L55)

___

### pageContext

• `Readonly` **pageContext**: [`RouteContext`](../wiki/Exports#routecontext)

Gets the [RouteContext](../wiki/Exports#routecontext) representing the initial visit.

#### Defined in

[src/services/routing/historyManager.ts:60](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L60)

## Accessors

### context

• `get` **context**(): [`RouteContext`](../wiki/Exports#routecontext)

Gets the current [RouteContext](../wiki/Exports#routecontext) representing the current route.

#### Returns

[`RouteContext`](../wiki/Exports#routecontext)

#### Defined in

[src/services/routing/historyManager.ts:65](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L65)

## Methods

### registerVisit

▸ **registerVisit**(`location`, `action`): `void`

Registers a new visit and adds it to the history.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `location` | `Location` | The `react-router-dom` `Location` object based on which to create the visit. |
| `action` | [`RouteAction`](../wiki/RouteAction) | Specifies how the `RouteVisit` should be added (pushed, popped or replaced). |

#### Returns

`void`

#### Defined in

[src/services/routing/historyManager.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/services/routing/historyManager.ts#L74)
