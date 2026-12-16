# Getting started

[Documentation](index.md)

## Add VanillaFeatures to your app

Install the package in your ASP.NET Core project.

```sh
dotnet add package VanillaFeatures
```

Add the two registrations before building the host. This example assumes the app has [already configured browser authentication and issues the roles shown below](authentication.md).

```csharp
using Microsoft.FeatureManagement;
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddVanillaFeaturesRoleAuthorization(
    readRoles: new[] { "FeatureReader", "FeatureWriter" },
    writeRoles: new[] { "FeatureWriter" });
await builder.AddVanillaFeaturesAsync();
builder.Services.AddFeatureManagement();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapVanillaFeatures();

app.MapGet("/reports/preview", (IFeatureManager features) =>
    features.IsEnabledAsync("ReportPreview"));
app.Run();
```

Use `MapVanillaFeaturesApi()` to mount the management API by itself. Map the built-in API once per host. If your feature filters depend on scoped services, register `AddScopedFeatureManagement()` in place of `AddFeatureManagement()`.

Reserve `feature_management` and `FeatureManagement` for the revision store. Register seed files using the [import callback](import.md) and keep your app's existing Microsoft filter and targeting registrations. [Microsoft.FeatureManagement reference](https://learn.microsoft.com/en-us/azure/azure-app-configuration/feature-management-dotnet-reference)

After saving in the editor, check the flag in a fresh request. Each definition lookup reads one revision. Microsoft feature snapshots can cache evaluations for the life of their scope. A Replica evaluates from its last successfully activated revision.

## Compatibility

Use a fully patched .NET 10 or 11 runtime on Linux or Windows in production. The package also provides compatibility assets for older applications. Check the [Microsoft support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) for runtime servicing.

| App target | NuGet asset |
| --- | --- |
| .NET 10 | `net10.0` |
| .NET 11 | `net11.0` |
| .NET 8 or 9 | `net8.0` |
| .NET 7 | `net7.0`, with `System.Text.Json` 8.0.6 as an additional dependency |

VanillaFeatures accepts Microsoft.FeatureManagement 4.7.0 through 4.8.0 inclusive. CI checks framework-dependent apps on Linux and Windows and single-file publishing on Linux x64, both framework-dependent and self-contained. Trimming and Native AOT are outside the tested matrix.
