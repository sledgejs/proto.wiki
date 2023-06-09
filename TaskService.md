# Class: TaskService

Service which manages creation, registration and handling 
of tasks in the application.

**`Remark`**

Not implemented yet.

## Hierarchy

- [`ServiceBase`](../wiki/ServiceBase)

  ↳ **`TaskService`**

## Table of contents

### Constructors

- [constructor](../wiki/TaskService#constructor)

### Properties

- [kernel](../wiki/TaskService#kernel)
- [nodeId](../wiki/TaskService#nodeid)
- [serviceName](../wiki/TaskService#servicename)

## Constructors

### constructor

• **new TaskService**(`kernel`)

Base constructor for [ServiceBase](../wiki/ServiceBase) which should be
invoked by derived classes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Inherited from

[ServiceBase](../wiki/ServiceBase).[constructor](../wiki/ServiceBase#constructor)

#### Defined in

[src/services/serviceBase.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/services/serviceBase.ts#L16)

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

• `Readonly` **serviceName**: [`Task`](../wiki/ServiceName#task) = `ServiceName.Task`

The qualified service name.

#### Overrides

[ServiceBase](../wiki/ServiceBase).[serviceName](../wiki/ServiceBase#servicename)

#### Defined in

[src/services/task/taskService.ts:15](https://github.com/sledgejs/proto/blob/45a90d4/src/services/task/taskService.ts#L15)
