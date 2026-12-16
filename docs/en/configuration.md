# Configuration reference

[Documentation](index.md)

`AddVanillaFeaturesAsync()` reads the `VanillaFeatures` configuration section. Its optional callback supplies code defaults and registers import sources. Explicit host settings override callback values. For example, `VanillaFeatures__History__MaxSnapshots=25` overrides the corresponding app setting. Restart the host after changing settings.

## Store and validation

| Setting | Default | Effect |
| --- | --- | --- |
| `StoragePath` | `vanillafeatures` | Absolute store path or a path relative to the app's content root. |
| `AllowManagementWrite` | `true` | Allows edits, imports, restores and antiforgery token issuance through management. Bootstrap, startup imports and Replica synchronization have separate write rules. |
| `MaxDocumentBytes` | 2 MiB | Limits each feature file, aggregate JSON and JSON request bodies. Range 128 bytes to 64 MiB. |
| `MaxDepth` | 64 | Limits JSON nesting to 3–128 container levels. A feature requires at least 4. |
| `MaxValidationIssues` | 100 | Caps reported issues. Range 1–1,000. |
| `ActorClaimType` | `ClaimTypes.NameIdentifier` | Selects the claim used for audit and revision history. |
| `History.Enabled` | `true` | Retains and exposes previous revisions. Commits always create revisions. |
| `History.MaxSnapshots` | 50 | Caps previous revisions. Range 1–10,000 when history is enabled. |
| `History.MaxBytes` | 128 MiB | Budgets the combined manifests and payloads of previous revisions. Minimum 128 bytes when history is enabled. |
| `ImportMode` | `Once` with a source, `None` without one | Overrides the configured [startup import mode](import.md). Set the source in the callback. |
| `Replication` | Standalone | Holds the [role and synchronization options](replication.md#settings). |

For example, set a persistent store path and keep up to 25 prior revisions in `appsettings.json`.

```json
{
  "VanillaFeatures": {
    "StoragePath": "App_Data/vanillafeatures",
    "History": {
      "MaxSnapshots": 25
    }
  }
}
```

These fixed limits also apply.

| Limit | Scope |
| --- | --- |
| 512 files and 10,000 features | Per revision, across all areas. |
| 64 MiB | Combined revision payload, independent of JSON and ZIP limits. |
| 4,096 UTF-16 code units per path and 8 million combined | Configuration paths generated from the JSON, including intermediate paths. |
| 16 area levels, 768 characters per logical area path, 64 per segment | See [area paths](multi-file.md). |
| 512 UTF-8 bytes per feature ID | Also applies to feature keys after decoding. |

## Routing

`MapVanillaFeatures` and `MapVanillaFeaturesApi` share endpoint options set in the mapping callback.

| Setting | Default | Effect |
| --- | --- | --- |
| `RoutePrefix` | `/featureflags` | Literal path with a leading slash and no trailing slash. Segments use ASCII letters, digits, hyphens or underscores. |
| `AuthenticationEnabled` | `true` | Applies the named mount policies. Parent group authorization also applies. |
| `ReadPolicy` | Role helper policy, if registered | Controls editor, asset and management API access. Required on authenticated mounts. |
| `WritePolicy` | Role helper policy, if registered | Adds a requirement for token issuance and writes. Required on authenticated writable mounts. |
| `HeaderOnlyBearerSchemes` | Empty | Opts named schemes into the [Bearer antiforgery exception](authentication.md#bearer-clients). |

`MapVanillaFeaturesUi` takes `VanillaFeaturesUiOptions`. It uses the same `RoutePrefix` default and syntax, requires a host `ReadPolicy`, and requires a literal, same-origin `ApiBasePath` relative to the application's `PathBase`. The API implements its own access rules. See the [UI contract](api-reference.md#serve-the-editor-with-your-api).
