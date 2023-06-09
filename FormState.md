# Class: FormState

Backing object for all forms in the application.
This class holds state at a very granular level, allowing for very complex
validation and styling scenarios which would otherwise be a 
lot more complicated using JSX.

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`FormState`**

## Table of contents

### Constructors

- [constructor](../wiki/FormState#constructor)

### Properties

- [initialId](../wiki/FormState#initialid)
- [elementProps](../wiki/FormState#elementprops)
- [parentForm](../wiki/FormState#parentform)
- [childForms](../wiki/FormState#childforms)
- [childInputs](../wiki/FormState#childinputs)
- [lastAction](../wiki/FormState#lastaction)
- [kernel](../wiki/FormState#kernel)
- [nodeId](../wiki/FormState#nodeid)

### Accessors

- [formId](../wiki/FormState#formid)
- [hooks](../wiki/FormState#hooks)
- [imperativeHooks](../wiki/FormState#imperativehooks)
- [hooksResult](../wiki/FormState#hooksresult)
- [error](../wiki/FormState#error)
- [isDisabled](../wiki/FormState#isdisabled)
- [hasErrorInputs](../wiki/FormState#haserrorinputs)
- [hasVisibleErrorMessageInputs](../wiki/FormState#hasvisibleerrormessageinputs)
- [hasVisibleErrorStatusInputs](../wiki/FormState#hasvisibleerrorstatusinputs)
- [hasVisibleErrorInputs](../wiki/FormState#hasvisibleerrorinputs)
- [hasSubmittedInputs](../wiki/FormState#hassubmittedinputs)
- [hasChangedOnceInputs](../wiki/FormState#haschangedonceinputs)

### Methods

- [handleSubmit](../wiki/FormState#handlesubmit)
- [handleInvalid](../wiki/FormState#handleinvalid)
- [handleReset](../wiki/FormState#handlereset)
- [handleChange](../wiki/FormState#handlechange)
- [handleParentChange](../wiki/FormState#handleparentchange)
- [attachForm](../wiki/FormState#attachform)
- [detachForm](../wiki/FormState#detachform)
- [attachInput](../wiki/FormState#attachinput)
- [detachInput](../wiki/FormState#detachinput)
- [elementPropsChanged](../wiki/FormState#elementpropschanged)
- [reset](../wiki/FormState#reset)

## Constructors

### constructor

• **new FormState**(`kernel`, `props?`)

Creates a new instance of [FormState](../wiki/FormState) using
the provided arguments.

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props?` | `Props` |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/components/form/formState.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L33)

## Properties

### initialId

• `Readonly` **initialId**: ``null`` \| `string`

The initial form ID for this instance.
This refers to the "id" attribute which will appear in DOM.

#### Defined in

[src/components/form/formState.ts:47](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L47)

___

### elementProps

• **elementProps**: `FormProps` = `{}`

The properties of the form as they have been set from React.

#### Defined in

[src/components/form/formState.ts:52](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L52)

___

### parentForm

• **parentForm**: ``null`` \| [`FormState`](../wiki/FormState) = `null`

Reference to the parent [FormState](../wiki/FormState) object that
gets automatically set through the React context.

#### Defined in

[src/components/form/formState.ts:79](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L79)

___

### childForms

• `Readonly` **childForms**: `IObservableArray`<[`FormState`](../wiki/FormState)\>

An array of [FormState](../wiki/FormState) objects that in the DOM are
the children of the current form.
Those forms will have a [parentForm](../wiki/FormState#parentform) 
property set to this instance.

#### Defined in

[src/components/form/formState.ts:87](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L87)

___

### childInputs

• `Readonly` **childInputs**: `IObservableArray`<[`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\>\>

An array of [InputState](../wiki/InputState) objects that in the DOM are
the children of the current form.
Those inputs will have a [parentForm](../wiki/InputState#parentform) 
property set to this instance.

#### Defined in

[src/components/form/formState.ts:95](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L95)

___

### lastAction

• **lastAction**: [`FormAction`](../wiki/FormAction) = `FormAction.Init`

The last action that was applied to the form state.

#### Defined in

[src/components/form/formState.ts:100](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L100)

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

## Accessors

### formId

• `get` **formId**(): ``null`` \| `string`

The form "id" attribute to set in the DOM for this form.

#### Returns

``null`` \| `string`

#### Defined in

[src/components/form/formState.ts:57](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L57)

___

### hooks

• `get` **hooks**(): [`FormHook`](../wiki/Exports#formhook)[]

The input array of hooks.

#### Returns

[`FormHook`](../wiki/Exports#formhook)[]

#### Defined in

[src/components/form/formState.ts:64](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L64)

___

### imperativeHooks

• `get` **imperativeHooks**(): [`FormImperativeHook`](../wiki/Exports#formimperativehook)[]

The input array of imperative hooks.

#### Returns

[`FormImperativeHook`](../wiki/Exports#formimperativehook)[]

#### Defined in

[src/components/form/formState.ts:71](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L71)

___

### hooksResult

• `get` **hooksResult**(): [`FormHookObject`](../wiki/Exports#formhookobject)

Returns the combined result of all hooks after invocation,
and updates each time the state changes.

#### Returns

[`FormHookObject`](../wiki/Exports#formhookobject)

#### Defined in

[src/components/form/formState.ts:106](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L106)

___

### error

• `get` **error**(): ``null`` \| `string` \| [`Error`](../wiki/Error)

Returns the error that should be displayed in the UI.

#### Returns

``null`` \| `string` \| [`Error`](../wiki/Error)

#### Defined in

[src/components/form/formState.ts:113](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L113)

___

### isDisabled

• `get` **isDisabled**(): `boolean`

Returns `true` if the form must be disabled,
either through the parent elements, the JSX attributes or the hook result.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:121](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L121)

___

### hasErrorInputs

• `get` **hasErrorInputs**(): `boolean`

Returns `true` if there is at least one child input which has an error.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:132](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L132)

___

### hasVisibleErrorMessageInputs

• `get` **hasVisibleErrorMessageInputs**(): `boolean`

Returns `true` if there is at least one child input which has an error
and [showMessage](../wiki/InputState#showmessage) returning `true`.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:140](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L140)

___

### hasVisibleErrorStatusInputs

• `get` **hasVisibleErrorStatusInputs**(): `boolean`

Returns `true` if there is at least one child input which has an error
and [showStatus](../wiki/InputState#showstatus) returning `true`.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:148](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L148)

___

### hasVisibleErrorInputs

• `get` **hasVisibleErrorInputs**(): `boolean`

Returns `true` if either [hasVisibleErrorMessageInputs](../wiki/FormState#hasvisibleerrormessageinputs) or
[hasVisibleErrorStatusInputs](../wiki/FormState#hasvisibleerrorstatusinputs) is `true`.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:156](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L156)

___

### hasSubmittedInputs

• `get` **hasSubmittedInputs**(): `boolean`

Returns `true` if there is at least one child input which has been submitted.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:165](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L165)

___

### hasChangedOnceInputs

• `get` **hasChangedOnceInputs**(): `boolean`

Returns `true` if there is at least one child input which has been changed once.

#### Returns

`boolean`

#### Defined in

[src/components/form/formState.ts:172](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L172)

## Methods

### handleSubmit

▸ **handleSubmit**(`evt`): `void`

Updates the state when a `submit` event occurs on the form.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `FormEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:180](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L180)

___

### handleInvalid

▸ **handleInvalid**(`evt`): `void`

Updates the state when an `invalid` event occurs on the form.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `FormEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:200](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L200)

___

### handleReset

▸ **handleReset**(`evt`): `void`

Updates the state when a `reset` event occurs on the form.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `FormEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:209](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L209)

___

### handleChange

▸ **handleChange**(`evt`): `void`

Updates the state when a `change` event occurs on the form.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `FormEvent`<`Element`\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:217](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L217)

___

### handleParentChange

▸ **handleParentChange**(`parent`): `void`

Updates the state when the parent form of this instance changes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `parent` | ``null`` \| [`FormState`](../wiki/FormState) |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:225](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L225)

___

### attachForm

▸ **attachForm**(`form`): `void`

Attaches a child form to this instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `form` | [`FormState`](../wiki/FormState) |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:232](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L232)

___

### detachForm

▸ **detachForm**(`form`): `void`

Detaches a child form from this instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `form` | [`FormState`](../wiki/FormState) |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:240](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L240)

___

### attachInput

▸ **attachInput**(`input`): `void`

Attaches a child input to this instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:248](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L248)

___

### detachInput

▸ **detachInput**(`input`): `void`

Detaches a child input from this instance.

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:256](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L256)

___

### elementPropsChanged

▸ **elementPropsChanged**(`props`): `void`

Handler for changes in the React element property attributes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `FormProps` |

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:264](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L264)

___

### reset

▸ **reset**(): `void`

Fully resets the state of the form by resetting all its child objects.

#### Returns

`void`

#### Defined in

[src/components/form/formState.ts:272](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/formState.ts#L272)
