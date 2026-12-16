# Seed a store from JSON

[Documentation](../index.md)

Seed the store of an existing ASP.NET Core app from JSON. Keep this anonymous example on loopback.

```sh
dotnet add package VanillaFeatures
```

Save `features.json` next to `Program.cs`.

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
await builder.AddVanillaFeaturesAsync(options => options.ImportFromFile("features.json"));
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

[Open the editor](http://127.0.0.1:5000/featureflags/) to see `NewDashboard`. [The runtime endpoint](http://127.0.0.1:5000/dashboard-enabled) returns `true`. Disable the flag, save and restart. The endpoint still returns `false` because `Once` seeds only a new store. See [startup modes and manual import](../import.md).
