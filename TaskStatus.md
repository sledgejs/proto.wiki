# Enumeration: TaskStatus

Describes the status of a [ITask](../wiki/ITask) at a particular moment in time.

## Table of contents

### Enumeration Members

- [Idle](../wiki/TaskStatus#idle)
- [Running](../wiki/TaskStatus#running)
- [Completed](../wiki/TaskStatus#completed)
- [Error](../wiki/TaskStatus#error)

## Enumeration Members

### Idle

• **Idle** = ``"Idle"``

The task has not been started yet.

#### Defined in

[src/tasks/taskSchema.ts:14](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L14)

___

### Running

• **Running** = ``"Running"``

The task has been started but it hasn't settled yet.

#### Defined in

[src/tasks/taskSchema.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L19)

___

### Completed

• **Completed** = ``"Completed"``

The task completed successfully, no error has occurred and a value has been set.

#### Defined in

[src/tasks/taskSchema.ts:24](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L24)

___

### Error

• **Error** = ``"Error"``

The task failed with an unrecoverable error.

#### Defined in

[src/tasks/taskSchema.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/tasks/taskSchema.ts#L29)
