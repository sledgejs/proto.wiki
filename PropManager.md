# Class: PropManager<TProps\>

Manages static and dynamic props which enables the structured dependency sharing between nodes.

## Type parameters

| Name | Type |
| :------ | :------ |
| `TProps` | extends `PropDictionary` = `PropDictionary` |

## Table of contents

### Constructors

- [constructor](../wiki/PropManager#constructor)

### Methods

- [setProps](../wiki/PropManager#setprops)
- [set](../wiki/PropManager#set)
- [get](../wiki/PropManager#get)
- [getResolved](../wiki/PropManager#getresolved)
- [delete](../wiki/PropManager#delete)
- [onChange](../wiki/PropManager#onchange)
- [onDiscard](../wiki/PropManager#ondiscard)

## Constructors

### constructor

• **new PropManager**<`TProps`\>(`props?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TProps` | extends `PropDictionary` = `PropDictionary` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `props?` | `TProps` |

#### Defined in

[src/core/props/propManager.ts:10](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L10)

## Methods

### setProps

▸ **setProps**(`props`): `void`

Sets properties on this manager.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Partial`<`TProps`\> |

#### Returns

`void`

#### Defined in

[src/core/props/propManager.ts:49](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L49)

___

### set

▸ **set**<`T`\>(`name`, `val`): [`PropManager`](../wiki/PropManager)<`TProps`\>

Sets a property on this manager.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |
| `val` | `BindingPropValue`<`TProps`[`T`]\> |

#### Returns

[`PropManager`](../wiki/PropManager)<`TProps`\>

#### Defined in

[src/core/props/propManager.ts:58](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L58)

___

### get

▸ **get**<`T`\>(`name`, `fallback?`): `BindingPropValue`<`TProps`[`T`]\>

Gets the value of the target property as it was specified, without any kind of resolving.
An optional fallback value can be provided, which will be returned only if the property name cannot be found in the lookup.
This means that if you provided your prop as `null`, it will be returned as such, instead of the fallback.
This method always returns `null` instead of `undefined`.

**`Example`**

```ts
// Returning a specified value
manager.set('prop', 0)
manager.get('prop') // -> 0
```

**`Example`**

```ts
// Returning a fallback when the value was not specified or deleted
manager.delete('prop')
manager.get('prop', 'fallback') // -> 'fallback'
```

**`Example`**

```ts
// Returning a value which was set to undefined, instead of the fallback
manager.set('prop', undefined)
manager.get('prop', 'fallback') // -> null
```

**`Example`**

```ts
// Returning the exact function when it is specified as the value
manager.set('prop', () => 'fn')
manager.get('prop') // -> () => 'fn'
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `T` | The name of the property for which to get the unresolved value. |
| `fallback?` | `TProps`[`T`] | A value which will be returned if the property name cannot be found in the lookup. |

#### Returns

`BindingPropValue`<`TProps`[`T`]\>

#### Defined in

[src/core/props/propManager.ts:89](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L89)

___

### getResolved

▸ **getResolved**<`T`\>(`name`, `fallback?`): ``null`` \| `ResolvedPropValue`<`TProps`[`T`]\>

Gets the value of the target property, attempting to resolve it.
This means that if the property is a function, it will be invoked and the result returned as the value.
An optional fallback value can be provided, which will be returned only if the property name cannot be found in the lookup.
This method always returns `null` instead of `undefined`.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `T` | The name of the property for which to get the resolved value. |
| `fallback?` | `TProps`[`T`] | A value which will be returned if the property name cannot be found in the lookup. |

#### Returns

``null`` \| `ResolvedPropValue`<`TProps`[`T`]\>

#### Defined in

[src/core/props/propManager.ts:112](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L112)

___

### delete

▸ **delete**<`T`\>(`name`): [`PropManager`](../wiki/PropManager)<`TProps`\>

Deletes a property from this manager.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `T` |

#### Returns

[`PropManager`](../wiki/PropManager)<`TProps`\>

#### Defined in

[src/core/props/propManager.ts:127](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L127)

___

### onChange

▸ **onChange**<`T`\>(`propName`, `listener`): [`PropManager`](../wiki/PropManager)<`TProps`\>

Adds a listener for a specific property which will be invoked
when a new property value is set.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `propName` | `T` |
| `listener` | `PropChangeListener`<`ResolvedPropValue`<`TProps`[`T`]\>\> |

#### Returns

[`PropManager`](../wiki/PropManager)<`TProps`\>

#### Defined in

[src/core/props/propManager.ts:136](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L136)

___

### onDiscard

▸ **onDiscard**<`T`\>(`propName`, `listener`): [`PropManager`](../wiki/PropManager)<`TProps`\>

Adds a listener for a specific property which will be invoked
before an old property value will be replaced.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `propName` | `T` |
| `listener` | `PropDiscardListener`<`ResolvedPropValue`<`TProps`[`T`]\>\> |

#### Returns

[`PropManager`](../wiki/PropManager)<`TProps`\>

#### Defined in

[src/core/props/propManager.ts:153](https://github.com/sledgejs/proto/blob/45a90d4/src/core/props/propManager.ts#L153)
