# Class: FieldState

Backing object for form fields in the application.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`FieldState`**

## Table of contents

### Constructors

- [constructor](../wiki/FieldState#constructor)

### Properties

- [input](../wiki/FieldState#input)
- [kernel](../wiki/FieldState#kernel)
- [nodeId](../wiki/FieldState#nodeid)

### Methods

- [attachInput](../wiki/FieldState#attachinput)
- [detachInput](../wiki/FieldState#detachinput)

## Constructors

### constructor

• **new FieldState**(`kernel`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/components/form/fieldState.ts:16](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/fieldState.ts#L16)

## Properties

### input

• **input**: ``null`` \| [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> = `null`

The child input which is contained by this field.

#### Defined in

[src/components/form/fieldState.ts:27](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/fieldState.ts#L27)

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

### attachInput

▸ **attachInput**(`input`): `void`

Attaches a child input to this instance.
If there is alreadty a child input attached, it will be overwritten.

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> |

#### Returns

`void`

#### Defined in

[src/components/form/fieldState.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/fieldState.ts#L33)

___

### detachInput

▸ **detachInput**(): `void`

Detaches the child input from this instance.

#### Returns

`void`

#### Defined in

[src/components/form/fieldState.ts:44](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/fieldState.ts#L44)
