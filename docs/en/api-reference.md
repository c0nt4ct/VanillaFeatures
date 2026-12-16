# API reference

[Documentation](index.md)

## ASP.NET Core extensions

All extensions are in the `VanillaFeatures` namespace. See [configuration](configuration.md) for options and defaults.

| Call | Purpose |
| --- | --- |
| `AddVanillaFeaturesAsync(CancellationToken = default)` or `AddVanillaFeaturesAsync(Action<VanillaFeaturesOptions>, CancellationToken = default)` on `WebApplicationBuilder` | Initialize the store and install the revision-backed configuration and definition providers. Await once before building the host. A Replica can acquire its initial revision during host startup. |
| `MapVanillaFeatures()` or `MapVanillaFeatures(Action<VanillaFeaturesEndpointOptions>)` on `IEndpointRouteBuilder` | Mount the built-in editor and API. |
| `MapVanillaFeaturesApi()` or `MapVanillaFeaturesApi(Action<VanillaFeaturesEndpointOptions>)` on `IEndpointRouteBuilder` | Mount the same API without the editor. |
| `MapVanillaFeaturesUi(Action<VanillaFeaturesUiOptions>)` on `IEndpointRouteBuilder` | Serve the editor for a host-provided API. |
| `AddVanillaFeaturesRoleAuthorization(readRoles, writeRoles)` on `IServiceCollection` | Register role-based management policies. The role collections are `IEnumerable<string>`. |
| `UseRoleAuthorization()` on `VanillaFeaturesEndpointOptions` | Select the registered role policy names explicitly. |
| `AddVanillaFeaturesHealthCheck(string name = "vanillafeatures")` on `IHealthChecksBuilder` | Check local feature availability and Replica synchronization. |
| `VanillaFeaturesServiceExtensions.ReplicationHttpClientName` | Use this client name to configure Replica requests. |

Import overloads are `ImportFromFile(string path, ImportMode mode = ImportMode.Once)`, `ImportFromFiles(params string[] paths)`, `ImportFromFiles(ImportMode mode, params string[] paths)`, and `ImportFromDirectory(string path, string pattern = "**/*.json", ImportMode mode = ImportMode.Once)`. See [import](import.md) for `ImportMode` and source rules.

## HTTP endpoints

Paths are relative to the mount. The built-in OpenAPI 3.1 document is at `GET /featureflags/api/openapi.json` with the default prefix. Include the host's `PathBase` and any parent prefix when building URLs. Point OpenAPI tools at the API mount and configure the host's authentication.

With authentication enabled, callers need `ReadPolicy` to use the management API. To change data or request an antiforgery token, they also need `WritePolicy`.

The API sets `Cache-Control: no-store` on its responses.

| Method | Path | Result or request body |
| --- | --- | --- |
| GET | `/api/openapi.json` | OpenAPI 3.1 description of the built-in API. |
| GET | `/api/capabilities` | Product and contract information, role, permissions, and limits. |
| GET | `/api/replication` | Instance role, active revision, and Replica synchronization status. |
| POST | `/api/import` | Replace the whole revision from configured sources with `{ "confirm": true }`. |
| GET | `/api/replication/snapshot` | Primary-only ZIP snapshot or HTTP 304. Requires replication access. |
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
| GET | `/api/history/{snapshotId}` | Snapshot summary and the original and current document. |
| GET | `/api/history/{snapshotId}/export` | Original snapshot bytes as a download, with ETag. |
| POST | `/api/history/{snapshotId}/restore` | Restore a snapshot with `{ "confirm": true }`. |

### Keys, paging and area scope

Use the `key` from the feature or area listing in URLs. A key is the exact ID or area path encoded as unpadded base64url UTF-8 bytes. For example, `A` becomes `QQ`. The root area has an empty path and a null key. After moving a branch, fetch fresh keys for it and its descendants. Feature summaries include `id`, `enabled`, nullable `description`, `filterCount`, `variantCount`, `area` and `key`.

Feature lists accept `offset` (default 0), `limit` (1–100, default 50), case-insensitive substring `search`, `filter` (`all`, `enabled`, `disabled`, `withFilters`, `withVariants`), and `sort` (`asc` or `desc`). Advance by the page size when `hasMore` is true.

