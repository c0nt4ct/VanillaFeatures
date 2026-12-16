# Serve the editor at a custom path

[Documentation](../index.md)

Serve the editor and API under an operations route in your existing ASP.NET Core app. Keep this anonymous example on loopback.

```sh
dotnet add package VanillaFeatures
```

Merge the registrations and routes into your existing `Program.cs`.

```csharp
using Microsoft.FeatureManagement;
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
await builder.AddVanillaFeaturesAsync();
builder.Services.AddFeatureManagement();

var app = builder.Build();
app.MapVanillaFeatures(options =>
{
    options.AuthenticationEnabled = false;
    options.RoutePrefix = "/ops/features";
});
app.MapGet("/dashboard-enabled", (IFeatureManager features) =>
    features.IsEnabledAsync("NewDashboard"));
app.Run();
```

```sh
dotnet run --no-launch-profile --urls http://127.0.0.1:5000
```

[Open the editor](http://127.0.0.1:5000/ops/features/), create and enable `NewDashboard`, and save. [Check the runtime](http://127.0.0.1:5000/dashboard-enabled). The list API is at `/ops/features/api/features`. See [route options](../configuration.md#routing).
