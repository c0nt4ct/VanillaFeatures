# Feature editor

[Documentation](index.md)

The overview shows the configured switch state, filter count and variant count. Search, filter and sort across the feature list. Choose **Create feature** to enter a definition directly or use the setup assistant. The editor keeps a draft until you select **Save changes**. The summary describes the draft. Your application's Microsoft.FeatureManagement runtime evaluates the resulting flag.

| Tab | What you configure |
| --- | --- |
| General | Feature ID, description and configured switch. The ID is fixed after creation. |
| Conditions | Percentage, time windows, recurrence, targeting, custom-filter parameters and Any/All matching. |
| Variants | Named variants, typed values and optional switch overrides. |
| Allocation | Default variants, user/group assignments, percentile ranges and a seed. |
| Advanced | Telemetry and full feature JSON. |

![Editor showing a rollout condition and its behavior summary](../assets/conditions.png)

A temporary pause is available for flags with empty conditions or an existing pause. The editor builds a pair of TimeWindow filters under `Any` to match before and after the pause. Register the time filter in the app to evaluate this rule. A disabled global switch always takes precedence. An imported empty `All` list follows the global switch with the supported Microsoft JSON runtime.

For variants, use unique names ignoring case and refer to them by exact name in allocations. Overlapping percentile ranges use the first matching rule. Unmatched evaluations use the configured default. A variant can override the evaluated state while the global switch is enabled.

![Allocation editor with the rollout split between two variants](../assets/allocation.png)

Use [areas](multi-file.md) to organize features or inspect the underlying JSON. If someone saves a newer revision first, the editor keeps your draft and can compare it against the current revision. Use [History](storage-and-revisions.md#restore-a-revision) to inspect or restore older state. The user menu controls language and appearance. Its displayed name comes from the read-policy identity. The audit actor comes from the configured `ActorClaimType`.