URL-encode the optional `area` query for feature lists, feature creation and replacement, and document reads, writes, validation and exports. An empty value selects root. Omit it for an aggregate document, a new flag at root or a replacement in the flag's existing area. Feature detail includes the percent-encoded area in `X-VanillaFeatures-Area`. ETags identify the full active revision across areas.

### History

Use `GET /api/history` to list snapshots, newest first.

| Query parameter | Range | Default | Meaning |
| --- | --- | --- | --- |
| `offset` | 0 to 1,000,000 | 0 | Number of entries to skip. |
| `limit` | 0 to 100 | 20 | Maximum number of entries to return. |

Use `GET /api/history/{snapshotId}` to compare a previous revision with the active document.

| Field | Response | Meaning |
| --- | --- | --- |
| `id` | List and detail | Snapshot ID. |
| `createdUtc` | List and detail | When a change superseded this revision (UTC, ISO 8601). |
| `previousETag` | List and detail | ETag of the previous revision. |
| `actor` | List and detail | Who made the change, or `null` if unavailable. |
| `operation` | List and detail | Action that superseded the previous revision. |
| `available` | List only | Whether the API found the snapshot files in the store. |
| `areas` | Detail only | Area paths in the snapshot. |
| `originalJson` | Detail only | Previous document as a JSON string. |
| `currentJson` | Detail only | Active document as a JSON string, or `null` if the requested area has since been deleted. |
| `currentETag` | Detail only | ETag of the active revision. |

Use `?area=Sales%2FCheckout` on detail or export requests to fetch one area. Restoring a snapshot always restores the entire revision.

### Capabilities

`GET /api/capabilities` reports what the instance supports and whether you can make changes.

| Field | Meaning |
| --- | --- |
| `product` | Product name (`VanillaFeatures`). |
| `version` | Installed VanillaFeatures version. |
| `contractVersion` | Version of the editor API contract (currently `1`). |
| `claim` | Product tagline. |
| `role` | Instance role (`Standalone`, `Primary`, or `Replica`). |
| `authenticationEnabled` | Whether VanillaFeatures applies its read and write policies to this mount. |
| `canWrite` | Whether you can make changes through this API. |
| `userName` | `Identity.Name` of the identity used for read access, or `null`. The app chooses the name claim. |
| `historyEnabled` | Whether history is enabled. |
| `areasEnabled` | Whether the API supports nested areas. |
| `sourceImportEnabled` | Whether an import source is configured. Importing also requires write access. |
| `maxDocumentBytes` | Maximum size of a JSON document in bytes. |
| `maxDepth` | Maximum JSON nesting depth. |
| `runtimeCompatibility` | Supported Microsoft.FeatureManagement version range. |
| `featureKeyEncoding` | Encoding for feature keys (`base64url-utf8`). |
| `maxFeatureIdBytes` | Maximum feature ID length in UTF-8 bytes. |

## Conditional writes

This C# example updates an existing flag with a cookie-backed session. Pass an authenticated, cookie-enabled `HttpClient` whose `BaseAddress` ends in `/featureflags/api/`. Pass the flag’s `key` from `GET /api/features`.

```csharp
using System.Net.Http.Json;
using System.Text.Json;

static async Task SetFeatureEnabledAsync(HttpClient client, string key, bool enabled)
{
    using var current = await client.GetAsync("document");
    current.EnsureSuccessStatusCode();
    var etag = current.Headers.ETag
        ?? throw new InvalidOperationException("The response did not contain an ETag.");

    var antiforgery = await client.GetFromJsonAsync<JsonElement>("antiforgery");
    using var update = new HttpRequestMessage(HttpMethod.Patch, $"features/{key}/enabled");
    update.Headers.IfMatch.Add(etag);
    update.Headers.Add(antiforgery.GetProperty("headerName").GetString()!,
        antiforgery.GetProperty("token").GetString());
    update.Content = JsonContent.Create(new { enabled });

    using var response = await client.SendAsync(update);
    response.EnsureSuccessStatusCode();
}
```

