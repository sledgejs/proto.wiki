# Enumeration: ActivityStatus

Describes the status of a [IActivity](../wiki/IActivity) at a particular moment in time.

## Table of contents

### Enumeration Members

- [Idle](../wiki/ActivityStatus#idle)
- [Started](../wiki/ActivityStatus#started)
- [Completed](../wiki/ActivityStatus#completed)
- [Error](../wiki/ActivityStatus#error)
- [Canceled](../wiki/ActivityStatus#canceled)

## Enumeration Members

### Idle

• **Idle** = ``"Idle"``

The activity has not been started yet using [run](../wiki/ITask#run).

#### Defined in

[src/activities/activitySchema.ts:13](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L13)

___

### Started

• **Started** = ``"Started"``

The activity has been started but it hasn't settled yet.

#### Defined in

[src/activities/activitySchema.ts:18](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L18)

___

### Completed

• **Completed** = ``"Completed"``

The activity completed successfully, no error has occurred and a value has been set.

#### Defined in

[src/activities/activitySchema.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L23)

___

### Error

• **Error** = ``"Error"``

The activity failed with an unrecoverable error.

#### Defined in

[src/activities/activitySchema.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L28)

___

### Canceled

• **Canceled** = ``"Canceled"``

The activity was canceled by the user.

#### Defined in

[src/activities/activitySchema.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/activities/activitySchema.ts#L33)
