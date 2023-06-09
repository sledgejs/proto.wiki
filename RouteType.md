# Enumeration: RouteType

The type of route as it relates to the
access privileges and authentication requirements.

## Table of contents

### Enumeration Members

- [Auth](../wiki/RouteType#auth)
- [Direct](../wiki/RouteType#direct)
- [Private](../wiki/RouteType#private)
- [Public](../wiki/RouteType#public)

## Enumeration Members

### Auth

• **Auth** = ``"Auth"``

Indicates that the route is one used by the user to authenticate themselves,
like a login or a register page. 
These pages will be bypassed if the user is already authorized.

#### Defined in

[src/routes/routeSchema.ts:14](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L14)

___

### Direct

• **Direct** = ``"Direct"``

Indicates that the route should be displayed as is, without any authorization.

#### Defined in

[src/routes/routeSchema.ts:19](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L19)

___

### Private

• **Private** = ``"Private"``

Indicates that the route is only accessible to authenticated users.
If the user is not authenticated then they will be redirected to the appropriate
authentication page.

#### Defined in

[src/routes/routeSchema.ts:26](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L26)

___

### Public

• **Public** = ``"Public"``

Indicates that the route is only accessible to both authenticated and anonymous users.
An authorization must still happen, but it will always fallback to anonymous mode
if the user is not authenticated.

#### Defined in

[src/routes/routeSchema.ts:33](https://github.com/sledgejs/proto/blob/45a90d4/src/routes/routeSchema.ts#L33)
