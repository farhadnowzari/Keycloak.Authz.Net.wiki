With this library the following authorization methods are provided:

* Attribute based authorization
* Extension method on endpoints
* Handle it yourself

## Attribute based authorization
You are probably already familiar with `[Authorize]` property. This package provides a new attribute called `[Authz]`.

To use `[Authz]` simply add it on your controller or your controller methods.

### [Authz] without arguments
If you do not pass anything to `[Authz]`, it will pass no `permission` field to keycloak authorization endpoint. This means, you need to make sure you have taken care of this in keycloak, to either let the user to go in if no permission matches, or add a default permission which is going to be granted for everyone.

```csharp
[Authz]
[HttpGet]
public async Task<Grade> GetGrade(string id);
```


### [Authz] and define permissions
You also can pass permissions to `[Authz]`. The permissions should be formatted the same as Keycloak explained [here].(https://www.keycloak.org/docs/latest/authorization_services/index.html#_service_obtaining_permissions)

```csharp
[Authz(["grade_{id}#read"])]
[HttpGet("{id}")]
public async Task<Grade> GetGrade(string id);
```

In the permission above, the `{id}` will be resolved from the request params.

In general you can resolve placeholders from:

* Headers
* Body
* Query
* Params

Now you also can rely on the `uri` of the authorization resource in keycloak.

```csharp
[Authz(["/grades/{id}#read", resourceFormat: PermissionResourceFormat.Uri])]
[HttpGet("{id}")]
public async Task<Grade> GetGrade(string id);
```

Well this may not be useful here, but it will be useful a lot when we check on query with permissions.

## Extension method on endpoints
If you do not have any controllers, you also can just use `RequireAuthz` on your endpoint.

For example:

```csharp
app.MapGet("/universities", () =>
{
    return new[] { "University of Lagos", "University of Ibadan", "University of Nigeria" };
})
.RequireAuthz(["university#read"]);
```

The arguments for `RequireAuthz` is exactly the same as the attribute.


## Handle it yourself!
If you wanna be flexible, inside your services, you simply can get `KeycloakAuthzContext` from the dependency injection and handle authorization with:

* .AuthorizeAsync
* .GetPermissionsAsync

### AuthorizeAsync
This method does the same as the `attribute` and the `extension method`.

### GetPermissionsAsync
With this you can implement query with permissions. You can simply get a list of all resources you can perhaps read. For example:

```csharp
authzContext.GetPermissionsAsync(["/grades#read", resourceFormat: PermissionResourceFormat.Uri])
```

In this case, keycloak will return all resources for `grade` that this user can read. Now you can pass this list to your database and filter out the authorized items.