For automation, see the [Bearer request example](examples/jwt-auth.md). For ZIP uploads, see [store import](storage-and-revisions.md#move-an-active-store).

Successful mutations return the committed document and ETag. Creation returns 201 and a `Location` header. Other mutations return 200. An equivalent edit keeps the ETag and adds no revision. A store ZIP import always creates a revision. The validation-only endpoint requires read access and skips the ETag and antiforgery checks.

On a 412, fetch the current revision and compare it with your draft before retrying. If a connection drops during a write, read the current document to find out whether the write persisted. The pointer can change before a response arrives. An aborted request can return 499 with no response body.

### Errors

The API returns ProblemDetails with `code` and optional `issues` for validation. Each issue includes a code, a JSON Pointer, an English message and a severity.

| Status | Error codes |
| --- | --- |
| 400 | `invalid_json`, `duplicate_property`, `invalid_if_match`, `invalid_request`, `invalid_feature_key`, `invalid_area_key`, `invalid_pagination`, `invalid_feature_query`, `antiforgery_failed`, `confirmation_required`, `full_restore_required` |
| 401 / 403 | `access_denied`, `read_only` (403) |
| 404 | `feature_not_found`, `snapshot_not_found`, `area_not_found` |
| 409 | `id_collision`, `area_collision`, `area_not_empty`, `import_not_configured` |
| 412 | `version_conflict` |
| 413 / 415 | `document_too_large`, `revision_too_large`, `configuration_too_large`, `store_archive_too_large`, `json_required`, `store_archive_required` |
| 422 | `validation_failed`, `invalid_document`, `rename_not_supported`, `invalid_enabled`, `invalid_area`, `duplicate_feature_id`, `file_collision`, `invalid_import`, `invalid_store_archive` |
| 428 | `if_match_required` |
| 500 | `internal_error` |
| 503 | `storage_unavailable`, `invalid_current_document`, `invalid_snapshot`, `store_archive_busy`, `commit_unknown` |

## Serve the editor with your API

This mapping assumes the host has registered browser sign-in and the named `FeatureRead` policy. It serves the editor and assets under the default route and calls the host API at `/internal/features/`.

```csharp
app.MapVanillaFeaturesUi(options =>
{
    options.ApiBasePath = "/internal/features/";
    options.ReadPolicy = "FeatureRead";
});
```

Serve the route suffixes after `/api/` at the chosen same-origin base path. With this mapping, the browser requests `/internal/features/capabilities` and `/internal/features/features`, prefixed by any `PathBase`. If another service owns the API, route to it through the host or reverse proxy. The page and assets use the UI policy. Your API owns access checks, antiforgery, persistence and concurrency.

- Return numeric `contractVersion: 1` independent of the product `version`. Include boolean `canWrite`, `authenticationEnabled` and `historyEnabled`, positive integer `maxDocumentBytes` and `maxFeatureIdBytes`, integer `maxDepth` from 3 to 128 (at least 4 for writers), and nullable string `userName`.
- For readers, set `canWrite: false` and provide list, detail, document, export and validation. Return `items` and boolean `hasMore` from the list. Return `application/json` for successful JSON and raw bytes for downloads. Use URL-safe snapshot IDs made of letters, digits, underscores or hyphens.
- For writers, add mutations and token issuance. Return a strong revision-wide ETag for document and feature reads. Check `If-Match` and commit as one conditional operation. Return 412 on conflicts, and return the committed document and ETag on success. Issue an antiforgery token bound to the browser session and return it with its header name. Validate it for session writes. Use `antiforgery_failed` for invalid tokens so the editor can obtain a fresh token and retry once. Use ProblemDetails for errors, including 401 or 403.
- Expose history endpoints when `historyEnabled` is true. Set `areasEnabled` only with area endpoints, scoping, and `path` and `key` in list entries. Set `sourceImportEnabled` only when writers can import configured sources.
- For multi-instance status, return `role` and implement the replication status route. Include `replicaId` for a Replica and `replicas` for an authenticated Primary. Each contact contains `replicaId`, `lastSeenUtc` and `statusCode`.
