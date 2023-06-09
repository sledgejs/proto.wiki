# Class: AuthState

Describes the authorization state that the application
is in to at any moment in time.
If the type is set to [Authorized](../wiki/AuthStateType#authorized) then an [AuthContext](../wiki/AuthContext)
must also be provided.
If the type is set to [Authorizing](../wiki/AuthStateType#authorizing) then an [AuthPermit](../wiki/AuthPermit)
must be provided such that is registered as the transient permit, 
for auth flows to use if needed.
If the type is set to  [Unauthorized](../wiki/AuthStateType#unauthorized) 
then no other references are permitted.

## Table of contents

### Constructors

- [constructor](../wiki/AuthState#constructor)

### Properties

- [type](../wiki/AuthState#type)
- [context](../wiki/AuthState#context)
- [transientPermit](../wiki/AuthState#transientpermit)

### Accessors

- [isUnauthorized](../wiki/AuthState#isunauthorized)
- [isAuthorized](../wiki/AuthState#isauthorized)
- [isAuthorizing](../wiki/AuthState#isauthorizing)
- [isStable](../wiki/AuthState#isstable)
- [isTransient](../wiki/AuthState#istransient)

## Constructors

### constructor

• **new AuthState**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Props` |

#### Defined in

[src/services/auth/authState.ts:28](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L28)

## Properties

### type

• `Readonly` **type**: [`AuthStateType`](../wiki/AuthStateType)

The authorization type of the current state.

#### Defined in

[src/services/auth/authState.ts:52](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L52)

___

### context

• `Readonly` **context**: ``null`` \| [`AuthContext`](../wiki/AuthContext)

The reference to the [AuthContext](../wiki/AuthContext) if [type](../wiki/AuthState#type)
is set to [Authorized](../wiki/AuthStateType#authorized).

#### Defined in

[src/services/auth/authState.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L58)

___

### transientPermit

• `Readonly` **transientPermit**: ``null`` \| [`AuthPermit`](../wiki/AuthPermit)

The reference to the transient [AuthPermit](../wiki/AuthPermit) if [type](../wiki/AuthState#type)
is set to [Authorizing](../wiki/AuthStateType#authorizing).

#### Defined in

[src/services/auth/authState.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L64)

## Accessors

### isUnauthorized

• `get` **isUnauthorized**(): `boolean`

Returns `true` if [type](../wiki/AuthState#type) is set to 
[Unauthorized](../wiki/AuthStateType#unauthorized).

#### Returns

`boolean`

#### Defined in

[src/services/auth/authState.ts:70](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L70)

___

### isAuthorized

• `get` **isAuthorized**(): `boolean`

Returns `true` if [type](../wiki/AuthState#type) is set to 
[Authorized](../wiki/AuthStateType#authorized).

#### Returns

`boolean`

#### Defined in

[src/services/auth/authState.ts:78](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L78)

___

### isAuthorizing

• `get` **isAuthorizing**(): `boolean`

Returns `true` if [type](../wiki/AuthState#type) is set to 
[Authorizing](../wiki/AuthStateType#authorizing).

#### Returns

`boolean`

#### Defined in

[src/services/auth/authState.ts:86](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L86)

___

### isStable

• `get` **isStable**(): `boolean`

Returns `true` if either [isAuthorized](../wiki/AuthState#isauthorized) 
or [isUnauthorized](../wiki/AuthState#isunauthorized) is `true`.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authState.ts:94](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L94)

___

### isTransient

• `get` **isTransient**(): `boolean`

Returns `true` if [isAuthorizing](../wiki/AuthState#isauthorizing) is `true`.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authState.ts:103](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authState.ts#L103)
