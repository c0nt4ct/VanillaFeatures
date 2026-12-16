# Run a writable Primary

[Documentation](../index.md)

Run the writable editor and serve snapshots for Replicas. Use the .NET 11 SDK and Bash. The host requires `VanillaFeatures` and the JWT Bearer package. Management is open to anyone who can reach this loopback demo. Snapshot requests require a separate JWT scope.

```sh
dotnet add package VanillaFeatures
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 11.0.1
dotnet add package Microsoft.Bcl.Cryptography --version 11.0.1
```

Pin the transitive cryptography dependency to a patched version. [Microsoft security advisory](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)

Merge the registrations and routes into your existing `Program.cs`.

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.FeatureManagement;
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("FeatureReplication", policy => policy
        .AddAuthenticationSchemes(JwtBearerDefaults.AuthenticationScheme)
        .RequireAuthenticatedUser()
        .RequireClaim("scope", "features.replicate"));
});
await builder.AddVanillaFeaturesAsync();
builder.Services.AddFeatureManagement();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapVanillaFeatures(options => options.AuthenticationEnabled = false);
app.MapGet("/dashboard-enabled", (IFeatureManager features) =>
    features.IsEnabledAsync("NewDashboard"));
app.Run();
```

Merge this section into your `appsettings.json`.

```json
{
  "VanillaFeatures": {
    "Replication": {
      "Role": "Primary",
      "AuthorizationPolicy": "FeatureReplication"
    }
  }
}
```

```sh
dotnet user-jwts create --valid-for 15m --scope features.replicate
export ASPNETCORE_ENVIRONMENT=Development
dotnet run --no-launch-profile --urls http://127.0.0.1:5192
```

[Open the editor](http://127.0.0.1:5192/featureflags/), create and enable `NewDashboard`, and save. [The runtime endpoint](http://127.0.0.1:5192/dashboard-enabled) returns `true`. Keep the token for a Replica. The snapshot URL `/featureflags/api/replication/snapshot` requires the token even though the demo editor is anonymous. For production, protect management with [host authentication](../authentication.md) and issue snapshot credentials through your identity provider. See [operating the pair](../replication.md).
