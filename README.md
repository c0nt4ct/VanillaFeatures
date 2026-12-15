# VanillaFeatures

**Feature management. Nothing extra.**

[![GitHub Release](https://img.shields.io/github/v/release/c0nt4ct/VanillaFeatures?sort=semver)](https://github.com/GITHUB_OWNER/VanillaFeatures/releases)
[![NuGet](https://img.shields.io/nuget/v/VanillaFeatures)](https://www.nuget.org/packages/VanillaFeatures)
[![NuGet Downloads](https://img.shields.io/nuget/dt/VanillaFeatures)](https://www.nuget.org/packages/VanillaFeatures)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-7%20%7C%208%20%7C%209%20%7C%2010%20%7C%2011-512BD4)](https://dotnet.microsoft.com/)

VanillaFeatures adds a feature flag editor and HTTP API to your ASP.NET Core application. Edit rollout rules, schedules, and variants in a dedicated JSON file. Your application evaluates those flags with [Microsoft.FeatureManagement](https://github.com/microsoft/FeatureManagement-Dotnet). The package includes the editor and its assets.

![Feature overview with search, filters and enabled switches](docs/screenshots/screenshot.png)

[Project screenshot gallery](https://sacw.de/vanillafeatures).

## Contents

- [Quickstart](#quickstart)
- [Integration](#integration) · [Reuse an existing feature file](#reuse-an-existing-feature-file) · [Integration modes](#integration-modes)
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

This example adds a dedicated feature file to a host that already has browser sign-in. Use the role names your host issues. Include writers in the read policy so they can open the editor.

```csharp
using Microsoft.FeatureManagement;
using VanillaFeatures;

// Before builder.Build()
await builder.AddVanillaFeaturesWithJsonFileAsync(options =>
{
    options.FilePath = "App_Data/features.json";
    options.InitializeIfMissing = true;
});
builder.Services.AddFeatureManagement();
builder.Services.AddVanillaFeaturesRoleAuthorization(
    readRoles: new[] { "FeatureReader", "Administrator" },
    writeRoles: new[] { "Administrator" });

// After builder.Build() and the host's UseAuthentication() and UseAuthorization() calls
app.MapVanillaFeatures();
```

Keep `App_Data/features.json` outside all static-file roots. Open `/featureflags/` over HTTPS, create a flag, and save it. Confirm the new value in a fresh request to your application. If your app already evaluates flags, [reuse its provider and runtime registration](#reuse-an-existing-feature-file).

## Integration

### Set up a feature file

The [quickstart](#add-vanillafeatures-to-your-app) assumes your host already registers an authentication scheme for browser sign-in and runs the authentication and authorization middleware. Put the registration block before `Build` and map the endpoints before `Run`. The [single-account example](#host-owned-basic-authentication) shows how a host can supply sign-in for a dedicated management application.

`AddVanillaFeaturesWithJsonFileAsync` validates the file, creates an empty one when `InitializeIfMissing` is enabled on a writable host, and adds a JSON provider with reload enabled. Its position in your startup code determines its place in the configuration provider order. Keep the resolved file outside every static-file root.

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

### Reuse an existing feature file

Keep your JSON provider, Microsoft.FeatureManagement registration, and any filters or targeting context already in use. Register management with the same file path as the provider. Use `AddVanillaFeatures()` when that file is `features.json` at the content root.

```csharp
builder.Services.AddVanillaFeatures(options => options.FilePath = existingFeaturesPath);
```

Then [map the endpoints with your access policies](#use-named-host-policies). Set `reloadOnChange: true` on your JSON provider if edits should take effect while the app is running.

For flags in a legacy `FeatureManagement` section or mixed with other values in `appsettings.json`, move the flags you want to manage to a [dedicated feature document](#feature-document). Add the new provider, check the app's evaluation in a fresh request, then remove superseded definitions. Your host still owns any remote sources and custom feature definition providers. [Microsoft.FeatureManagement reference](https://learn.microsoft.com/en-us/azure/azure-app-configuration/feature-management-dotnet-reference)

If you manage provider registration yourself and need to create the file first, call `await VanillaFeaturesFile.InitializeAsync(filePath, builder.Environment.ContentRootPath)` before adding the required provider. That helper uses the default document limits. Use `AddVanillaFeaturesWithJsonFileAsync` for a new provider that needs customized limits.

### Integration modes

For the built-in API, register VanillaFeatures once before building the host. Use `AddVanillaFeatures` when your host registers the JSON provider for the feature file. Use `AddVanillaFeaturesWithJsonFileAsync` when VanillaFeatures should register that provider.

Choose the mapping after building the host.

| What you serve | Registration | Mapping |
| --- | --- | --- |
| Built-in editor and API | `AddVanillaFeatures` or `AddVanillaFeaturesWithJsonFileAsync` | `MapVanillaFeatures` |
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

## Authentication

### Use host roles

`AddVanillaFeaturesRoleAuthorization` registers `VanillaFeatures.Read` and `VanillaFeatures.Write`. A user can satisfy each policy with any role in the corresponding list. Include administrators in both lists if they should read and write. The parameterless `MapVanillaFeatures` and `MapVanillaFeaturesApi` use those policies. If your ASP.NET Core Identity setup does not issue roles, enable role support in the host when you configure Identity.

When you customize the route in a callback, select the role policies explicitly with `UseRoleAuthorization()`. Apply additional endpoint conventions to a dedicated parent group. This snippet assumes the host has registered the `TeamAccess` policy and the role helper. It serves the editor at `/team/features/`.

```csharp
var management = app.MapGroup("/team").RequireAuthorization("TeamAccess");
management.MapVanillaFeatures(options =>
{
    options.RoutePrefix = "/features";
    options.UseRoleAuthorization();
});
```

### Use named host policies

If your application already has policies for feature management, assign them when you map the endpoints. This snippet assumes the host has registered `FeatureRead` and `FeatureWrite` and that users who can write also satisfy `FeatureRead`.

```csharp
app.MapVanillaFeatures(options =>
{
    options.ReadPolicy = "FeatureRead";
    options.WritePolicy = "FeatureWrite";
});
```

A policy can select specific authentication schemes. Policies without schemes use the host's defaults for authentication and challenge. Any authorization applied through a parent route group also applies. The browser uses the host's sign-in flow. The built-in API returns HTTP 401 or 403 for denied requests.

### Read-only and anonymous mounts

Set `ReadOnly = true` when you register management to disable writes and token issuance. A read-only mapping with named policies needs just `ReadPolicy`.

Set `AuthenticationEnabled = false` in the mapping callback to omit the mount's named policies. Explicit parent-group authorization still applies. Protect the mount with a separate access boundary before allowing anonymous access. Anyone who can reach an unprotected writable mount can obtain a token and edit the file.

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
- **JSON.** Use the sidebar to validate, import, edit or export the whole dedicated file. Import replaces the document. Targeted edits preserve unknown fields and exact number tokens, and can reformat the document. Imports and history restores preserve exact bytes.
- **History.** Preview, export or restore a previous revision. A stale save returns a conflict. The editor keeps the draft and can compare it against the current revision.
- **User menu.** Choose English or German and system, light or dark appearance. The displayed name comes from the read-policy identity. `ActorClaimType` controls the separate audit identifier.

See the [condition editor](docs/screenshots/rule-editor.png), [allocation editor](docs/screenshots/guided-editor.png) and [JSON editor](docs/screenshots/json-page.png).

## Configuration

### Feature document

The editor manages one JSON file with a single top-level `feature_management` property. Use the modern Microsoft feature management schema for the definitions inside it.

```json
{
  "feature_management": {
    "feature_flags": [
      { "id": "NewDashboard", "enabled": false }
    ]
  }
}
```

Use canonical property names, nested objects, and standard JSON. The validator rejects comments, trailing commas, duplicate or case-colliding keys, and flattened paths that target known fields. Recurrence integer fields require integer tokens such as `1`. Feature IDs must be nonblank, contain no colons, fit in 512 UTF-8 bytes, and be unique regardless of case.

The host registers any custom filters and supplies targeting context to Microsoft.FeatureManagement. See the [Microsoft.FeatureManagement reference](https://learn.microsoft.com/en-us/azure/azure-app-configuration/feature-management-dotnet-reference) for filter and allocation schemas.

### Storage and validation

Set these options in the `AddVanillaFeatures` or `AddVanillaFeaturesWithJsonFileAsync` callback.

| Property | Default | Use |
| --- | --- | --- |
| `FilePath` | `features.json` | Relative paths resolve against the host's content root. |
| `InitializeIfMissing` | `false` | Create the document on a writable host. The async helper does this before adding the JSON provider. `AddVanillaFeatures` does it at startup. |
| `ReadOnly` | `false` | Allow reads and validation. Disable writes, token issuance, and provisioning. |
| `MaxDocumentBytes` | 2 MiB | Limit the document and request body to 128 bytes–64 MiB. |
| `MaxDepth` | 64 | Limit JSON container nesting to 4–128 levels for writable hosts or 3–128 for read-only hosts. |
| `MaxValidationIssues` | 100 | Return up to 1–1,000 validation issues. |
| `ActorClaimType` | `ClaimTypes.NameIdentifier` | Choose which claim the history uses to identify the writer. |
| `History.Enabled` | `true` | Save and expose previous revisions. The remaining history settings apply only when history is enabled. |
| `History.MaxSnapshots` | 50 | Retain 1–10,000 snapshots per document. |
| `History.MaxBytes` | 128 MiB | Limit retained history per document. The minimum budget is 128 bytes. |
| `History.DirectoryPath` | `<resolved FilePath>.history` | Set the history root. Relative paths resolve against the content root. |

Bind host settings inside the callback. VanillaFeatures captures the resulting values at registration or mapping. Use the host's normal configuration precedence to select environment overrides.

```csharp
builder.Services.AddVanillaFeatures(options =>
    builder.Configuration.GetSection("FeatureUi:Storage").Bind(options));
```

For example, set `FeatureUi__Storage__History__MaxSnapshots` as an environment variable. Restart the host after changing management settings. Feature document reload is separate and depends on the host's JSON provider.

### Routing and policies

`MapVanillaFeatures` and `MapVanillaFeaturesApi` accept the same endpoint options.

| Property | Default | Use |
| --- | --- | --- |
| `RoutePrefix` | `/featureflags` | Use literal path segments made of letters, digits, hyphens, or underscores. Start with `/` and omit the trailing slash. |
| `AuthenticationEnabled` | `true` | Require the named mount policies. An existing parent group's authorization also applies. |
| `ReadPolicy` | Set by the caller or role helper | Allow access to the editor, assets, and API. Required when authentication is enabled. |
| `WritePolicy` | Set by the caller or role helper | Further restrict token issuance and writes. Required for authenticated writable mounts. |

`MapVanillaFeaturesUi` accepts its own `RoutePrefix` with the same default and syntax, a required `ReadPolicy`, and a required `ApiBasePath`. The latter is a literal same-origin path relative to the application's `PathBase`. Give the API its own access rules. [Integration modes](#integration-modes)

## HTTP API

Paths in this reference are relative to the built-in mount. With the default route, `/api/document` is served at `/featureflags/api/document`. Include the host's `PathBase` and any parent route prefix when you build the URL.

An authenticated caller must satisfy the read policy. Token issuance and mutations on a writable mount also require the write policy. Responses produced by the mount use `Cache-Control: no-store`.

### OpenAPI

`MapVanillaFeatures` and `MapVanillaFeaturesApi` serve an embedded OpenAPI 3.1 document at `GET /featureflags/api/openapi.json` with the default mount. The endpoint follows the mount's read policy. Prepend the host's `PathBase` and any parent route prefix, and substitute your configured route prefix when applicable.

Point an OpenAPI tool at the URL or download the JSON and set the tool's server URL to your API mount. Use the host's authentication scheme and the [antiforgery and ETag flow](#update-a-flag) for mutations.

### Endpoints

| Method | Path | Result or request body |
| --- | --- | --- |
| GET | `/api/openapi.json` | OpenAPI 3.1 description of the built-in API. |
| GET | `/api/capabilities` | Product and contract information, permissions, and limits. |
| GET | `/api/antiforgery` | Sets the cookie when needed and returns `token` and `headerName`. |
| GET | `/api/document` | Full JSON document and ETag. |
| GET | `/api/export` | Full JSON as a download, with ETag. |
| GET | `/api/features` | Page of feature summaries and document ETag. |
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

The capabilities response includes `product`, `version`, `contractVersion`, `claim`, `authenticationEnabled`, `canWrite`, `userName`, `maxDocumentBytes`, `maxDepth`, `historyEnabled`, `runtimeCompatibility`, `featureKeyEncoding`, and `maxFeatureIdBytes`. The `userName` field comes from the read-policy identity's `Identity.Name`, or is null when that identity has no name. The host chooses the name claim.

#### Feature keys and pagination

Use the `key` returned by `GET /api/features` in feature URLs. The key is the exact ID encoded as unpadded base64url UTF-8 bytes. For example, `A` becomes `QQ`. Summaries also include `id`, `enabled`, `description` (which can be null), `filterCount`, and `variantCount`. The ETag refers to the entire current document.

The list accepts `offset` (default 0), `limit` (1–100, default 50), and case-insensitive substring `search`. Use `filter` with `all`, `enabled`, `disabled`, `withFilters`, or `withVariants`, and `sort` with `asc` or `desc`. The server returns `X-VanillaFeatures-HasMore: true` when another page is available. Advance the offset by the page size.

#### Snapshot responses

The history list accepts `offset` from 0 to 1,000,000 and `limit` from 0 to 100. The defaults are 0 and 20. Each summary contains `id`, `createdUtc` (ISO 8601), `previousETag`, `actor` (a string or null), `operation`, and `available` (a boolean). The detail response also includes `originalJson`, `currentJson`, and `currentETag`. JSON fields contain document strings. The current fields are null when the live document is missing or invalid.

### Update a flag

1. Read the current document or feature and retain its quoted ETag.
2. Fetch `/api/antiforgery`. Keep the cookie and send the returned `token` in the header named by `headerName`.
3. Send the ETag as a single strong `If-Match` value. For requests with a body, send UTF-8 `application/json` within the configured limits.

This snippet uses an authenticated `HttpClient` named `client` with cookies enabled and a base address ending at the mount, for example `https://app.example/featureflags/`. Set `key` to the value from the feature listing. Bearer clients send their authorization header and retain the antiforgery cookie as well.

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

Successful mutations return the committed document and its ETag. Creation returns 201 and a `Location` header. The others return 200. A no-op keeps the ETag and adds no snapshot. Targeted edits compare structure and exact numeric tokens. Whole-document replacement and restore compare exact bytes. Validation-only requests work without an antiforgery token or ETag.

### Errors

The API returns ProblemDetails with a `code` and, for validation errors, optional `issues`. Each issue has a code, a JSON Pointer, an English message, and a severity.

| Status | Error codes |
| --- | --- |
| 400 | `invalid_json`, `duplicate_property`, `invalid_if_match`, `invalid_request`, `invalid_feature_key`, `invalid_pagination`, `invalid_feature_query`, `antiforgery_failed`, `confirmation_required` |
| 401 / 403 | `access_denied`, `read_only` (403) |
| 404 | `feature_not_found`, `snapshot_not_found` |
| 409 | `id_collision` |
| 412 | `version_conflict` |
| 413 / 415 | `document_too_large`, `json_required` |
| 422 | `validation_failed`, `invalid_document`, `rename_not_supported`, `invalid_enabled` |
| 428 | `if_match_required` |
| 500 | `internal_error` |
| 503 | `storage_unavailable`, `invalid_current_document`, `invalid_snapshot` |
| 507 | `history_budget_exceeded` |

On 412, fetch the current revision and compare it with your draft before retrying. If a connection drops during a save, read the current document to see whether the write persisted. The file may have committed before the response reached the client. An aborted request can return 499 with no response body.

### Implement the UI contract

For [UI-only hosting](#integration-modes), serve the route suffixes after `/api/` at your configured base path. For example, `/api/features` becomes `/internal/features/features` when `ApiBasePath` is `/internal/features/`. Check the connection by requesting `capabilities` and then `features` in the same authenticated session. The repository’s [UI-only browser test](https://github.com/c0nt4ct/VanillaFeatures.NET/blob/257aebe083899bbee3d3da82719d6237f738230d/tests/VanillaFeatures.BrowserTests/UiOnlyTests.cs) shows a host policy and a working toggle flow.

Return numeric `contractVersion: 1` from `capabilities`. This is independent of the product `version` shown in About. Include boolean `canWrite`, `authenticationEnabled`, and `historyEnabled`, positive integer `maxDocumentBytes` and `maxFeatureIdBytes`, and integer `maxDepth` from 3 to 128 (at least 4 for writers). Return `userName` as a string or null. Use `canWrite: false` for readers and `historyEnabled: false` when history is unavailable.

Provide feature list and detail, document, export, and validation endpoints for a read-only UI. Add token issuance and mutation endpoints for writers, and history endpoints when enabled. Use `application/json` for successful JSON responses, raw JSON bytes for downloads, and URL-safe snapshot IDs made of letters, digits, underscores, or hyphens.

Return a strong document-wide ETag on document, feature list, and feature detail responses. Treat it as an opaque quoted value. Check `If-Match` and commit as one conditional operation. Return 412 on conflicts. Send the committed document and its ETag after each write, including a `Location` header and 201 for creation.

Issue a token bound to the browser session and validate it on every write. Return its header name and token together. Return 401 or 403 on denied requests and use ProblemDetails for errors. Use the `antiforgery_failed` code for an expired or invalid token so the editor can obtain a fresh token and retry once.

## Operations

### Deploy a writable host

Put the feature document and its history on persistent local storage that supports exclusive opens and atomic replacement. In a container, mount the containing directory so the writer can create its lock and temporary files. Use canonical paths and avoid symlinks, junctions, and hard-link aliases. Keep the document, lock, temporary files, and snapshots outside every static-file provider and proxy file mapping. NFS and SMB are unsupported.

Assign one writable host per document. It holds `<document>.vanillafeatures.lock` until shutdown. An empty lock file can remain on disk after the holder exits. Configure any other management replicas as read-only. When enabling management by environment, use the same condition for service registration and endpoint mapping.

Serve management over HTTPS. Behind a reverse proxy, process trusted forwarded headers and set the path base before authentication. Scope the antiforgery cookie to cover the token and mutation routes. Share ASP.NET Core Data Protection keys across hosts that share protected cookies. [ASP.NET Core antiforgery](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)

### Manage history

A write validates the update, saves the previous revision when history is enabled, and atomically replaces the live document. New files start with mode `0600` on Unix. Replacements preserve the document's mode. Configure the directory's ACLs on Windows.

Allow space for retained history and for the next write's temporary files. Cleanup runs at startup and after commits. The host logs a warning at 80% of the history byte budget. An interrupted write can leave a snapshot of the previous revision even if the new document never committed.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| The UI saves, but the application keeps the previous value. | Point the editor and evaluator at the same file. Enable `reloadOnChange`, check whether a later configuration source overrides the value, and evaluate again in a fresh request to avoid reusing a scoped snapshot. Check each relevant replica when deploying a change. |
| Startup reports an unmapped mount. | Call `MapVanillaFeatures` or `MapVanillaFeaturesApi` before starting the host. If you disable management in this environment, omit both registration and mapping. |
| Mapping asks for a policy. | Register the role helper for parameterless mapping, or set `ReadPolicy` and `WritePolicy` in the callback. A read-only mapping needs only its read policy. |
| UI-only mapping or requests report an authorization configuration error. | Check the named UI `ReadPolicy` and its schemes or the host's default authenticate and challenge schemes. For a custom provider, look for event 1103 in `VanillaFeatures.Endpoints`. |
| Startup reports a missing or invalid document. | Check `FilePath` relative to the content root, the [document format](#feature-document), and the configured limits. Supply the file before loading a required JSON provider. `ReadOnly` prevents `InitializeIfMissing` from creating it. |
| Startup reports a writer lock or storage access problem. | Verify directory permissions and stop any other writer for the same document. |
| NuGet reports a Microsoft.FeatureManagement conflict. | List transitive packages with `dotnet list package --include-transitive`. Check the app's direct and central package versions against the [compatible range](#compatibility). |

Match HTTP and storage log entries using the request correlation ID. Restrict access to snapshots and logs because they may contain feature values and actor identifiers.

| Event ID | Area |
| --- | --- |
| 1000–1004 | Startup, document read or validation, snapshot save, document replacement, snapshot read or validation. |
| 1005–1008 | Cleanup, mutation audit, history budget warning, legacy history detection. |
| 1100–1103 | Rejected mutation, transport or storage failure, unexpected request failure, UI authorization configuration. |

### Recover a document

Use **History** in the editor to preview, export, or restore a revision while the current document is readable. If startup fails or the API reports `invalid_current_document`, restore a known good copy offline.

1. Stop all writers and pause any job that updates the file. Stop runtimes that might reload it during recovery.
2. Select a known good backup or an exported snapshot. For a snapshot payload on disk, verify its SHA-256 against the metadata's `PreviousETag`.
3. Back up the damaged file privately. Stage the recovered file in the document directory, set the correct ownership and permissions, flush it, and replace the file atomically.
4. Restart the writer. Compare the document and a fresh runtime evaluation before resuming the other replicas.

#### Import a legacy history file

Follow this procedure only if the host logs a legacy history warning and you need those revisions. Back up the files and identify which snapshots belong to each document before you start.

With the writer stopped, decode each selected envelope's `OriginalBase64` to `<id>.snapshot` and verify it against `PreviousETag`. Store the original `Id`, `CreatedUtc`, `PreviousETag`, `Actor`, and `Operation` in `<id>.json`. Set the metadata file's last-write time to `CreatedUtc`.

Place both files in the document's history subdirectory. Its name is the lowercase hexadecimal SHA-256 of the UTF-8 absolute document path used by the host. On Windows, uppercase the path before hashing. The configured retention limits apply when the writer starts.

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
    options.UseRoleAuthorization();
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

## Package versions

MinVer derives the package and assembly versions from Git tags prefixed with `v`. A commit tagged `v5.0.0` builds version `5.0.0`. After a stable tag, untagged commits build prereleases for the next patch, such as `5.0.1-ci.1` one commit after `v5.0.0`. Before the first tag, builds use `0.1.0-ci` with a suffix based on Git history. [MinVer documentation](https://github.com/adamralph/minver)

For a `5.0.0` release, tag the release commit on `main` with `git tag v5.0.0 <commit>` and push the tag with `git push origin v5.0.0`. The tag push authorizes publication. After verification passes on Linux and Windows, GitHub Actions publishes the tested Linux package and its symbols to NuGet.org. Track publication in the tag's `build-test-pack` workflow run.

### Set up NuGet publishing

1. In GitHub, create the Actions environment `nuget` and limit its deployments to tags matching `v*`. Use a tag ruleset to restrict creation to release maintainers and prevent release tags from being moved or deleted. Add `NUGET_USER` as an environment secret with the NuGet.org profile name of the publishing account.
2. In NuGet.org, create a Trusted Publishing policy for repository owner `c0nt4ct`, repository `VanillaFeatures.NET`, workflow file `ci.yml`, and environment `nuget`. Set the package pattern to `VanillaFeatures` and grant permission to publish the package and subsequent versions. The release job exchanges its GitHub identity for a temporary API key. [NuGet Trusted Publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing)

To run the sample against a package, pass `-p:UsePackedVanillaFeatures=true` and set `-p:VanillaFeaturesVersion=<package-version>` to the version available in your NuGet feed.

## License

VanillaFeatures is distributed under the [MIT license](LICENSE).
