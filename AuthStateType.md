# Enumeration: AuthStateType

The current authorization state of the application,
to be used on the [AuthState](../wiki/AuthState) object.

## Table of contents

### Enumeration Members

- [Authorized](../wiki/AuthStateType#authorized)
- [Unauthorized](../wiki/AuthStateType#unauthorized)
- [Authorizing](../wiki/AuthStateType#authorizing)

## Enumeration Members

### Authorized

• **Authorized** = ``"Authorized"``

Indicates that the user is authorized and an [AuthContext](../wiki/AuthContext) exists,
regardless of its type. 
For accessing private routes the user must be authorized using an
[Authenticated](../wiki/AuthContextType#authenticated) `AuthContext`.
For accessing public routes the user can be authorized with either type of `AuthContext`.

#### Defined in

[src/services/auth/authSchema.ts:61](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L61)

___

### Unauthorized

• **Unauthorized** = ``"Unauthorized"``

Indicates that the user is unauthorized and no [AuthContext](../wiki/AuthContext) exists.
The application should be in this state while the user is viewing Auth routes,
in order to login, register, recover password, etc.
For public pages the user should still be authorized using an 
[Anonymous](../wiki/AuthContextType#anonymous) `AuthContext`.

#### Defined in

[src/services/auth/authSchema.ts:70](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L70)

___

### Authorizing

• **Authorizing** = ``"Authorizing"``

Indicates that the application is in the process of authorizing the user.
This does not guarantee that the authorization will succeed.
During this state, once an [AuthPermit](../wiki/AuthPermit) is obtained, it will be set 
on the [transientPermit](../wiki/AuthState#transientpermit) field.
The application will be in this state while the user is authenticating using
login or reauthorization flows.

#### Defined in

[src/services/auth/authSchema.ts:80](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authSchema.ts#L80)
