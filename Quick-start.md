To add the package run:

```sh
dotnet add Keycloak.Authz.Net
```

Now you need to add the following to your `program.cs`


## Add dependencies

You need to register `KeycloakAuthz` and `HttpContextAccessor`

```csharp
builder.Services.AddHttpContextAccessor();
builder.Services.AddKeycloakAuthz(configure => {
    configure.BaseUrl = ""; //BaseUrl of Keycloak
    configure.Realm = ""; //The realm which owns your users and the authorization client
    configure.AuthzAudience = ""; //This is your authorization owner client id.
})
```

`HttpContextAccessor` is used to access the HttpContext inside the Authorization context.

Now if you want to have a cleaner way of configuring the KeycloakAuthz, you can put the configurations inside your `appsettings.json`

```json
"Keycloak": {
    "BaseUrl": "",
    "Realm": "",
    "AuthzAudience": ""
}
```

Now you can simply change the dependency configuration to:

```csharp
builder.Services.AddHttpContextAccessor();
builder.Services.AddKeycloakAuthz(configure => builder.Configuration.GetSection("Keycloak").Bind(configure));
```

## Optional middleware

In case you want to have authorization on your endpoints and do not want to use `controllers`. Then you need to add.

```csharp
app.UseKeycloakAuthz();
```

The order, doesn't matter, add it where ever fits, since this only is required if you are using the endpoint routing and not the controllers. For controllers you can use `[Authz]` attribute and that is handled differently.