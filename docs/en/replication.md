# Primary and Replica operation

[Documentation](index.md)

A **Primary** accepts changes to flags, imports and restores. Each **Replica** polls the Primary for the complete active revision and evaluates flags from its own local store. Replicas offer reads, validation and exports through management. Mutation requests return 403. A single-instance deployment can use the default **Standalone** role.

```mermaid
flowchart LR
    Operator -->|Edits, imports, restores| Primary
    Primary --> PrimaryStore[(Primary revision store)]
    Replica -->|Authenticated conditional GET| Primary
    Replica --> ReplicaStore[(Replica revision store)]
    ReplicaStore -->|Local evaluation| App[Application requests]
```

## Run the pair locally

1. Start the [Primary example](examples/primary.md). Create and enable `NewDashboard` in its editor.
2. Start the [Replica example](examples/replica.md) in a second terminal and provide the Primary snapshot token. The apps use separate project directories and stores.
3. Change the flag on the Primary. The Replica's editor and runtime show the updated value after the next successful check. Stop the Primary to see the Replica continue evaluating its local revision. Restart the Primary to let polling recover.

## Settings

Set these under `VanillaFeatures:Replication` in app settings. For example, use `VanillaFeatures__Replication__Role=Replica` to set the role through the environment. Restart after changing settings. When shared code registers an import source with `Once` or `OnStartup`, set `VanillaFeatures__ImportMode=None` on each Replica.

| Key | Default | Scope and purpose |
| --- | --- | --- |
| `Role` | `Standalone` | `Standalone`, `Primary` or `Replica`. |
| `PrimaryUrl` | Required on Replica | Absolute HTTP(S) base URL. A base path is supported. Exclude credentials, query and fragment. |
| `SnapshotPath` | `/featureflags/api/replication/snapshot` | Replica. Set the literal path for a different mount, with a leading slash and no trailing slash. Include any external path base in either the URL or the path. |
| `ReplicaId` | Hostname plus random 12-character hex suffix | Replica. Set a unique stable ID of 1–128 ASCII letters, digits, dots, underscores or hyphens. |
| `PollingInterval` | `00:00:05` | Replica. Delay after a successful check and base for retry delays. |
| `RequestTimeout` | `00:00:10` | Replica. Per-request limit, including snapshot download. |
| `InitialSynchronizationTimeout` | `00:00:30` | Replica. Deadline to obtain an active revision when the store has no valid one. |
| `RetainedRevisions` | 2 | Replica. Keep 1–100 local revisions, including the active one. |
| `AuthorizationPolicy` | Host default authorization policy | Primary. Snapshot policy. Parent-group policies still apply. |
| `MaxArchiveBytes` | 75,497,472 bytes (72 MiB) | Primary and Replica. Range 1,024–75,497,472 bytes. The document and revision limits also apply. |

Time spans accept 10 milliseconds through one day.

## Snapshot access

The Primary maps `GET /featureflags/api/replication/snapshot`. This route uses a separate replication policy. The snapshot route requires an authenticated principal even with anonymous management. Give the Replica identity a dedicated named policy when you need to restrict access by scheme, role or scope.

On the Replica, customize the named HTTP client after `AddVanillaFeaturesAsync`. The client name is `VanillaFeaturesServiceExtensions.ReplicationHttpClientName` (`VanillaFeatures.Replication`). Register a delegating handler to acquire or refresh a service access token, or use a host authentication mechanism such as mTLS. If you replace the primary HTTP handler, preserve disabled redirects and cookies, and retain server certificate validation. Use HTTPS and a secret store for deployed credentials. The local example uses a one-off development token over loopback HTTP.

A request sends the Replica ID in `X-VanillaFeatures-Replica-Id`. The authenticated Primary management page lists the most recent successful snapshot request (200 or 304) per ID, with up to 256 contacts kept in memory for 15 minutes. A restart clears the list. Treat the ID as an operational label. For proof of activation, check the Replica's own status.

![Primary page showing recent requests from two example Replicas](../assets/primary.png)

## Startup and outages

A Replica with a valid local revision starts using it and checks the Primary in the background. A fresh or damaged store must successfully synchronize during host startup. If the deadline expires, the host fails startup. Read feature configuration after the host has started.

When a check fails, a Replica with a valid revision continues evaluating that revision and retries with capped exponential backoff and jitter. An intact store also supports restart during a Primary outage. The **Replica** page shows its active revision, last successful check and last activation. A successful check may leave the revision unchanged. After restart, the check time starts from persisted activation time until a new check succeeds.

![Replica page showing synchronization and activation times](../assets/replica.png)

Add these calls to your app for a health check.

```csharp
builder.Services.AddHealthChecks().AddVanillaFeaturesHealthCheck();

var app = builder.Build();
app.MapHealthChecks("/health");
```

The check reports `Unhealthy` with no valid local revision and `Degraded` if synchronization fails while a valid revision remains available. ASP.NET Core returns HTTP 200 for `Degraded` by default.

## Storage, compatibility and promotion

Mount a persistent writable [local store](storage-and-revisions.md#deploy-persistent-storage) per instance. Do not share a volume between Primary and Replica. Use a stable Primary-only service address for snapshot traffic and direct management writes to the Primary. Budget space on Replicas for retained revisions, one unpacked revision and a ZIP download. The Primary creates temporary snapshot files in its system temp directory and allows four concurrent snapshot transfers. Replicas retry when slots are busy.

Snapshot protocol version 1 sends a ZIP containing the active manifest and feature files, including nested and empty area paths. A weak ETag identifies the revision and manifest checksum. Conditional requests can receive 304. Replicas validate and activate each received revision locally. The Primary's history is outside the snapshot. Replicas retain up to `RetainedRevisions` locally and hide management history while serving in that role.

Different package versions can interoperate with compatible protocol, revision format and validation limits. During an upgrade from versions that count the full relative filename toward the path limit, keep relative filenames within 768 characters until all Replicas are upgraded. An incompatible snapshot leaves any already-active local state available. Instances can temporarily serve different valid revisions. The local switch is atomic on each instance.

For promotion, fence or stop the former Primary first. Stop the Replica, change its role to `Primary`, remove Replica-only settings and restart with the same store and `ImportMode=None`. Configure its snapshot authorization and update other Replicas' Primary URL as needed. Promotion can recover local history whose ancestry is present on that Replica. Recent changes that never reached it may be lost. Promotion is an operator action.
