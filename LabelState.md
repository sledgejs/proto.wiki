# Class: LabelState

Backing object for form labels in the application.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`LabelState`**

## Table of contents

### Constructors

- [constructor](../wiki/LabelState#constructor)

### Properties

- [inputId](../wiki/LabelState#inputid)
- [labelId](../wiki/LabelState#labelid)
- [kernel](../wiki/LabelState#kernel)
- [nodeId](../wiki/LabelState#nodeid)

### Methods

- [setInputId](../wiki/LabelState#setinputid)
- [clearInputId](../wiki/LabelState#clearinputid)
- [setLabelId](../wiki/LabelState#setlabelid)
- [clearLabelId](../wiki/LabelState#clearlabelid)

## Constructors

### constructor

• **new LabelState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/components/form/labelState.ts:13](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L13)

## Properties

### inputId

• **inputId**: ``null`` \| `string` = `null`

The DOM ID of the input with which this label is associated.

#### Defined in

[src/components/form/labelState.ts:21](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L21)

___

### labelId

• **labelId**: ``null`` \| `string` = `null`

The DOM ID of this label.

#### Defined in

[src/components/form/labelState.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L26)

___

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

## Methods

### setInputId

▸ **setInputId**(`inputId`): `void`

Sets the value of [inputId](../wiki/LabelState#inputid).

#### Parameters

| Name | Type |
| :------ | :------ |
| `inputId` | [`Maybe`](../wiki/Exports#maybe)<`string`\> |

#### Returns

`void`

#### Defined in

[src/components/form/labelState.ts:31](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L31)

___

### clearInputId

▸ **clearInputId**(): `void`

Clears the value of [inputId](../wiki/LabelState#inputid).

#### Returns

`void`

#### Defined in

[src/components/form/labelState.ts:39](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L39)

___

### setLabelId

▸ **setLabelId**(`labelId`): `void`

Sets the value of [labelId](../wiki/LabelState#labelid).

#### Parameters

| Name | Type |
| :------ | :------ |
| `labelId` | [`Maybe`](../wiki/Exports#maybe)<`string`\> |

#### Returns

`void`

#### Defined in

[src/components/form/labelState.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L47)

___

### clearLabelId

▸ **clearLabelId**(): `void`

Clears the value of [labelId](../wiki/LabelState#labelid).

#### Returns

`void`

#### Defined in

[src/components/form/labelState.ts:55](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/labelState.ts#L55)
