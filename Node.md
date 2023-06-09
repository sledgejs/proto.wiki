# Class: Node

A Node is any object in the application which keeps a reference to the Kernel. It should be really lightweight, ideally doing the following:

- Receiving and storing the reference to the Kernel through its constructor 
- Initializing debugging utilities
- Assigning an internal unique ID which can then be used for diagnostics or used as a key if needed

## Hierarchy

- `DevAnnotatedObject`

  ↳ **`Node`**

  ↳↳ [`Kernel`](../wiki/Kernel)

  ↳↳ [`ITask`](../wiki/ITask)

  ↳↳ [`BaseTask`](../wiki/BaseTask)

  ↳↳ [`TaskDelegate`](../wiki/TaskDelegate)

  ↳↳ [`BaseActivity`](../wiki/BaseActivity)

  ↳↳ [`ActivityDelegate`](../wiki/ActivityDelegate)

  ↳↳ [`ServiceBase`](../wiki/ServiceBase)

  ↳↳ [`ServiceLoader`](../wiki/ServiceLoader)

  ↳↳ [`GraphQlSubscription`](../wiki/GraphQlSubscription)

  ↳↳ [`AuthStateMediator`](../wiki/AuthStateMediator)

  ↳↳ [`AuthStateManager`](../wiki/AuthStateManager)

  ↳↳ [`UserIdentity`](../wiki/UserIdentity)

  ↳↳ [`AuthOrchestrator`](../wiki/AuthOrchestrator)

  ↳↳ [`BaseAuthFlow`](../wiki/BaseAuthFlow)

  ↳↳ [`Notification`](../wiki/Notification)

  ↳↳ [`HistoryManager`](../wiki/HistoryManager)

  ↳↳ [`StorageManager`](../wiki/StorageManager)

  ↳↳ [`BaseRouteState`](../wiki/BaseRouteState)

  ↳↳ [`FormState`](../wiki/FormState)

  ↳↳ [`InputState`](../wiki/InputState)

  ↳↳ [`FieldState`](../wiki/FieldState)

  ↳↳ [`LabelState`](../wiki/LabelState)

  ↳↳ [`BasePageState`](../wiki/BasePageState)

## Implements

- `DevAnnotatedObject`

## Implemented by

- [`Kernel`](../wiki/Kernel)

## Table of contents

### Constructors

- [constructor](../wiki/Node#constructor)

### Properties

- [kernel](../wiki/Node#kernel)
- [nodeId](../wiki/Node#nodeid)

## Constructors

### constructor

• **new Node**(`kernel`)

Creates a new instance of the [Node](../wiki/Node) class.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) | The [Kernel](../wiki/Kernel) to be referenced by this `Node`. |

#### Inherited from

DevAnnotatedObject.constructor

#### Defined in

[src/kernel/node.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L22)

## Properties

### kernel

• `Readonly` **kernel**: [`Kernel`](../wiki/Kernel)

The [Kernel](../wiki/Kernel) which is referenced by this `Node`.

#### Defined in

[src/kernel/node.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L29)

___

### nodeId

• `Readonly` **nodeId**: `string`

The locally unique ID of this node.
Should be use for diagnostics or it can be used as a key if needed.

#### Defined in

[src/kernel/node.ts:35](https://github.com/sledgejs/proto/blob/45a90d4/src/kernel/node.ts#L35)
