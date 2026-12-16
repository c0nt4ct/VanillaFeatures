# Authentication and authorization

[Documentation](index.md)

## Protect the editor with existing sign-in

Add the following to the `Program.cs` of an app with working cookie sign-in or OpenID Connect. Keep its default authenticate and challenge schemes. In this example, `FeatureReader` can view and export flags. `FeatureWriter` can also edit them.

```csharp
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
// Keep the app's existing cookie or OpenID Connect registration.
builder.Services.AddVanillaFeaturesRoleAuthorization(
    readRoles: new[] { "FeatureReader", "FeatureWriter" },
    writeRoles: new[] { "FeatureWriter" });
await builder.AddVanillaFeaturesAsync();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
// Keep the app's existing sign-in and application routes.
app.MapVanillaFeatures();
app.Run();
```

The helper registers `VanillaFeatures.Read` and `VanillaFeatures.Write`. For ASP.NET Core Identity, use the app's existing role support and names.

## Define your own policies

This example uses named policies in a host with existing authentication. Add another requirement to either policy as needed. Parent route group policies also apply.

```csharp
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
// Keep the app's existing authentication registration.
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("FeatureRead", policy => policy.RequireAuthenticatedUser()
        .RequireRole("FeatureReader", "FeatureWriter"));
    options.AddPolicy("FeatureWrite", policy => policy.RequireAuthenticatedUser()
        .RequireRole("FeatureWriter"));
});
await builder.AddVanillaFeaturesAsync();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapVanillaFeatures(options =>
{
    options.ReadPolicy = "FeatureRead";
    options.WritePolicy = "FeatureWrite";
});
app.Run();
```

The editor uses the host's challenge flow. Denied API requests return 401 or 403. Standard policies and schemes are checked when the app maps the routes. Custom providers can resolve them per request.

## Read-only access

Add this to `appsettings.json` to disable writes and antiforgery token issuance.

```json
{
  "VanillaFeatures": {
    "AllowManagementWrite": false
  }
}
```

For custom policies, assign only `ReadPolicy` when mapping a read-only editor. Replicas always expose read-only management. `AuthenticationEnabled=false` skips the mount's own policies. Parent-group authorization still applies. Use anonymous management only on loopback or behind a separate access boundary. Anyone with access to an unprotected writable mount can edit flags.

## Bearer clients

The [JWT example](examples/jwt-auth.md) includes the API mapping, separate read and write policies, and a request that creates a flag. In production, replace its local `FeatureBearer` registration with your OAuth or OpenID Connect issuer.

```csharp
builder.Services.AddAuthentication()
    .AddJwtBearer("FeatureBearer", options =>
    {
        options.Authority = builder.Configuration["FeatureAuth:Authority"]
            ?? throw new InvalidOperationException("Set FeatureAuth:Authority.");
        options.Audience = builder.Configuration["FeatureAuth:Audience"]
            ?? throw new InvalidOperationException("Set FeatureAuth:Audience.");
    });
```

```json
{
  "FeatureAuth": {
    "Authority": "https://identity.example.com",
    "Audience": "feature-management-api"
  }
}
```

Use the issuer's real HTTPS authority and access-token audience. Adapt the authorization policies to its claims. Keep the token in the `Authorization: Bearer` header. The [conditional write example](api-reference.md#conditional-writes) shows the cookie and antiforgery flow. Bearer clients can skip that flow only when every applicable policy authorizes the same opted-in header-only scheme. Both flows require `If-Match`. [ASP.NET Core JWT Bearer guidance](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication)

Serve management over HTTPS. Behind a reverse proxy, process trusted forwarded headers and set `PathBase` before authentication. Scope the antiforgery cookie to cover the token and mutation routes. Share ASP.NET Core Data Protection keys across hosts that share protected cookies. [ASP.NET Core antiforgery](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)

Primary snapshot access always requires authentication and uses a [separate policy](replication.md#snapshot-access).
