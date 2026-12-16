# Storage, revisions and recovery

[Documentation](index.md)

The revision store is the source of truth. At first startup a Standalone or Primary initializes an empty revision or [imports seed files](import.md). Subsequent starts use the revision named by `current.json`, subject to the configured import mode.

Each revision has a `revisions/<id>/manifest.json` and a `files/` tree. VanillaFeatures validates and flushes the complete revision, verifies the files against the manifest and publishes the revision directory. The atomic replacement of `current.json` commits the revision. The pointer records the revision ID and manifest checksum. A failure during cleanup or reload notification after commit leaves the committed ETag valid and is logged. A later write or restart retries maintenance.

History limits apply to **previous** revisions. Budget space for the active revision, the retained history and a full revision in progress. Disabling history still creates a revision per successful change. An equivalent edit keeps the ETag and adds no revision. A store ZIP import always creates a revision. See [retention settings](configuration.md#store-and-validation).

## Restore a revision

1. Run the [local example](examples/basic.md), add `NewDashboard`, enable it and save. Disable it and save again.
2. Open **History**, select the earlier revision that contains the enabled flag, and preview or export its JSON. Use the area selector to inspect a historical area where applicable.
3. Choose **Restore snapshot** and confirm. Refresh `/dashboard-enabled` to see `true`. Restore validates and copies the whole historical revision, including area layout, into a new active revision with its own ETag if the restored content differs. The history records the source revision ID.

![History preview comparing a saved revision with the active JSON](../assets/history.png)

When the active ETag changes before a save, the API returns a conflict. The editor keeps the draft for comparison. An existing Microsoft feature snapshot can retain previously evaluated values until its scope ends.

## Move an active store

1. On the source instance, open **Advanced → Export store**. The ZIP contains the active manifest and its feature files, including nested and empty areas.
2. Initialize the target normally, open **Advanced → Import store**, select the ZIP and confirm replacement. This validates the archive and creates a new local revision. The source instance is unaffected.

To automate the transfer, provide `SOURCE_TOKEN` with read access and `TARGET_TOKEN` with write access via a [header-only Bearer scheme](authentication.md#bearer-clients). Set the API URLs for your apps. The target checks `If-Match` against its current revision.

```sh
source_api=https://source.example.com/featureflags/api
target_api=https://target.example.com/featureflags/api

curl -fsS -H "Authorization: Bearer ${SOURCE_TOKEN:?Set SOURCE_TOKEN}" \
  "$source_api/store/export" --output vanillafeatures-store.zip

etag=$(curl -fsS -D - -o /dev/null \
  -H "Authorization: Bearer ${TARGET_TOKEN:?Set TARGET_TOKEN}" "$target_api/document" |
  awk 'tolower($1) == "etag:" {sub(/\r$/, "", $2); print $2}')
test -n "$etag" || exit 1

curl -fsS -X POST "$target_api/store/import" \
  -H "Authorization: Bearer $TARGET_TOKEN" -H "If-Match: $etag" \
  -H 'Content-Type: application/zip' --data-binary @vanillafeatures-store.zip
```

The ZIP limit is 72 MiB. A proxy or web server can impose a lower limit.

The ZIP transfers one active revision. For past revisions, back up the entire store. Back up host settings and credentials through your host's regular backup process. An aggregate JSON export carries definitions but cannot reconstruct area assignments by itself.

## Deploy persistent storage

Use one persistent local volume per store. The volume must support exclusive locks, atomic same-directory rename and flush operations. Use a Linux local filesystem with directory `fsync` and .NET file locking enabled, or local NTFS on Windows. Mount the whole store in containers. Keep it outside static-file roots with write access restricted to the host account or trusted operators. New files use mode `0600` on Unix and inherit directory ACLs on Windows. Managed paths reject symlinks and reparse points. Avoid hard-link aliases, separate mounts within the store, NFS and SMB.

Run one writer for each store. It holds `.writer.lock` for the host lifetime. The lock file can remain after exit. For a read-only Standalone or Primary on a read-only volume, initialize and validate on writable storage first, set `AllowManagementWrite=false`, and use `None` or `Once` with a configured source. `OnStartup` requires write access. An initialized read-only host with `Once` or `None` loads its view at startup without a writer lease. Restart it to load another process's commit. Replicas always need writable local storage.

Linux flushes revision directories and the parent of the pointer before pruning history. Windows flushes file contents and requests write-through same-volume renames. Process termination before the pointer switch preserves the previous revision. After the switch, the new revision is active on restart. Power-loss durability depends on the filesystem and storage honoring flush and rename guarantees. On Windows, directory metadata follows the volume's rename semantics.

## Recover and diagnose

A fresh store or one containing only interrupted staging files can bootstrap automatically. A missing pointer alongside published revisions, a mismatched manifest or a damaged active file requires operator recovery on a Standalone or Primary.

1. Stop hosts using the store and back up the damaged directory privately.
2. Restore from a consistent backup containing `current.json` and its referenced revision. If only exported JSON is available, import it into a separate empty store and point `StoragePath` there. Use per-area exports to reconstruct area assignments.
3. Restart, inspect the active document and area paths, and evaluate a flag in a fresh request.

| Symptom | Check |
| --- | --- |
| A save succeeds but evaluation stays stale | Register the Microsoft runtime after VanillaFeatures. Try a fresh request. Check snapshot scope and which instance handled the request. |
| Startup reports an unmapped mount | Map the built-in API before starting. To disable it in an environment, omit both registration and mapping. |
| Startup reports an invalid import | Check source paths, JSON, global ID uniqueness and storage limits. The last active pointer stays in place. |
| Storage access or writer lock fails | Check permissions and stop other writers to the same store. |
| An authenticated mount asks for a policy | Register the role helper or provide the named policies in the mapping. With a custom UI policy provider, see event 1103. |
| NuGet reports a runtime dependency conflict | Inspect transitive packages with `dotnet list package --include-transitive` and check [compatibility](getting-started.md#compatibility). |

Mutation audit event 1006 includes actor, operation, outcome, old and new ETags, request correlation ID and restore source where applicable. Storage event 1005 records maintenance and reload errors. Endpoint events 1100–1103 cover rejected mutations, transport or storage failures, unexpected errors and UI authorization diagnostics.
