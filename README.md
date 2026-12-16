# VanillaFeatures

*Feature management. Nothing extra.*

VanillaFeatures adds a feature flag editor and HTTP API to your ASP.NET Core app. The editor ships with the NuGet package. Change flags without redeploying. Your app evaluates them through `Microsoft.FeatureManagement`, and the revision store keeps changes across restarts.

## Quickstart

Install [VanillaFeatures](https://www.nuget.org/packages/VanillaFeatures) in your existing ASP.NET Core project.

```sh
dotnet add package VanillaFeatures
```

Add the registration before `Build()` and map the routes in your existing `Program.cs`.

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

Bind this writable demo to loopback. Before sharing it, configure [host authentication and authorization](docs/en/authentication.md).

![Feature overview with search, filters and configured flag states](docs/assets/overview.png)

## Documentation

Add rollout rules, schedules, variants, area-specific JSON files or host authorization as your application needs them. Use a single Primary with read-only Replicas when you deploy multiple instances.

- [Integration and runtime evaluation](docs/en/getting-started.md)
- [Standalone examples by task](docs/en/examples/index.md)
- [Configuration and operating guides](docs/en/index.md)
- [Release notes](https://github.com/c0nt4ct/VanillaFeatures/releases) · [Issues](https://github.com/c0nt4ct/VanillaFeatures/issues) · [MIT license](LICENSE)
