# VanillaFeatures

**Feature management. Nothing extra.**

[![GitHub Release](https://img.shields.io/github/v/release/c0nt4ct/VanillaFeatures.NET?sort=semver)](https://github.com/c0nt4ct/VanillaFeatures.NET/releases)
[![NuGet](https://img.shields.io/nuget/v/VanillaFeatures)](https://www.nuget.org/packages/VanillaFeatures)
[![NuGet Downloads](https://img.shields.io/nuget/dt/VanillaFeatures)](https://www.nuget.org/packages/VanillaFeatures)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-7%20%7C%208%20%7C%209%20%7C%2010%20%7C%2011-512BD4)](https://dotnet.microsoft.com/)

VanillaFeatures adds a feature flag editor and HTTP API to your ASP.NET Core application. Edit rollout rules, schedules, and variants across hierarchical areas in a revision store. Your application evaluates those flags with [Microsoft.FeatureManagement](https://github.com/microsoft/FeatureManagement-Dotnet). The package includes the editor and its assets.

![Feature overview with search, filters and enabled switches](docs/screenshots/screenshot.png)

[More screenshots](docs/screenshots) · [Report a bug or request a feature](https://github.com/c0nt4ct/VanillaFeatures.NET/issues)

## Contents

- [Quickstart](#quickstart)
- [Integration](#integration) · [Import feature documents](#import-feature-documents) · [Integration modes](#integration-modes) · [Multiple instances](#multiple-instances)
- [Authentication](#authentication) · [Host roles](#use-host-roles) · [Named policies](#use-named-host-policies) · [Read-only and anonymous mounts](#read-only-and-anonymous-mounts) · [Basic authentication example](#host-owned-basic-authentication)
- [Manage features](#manage-features)
- [Configuration](#configuration) · [Feature document](#feature-document) · [Storage and validation](#storage-and-validation) · [Routing and policies](#routing-and-policies)
- [HTTP API](#http-api) · [OpenAPI](#openapi) · [Endpoints](#endpoints) · [Update a flag](#update-a-flag) · [Errors](#errors) · [Implement the UI contract](#implement-the-ui-contract)
- [Operations](#operations) · [Troubleshooting](#troubleshooting) · [Recovery](#recover-a-document)
- [Compatibility](#compatibility)

## Quickstart

### Add VanillaFeatures to your app

Install VanillaFeatures from NuGet.

```sh
dotnet add package VanillaFeatures
```

This example creates a revision store for a host that already has browser sign-in. Use the role names your host issues. Include writers in the read policy so they can open the editor.

```csharp
using Microsoft.FeatureManagement;
using VanillaFeatures;

// Before builder.Build()
await builder.AddVanillaFeaturesAsync();
builder.Services.AddFeatureManagement();
builder.Services.AddVanillaFeaturesRoleAuthorization(
    readRoles: new[] { "FeatureReader", "Administrator" },
    writeRoles: new[] { "Administrator" });

// After builder.Build() and the host's UseAuthentication() and UseAuthorization() calls
app.MapVanillaFeatures();
```

The default store is `vanillafeatures` under the content root. Keep the store outside all static-file roots. Open `/featureflags/` over HTTPS, create a flag, and save it. Confirm the new value in a fresh request to your application. If your app already evaluates flags, [import its feature file](#import-feature-documents).

## Integration

### Initialize the revision store

The [quickstart](#add-vanillafeatures-to-your-app) assumes your host already registers an authentication scheme for browser sign-in and runs the authentication and authorization middleware. Put the registration block before `Build` and map the endpoints before `Run`. The [single-account example](#host-owned-basic-authentication) shows how a host can supply sign-in for a dedicated management application.

In standalone or primary mode with no import configured, the first start creates an empty feature document in the store. A later startup loads the revision named by `current.json`. Register the Microsoft feature runtime explicitly after awaiting `AddVanillaFeaturesAsync`. Keep your Microsoft filters and targeting registrations. Reserve `feature_management` and `FeatureManagement` for the revision store by removing those keys from other configuration sources. VanillaFeatures rejects overlapping host providers detected during registration or startup. The Microsoft runtime reads a fixed configuration view for each definition lookup or enumeration, so a reload cannot mix fields from different revisions. An existing Microsoft feature snapshot can still return results it previously cached. [Microsoft.FeatureManagement 4.7 configuration provider](https://github.com/microsoft/FeatureManagement-Dotnet/blob/4.7.0/src/Microsoft.FeatureManagement/ConfigurationFeatureDefinitionProvider.cs)

Create `NewDashboard` in the UI and switch it on. The following optional development endpoint makes it easy to check that the host evaluates the new value. It uses the read policy registered by the role helper in the quickstart.

```csharp
if (app.Environment.IsDevelopment())
{
    app.MapGet("/dev/new-dashboard", (IFeatureManager features) =>
        features.IsEnabledAsync("NewDashboard"))
        .RequireAuthorization("VanillaFeatures.Read");
}
```

Open the endpoint in a new authenticated request after saving. If the result stays the same, check [runtime reload](#troubleshooting).

### Import feature documents

Use a dedicated Microsoft JSON document to seed a new revision store.

```csharp
await builder.AddVanillaFeaturesAsync(options =>
{
    options.StoragePath = "App_Data/vanillafeatures";
    options.ImportFromFile("config/features.json");
});
builder.Services.AddFeatureManagement();
```

Choose one source per store. Paths are absolute or relative to the content root.

| Source | Mapping |
| --- | --- |
| `ImportFromFile("features.json")` | Imports one document into the root area. |
| `ImportFromFiles("sales.json", "production.json")` | Uses basenames as storage paths. `sales.json` maps to the `sales` area. Basenames must be unique ignoring case, including files from separate directories. |
| `ImportFromDirectory("config/features")` | Recursively imports JSON files and preserves their relative paths. `Sales/Checkout/features.json` maps to `Sales/Checkout`. Other filenames use their stem as the final area segment. |

Directory patterns use basename globs such as `*.json` for the selected directory or `**/features.json` for recursive matching. Matching and path collision checks are case-insensitive on both platforms. Parent areas with no imported document get an empty file. Store revision files outside the imported tree.

`ImportMode.Once` is the default when you register a source. VanillaFeatures reads the sources only when initializing the store. Later source changes and missing source files have no effect on a valid store until you request an import. `ImportMode.OnStartup` treats the configured inputs as the entire feature collection at each start. A changed input can replace UI edits, including area assignments and empty areas. Writable hosts log a startup warning about that behavior. If the file assignments and JSON content match the active revision, the startup keeps its ETag and adds no revision. The comparison ignores whitespace and object property order. It retains array order, exact number tokens, and unknown fields. An invalid import fails startup and leaves the previous pointer intact.

Set `VanillaFeatures:ImportMode` in app settings or `VanillaFeatures__ImportMode` in the environment to override the mode passed to `ImportFromFile`, `ImportFromFiles` or `ImportFromDirectory`. With `None`, the instance skips startup import. A fresh standalone or primary store starts with an empty active revision, and configured sources remain available for manual import. Without a configured source, startup defaults to `None`.

```csharp
options.ImportFromDirectory("config/features", pattern: "**/features.json", mode: ImportMode.OnStartup);
// For an explicit list, pass the mode first.
// options.ImportFromFiles(ImportMode.OnStartup, "sales.json", "production.json");
```

Select one of these calls in your registration callback.

To replace the complete revision on demand, open **JSON** and choose **Import configured sources**. The API equivalent is `POST /api/import` with `{"confirm":true}`, the current `If-Match` ETag and the applicable [write protections](#update-a-flag). All configured files are read and validated together. The **Import JSON** button uploads a JSON document into the selected scope.

### Integration modes

For the built-in API, await `AddVanillaFeaturesAsync` once before building the host. Register Microsoft.FeatureManagement separately with `AddFeatureManagement()` or `AddScopedFeatureManagement()`.

Choose the mapping after building the host.

| What you serve | Registration | Mapping |
| --- | --- | --- |
| Built-in editor and API | `AddVanillaFeaturesAsync` | `MapVanillaFeatures` |
| Built-in API for your own client | Same as the combined mode | `MapVanillaFeaturesApi` |
| Built-in editor for your own API | Your host's authentication and authorization | `MapVanillaFeaturesUi` |

The API-only mapping exposes `/featureflags/api/` by default and accepts the same routing and policy options as the combined mapping. Register and map the built-in API once per host.

For UI-only hosting, assign a host read policy and the path at which the browser can reach your API. This snippet uses the default editor route, `/featureflags/`.

```csharp
app.MapVanillaFeaturesUi(options =>
{
    options.ApiBasePath = "/internal/features/";
    options.ReadPolicy = "FeatureRead";
});
```

Here the browser requests `/internal/features/capabilities` unless the host has a `PathBase`, in which case that base comes first. The API path is same-origin and independent of the UI route group. For an API hosted in another service, publish it under that path through your host or reverse proxy.

The UI read policy protects the page and its assets. The host-provided API owns access checks, antiforgery, persistence, and concurrency. The editor uses [the UI HTTP contract](#implement-the-ui-contract).

Standard host policies and authentication schemes are checked when the UI is mapped. Custom policy and scheme providers are evaluated on each request. See [troubleshooting](#troubleshooting) for the corresponding diagnostics.

## Multiple instances

Use the same application build for one Primary and any number of Replicas. The Primary accepts feature changes, imports and restores. Each Replica pulls complete revisions and serves its own local feature configuration. The editor on a Replica allows reads, validation and exports. Write requests return HTTP 403. Applications that run on a single instance can keep their existing settings.

Keep the existing `AddVanillaFeaturesAsync`, `AddFeatureManagement` and `MapVanillaFeatures` calls. Set the role in `appsettings.json` or through the normal ASP.NET Core configuration sources. Role and replication settings are captured at registration and require a restart.

On the Primary, set the role and, when using a dedicated policy, its name.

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

On every Replica, configure the Primary base URL. Set `VanillaFeatures:ImportMode` to `None` when the shared application configures an import source through `ImportFromFile`, `ImportFromFiles` or `ImportFromDirectory`.

```json
{
  "VanillaFeatures": {
    "ImportMode": "None",
    "Replication": {
      "Role": "Replica",
      "PrimaryUrl": "https://app-primary",
      "PollingInterval": "00:00:05",
      "RequestTimeout": "00:00:10",
      "InitialSynchronizationTimeout": "00:00:30"
    }
  }
}
```

Use `VanillaFeatures__Replication__Role=Replica` and `VanillaFeatures__Replication__PrimaryUrl=https://app-primary` to set the same values through environment variables. Set `VanillaFeatures__ImportMode=None` when the shared code registers an import source with `Once` or `OnStartup`. A fresh Replica obtains its first revision from the Primary.

| Setting under `VanillaFeatures:Replication` | Default | Applies to |
| --- | --- | --- |
| `Role` | `Standalone` | `Standalone`, `Primary` or `Replica` |
| `PrimaryUrl` | Required on Replica | Absolute HTTP or HTTPS base URL on Replica. A base path is supported. Keep credentials, queries and fragments out of the URL. |
| `ReplicaId` | Hostname plus a random 12-character hexadecimal suffix | Optional Replica identity. Set a unique value of 1–128 ASCII letters, digits, dots, underscores or hyphens to keep it stable across restarts. |
| `SnapshotPath` | `/featureflags/replication/snapshot` | Replica. Set this to the actual mount path for a different route prefix or parent route group. Include any externally visible path base in either the URL or the path. |
| `PollingInterval` | `00:00:05` | Replica. Time between successful checks and the base for retry delays. |
| `RequestTimeout` | `00:00:10` | Replica. Time limit for the HTTP request and download. |
| `InitialSynchronizationTimeout` | `00:00:30` | Replica. Deadline for obtaining an active revision when the local store has no valid one. |
| `RetainedRevisions` | 2 | Replica. Keep between 1 and 100 locally activated revisions, including the active one. |
| `AuthorizationPolicy` | Host default authorization policy | Primary. The snapshot requires an authenticated principal and evaluates this policy and any parent-group policies. |
| `MaxArchiveBytes` | 75,497,472 (72 MiB) | Primary and Replica. Configure an archive limit from 1,024 to 75,497,472 bytes. The existing document, revision and directory limits also apply. |

Time spans range from 10 milliseconds to one day.

### Authenticate snapshot requests

The Primary maps `GET /featureflags/replication/snapshot` beside the management API. The snapshot policy is independent of the management read and write policies. Give the Replica identity permission to read snapshots. The route still requires authentication when the management mount disables authentication.

Add a named policy to the host's authorization configuration if snapshot access needs its own role, scope or authentication scheme. For example, with a host-registered bearer scheme called `ReplicationBearer`:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("FeatureReplication", policy => policy
        .AddAuthenticationSchemes("ReplicationBearer")
        .RequireAuthenticatedUser()
        .RequireClaim("scope", "features.replicate"));
});
```

After `AddVanillaFeaturesAsync`, configure the named HTTP client used by Replicas. A host-provided delegating handler can acquire or refresh an OAuth client-credentials token, add an API key, or supply another authentication header.

```csharp
builder.Services.AddTransient<ReplicationCredentialsHandler>();
builder.Services.AddHttpClient(VanillaFeaturesServiceExtensions.ReplicationHttpClientName)
    .AddHttpMessageHandler<ReplicationCredentialsHandler>();
```

For mutual TLS, configure a primary HTTP handler with the client certificate and keep ordinary server-certificate validation enabled. Preserve the built-in client's disabled redirects and cookies when replacing its handler. Use HTTPS in production and keep credentials in the host's secret store. HTTP is available for trusted local development.

### See recent Replica contacts

The **Primary** page shows recent Replica contacts to authenticated management users. Each entry shows the ID, last contact and HTTP status from a successful snapshot request (`200` or `304`). Select **Refresh** to update the list. The Primary keeps up to 256 contacts in memory for 15 minutes. A Primary restart clears the list.

Replicas send their identity in `X-VanillaFeatures-Replica-Id`. The app creates the default ID at Replica registration, so instances on the same host have separate entries. To keep an ID across restarts, set `VanillaFeatures__Replication__ReplicaId`, for example to `checkout-east-02`. Give each Replica its own configured ID. The header provides an operational label. The snapshot policy controls access.

The **Replica** page shows its effective ID and local activation status. The Primary's contact list reports snapshot requests. Activation is visible on the Replica.

![Primary status with the latest snapshot request from each Replica](docs/screenshots/replication-primary.png)

![Replica status with its ID, last successful check and last activation](docs/screenshots/replication-replica.png)

### Startup, outages and health

A Replica with a valid local revision starts using that revision and checks the Primary in the background. A fresh or damaged store needs a successful synchronization during host startup. If the deadline expires, the host fails startup. Read feature configuration after the host has started. The feature runtime always evaluates from its local revision.

A failed check leaves the last activated configuration available in memory and retries with capped exponential backoff and jitter. An intact store also supports restart during a Primary outage. The **Replica** page shows the current local revision, the last successful check and the last activation. A successful check can report that the active revision was unchanged. After restart, the displayed check time starts from the persisted activation time until a new check succeeds.

Optional health check registration uses the host's regular ASP.NET Core setup.

```csharp
builder.Services.AddHealthChecks().AddVanillaFeaturesHealthCheck();
// After building the host:
app.MapHealthChecks("/health");
```

The check reports `Unhealthy` when there is no valid local configuration for evaluation. It reports `Degraded` after a failed replica synchronization when a local configuration is still available. Configure the health endpoint and probe status mapping as appropriate for the host.

### Deploy and promote a Replica

Mount a persistent, writable directory for each instance's revision store. In Docker, give each container its own volume. In Kubernetes, give each Pod its own persistent volume and use a stable Service or DNS address targeting only the Primary for `PrimaryUrl`. The usual application load balancer can continue serving Primary and Replica instances. Keep management writes and replica snapshot traffic directed to the authoritative Primary. Plan storage for retained revisions, one unpacked revision and a ZIP download during synchronization. The Primary creates temporary snapshot files in its system temp directory and serves up to four snapshot transfers concurrently. Replicas retry when all four slots are busy.

To promote a Replica, first stop or fence the old Primary against writes. Stop the Replica, change its role to `Primary`, remove Replica-only settings such as `PrimaryUrl`, `SnapshotPath` and `ReplicaId`, and restart with the same store. Keep `VanillaFeatures:ImportMode=None` during promotion so an authoritative startup import cannot replace the received revision. Configure the new Primary's authorization policy and update the remaining Replicas' Primary URL if the stable address has changed. Changes still waiting to replicate may be lost. The promoted Primary can expose history whose ancestry is present in its local store. The operator is responsible for a single Primary and exclusive ownership of each local store.

Instances can temporarily serve different valid revisions. The switch is atomic on each instance, and each Replica sees a Primary change after its next successful check. Existing Microsoft feature snapshots keep their normal caching semantics.

Snapshot protocol version 1 uses a ZIP of the active revision's manifest and feature files. Its weak ETag identifies the revision and the manifest checksum. Conditional snapshot requests use HTTP weak comparison. A Replica can follow a Primary running a different package version when both support the same snapshot protocol and revision format and use compatible feature validation limits. An incompatible snapshot leaves any already-active local configuration available. Versions without replication support cannot act as Primary or Replica. [HTTP conditional requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)

## Authentication

### Use host roles

`AddVanillaFeaturesRoleAuthorization` registers `VanillaFeatures.Read` and `VanillaFeatures.Write`. A user can satisfy each policy with any role in the corresponding list. Include administrators in both lists if they should read and write. Both overloads of `MapVanillaFeatures` and `MapVanillaFeaturesApi` use the registered role policies by default. If your ASP.NET Core Identity setup does not issue roles, enable role support in the host when you configure Identity.

Set `RoutePrefix` in the callback to use the registered roles at a different path. Apply additional endpoint conventions to a dedicated parent group. This snippet assumes the host has registered the `TeamAccess` policy and the role helper. It serves the editor at `/team/features/`.

```csharp
var management = app.MapGroup("/team").RequireAuthorization("TeamAccess");
management.MapVanillaFeatures(options =>
{
    options.RoutePrefix = "/features";
});
```

### Use named host policies

Assign your named host policies when you map the endpoints. Choose either the role policies or a complete set of host policies. A writable mount requires both read and write policies. For a read-only mount, set the read policy. This snippet assumes the host has registered `FeatureRead` and `FeatureWrite` and that users who can write also satisfy `FeatureRead`.

```csharp
app.MapVanillaFeatures(options =>
{
    options.ReadPolicy = "FeatureRead";
    options.WritePolicy = "FeatureWrite";
});
```

A policy can select specific authentication schemes. Policies without schemes use the host's defaults for authentication and challenge. Any authorization applied through a parent route group also applies. The browser uses the host's sign-in flow. The built-in API returns HTTP 401 or 403 for denied requests.

### Read-only and anonymous mounts

Set `AllowManagementWrite = false` when you register management to disable writes and token issuance. A read-only mapping with named policies needs just `ReadPolicy`. Set `VanillaFeatures__AllowManagementWrite=false` to configure the same behavior through an environment variable.

Set `AuthenticationEnabled = false` in the mapping callback to omit the mount's named policies. Explicit parent-group authorization still applies. Protect the mount with a separate access boundary before allowing anonymous access. Anyone who can reach an unprotected writable mount can obtain a token and change the active revision.

## Manage features

The overview shows the flag's configured state, filter count and variant count. Search, filters and sorting apply across all pages. The **Create feature** action offers direct entry or a [setup assistant](docs/screenshots/setup-assistant.png). Changes stay in a draft until **Save changes**. The behavior summary describes the draft's rules. Your application's runtime determines each evaluation result.

![Feature editor with general settings and resulting behavior](docs/screenshots/simple-editor.png)

| Tab | Settings |
| --- | --- |
| General | Immutable feature ID, description and configured enabled state |
| Conditions | Percentage, time windows, recurrence, targeting, custom-filter parameters and Any/All |
| Variants | Named variants, typed configuration values and enabled-state overrides |
| Allocation | Default variants, user/group assignments, percentile ranges and seed |
| Advanced | Telemetry and full feature JSON |

- **Conditions.** Use a temporary pause for flags with empty conditions or an existing pause. The editor uses two TimeWindow filters under `Any` to match before the pause starts and after it ends. Register the time filter in your runtime if you use this rule. Variant overrides can affect availability while the global switch is enabled. A disabled global switch always takes precedence. An imported empty `All` filter list follows the global switch in the supported Microsoft JSON runtime.
- **Variants.** Names are unique ignoring case. Allocation references use the exact variant name. Overlapping percentile ranges use the first matching rule, and unmatched evaluations use the configured default.
- **Areas.** Create empty areas, rename or move a branch, and delete empty leaf areas. Select an area in the feature editor to assign or move a feature. The feature ID stays the same.
- **JSON.** Validate, import, edit or export the aggregate document or one area. Aggregate imports keep existing feature IDs in their areas and put new IDs at the root. Use the per-area view for document-level extension fields specific to that area. The aggregate view uses the first definition of a repeated extension key, with the root document first and other files in ordinal path order.
- **History.** Preview or export aggregate JSON or a single historical area. Restore activates a new revision with all the historical files and areas. A stale save returns a conflict. The editor keeps the draft and can compare it against the current revision.
- **User menu.** Choose English or German and system, light or dark appearance. The displayed name comes from the read-policy identity. `ActorClaimType` controls the separate audit identifier.

See the [condition editor](docs/screenshots/rule-editor.png), [allocation editor](docs/screenshots/guided-editor.png) and [JSON editor](docs/screenshots/json-page.png).

## Configuration

### Feature document

Each feature file has a single top-level `feature_management` property. Use the modern Microsoft feature management schema for the definitions inside it.

```json
{
  "feature_management": {
    "feature_flags": [
      { "id": "NewDashboard", "enabled": false }
    ]
  }
}
```

Use canonical property names, nested objects, and standard JSON. The validator rejects comments, trailing commas, duplicate or case-colliding keys, and flattened paths that target known fields. Recurrence integer fields require integer tokens such as `1`. Feature IDs must be nonblank, contain no colons, fit in 512 UTF-8 bytes, and be unique across the entire store regardless of case.

The host registers any custom filters and supplies targeting context to Microsoft.FeatureManagement. See the [Microsoft.FeatureManagement reference](https://learn.microsoft.com/en-us/azure/azure-app-configuration/feature-management-dotnet-reference) for filter and allocation schemas.

### Storage and validation

Set these options under `VanillaFeatures` in the host configuration. The same section contains `ImportMode` and the nested `Replication` settings.

| Property | Default | Use |
| --- | --- | --- |
| `StoragePath` | `vanillafeatures` | Store directory relative to the content root, or an absolute path. |
| `AllowManagementWrite` | `true` | Set to `false` to disable management writes and token issuance. Bootstrap and startup imports can still write under a temporary lease. |
| `MaxDocumentBytes` | 2 MiB | Limit each feature file, the aggregate JSON document, and JSON request bodies. Accepts 128 bytes–64 MiB. |
| `MaxDepth` | 64 | Limit JSON container nesting to 4–128 levels for writable hosts or 3–128 for read-only hosts. |
| `MaxValidationIssues` | 100 | Return up to 1–1,000 validation issues. |
| `ActorClaimType` | `ClaimTypes.NameIdentifier` | Choose which claim the history uses to identify the writer. |
| `History.Enabled` | `true` | Retain and expose previous revisions. Commits always create revisions even with history disabled. |
| `History.MaxSnapshots` | 50 | Retain up to 1–10,000 previous revisions. |
| `History.MaxBytes` | 128 MiB | Limit previous revisions by combined manifest and payload size. The minimum budget is 128 bytes. |

VanillaFeatures reads this section automatically when you call `AddVanillaFeaturesAsync()`. The optional callback can register import sources and set defaults in code. Explicit host settings take precedence over callback values and follow the host's configuration provider order. VanillaFeatures captures them at registration.

For a read-only volume, initialize and validate the store on writable storage before mounting it. Run the Standalone or Primary instance with `AllowManagementWrite = false`. Use `ImportMode.None`, or `ImportMode.Once` with a configured import source. `OnStartup` requires write access. Replicas always need writable local storage for synchronization.

```json
{
  "VanillaFeatures": {
    "StoragePath": "App_Data/vanillafeatures",
    "History": {
      "MaxSnapshots": 25
    },
    "ImportMode": "None",
    "Replication": {
      "Role": "Standalone"
    }
  }
}
```

Set `VanillaFeatures__History__MaxSnapshots=50` to override the example in the environment. Restart the host after changing settings.

Each revision has at most 512 files, 64 MiB of file contents, and 10,000 features. Flattened configuration keys have at most 4,096 characters each and a combined 8 million characters. Area paths have at most 16 levels and 768 characters overall. Each segment has up to 64 characters and uses letters, digits, spaces, dots, hyphens or underscores. Reserved device names and leading or trailing spaces or dots are rejected.

### Routing and policies

`MapVanillaFeatures` and `MapVanillaFeaturesApi` accept the same endpoint options.

| Property | Default | Use |
| --- | --- | --- |
| `RoutePrefix` | `/featureflags` | Use literal path segments made of letters, digits, hyphens, or underscores. Start with `/` and omit the trailing slash. |
| `AuthenticationEnabled` | `true` | Require the named mount policies. An existing parent group's authorization also applies. |
| `ReadPolicy` | Registered role read policy when available | Allow access to the editor, assets, and API. Required when authentication is enabled. |
| `WritePolicy` | Registered role write policy when available | Further restrict token issuance and writes. Required for authenticated writable mounts. |
| `HeaderOnlyBearerSchemes` | Empty | Opt registered header-only Bearer schemes into the [API antiforgery exception](#write-with-bearer-authentication). |

`MapVanillaFeaturesUi` accepts its own `RoutePrefix` with the same default and syntax, a required `ReadPolicy`, and a required `ApiBasePath`. The latter is a literal same-origin path relative to the application's `PathBase`. Give the API its own access rules. [Integration modes](#integration-modes)

## HTTP API

Paths in this reference are relative to the built-in mount. With the default route, `/api/document` is served at `/featureflags/api/document`. Include the host's `PathBase` and any parent route prefix when you build the URL.

An authenticated management caller must satisfy the read policy. Token issuance and mutations on a writable mount also require the write policy. Responses produced by the mount use `Cache-Control: no-store`.

### Export and restore a store

On the **JSON** page, use **Export JSON** to download a Microsoft Feature Management document for all areas or the selected area. The JSON uses the Microsoft schema, which has no field for VanillaFeatures area assignments.

Use **Export store** to download a ZIP containing the active revision manifest and all feature documents with their relative paths. The ZIP preserves nested and empty areas. It contains one revision. Host settings and previous revisions are outside the archive.

Start the target instance normally to initialize its store. On its **JSON** page, choose **Import store**, select the ZIP, and confirm the replacement. The import replaces the target's active feature configuration and records a new local revision. The source instance is unaffected.

API clients can download the ZIP with `GET /api/store/export`. To restore it, get the target's current ETag from `GET /api/document`, then send the ZIP as the raw body of `POST /api/store/import` with `Content-Type: application/zip` and that ETag in `If-Match`. Use the same authorization and antiforgery requirements as other writes. The ZIP upload limit is 72 MiB. The web server or reverse proxy may impose a lower request limit.

### OpenAPI

`MapVanillaFeatures` and `MapVanillaFeaturesApi` serve an embedded OpenAPI 3.1 document at `GET /featureflags/api/openapi.json` with the default mount. The endpoint follows the mount's read policy. Prepend the host's `PathBase` and any parent route prefix, and substitute your configured route prefix when applicable.

Point an OpenAPI tool at the URL or download the JSON and set the tool's server URL to your API mount. Use the host's authentication scheme and the [antiforgery and ETag flow](#update-a-flag) for mutations.

### Endpoints

| Method | Path | Result or request body |
| --- | --- | --- |
| GET | `/api/openapi.json` | OpenAPI 3.1 description of the built-in API. |
| GET | `/api/capabilities` | Product and contract information, role, permissions, and limits. |
| GET | `/api/replication` | Instance role, active revision, and Replica synchronization status. |
| POST | `/api/import` | Replace the whole revision from configured sources with `{ "confirm": true }`. |
| GET | `/replication/snapshot` | Primary-only ZIP snapshot or HTTP 304. Requires replication access. |
| GET | `/api/antiforgery` | Sets the cookie when needed and returns `token` and `headerName`. |
| GET | `/api/document` | Full JSON document and ETag. |
| GET | `/api/export` | Full JSON as a download, with ETag. |
| GET | `/api/store/export` | Download the active revision as a ZIP with its manifest and area files. |
| POST | `/api/store/import` | Replace the active feature configuration from a ZIP request body. |
| GET | `/api/areas` | All area paths and keys, including the root with an empty path and a null key, with ETag. |
| POST | `/api/areas` | Create an empty area from `{ "path": "Sales/Checkout" }`. |
| PUT | `/api/areas/{key}` | Rename or move a branch to `{ "destination": "Retail" }`. |
| DELETE | `/api/areas/{key}` | Delete an empty leaf area. |
| GET | `/api/features` | Object with feature summaries in `items`, pagination in `hasMore`, and the document ETag header. |
| GET | `/api/features/{key}` | Single feature and document ETag. |
| POST | `/api/features` | Create a feature from a feature object. Returns 201 with `Location`, the full committed document, and ETag. |
| PUT | `/api/features/{key}` | Replace a feature with an object that has the same ID. |
| PATCH | `/api/features/{key}/enabled` | Change the switch with `{ "enabled": true }` or `{ "enabled": false }`. |
| DELETE | `/api/features/{key}` | Delete the feature. |
| POST | `/api/validate` | Validate a full document. Returns `valid` and `issues` with 200 or 422 for semantic validation. Available with read access. |
| PUT | `/api/document` | Replace the full document. |
| GET | `/api/history` | Snapshot summaries, newest first. |
| GET | `/api/history/{id}` | Snapshot summary and the original and current document. |
| GET | `/api/history/{id}/export` | Original snapshot bytes as a download, with ETag. |
| POST | `/api/history/{id}/restore` | Restore a snapshot with `{ "confirm": true }`. |

The capabilities response includes `role`, `sourceImportEnabled`, `areasEnabled`, `product`, `version`, `contractVersion`, `claim`, `authenticationEnabled`, `canWrite`, `userName`, `maxDocumentBytes`, `maxDepth`, `historyEnabled`, `runtimeCompatibility`, `featureKeyEncoding`, and `maxFeatureIdBytes`. The `userName` field comes from the read-policy identity's `Identity.Name`, or is null when that identity has no name. The host chooses the name claim.

#### Feature and area keys

Use the `key` returned by `GET /api/features` in feature URLs. The key is the exact ID encoded as unpadded base64url UTF-8 bytes. For example, `A` becomes `QQ`. Summaries also include `id`, `enabled`, `description` (which can be null), `filterCount`, `variantCount`, and `area`. The ETag refers to the entire active revision.

Use the `key` returned by `GET /api/areas` to rename, move or delete an area. An area key encodes its full path with the same unpadded base64url UTF-8 encoding. For example, `Sales/Checkout` becomes `U2FsZXMvQ2hlY2tvdXQ`. After a rename or move, fetch the new keys for the branch and its descendants. The root has a null key.

#### Feature pagination

The list accepts `offset` (default 0), `limit` (1–100, default 50), and case-insensitive substring `search`. Use `filter` with `all`, `enabled`, `disabled`, `withFilters`, or `withVariants`, and `sort` with `asc` or `desc`. The response body contains `items` and the boolean `hasMore`. When `hasMore` is true, advance the offset by the page size.

#### Scope requests to an area

Use the optional URL-encoded `area` query parameter for feature lists, feature creation and replacement, and document reads, writes, validation and exports. A supplied empty value selects the root. Omit the parameter to read or edit the aggregate document, create a feature at the root, or replace a feature in its current area. Feature detail responses include the percent-encoded area in `X-VanillaFeatures-Area`. Area paths stay outside the Microsoft feature JSON schema.

#### Snapshot responses

The history list accepts `offset` from 0 to 1,000,000 and `limit` from 0 to 100. The defaults are 0 and 20. Each summary contains `id`, `createdUtc` (ISO 8601), `previousETag`, `actor` (a string or null), `operation`, and `available` (a boolean). The detail response also includes `areas`, `originalJson`, `currentJson`, and `currentETag`. Use `area` on detail and export requests to see one historical area. The current JSON is null if the requested historical area has since been removed. Restore always uses all areas.

### Update a flag

1. Read the current document or feature and retain its quoted ETag.
2. For browser-session writes, fetch `/api/antiforgery`. Keep the cookie and send the returned `token` in the header named by `headerName`. See [Bearer writes](#write-with-bearer-authentication) for CI clients.
3. Send the ETag as a single strong `If-Match` value. For requests with a body, send UTF-8 `application/json` within the configured limits.

This snippet uses an authenticated `HttpClient` named `client` with cookies enabled and a base address ending at the mount, for example `https://app.example/featureflags/`. Set `key` to the value from the feature listing.

```csharp
using System.Net.Http.Json;
using System.Text.Json;

using var feature = await client.GetAsync($"api/features/{key}");
feature.EnsureSuccessStatusCode();
var revision = feature.Headers.ETag
    ?? throw new InvalidOperationException("The feature response did not include an ETag.");

JsonElement token = await client.GetFromJsonAsync<JsonElement>("api/antiforgery");
using var change = new HttpRequestMessage(HttpMethod.Patch, $"api/features/{key}/enabled")
{
    Content = JsonContent.Create(new { enabled = true })
};
change.Headers.IfMatch.Add(revision);
change.Headers.Add(token.GetProperty("headerName").GetString()!, token.GetProperty("token").GetString());
using var saved = await client.SendAsync(change);
saved.EnsureSuccessStatusCode();
```

Successful mutations return the committed document and its ETag. Feature creation returns 201 and a `Location` header. Other mutations return 200. A no-op keeps the ETag and adds no revision. Comparisons consider document structure, exact numeric tokens and file assignments. Validation-only requests work without an antiforgery token or ETag.

### Write with Bearer authentication

For CI, opt the host's registered header-only authentication scheme into `HeaderOnlyBearerSchemes`. Register a scheme whose handler reads the credential exclusively from the `Authorization: Bearer` header. The host's parent, read and write policies must authorize that same Bearer identity. Hosts that also support browser sessions can allow both schemes in those policies.

```csharp
app.MapVanillaFeaturesApi(options =>
{
    options.ReadPolicy = "FeatureFlagReader";
    options.WritePolicy = "FeatureFlagAdministrator";
    options.HeaderOnlyBearerSchemes.Add("CiBearer");
});
```

With only the opted-in Bearer scheme authenticating the request, use the Bearer token to fetch the current ETag and then send it with the mutation in `If-Match`. This flow works with cookies disabled. For browser sessions, mixed authentication results and schemes outside the list, use the antiforgery flow above.

### Errors

The API returns ProblemDetails with a `code` and, for validation errors, optional `issues`. Each issue has a code, a JSON Pointer, an English message, and a severity.

| Status | Error codes |
| --- | --- |
| 400 | `invalid_json`, `duplicate_property`, `invalid_if_match`, `invalid_request`, `invalid_feature_key`, `invalid_area_key`, `invalid_pagination`, `invalid_feature_query`, `antiforgery_failed`, `confirmation_required`, `full_restore_required` |
| 401 / 403 | `access_denied`, `read_only` (403) |
| 404 | `feature_not_found`, `snapshot_not_found`, `area_not_found` |
| 409 | `id_collision`, `area_collision`, `area_not_empty`, `import_not_configured` |
| 412 | `version_conflict` |
| 413 / 415 | `document_too_large`, `revision_too_large`, `configuration_too_large`, `json_required` |
| 422 | `validation_failed`, `invalid_document`, `rename_not_supported`, `invalid_enabled`, `invalid_area`, `duplicate_feature_id`, `invalid_import` |
| 428 | `if_match_required` |
| 500 | `internal_error` |
| 503 | `storage_unavailable`, `invalid_current_document`, `invalid_snapshot`, `commit_unknown` |

On 412, fetch the current revision and compare it with your draft before retrying. If a connection drops during a save, read the current document to see whether the write persisted. The pointer may have changed before the response reached the client. An aborted request can return 499 with no response body.

### Implement the UI contract

For [UI-only hosting](#integration-modes), serve the route suffixes after `/api/` at your configured base path. For example, `/api/features` becomes `/internal/features/features` when `ApiBasePath` is `/internal/features/`. Check the connection by requesting `capabilities` and then `features` in the same authenticated session.

Return numeric `contractVersion: 1` from `capabilities`. This is independent of the product `version` shown in About. Include boolean `canWrite`, `authenticationEnabled`, and `historyEnabled`, positive integer `maxDocumentBytes` and `maxFeatureIdBytes`, and integer `maxDepth` from 3 to 128 (at least 4 for writers). Return `userName` as a string or null. Use `canWrite: false` for readers and `historyEnabled: false` when history is unavailable.

Provide feature list and detail, document, export, and validation endpoints for a read-only UI. Return an object with the array `items` and the boolean `hasMore` from the feature list. Add token issuance and mutation endpoints for writers, and history endpoints when enabled. Use `application/json` for successful JSON responses, raw JSON bytes for downloads, and URL-safe snapshot IDs made of letters, digits, underscores, or hyphens.

Return a strong document-wide ETag on document, feature list, and feature detail responses. Treat it as an opaque quoted value. Check `If-Match` and commit as one conditional operation. Return 412 on conflicts. Send the committed document and its ETag after each write, including a `Location` header and 201 for creation.

Set `areasEnabled: true` only if you implement the area endpoints, area scoping and area information described above. Include both `path` and `key` in area list entries. For multi-instance status, return `role` from capabilities and implement the `replication` status endpoint. Return `replicaId` for the Replica view and `replicas` for the authenticated Primary view. Each contact contains `replicaId`, `lastSeenUtc`, and `statusCode`. The editor uses `sourceImportEnabled: true` to offer the configured-source import action to writers.

Issue a token bound to the browser session and validate it on browser-session writes. Return its header name and token together. Return 401 or 403 on denied requests and use ProblemDetails for errors. Use the `antiforgery_failed` code for an expired or invalid token so the editor can obtain a fresh token and retry once.

## Operations

### Deploy a writable host

Put the entire storage directory on one persistent local volume that supports exclusive locks, atomic same-directory rename and flush operations. On Linux, use a local filesystem with directory `fsync` support and keep .NET file locking enabled. On Windows, use a local NTFS volume. Mount the whole store in containers. Keep it outside static-file roots and grant write access only to the host account or trusted operators. New files use mode `0600` on Unix and inherit the directory ACL on Windows. Symlinks and reparse points are rejected along managed paths. Keep hard-link aliases, separate mounts within the store, NFS, and SMB out of the store.

Run one writer for each store. It holds `.writer.lock` for the host lifetime. The lock file can remain after the process exits. A read-only standalone host with an initialized store and `Once` or `None` loads its view at startup without taking the writer lease. Restart it to load changes committed by another process. Writable hosts publish their own committed changes immediately through the .NET configuration reload token. Microsoft feature snapshots can keep cached evaluations until their scope ends.

Serve management over HTTPS. Behind a reverse proxy, process trusted forwarded headers and set the path base before authentication. Scope the antiforgery cookie to cover the token and mutation routes. Share ASP.NET Core Data Protection keys across hosts that share protected cookies. [ASP.NET Core antiforgery](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)

### Activation and history

Each revision contains its own manifest at `revisions/<id>/manifest.json` and Microsoft-compatible feature documents in its `files/` directory. VanillaFeatures validates the complete set, flushes it to disk, verifies the written files against the manifest, and publishes the revision directory. The atomic replacement of `current.json` commits the revision. The pointer includes the active revision ID and the manifest checksum. The store can discard unpublished work and published revisions outside the active history chain.

Linux flushes revision directories and the parent of the pointer before pruning history. Windows flushes file contents and requests write-through same-volume renames. Process termination before the pointer switch preserves the previous revision. Process termination after the switch leaves the new revision active on restart. The tests exercise process termination without orderly cleanup. Power-loss behavior depends on the filesystem, volume, and storage hardware honoring flush and rename guarantees. On Windows, directory-metadata durability follows the volume's rename semantics. Back up the entire store. [Linux rename](https://man7.org/linux/man-pages/man2/rename.2.html) [Linux fsync](https://man7.org/linux/man-pages/man2/fsync.2.html) [Windows MoveFileExW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw)

History limits cover previous revisions. Plan disk space for the active revision, retained history, and a complete revision in progress. When history is disabled, successful activation is still atomic and cleanup removes older revisions. A cleanup or reload notification failure after commit leaves the committed ETag valid and is logged. A later startup or write retries cleanup. A restore validates the historical revision, creates a new revision with all its files, and records the source revision ID.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| The UI saves, but the application keeps the previous value. | Use the standard Microsoft.FeatureManagement registration after `AddVanillaFeaturesAsync`. Check with a fresh request and account for existing snapshot scopes or separate read-only processes. |
| Startup reports an unmapped mount. | Call `MapVanillaFeatures` or `MapVanillaFeaturesApi` before starting the host. If you disable management in this environment, omit both registration and mapping. |
| Mapping asks for a policy. | Register the role helper for parameterless mapping, or set `ReadPolicy` and `WritePolicy`. A read-only mapping needs only its read policy. |
| UI-only mapping or requests report an authorization configuration error. | Check the named UI `ReadPolicy` and its schemes or the host's default authenticate and challenge schemes. For a custom provider, look for event 1103 in `VanillaFeatures.Endpoints`. |
| Startup reports an invalid import. | Check the configured source paths, feature schema, global ID uniqueness and storage limits. The active revision, if any, stays in place. |
| Startup reports an invalid pointer or revision. | Follow [offline recovery](#recover-a-document). |
| Startup reports a writer lock or storage access problem. | Verify directory permissions and stop any other writer for the same store. |
| NuGet reports a Microsoft.FeatureManagement conflict. | List transitive packages with `dotnet list package --include-transitive` and check the [compatible range](#compatibility). |

Mutation audit event 1006 includes the actor, operation, outcome, old and new ETags, request correlation ID, and restore source when applicable. Storage event 1005 records maintenance and reload errors. Endpoint events 1100–1103 cover rejected mutations, transport or storage failures, unexpected errors, and UI authorization diagnostics.

### Recover a document

With a valid active revision, use **History** to restore the complete collection. A fresh store or one containing only interrupted staging files can bootstrap automatically. A missing pointer alongside published revisions requires operator recovery because an interrupted first activation and a lost pointer can look identical. An invalid pointer, mismatched manifest, or missing or damaged active feature file also stops startup.

1. Stop all hosts that access the store and back up the damaged directory privately.
2. Recover the store from a consistent backup containing `current.json` and the referenced revision directory. Keep both together and verify the host account's access to the restored files.
3. If you have only exported JSON, import the known-good files into a separate empty store and point `StoragePath` there. An aggregate JSON export carries feature definitions. Export each relevant area separately if you need to reconstruct area assignments.
4. Restart and check the active document, area paths, and an evaluation in a fresh request.

## Compatibility

Use a fully patched .NET 10 or 11 runtime on Linux or Windows for production. The package also provides legacy compatibility for applications that still target .NET 7, 8, or 9. Microsoft servicing has ended for those three runtimes. [Microsoft .NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)

| Application target | NuGet asset |
| --- | --- |
| .NET 10 | `net10.0` |
| .NET 11 | `net11.0` |
| .NET 8 or 9 | `net8.0` |
| .NET 7 | `net7.0`, with `System.Text.Json` 8.0.6 as an additional dependency |

The package supports Microsoft.FeatureManagement 4.7.0 through 4.8.0, inclusive. CI checks framework-dependent applications on Linux and Windows, and framework-dependent and self-contained single-file publishing on Linux x64. Trimming and Native AOT are outside the support matrix.

## Host-owned Basic authentication

Use this example in a dedicated management host where Basic is the default authentication scheme. The host owns the account and handler. The handler serves the default `/featureflags` path and requires HTTPS from the first request. Use the existing [host login and policies](#authentication) for applications that already provide browser sign-in. [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617.html)

Follow the [quickstart](#add-vanillafeatures-to-your-app) for package installation, document registration, and the role helper. The following sections supply the authentication and endpoint setup. Each API request sends its Basic authorization header. Mutations also follow the [cookie, token, and ETag flow](#update-a-flag).

### Configure the account

Store the account name and password hash in your host's secret provider or deployment environment.

```json
{
  "ManagementBasic": {
    "UserName": "feature-admin",
    "PasswordHash": "<output from PasswordHasher<string>.HashPassword>"
  }
}
```

Use `ManagementBasic__UserName` and `ManagementBasic__PasswordHash` for environment variables. During account provisioning, call `new PasswordHasher<string>().HashPassword(userName, password)` and store only the resulting hash. Enter the original password at sign-in. [ASP.NET Core password hashing](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/consumer-apis/password-hashing?view=aspnetcore-10.0)

### Register authentication and request limits

Add this registration to `Program.cs` before `builder.Build()`. Keep the document, feature runtime, and role registrations from the quickstart. Place these imports at the top of the file.

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.RateLimiting;
using Microsoft.Extensions.Options;
using System.Threading.RateLimiting;

builder.Services.AddSingleton<IPasswordHasher<string>, PasswordHasher<string>>();
builder.Services.AddOptions<FeatureBasicOptions>(FeatureBasicHandler.SchemeName)
    .Bind(builder.Configuration.GetSection("ManagementBasic"))
    .Validate(options => !string.IsNullOrWhiteSpace(options.UserName)
        && !options.UserName.Contains(':')
        && !options.UserName.Any(char.IsControl)
        && !string.IsNullOrWhiteSpace(options.PasswordHash),
        "Configure ManagementBasic:UserName and a PasswordHasher password hash.");

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = FeatureBasicHandler.SchemeName;
    options.DefaultChallengeScheme = FeatureBasicHandler.SchemeName;
})
.AddScheme<FeatureBasicOptions, FeatureBasicHandler>(
    FeatureBasicHandler.SchemeName, _ => { });

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("FeatureManagementAccess", context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 120,
                Window = TimeSpan.FromMinutes(1),
                QueueLimit = 0
            }));
});
```

The handler issues the `Administrator` role. Keep that role in both role lists. Audit entries identify the configured account.

After `builder.Build()`, configure the pipeline and mount the editor. Call `app.Run()` after the block.

```csharp
_ = app.Services.GetRequiredService<IOptionsMonitor<FeatureBasicOptions>>()
    .Get(FeatureBasicHandler.SchemeName);

app.UseRouting();
app.UseRateLimiter();
app.UseAuthentication();
app.UseAuthorization();

RouteGroupBuilder management = app.MapGroup("");
management.RequireRateLimiting("FeatureManagementAccess");
management.MapVanillaFeatures(options =>
{
    options.RoutePrefix = FeatureBasicHandler.ManagementPath;
});
```

Resolving the named options validates the account configuration before startup. Place routing before rate limiting and rate limiting before authentication. The per-IP limit applies to all mount requests, including assets. Configure trusted forwarded headers ahead of this pipeline when using a reverse proxy.

### Add the host-owned handler

Add `FeatureBasicOptions.cs` to your application:

```csharp
using Microsoft.AspNetCore.Authentication;

public sealed class FeatureBasicOptions : AuthenticationSchemeOptions
{
    public string UserName { get; set; } = "";
    public string PasswordHash { get; set; } = "";
}
```

Add `FeatureBasicHandler.cs`:

```csharp
using System.Net.Http.Headers;
using System.Security.Claims;
using System.Text;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.Options;
using Microsoft.Extensions.Primitives;

public sealed class FeatureBasicHandler : AuthenticationHandler<FeatureBasicOptions>
{
    public const string SchemeName = "FeatureManagementBasic";
    public const string ManagementPath = "/featureflags";
    private readonly IPasswordHasher<string> _passwordHasher;

    public FeatureBasicHandler(
        IOptionsMonitor<FeatureBasicOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
#if NET7_0
        ISystemClock clock,
#endif
        IPasswordHasher<string> passwordHasher)
#if NET7_0
        : base(options, logger, encoder, clock)
#else
        : base(options, logger, encoder)
#endif
    {
        _passwordHasher = passwordHasher;
    }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Path.StartsWithSegments(ManagementPath))
            return Task.FromResult(AuthenticateResult.NoResult());
        if (!Request.IsHttps) return Reject();

        if (!Request.Headers.TryGetValue("Authorization", out StringValues headers))
            return Task.FromResult(AuthenticateResult.NoResult());
        if (headers.Count != 1 || headers[0] is not string value || value.Length > 4096
            || !AuthenticationHeaderValue.TryParse(value, out AuthenticationHeaderValue? header))
            return Reject();
        if (!string.Equals(header.Scheme, "Basic", StringComparison.OrdinalIgnoreCase))
            return Task.FromResult(AuthenticateResult.NoResult());
        if (string.IsNullOrWhiteSpace(header.Parameter)) return Reject();

        try
        {
            byte[] bytes = Convert.FromBase64String(header.Parameter);
            string credentials = new UTF8Encoding(false, true).GetString(bytes);
            int separator = credentials.IndexOf(':');
            if (separator <= 0 || separator == credentials.Length - 1
                || credentials.Any(char.IsControl)) return Reject();

            string userName = credentials[..separator];
            string password = credentials[(separator + 1)..];
            PasswordVerificationResult verified = _passwordHasher.VerifyHashedPassword(
                Options.UserName, Options.PasswordHash, password);
            if (verified == PasswordVerificationResult.Failed
                || !string.Equals(userName, Options.UserName, StringComparison.Ordinal))
                return Reject();

            Claim[] claims =
            {
                new Claim(ClaimTypes.NameIdentifier, Options.UserName),
                new Claim(ClaimTypes.Name, Options.UserName),
                new Claim(ClaimTypes.Role, "Administrator")
            };
            ClaimsIdentity identity = new ClaimsIdentity(claims, SchemeName);
            AuthenticationTicket ticket = new AuthenticationTicket(
                new ClaimsPrincipal(identity), SchemeName);
            return Task.FromResult(AuthenticateResult.Success(ticket));
        }
        catch (Exception error) when (error is FormatException or DecoderFallbackException)
        {
            return Reject();
        }
    }

    protected override Task HandleChallengeAsync(AuthenticationProperties properties)
    {
        if (!Request.IsHttps)
        {
            Response.StatusCode = StatusCodes.Status400BadRequest;
            return Task.CompletedTask;
        }
        Response.StatusCode = StatusCodes.Status401Unauthorized;
        Response.Headers.WWWAuthenticate = "Basic realm=\"VanillaFeatures\", charset=\"UTF-8\"";
        return Task.CompletedTask;
    }

    private static Task<AuthenticateResult> Reject() =>
        Task.FromResult(AuthenticateResult.Fail("Invalid Basic credentials."));
}
```

Start the host and open `/featureflags/` over HTTPS. Sign in with the configured account and confirm you can create and save a flag. Rotate the stored hash when your credential provisioning policy changes.

## License

VanillaFeatures is distributed under the [MIT license](LICENSE).
