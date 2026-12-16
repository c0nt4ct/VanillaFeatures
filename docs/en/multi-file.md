# Areas and multiple files

[Documentation](index.md)

Use areas to organize flags across teams or app modules. Each area has one Microsoft-compatible feature document in the revision. The runtime evaluates flags by their globally unique IDs regardless of location.

| Input in a directory import | Resulting area |
| --- | --- |
| `features.json` | Root |
| `Sales.json` or `Sales/features.json` | `Sales` |
| `Sales/Checkout.json` or `Sales/Checkout/features.json` | `Sales/Checkout` |

Choose one form per area. Case-insensitive collisions between logical areas or files fail validation. An imported branch gets empty documents for missing parents. Area paths use up to 16 segments, each up to 64 characters, with a total path limit of 768 characters. Segments accept letters, digits, spaces, dots, hyphens and underscores. Leading or trailing dots or spaces and reserved device names are invalid. See the [complete nested area example](examples/areas.md).

## Create, move and inspect flags

- In the feature tree, use the folder with a plus to create an area and the VanillaFeatures icon with a plus to create a flag in the selected row. The root row creates flags outside named areas.
- Drag an existing flag into a target area or choose **Move feature**. Its ID stays fixed, so existing calls to `IsEnabledAsync` keep working.
- Use the eye beside an area to open its JSON. Use the top eye for the aggregate document. Both views support validation and export. Writers can format, edit and import JSON.

![JSON editor with validation and export actions](../assets/json-editor.png)

## Choose an export for the task

An area-scoped JSON export keeps that file's document-level extension fields. The aggregate export combines definitions. If an extension key repeats, the first value wins, with root first and remaining files in ordinal path order. An aggregate JSON import keeps existing IDs in their areas and assigns new IDs to root.

Use a store ZIP to move the active revision with all folder paths and empty areas. [Storage archives](storage-and-revisions.md#move-an-active-store) also explain the difference between a transfer and a full backup. A [Replica](replication.md) receives the same area paths as its Primary.
