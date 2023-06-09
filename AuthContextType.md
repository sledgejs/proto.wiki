# Enumeration: AuthContextType

The authentication type of the [AuthContext](../wiki/AuthContext).

## Table of contents

### Enumeration Members

- [Authenticated](../wiki/AuthContextType#authenticated)
- [Anonymous](../wiki/AuthContextType#anonymous)

## Enumeration Members

### Authenticated

• **Authenticated** = ``"Authenticated"``

Indicates that the user is authenticated, a [UserIdentity](../wiki/UserIdentity) has
been successfully obtained and it is set on the [identity](../wiki/AuthContext#identity) field.
An authenticated `AuthContext` is required for private routes.

#### Defined in

[src/services/auth/authSchema.ts:38](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L38)

___

### Anonymous

• **Anonymous** = ``"Anonymous"``

Indicates that the user is not authenticated, and no [UserIdentity](../wiki/UserIdentity) exists.
For public routes an [AuthContext](../wiki/AuthContext) is required but it can have the anonymous type,
if no authentication happened.

#### Defined in

[src/services/auth/authSchema.ts:45](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L45)
