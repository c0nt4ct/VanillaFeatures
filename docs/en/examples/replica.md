# Run a read-only Replica

[Documentation](../index.md)

Run a read-only editor and evaluate locally replicated flags. Use the .NET 11 SDK and Bash. This example needs a reachable Primary at `http://127.0.0.1:5192` and a valid Bearer token for its snapshot policy. Use any Primary with that contract, or start the [local Primary demo](primary.md). This project has its own store and uses only `VanillaFeatures`.

```sh
dotnet add package VanillaFeatures
```

Merge the registrations and routes into your existing `Program.cs`.

```csharp
using System.Net.Http.Headers;
using Microsoft.FeatureManagement;
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
var token = builder.Configuration["ReplicationToken"]
    ?? throw new InvalidOperationException("Set ReplicationToken to a Primary snapshot access token.");

await builder.AddVanillaFeaturesAsync();
builder.Services.AddHttpClient(VanillaFeaturesServiceExtensions.ReplicationHttpClientName, client =>
    client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token));
builder.Services.AddFeatureManagement();
builder.Services.AddHealthChecks().AddVanillaFeaturesHealthCheck();

var app = builder.Build();
app.MapVanillaFeatures(options => options.AuthenticationEnabled = false);
app.MapGet("/dashboard-enabled", (IFeatureManager features) =>
    features.IsEnabledAsync("NewDashboard"));
app.MapHealthChecks("/health");
app.Run();
```

Merge this section into your `appsettings.json`.

```json
{
  "VanillaFeatures": {
    "Replication": {
      "Role": "Replica",
      "PrimaryUrl": "http://127.0.0.1:5192",
      "ReplicaId": "local-replica"
    }
  }
}
```

Paste the Primary’s token into the hidden Bash prompt.

```sh
read -rsp 'Bearer token: ' ReplicationToken
printf '\n'
export ReplicationToken
dotnet run --no-launch-profile --urls http://127.0.0.1:5193
```

[Open the Replica editor](http://127.0.0.1:5193/featureflags/). Change `NewDashboard` on the Primary and check [the Replica runtime](http://127.0.0.1:5193/dashboard-enabled) after the next successful poll. The Replica has no save controls. If the Primary goes offline after synchronization, the Replica continues evaluating its local revision and reports degraded synchronization at `/health`. Keep this anonymous demo on loopback. For production, protect the editor, use HTTPS and supply renewable credentials through the [replication HTTP client](../replication.md).
