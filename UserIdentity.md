# Class: UserIdentity

Represents the currently authenticated user in the application.
Should have the same interface as a User object.
This is a data entity and it should be immutable.

**`Remarks`**

This implementation is a stub and is used as a sample.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`UserIdentity`**

## Table of contents

### Constructors

- [constructor](../wiki/UserIdentity#constructor)

### Properties

- [kernel](../wiki/UserIdentity#kernel)
- [nodeId](../wiki/UserIdentity#nodeid)
- [id](../wiki/UserIdentity#id)
- [source](../wiki/UserIdentity#source)

### Accessors

- [email](../wiki/UserIdentity#email)
- [firstName](../wiki/UserIdentity#firstname)
- [lastName](../wiki/UserIdentity#lastname)

## Constructors

### constructor

• **new UserIdentity**(`kernel`, `source`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `source` | `Source` |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/services/auth/userIdentity.ts:22](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L22)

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

### id

• `Readonly` **id**: `string`

#### Defined in

[src/services/auth/userIdentity.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L29)

___

### source

• `Readonly` **source**: `Source`

#### Defined in

[src/services/auth/userIdentity.ts:30](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L30)

## Accessors

### email

• `get` **email**(): ``null`` \| `string`

#### Returns

``null`` \| `string`

#### Defined in

[src/services/auth/userIdentity.ts:32](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L32)

___

### firstName

• `get` **firstName**(): ``null`` \| `string`

#### Returns

``null`` \| `string`

#### Defined in

[src/services/auth/userIdentity.ts:36](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L36)

___

### lastName

• `get` **lastName**(): ``null`` \| `string`

#### Returns

``null`` \| `string`

#### Defined in

[src/services/auth/userIdentity.ts:40](https://github.com/sledgejs/proto/blob/45a90d4/src/services/auth/userIdentity.ts#L40)
