# Enumeration: LoadResourceInjectPoint

Describes the place at which to inject a script once it's loaded.

## Table of contents

### Enumeration Members

- [HeadStart](../wiki/LoadResourceInjectPoint#headstart)
- [HeadEnd](../wiki/LoadResourceInjectPoint#headend)
- [BodyStart](../wiki/LoadResourceInjectPoint#bodystart)
- [BodyEnd](../wiki/LoadResourceInjectPoint#bodyend)

## Enumeration Members

### HeadStart

• **HeadStart** = ``0``

Instructs the loader to inject the resource before any other 
scripts and stylesheets within the <head> tag.

#### Defined in

[src/services/resource/resourceSchema.ts:11](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceSchema.ts#L11)

___

### HeadEnd

• **HeadEnd** = ``1``

Instructs the loader to inject the resource after all the other 
scripts and stylesheets within the <head> tag.

#### Defined in

[src/services/resource/resourceSchema.ts:17](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceSchema.ts#L17)

___

### BodyStart

• **BodyStart** = ``2``

Instructs the loader to inject the resource before any other 
scripts and stylesheets within the <body> tag.

#### Defined in

[src/services/resource/resourceSchema.ts:23](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceSchema.ts#L23)

___

### BodyEnd

• **BodyEnd** = ``3``

Instructs the loader to inject the resource after all the other 
scripts and stylesheets within the <body> tag.

#### Defined in

[src/services/resource/resourceSchema.ts:29](https://github.com/sledgejs/proto/blob/45a90d4/src/services/resource/resourceSchema.ts#L29)
