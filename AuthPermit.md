# Class: AuthPermit

Container for the tokens obtained for the current authenticated state.
This object only represents a partially authenticated state, since a fully authenticated
state also requires a [UserIdentity](../wiki/UserIdentity).

**`Remark`**

This object is immutable using `Object.freeze`.

## Table of contents

### Properties

- [permitId](../wiki/AuthPermit#permitid)
- [token](../wiki/AuthPermit#token)
- [tokenExpires](../wiki/AuthPermit#tokenexpires)
- [tokenPayload](../wiki/AuthPermit#tokenpayload)

### Accessors

- [isTokenValid](../wiki/AuthPermit#istokenvalid)
- [isValid](../wiki/AuthPermit#isvalid)

### Methods

- [create](../wiki/AuthPermit#create)

## Properties

### permitId

• `Readonly` **permitId**: `string`

#### Defined in

[src/services/auth/authPermit.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L69)

___

### token

• `Readonly` **token**: `string`

The sample JWT token of the permit.

**`Remark`**

Since this is only a sample implementation, in real-life scenarios
there would be multiple tokens defined (ID token, access token, refresh token).

#### Defined in

[src/services/auth/authPermit.ts:77](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L77)

___

### tokenExpires

• `Readonly` **tokenExpires**: `number`

The expiration timestamp, in milliseconds, of the sample JWT token.

#### Defined in

[src/services/auth/authPermit.ts:82](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L82)

___

### tokenPayload

• `Readonly` **tokenPayload**: `AuthTokenPayload`

The sample payload of the sample JWT token.

#### Defined in

[src/services/auth/authPermit.ts:87](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L87)

## Accessors

### isTokenValid

• `get` **isTokenValid**(): `boolean`

Returns `true` if the current sample token is still valid (not expired).

#### Returns

`boolean`

#### Defined in

[src/services/auth/authPermit.ts:92](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L92)

___

### isValid

• `get` **isValid**(): `boolean`

Returns `true` if the permit is still valid (no token has expired).

#### Returns

`boolean`

#### Defined in

[src/services/auth/authPermit.ts:99](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L99)

## Methods

### create

▸ `Static` **create**(`data`): [`Result`](../wiki/Exports#result)<[`AuthPermit`](../wiki/AuthPermit)\>

Creates a new instance of AuthPermit or returns an error if the data is invalid.

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `AuthPermitData` |

#### Returns

[`Result`](../wiki/Exports#result)<[`AuthPermit`](../wiki/AuthPermit)\>

#### Defined in

[src/services/auth/authPermit.ts:59](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/authPermit.ts#L59)
