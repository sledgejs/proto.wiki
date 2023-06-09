# Class: InputState<TRole\>

Backing object for all inputs in the application.
This class holds state at a very granular level, allowing for very complex
validation and styling scenarios which would otherwise be a 
lot more complicated using JSX.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `TRole` | extends [`InputRole`](../wiki/InputRole) = [`InputRole`](../wiki/InputRole) | The type of the role of the input, from which a lot of other types will be inferred. |

## Hierarchy

- [`Node`](../wiki/Node)

  ↳ **`InputState`**

## Table of contents

### Constructors

- [constructor](../wiki/InputState#constructor)

### Properties

- [role](../wiki/InputState#role)
- [component](../wiki/InputState#component)
- [initialId](../wiki/InputState#initialid)
- [nativeInputRef](../wiki/InputState#nativeinputref)
- [elementProps](../wiki/InputState#elementprops)
- [elementValue](../wiki/InputState#elementvalue)
- [initialValue](../wiki/InputState#initialvalue)
- [localValue](../wiki/InputState#localvalue)
- [parentForm](../wiki/InputState#parentform)
- [parentField](../wiki/InputState#parentfield)
- [parentInput](../wiki/InputState#parentinput)
- [associatedLabel](../wiki/InputState#associatedlabel)
- [innerInputs](../wiki/InputState#innerinputs)
- [optionId](../wiki/InputState#optionid)
- [lastAction](../wiki/InputState#lastaction)
- [isFocused](../wiki/InputState#isfocused)
- [isHovered](../wiki/InputState#ishovered)
- [isChecked](../wiki/InputState#ischecked)
- [isIndeterminate](../wiki/InputState#isindeterminate)
- [isChangedOnce](../wiki/InputState#ischangedonce)
- [isFocusedOnce](../wiki/InputState#isfocusedonce)
- [isBlurredOnce](../wiki/InputState#isblurredonce)
- [isSubmitted](../wiki/InputState#issubmitted)
- [kernel](../wiki/InputState#kernel)
- [nodeId](../wiki/InputState#nodeid)

### Accessors

- [inheritedValue](../wiki/InputState#inheritedvalue)
- [hooks](../wiki/InputState#hooks)
- [imperativeHooks](../wiki/InputState#imperativehooks)
- [inputId](../wiki/InputState#inputid)
- [isControlled](../wiki/InputState#iscontrolled)
- [value](../wiki/InputState#value)
- [isDirty](../wiki/InputState#isdirty)
- [isDisabled](../wiki/InputState#isdisabled)
- [label](../wiki/InputState#label)
- [error](../wiki/InputState#error)
- [showMessage](../wiki/InputState#showmessage)
- [showStatus](../wiki/InputState#showstatus)
- [hooksResult](../wiki/InputState#hooksresult)

### Methods

- [setInitialValue](../wiki/InputState#setinitialvalue)
- [parentFormAttached](../wiki/InputState#parentformattached)
- [parentFormDetached](../wiki/InputState#parentformdetached)
- [parentFieldAttached](../wiki/InputState#parentfieldattached)
- [parentFieldDetached](../wiki/InputState#parentfielddetached)
- [parentInputAttached](../wiki/InputState#parentinputattached)
- [parentInputDetached](../wiki/InputState#parentinputdetached)
- [associatedLabelAttached](../wiki/InputState#associatedlabelattached)
- [associatedLabelDetached](../wiki/InputState#associatedlabeldetached)
- [handleFocus](../wiki/InputState#handlefocus)
- [handleBlur](../wiki/InputState#handleblur)
- [handleClick](../wiki/InputState#handleclick)
- [handleInvalid](../wiki/InputState#handleinvalid)
- [handleSubmit](../wiki/InputState#handlesubmit)
- [handlePointerEnter](../wiki/InputState#handlepointerenter)
- [handlePointerLeave](../wiki/InputState#handlepointerleave)
- [attachInput](../wiki/InputState#attachinput)
- [detachInput](../wiki/InputState#detachinput)
- [elementPropsChanged](../wiki/InputState#elementpropschanged)
- [elementValueChanged](../wiki/InputState#elementvaluechanged)
- [handleTextInputChange](../wiki/InputState#handletextinputchange)
- [handleDateTimeRangePickerChange](../wiki/InputState#handledatetimerangepickerchange)
- [handleNumberRangePickerChange](../wiki/InputState#handlenumberrangepickerchange)
- [handleCheckboxChange](../wiki/InputState#handlecheckboxchange)
- [handleCheckboxGroupItemCheckedChange](../wiki/InputState#handlecheckboxgroupitemcheckedchange)
- [reset](../wiki/InputState#reset)

## Constructors

### constructor

• **new InputState**<`TRole`\>(`kernel`, `props`)

Creates a new instance of [InputState](../wiki/InputState) using
the provided arguments.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TRole` | extends [`InputRole`](../wiki/InputRole) = [`InputRole`](../wiki/InputRole) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `kernel` | [`Kernel`](../wiki/Kernel) |
| `props` | `Props`<`TRole`\> |

#### Overrides

[Node](../wiki/Node).[constructor](../wiki/Node#constructor)

#### Defined in

[src/components/form/inputState.ts:42](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L42)

## Properties

### role

• `Readonly` **role**: `TRole`

The role of the input, based on which the behavior of the input will be determined.

#### Defined in

[src/components/form/inputState.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L58)

___

### component

• `Readonly` **component**: `FunctionComponent`<{}\>

The React.Component which renders this input.

#### Defined in

[src/components/form/inputState.ts:63](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L63)

___

### initialId

• `Readonly` **initialId**: ``null`` \| `string`

The initial input ID for this instance.
This refers to the "id" attribute which will appear in DOM.

#### Defined in

[src/components/form/inputState.ts:69](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L69)

___

### nativeInputRef

• `Readonly` **nativeInputRef**: `ObservableRef`<``null`` \| `HTMLInputElement`\>

React ref (observable) to the DOM input element.

#### Defined in

[src/components/form/inputState.ts:74](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L74)

___

### elementProps

• **elementProps**: `InputProps` = `{}`

The properties of the input as they have been set from React.

#### Defined in

[src/components/form/inputState.ts:79](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L79)

___

### elementValue

• **elementValue**: `any` = `null`

The value of the input as it has been set from React.

#### Defined in

[src/components/form/inputState.ts:84](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L84)

___

### initialValue

• **initialValue**: ``null`` \| `InputValue`<`TRole`\> = `null`

The initial value that should be displayed when the input loads
and if the form is reset.

#### Defined in

[src/components/form/inputState.ts:90](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L90)

___

### localValue

• **localValue**: ``null`` \| `InputValue`<`TRole`\> = `null`

The value of the input that has been set by this instance of [InputState](../wiki/InputState).
We keep this separate because the actual value that is visible in the DOM
might come either from custom JSX attributes or through inheritance from parent
input states.

#### Defined in

[src/components/form/inputState.ts:98](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L98)

___

### parentForm

• **parentForm**: ``null`` \| [`FormState`](../wiki/FormState) = `null`

Reference to the parent [FormState](../wiki/FormState) object that
gets automatically set through the React context.

#### Defined in

[src/components/form/inputState.ts:150](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L150)

___

### parentField

• **parentField**: ``null`` \| [`FieldState`](../wiki/FieldState) = `null`

Reference to the parent [@link FieldState} object that
gets automatically set through the React context.

#### Defined in

[src/components/form/inputState.ts:156](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L156)

___

### parentInput

• **parentInput**: ``null`` \| [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> = `null`

Reference to the parent [InputState](../wiki/InputState) object that
gets automatically set through the React context.
That input will contain this instance in its [innerInputs](../wiki/InputState#innerinputs) array.

#### Defined in

[src/components/form/inputState.ts:163](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L163)

___

### associatedLabel

• **associatedLabel**: ``null`` \| [`LabelState`](../wiki/LabelState) = `null`

Reference to the associated [LabelState](../wiki/LabelState) object that
gets automatically set through the React context.

#### Defined in

[src/components/form/inputState.ts:169](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L169)

___

### innerInputs

• `Readonly` **innerInputs**: `IObservableArray`<[`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\>\>

An array of [InputState](../wiki/InputState) objects that in the DOM are
the children of the current input.
Those inputs will have a [parentInput](../wiki/InputState#parentinput) 
property set to this instance.

#### Defined in

[src/components/form/inputState.ts:177](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L177)

___

### optionId

• **optionId**: ``null`` \| `string` = `null`

The ID of an `Option` element when the [role](../wiki/InputState#role) 
is set to [Option](../wiki/InputRole#option). 
Will get applied as `<option value=""/>` in the DOM.

#### Defined in

[src/components/form/inputState.ts:184](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L184)

___

### lastAction

• **lastAction**: [`InputAction`](../wiki/InputAction) = `InputAction.Init`

The last action that was applied to the input state.

#### Defined in

[src/components/form/inputState.ts:189](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L189)

___

### isFocused

• **isFocused**: `boolean` = `false`

Keeps track of the focus state of the input.

#### Defined in

[src/components/form/inputState.ts:194](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L194)

___

### isHovered

• **isHovered**: `boolean` = `false`

Keeps track of the hover state of the input.

#### Defined in

[src/components/form/inputState.ts:199](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L199)

___

### isChecked

• **isChecked**: `boolean` = `false`

The current checked state when the [role](../wiki/InputState#role) 
is set to [CheckBox](../wiki/InputRole#checkbox) or [Radio](../wiki/InputRole#radio). 
Will get applied as `<input type="checkbox" checked />` in the DOM.

#### Defined in

[src/components/form/inputState.ts:206](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L206)

___

### isIndeterminate

• **isIndeterminate**: `boolean` = `false`

The "third" state of a checkbox when the [role](../wiki/InputState#role) 
is set to [CheckBox](../wiki/InputRole#checkbox).

**`See`**

https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox#indeterminate_state_checkboxes

#### Defined in

[src/components/form/inputState.ts:213](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L213)

___

### isChangedOnce

• **isChangedOnce**: `boolean` = `false`

Set to `true` if the input has been changed at least once.

#### Defined in

[src/components/form/inputState.ts:272](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L272)

___

### isFocusedOnce

• **isFocusedOnce**: `boolean` = `false`

Set to `true` if the input has been focused at least once.

#### Defined in

[src/components/form/inputState.ts:277](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L277)

___

### isBlurredOnce

• **isBlurredOnce**: `boolean` = `false`

Set to `true` if the input has been blurred at least once.

#### Defined in

[src/components/form/inputState.ts:282](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L282)

___

### isSubmitted

• **isSubmitted**: `boolean` = `false`

Set to `true` if the parent form of the input has been submitted.

#### Defined in

[src/components/form/inputState.ts:287](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L287)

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

### inheritedValue

• `get` **inheritedValue**(): ``null`` \| `InputValue`<`TRole`\>

Returns a value that is retrieved from the parent input if this input
is being controlled by that parent input.
In the implementation it should override the local value.

#### Returns

``null`` \| `InputValue`<`TRole`\>

#### Defined in

[src/components/form/inputState.ts:105](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L105)

___

### hooks

• `get` **hooks**(): [`InputHook`](../wiki/Exports#inputhook)[]

The input array of hooks.

#### Returns

[`InputHook`](../wiki/Exports#inputhook)[]

#### Defined in

[src/components/form/inputState.ts:131](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L131)

___

### imperativeHooks

• `get` **imperativeHooks**(): [`InputImperativeHook`](../wiki/Exports#inputimperativehook)[]

The input array of imperative hooks.

#### Returns

[`InputImperativeHook`](../wiki/Exports#inputimperativehook)[]

#### Defined in

[src/components/form/inputState.ts:138](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L138)

___

### inputId

• `get` **inputId**(): ``null`` \| `string`

#### Returns

``null`` \| `string`

#### Defined in

[src/components/form/inputState.ts:142](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L142)

___

### isControlled

• `get` **isControlled**(): `boolean`

Returns `true` if the current state is the child of a parent [InputState](../wiki/InputState)
and is functionally dependent on that parent, as it is the case with
checkbox groups, radio groups, options, etc.

#### Returns

`boolean`

#### Defined in

[src/components/form/inputState.ts:220](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L220)

___

### value

• `get` **value**(): ``null`` \| `InputValue`<`TRole`\>

Returns the actual value that should be used for the input in the UI.
The priority of the value sources is the following:

1. Value set through JSX
2. [inheritedValue](../wiki/InputState#inheritedvalue)
3. [localValue](../wiki/InputState#localvalue)
4. [initialValue](../wiki/InputState#initialvalue)

#### Returns

``null`` \| `InputValue`<`TRole`\>

#### Defined in

[src/components/form/inputState.ts:243](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L243)

___

### isDirty

• `get` **isDirty**(): `boolean`

Returns `true` if the input has been modified at least once,
regardless of the current value.

#### Returns

`boolean`

#### Defined in

[src/components/form/inputState.ts:261](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L261)

___

### isDisabled

• `get` **isDisabled**(): `boolean`

Returns `true` if the input must be disabled,
either through the parent elements, the JSX attributes or the hook result.

#### Returns

`boolean`

#### Defined in

[src/components/form/inputState.ts:293](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L293)

___

### label

• `get` **label**(): `ReactNode`

Returns the label that should be displayed in the UI.

#### Returns

`ReactNode`

#### Defined in

[src/components/form/inputState.ts:305](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L305)

___

### error

• `get` **error**(): [`Error`](../wiki/Error) \| `ReactNode`

Returns the error that should be displayed in the UI.

#### Returns

[`Error`](../wiki/Error) \| `ReactNode`

#### Defined in

[src/components/form/inputState.ts:312](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L312)

___

### showMessage

• `get` **showMessage**(): ``null`` \| `boolean`

Returns whether to show the text message regarding 
validation or information in the UI.
Does not refer to any other type of visual feedback.

#### Returns

``null`` \| `boolean`

#### Defined in

[src/components/form/inputState.ts:321](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L321)

___

### showStatus

• `get` **showStatus**(): ``null`` \| `boolean`

Returns whether to show visual feedback (borders, icons, etc)
regarding validation or information in the UI.
Does not refer to the actual message content.

#### Returns

``null`` \| `boolean`

#### Defined in

[src/components/form/inputState.ts:330](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L330)

___

### hooksResult

• `get` **hooksResult**(): [`InputHookObject`](../wiki/Exports#inputhookobject)

Returns the combined result of all hooks after invocation,
and updates each time the state changes.

#### Returns

[`InputHookObject`](../wiki/Exports#inputhookobject)

#### Defined in

[src/components/form/inputState.ts:338](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L338)

## Methods

### setInitialValue

▸ **setInitialValue**(`initialValue`): `void`

Setter for [initialValue](../wiki/InputState#initialvalue).

#### Parameters

| Name | Type |
| :------ | :------ |
| `initialValue` | `any` |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:346](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L346)

___

### parentFormAttached

▸ **parentFormAttached**(`parentForm`): `void`

Handler for the React effect which monitors the changes of the parent form, through FormContext.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentForm` | ``null`` \| [`FormState`](../wiki/FormState) | The parent form state which has been attached. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:372](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L372)

___

### parentFormDetached

▸ **parentFormDetached**(): `void`

Disposer for the React effect which monitors the changes of the parent form through FormContext.

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:386](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L386)

___

### parentFieldAttached

▸ **parentFieldAttached**(`parentField`): `void`

Handler for the React effect which monitors the changes of the parent field through FieldContext.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentField` | ``null`` \| [`FieldState`](../wiki/FieldState) | The parent field state which has been attached. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:401](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L401)

___

### parentFieldDetached

▸ **parentFieldDetached**(): `void`

Disposer for the React effect which monitors the changes of the parent field through FieldContext.

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:413](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L413)

___

### parentInputAttached

▸ **parentInputAttached**(`parentInput`): `void`

Handler for the React effect which monitors the changes of the parent input through InputContext.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parentInput` | ``null`` \| [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> | The parent input state which has been attached. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:426](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L426)

___

### parentInputDetached

▸ **parentInputDetached**(): `void`

Disposer for the React effect which monitors the changes of the parent input through InputContext.

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:438](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L438)

___

### associatedLabelAttached

▸ **associatedLabelAttached**(`associatedLabel`): `void`

Handler for the React effect which monitors the changes of the associated label through LabelContext.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `associatedLabel` | ``null`` \| [`LabelState`](../wiki/LabelState) | The associated label state which has been attached. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:452](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L452)

___

### associatedLabelDetached

▸ **associatedLabelDetached**(): `void`

Disposer for the React effect which monitors the changes of the parent / sibling label through LabelContext.

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:464](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L464)

___

### handleFocus

▸ **handleFocus**(`evt`): `void`

Updates the state when a `focus` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `FocusEvent`<`Element`, `Element`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:477](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L477)

___

### handleBlur

▸ **handleBlur**(`evt`): `void`

Updates the state when a `blur` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `FocusEvent`<`Element`, `Element`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:488](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L488)

___

### handleClick

▸ **handleClick**(`evt`): `void`

Updates the state when a `click` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `MouseEvent`<`Element`, `MouseEvent`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:499](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L499)

___

### handleInvalid

▸ **handleInvalid**(`evt`): `void`

Updates the state when an `invalid` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `SyntheticEvent`<`Element`, `Event`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:525](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L525)

___

### handleSubmit

▸ **handleSubmit**(`evt`): `void`

Updates the state when a `submit` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `FormEvent`<`Element`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:534](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L534)

___

### handlePointerEnter

▸ **handlePointerEnter**(`evt`): `void`

Updates the state when a `pointerenter` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `PointerEvent`<`Element`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:543](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L543)

___

### handlePointerLeave

▸ **handlePointerLeave**(`evt`): `void`

Updates the state when a `pointerleave` event occurs on the input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `PointerEvent`<`Element`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:553](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L553)

___

### attachInput

▸ **attachInput**(`input`): `void`

Attaches a child input to this instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> | The input state to attach. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:562](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L562)

___

### detachInput

▸ **detachInput**(`input`): `void`

Detaches a child input from this instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | [`InputState`](../wiki/InputState)<[`InputRole`](../wiki/InputRole)\> | The input state to detach. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:571](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L571)

___

### elementPropsChanged

▸ **elementPropsChanged**(`props`): `void`

Handler for changes in the React element property attributes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `InputProps` |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:579](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L579)

___

### elementValueChanged

▸ **elementValueChanged**(`value`): `void`

Handler for changes in the React element value attribute.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | The new value which has been set from React. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:591](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L591)

___

### handleTextInputChange

▸ **handleTextInputChange**(`evt`): `void`

Handles changes to the value of an `<input type="text"/>`,
applying them accordingly to the current state.

#### Parameters

| Name | Type |
| :------ | :------ |
| `evt` | `ChangeEvent`<`HTMLInputElement`\> |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:604](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L604)

___

### handleDateTimeRangePickerChange

▸ **handleDateTimeRangePickerChange**(`evt`): `void`

Handles changes to the value of a [DateTimeRangePicker](../wiki/InputRole#datetimerangepicker),
applying them accordingly to the current state.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `DateRangeChangeEvent` | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:621](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L621)

___

### handleNumberRangePickerChange

▸ **handleNumberRangePickerChange**(`evt`): `void`

Handles changes to the value of a [NumberRangePicker](../wiki/InputRole#numberrangepicker),
applying them accordingly to the current state.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `NumberRangeChangeEvent` | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:636](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L636)

___

### handleCheckboxChange

▸ **handleCheckboxChange**(`evt`): `void`

Handles changes to the value of a `<input type="checkbox"/>`,
applying them accordingly to the current state.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `evt` | `ChangeEvent`<`HTMLInputElement`\> | The event to handle. |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:651](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L651)

___

### handleCheckboxGroupItemCheckedChange

▸ **handleCheckboxGroupItemCheckedChange**(`checked`, `value`): `void`

Handles changes to the value of a InputRole.Checkbox 
which is part of a InputRole.Checkbox,
applying them accordingly to the current state.

#### Parameters

| Name | Type |
| :------ | :------ |
| `checked` | `boolean` \| ``"indeterminate"`` |
| `value` | ``null`` \| `string` |

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:671](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L671)

___

### reset

▸ **reset**(): `void`

Fully resets the state of the input.

#### Returns

`void`

#### Defined in

[src/components/form/inputState.ts:698](https://github.com/sledgejs/proto/blob/45a90d4/src/components/form/inputState.ts#L698)
