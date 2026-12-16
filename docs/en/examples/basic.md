# Toggle a flag locally

[Documentation](../index.md)

Add VanillaFeatures to an existing ASP.NET Core app. Run this anonymous example only on loopback.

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
app.MapVanillaFeatures(options => options.AuthenticationEnabled = false);
app.MapGet("/dashboard-enabled", (IFeatureManager features) =>
    features.IsEnabledAsync("NewDashboard"));
app.Run();
```

```sh
dotnet run --no-launch-profile --urls http://127.0.0.1:5000
```

Open [the editor](http://127.0.0.1:5000/featureflags/). Select the VanillaFeatures icon with a plus in the root row, choose **Direct entry**, and create and enable `NewDashboard`. Select **Save changes**. [Open the runtime endpoint](http://127.0.0.1:5000/dashboard-enabled) to see `true`. Disable the flag, save and refresh the endpoint to see `false`. The app saves changes under `vanillafeatures/` in its content root.

[Integrate with an existing application](../getting-started.md).
