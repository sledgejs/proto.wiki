# Class: AuthContext

Represents a fully authorized state of the application.
If the type is set to [Authenticated](../wiki/AuthContextType#authenticated) then the object 
will contain both an [AuthPermit](../wiki/AuthPermit) and a [UserIdentity](../wiki/UserIdentity).
If the type is set to [Anonymous](../wiki/AuthContextType#anonymous) then 
no additional objects are referenced.

## Table of contents

### Constructors

- [constructor](../wiki/AuthContext#constructor)

### Properties

- [contextId](../wiki/AuthContext#contextid)
- [type](../wiki/AuthContext#type)
- [permit](../wiki/AuthContext#permit)
- [identity](../wiki/AuthContext#identity)

### Accessors

- [isAuthenticated](../wiki/AuthContext#isauthenticated)
- [isAnonymous](../wiki/AuthContext#isanonymous)
- [isValid](../wiki/AuthContext#isvalid)

## Constructors

### constructor

• **new AuthContext**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`AuthContextProps`](../wiki/Exports#authcontextprops) |

#### Defined in

[src/services/auth/authContext.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L47)

## Properties

### contextId

• `Readonly` **contextId**: `string`

A locally unique identifier for the current context.

#### Defined in

[src/services/auth/authContext.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L69)

___

### type

• `Readonly` **type**: [`AuthContextType`](../wiki/AuthContextType)

The authentication type of the current context.

#### Defined in

[src/services/auth/authContext.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L74)

___

### permit

• `Readonly` **permit**: ``null`` \| [`AuthPermit`](../wiki/AuthPermit) = `null`

Reference to the [AuthPermit](../wiki/AuthPermit) set on the current context,
or `null` if the context is of the [Anonymous](../wiki/AuthContextType#anonymous) type.

#### Defined in

[src/services/auth/authContext.ts:80](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L80)

___

### identity

• `Readonly` **identity**: ``null`` \| [`UserIdentity`](../wiki/UserIdentity) = `null`

Reference to the [UserIdentity](../wiki/UserIdentity) set on the current context,
or `null` if the context is of the [Anonymous](../wiki/AuthContextType#anonymous) type.

#### Defined in

[src/services/auth/authContext.ts:86](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L86)

## Accessors

### isAuthenticated

• `get` **isAuthenticated**(): `boolean`

Returns `true` if [type](../wiki/AuthContext#type) is set to 
[Anonymous](../wiki/AuthContextType#anonymous) and `false` otherwise.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authContext.ts:92](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L92)

___

### isAnonymous

• `get` **isAnonymous**(): `boolean`

Returns `true` if [type](../wiki/AuthContext#type) is set to 
[Authenticated](../wiki/AuthContextType#authenticated) and `false` otherwise.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authContext.ts:100](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L100)

___

### isValid

• `get` **isValid**(): `boolean`

Gets the current validity status of the context.
If the type is set to [Authenticated](../wiki/AuthContextType#authenticated) then this returns
the validity of the [permit](../wiki/AuthContext#permit).
If the type is set to [Anonymous](../wiki/AuthContextType#anonymous) then this returns `true`
since anonymous context are always valid and never expire.

#### Returns

`boolean`

#### Defined in

[src/services/auth/authContext.ts:111](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authContext.ts#L111)
