# Import a nested area

[Documentation](../index.md)

Organize flags in an ASP.NET Core app with one JSON file per area. Keep this anonymous example on loopback.

```sh
dotnet add package VanillaFeatures
```

Create `flags/features.json` for the root and `flags/Sales/Checkout/features.json` for the nested area. Put the following in the root file.

```json
{
  "feature_management": {
    "feature_flags": [
      { "id": "RootFlag", "enabled": false }
    ]
  }
}
```

Put this in the nested file.

```json
{
  "feature_management": {
    "feature_flags": [
      { "id": "NewDashboard", "enabled": true }
    ]
  }
}
```

Merge the registrations and routes into your existing `Program.cs`.

```csharp
using Microsoft.FeatureManagement;
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
await builder.AddVanillaFeaturesAsync(options => options.ImportFromDirectory("flags"));
builder.Services.AddFeatureManagement();

var app = builder.Build();
app.MapVanillaFeatures(options => options.AuthenticationEnabled = false);
app.MapGet("/dashboard-enabled", (IFeatureManager features) =>
    features.IsEnabledAsync("NewDashboard"));
app.Run();
```

```sh
dotnet run --no-launch-profile --urls http://127.0.0.1:5000
```

[Open the editor](http://127.0.0.1:5000/featureflags/) and choose **Sales → Checkout** in the tree. `NewDashboard` belongs to Checkout. [The runtime endpoint](http://127.0.0.1:5000/dashboard-enabled) returns `true` using just the ID. Check [area paths and exports](../multi-file.md) before migrating a store.
