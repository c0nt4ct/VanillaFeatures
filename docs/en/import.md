# Import feature definitions

[Documentation](index.md)

Use a startup import to seed a store from dedicated Microsoft feature JSON. Use a manual import to replace the active configuration on demand. The [complete import example](examples/import.md) uses a single file.

| Method | File layout |
| --- | --- |
| `ImportFromFile("features.json")` | Imports one document into the root area. |
| `ImportFromFiles("sales.json", "production.json")` | Uses the basenames as storage paths. They must be unique ignoring case, including files from separate directories. |
| `ImportFromDirectory("flags")` | Preserves relative paths. `Sales/Checkout/features.json` maps to the `Sales/Checkout` area. |

Register one source in the `AddVanillaFeaturesAsync` callback. Paths can be absolute or relative to the app's content root. The default directory pattern is `**/*.json`. Use a basename glob such as `*.json` for one directory, or `**/features.json` to match that name recursively. Matching and path collision checks ignore case on both Windows and Linux. Keep the store outside the import tree. See [area mapping](multi-file.md).

```csharp
await builder.AddVanillaFeaturesAsync(options =>
    options.ImportFromDirectory("flags", pattern: "**/features.json", mode: ImportMode.Once));
```

## Startup modes

| Mode | When it reads the source |
| --- | --- |
| `Once` | Default when a source is registered. Reads it to initialize a new store. A valid existing store remains authoritative, even if the source changes or goes missing. |
| `OnStartup` | Reads the complete input set every time. Changed input can replace UI edits, including area layout. Writable hosts log a startup warning. |
| `None` | Skips startup import and keeps a configured source available for manual import on a writable Standalone or Primary. A new Standalone or Primary starts with an empty revision. |

Pass the mode to the registration call, for example `ImportFromFile("features.json", ImportMode.OnStartup)`, or override it with `VanillaFeatures:ImportMode` in configuration. The environment variable is `VanillaFeatures__ImportMode`. `Once` and `OnStartup` require a configured source. A Replica runs without startup imports. In shared code that registers a source, set the Replica's mode to `None`.

An invalid startup import stops the host and leaves the previous pointer intact. An equivalent startup import keeps the active ETag and creates no revision. The comparison ignores whitespace and object property order. It retains array order, exact number tokens, unknown fields and file assignments.

## Import on demand

- To reread configured sources, choose **Advanced → Import configured sources**. The API uses `POST /api/import` with `{"confirm":true}`, the current `If-Match` ETag and the [write protections](api-reference.md#conditional-writes). It reads and validates the whole configured set before activation.
- To upload an ad hoc JSON document, use **Import JSON** in Advanced for all areas, or open a named area's JSON view for an area-scoped import. For area assignment rules, see [Areas and multiple files](multi-file.md).
- To replace the active state while preserving nested and empty areas, use [Export store and Import store](storage-and-revisions.md#move-an-active-store).

## Feature document format

Every file contains a single top-level `feature_management` property with the modern Microsoft schema. Use canonical field names, nested objects and standard JSON. The validator rejects comments, trailing commas, duplicate or case-colliding keys and flattened paths that target known fields. Recurrence integer fields require integer tokens such as `1`. Feature IDs must be nonblank, contain no colons, fit in 512 UTF-8 bytes and be unique across all areas ignoring case. See the [schema and filter reference](https://learn.microsoft.com/en-us/azure/azure-app-configuration/feature-management-dotnet-reference).
