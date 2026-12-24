# Changelog

Releases of the FinOps Operator, newest first. Each entry summarises what changed for someone running or configuring the operator; the chart and the operator image share a version.

## v0.2.x

### v0.2.1

_**December 11, 2026**_

Ships FinOps Gateway v0.1.11. Upgrade the operator and the gateway together, since older gateways read allocation columns that this release removes.

#### Features

- PriceBooks are versioned. Editing a PriceBook or switching the active one records a new version, and each hour is priced by the version that was active at its start, so a rate change no longer reprices hours that were collected but not yet finalised. See [PriceBook](concepts/pricebook.md).
- A Subscription can declare the quantity of a meter instead of having it measured, for resources sold by size such as a VM disk. `usageSources: [{declared: {meter: pvGbHour, value: 80}}]` bills 80 GiB for every active hour at the PriceBook rate and the Offering's margin. `cpuHour`, `gpuHour`, `ramGbHour` and `pvGbHour` can be declared. The value is in the meter's own unit, so `80Gi` is rejected, and the set of declared meters cannot change after creation, only their values.
- Subscription charge collection runs are now recorded on the CostJob status. Before, only allocation runs were, so a subscription CostJob showed an empty last status even while its Jobs succeeded.

#### Enhancements

- Allocation labels, annotations and namespace labels are stored once per distinct set rather than copied onto every hourly row, where they made up most of each row's size. The upgrade migration rewrites `provider_allocations` and can take a while on a large table, so the manager now has a one-hour startup probe to keep it from being restarted mid-migration. `tenant` is now read from the namespace's `stakater.com/tenant` label only.

#### Bug Fixes

- PV and network usage is billed in full for allocation rows shorter than an hour, such as short-lived pods, restarts and Jobs. Before, it was scaled down as though every row lasted the whole hour. Hours already finalised are not recomputed.
- The hour in which a Subscription activates or deactivates is billed from OpenCost usage for the active part of that hour only. Before, the whole hour's average was used, so usage from outside the Subscription's active span leaked into its charge. If OpenCost cannot answer, the stored hour is used as before.
- Hours older than the 744-hour catch-up cap are no longer dropped silently. The collection job logs the dropped range and emits a `ChargeCatchUpCapped` warning event on the Subscription. Idle hours now advance the watermark, hours whose OpenCost fetch failed are retried instead of sealed, and a deactivated Subscription stops producing charges while still billing its last fee period.
- The cost job prices each hour with the active PriceBook rather than the first one listed, and scopes rows to the real cluster ID.
- Databases first created by v0.1.1 or v0.1.2 get the missing `content_hash` column. Without it every collection run failed with `offering or subscription not found in versioned mirror`. Restart the manager after upgrading so every Offering and Subscription is mirrored right away.
- Fixed a Subscription validation rule that used `namespace`, a reserved word in CEL, without escaping it.

#### Changes to behaviour

- `spec.lifecycle.targetRef` on Subscription is deprecated and ignored. It was never fully wired: nothing reconciled a Subscription when its target changed, so deactivation on target deletion only happened by chance. The field is still accepted so existing manifests stay valid, and will be removed in a future API version. A Subscription the old gate was holding at `TargetNotFound` activates on its next reconcile and starts billing; one it had already deactivated stays deactivated.

### v0.2.0

_**October 7, 2026**_

Ships FinOps Gateway v0.1.7.

#### Features

- Usage sources accept a `labelSelector`, which matches resources by their labels with standard Kubernetes selector semantics. Each source must set at least one of `resourceType`, `name`, `namespace` or `labelSelector`.
- `Offering.spec.compatibility.requiredOfferings` is enforced. A Subscription to such an Offering activates only while each required offering is actively subscribed elsewhere in the same Subscription family, meaning the tree sharing its root, excluding the Subscription's own descendants. Until then it waits with reason `CompatibilityRequirementNotMet`, and an active Subscription that loses that coverage is deactivated. See [Compatibility and hierarchy](concepts/compatibility-and-hierarchy.md).

#### Bug Fixes

- A Subscription being deleted is now charged for its remaining hours and final fee, and its finalizer is released. Before, every deleting Subscription failed with `not found in versioned mirror` and stayed stuck in deletion.
- An Offering whose subscription fee `period` cannot be parsed is marked not ready with reason `InvalidSubscriptionFeePeriod`, and the collection job skips its Subscriptions with an error. Before, the period silently fell back to 1. A period of zero is rejected at admission.

#### Changes to behaviour

- `valuationMode: percent` is removed from PriceBook, so creating one is rejected at admission. The mode never priced anything. PriceBooks already stored with it stay ignored for pricing.
- `namespace` is required on every object reference: `offeringRef`, `parent.subscriptionRef` and `requiredOfferings` entries. A reference is never resolved against the referrer's own namespace.

## v0.1.x

### v0.1.7

_**September 14, 2026**_

Ships FinOps Gateway v0.1.6. No operator change.

### v0.1.6

_**September 14, 2026**_

#### Enhancements

- The `CostJob` and `SubscriptionChargeCollection` intervals now default to `1h` rather than `1m`, which is a realistic cadence for collection rather than one meant for a demo.
- The chart exposes `costJob.resources` and `costJob.sharding`.

### v0.1.5

_**September 2, 2026**_

#### Features

- `CostJob.spec.sharding` splits the hourly allocation query into namespace-filtered batches run in parallel, which is intended for clusters where the single cluster-wide request times out. It is opt-in, and leaving it unset preserves the existing behaviour. See [CostJob](concepts/costjob.md#sharding-the-allocation-query).
- `CostJob.spec.resources` sets the collection container's requests and limits, which previously lived only in the operator image and so could not be changed without rebuilding it. It replaces the defaults rather than merging with them, so a requests-only spec leaves the container without a memory limit.
- `Offering.status.resolvedPricing.subscriptionFee.period` now always carries an explicit unit suffix, so a reader no longer has to fetch `tickAlignment` to learn whether `1` means an hour, a day or a month. The spec accepts both the bare and the suffixed form, since Offering specs are immutable and existing ones cannot be migrated, and a suffix belonging to a different alignment is rejected at admission rather than misread.

#### Bug Fixes

- Fixed the collection job discarding the environment variables declared in its own job template. The one that mattered is `SCHEDULED_TIMESTAMP`, which the operator cannot supply any other way, and without it a retried run collected the current window instead of the window it was retrying. `HOURS_LOOKBACK`, `CLUSTER_ID` and the OpenCost tuning values were falling back to built-in defaults for the same reason.

#### Enhancements

- Seed data tooling gained subscription-aware backfill, with pre-flight checks and a verification runbook.

### v0.1.4

_**August 10, 2026**_

#### Enhancements

- Collection runs no longer maintain the `mv_provider_allocations_summary` materialised view. It had no readers left and was rebuilt on every tick, which meant a full re-scan and re-aggregate of `provider_allocations` growing with retained history. Nothing read from it, so no report changes.
- Dependency and security updates, including the PostgreSQL driver `pgx` at v5.9.2.

#### Changes to behaviour

- `CostJob.spec.databaseViewsRefreshTimeout` now bounds nothing. It is kept on the type so existing objects still apply, and setting it is accepted and changes no behaviour.

### v0.1.3

_**July 13, 2026**_

The release that made the cost data durable and the pricing metered.

#### Features

- Offerings and Subscriptions are mirrored into PostgreSQL as versioned rows, so a spec that existed when a charge was written can still be read back afterwards.
- Hourly subscription charges are persisted rather than only computed, and `Subscription.status.costs` is loaded from those stored rows instead of being recalculated on every run. The `CostsResolved` condition records which of the two paths produced the figures.
- Metered pricing, through `usageSources` on a Subscription paired with `resourcePricing` on its Offering, with resolved per-meter pricing published on the Offering's status. Meters for CPU, GPU, RAM, persistent volume, and network transfer ship with it, so a Subscription can bill measured consumption as well as a recurring fee.

### v0.1.2

_**April 23, 2026**_

#### Features

- An Offering now publishes its resolved pricing on `status.resolvedPricing`, so what a subscriber will be charged is readable from the object rather than inferred from the spec and the active PriceBook together.

#### Bug Fixes

- The `Ready` and `PricingResolved` conditions on an Offering now agree with each other.

### v0.1.1

_**April 13, 2026**_

#### Features

- Offerings and Subscriptions each gained a reconciler and a validating admission webhook, which is the point at which a Subscription starts activating against an Offering, and cycles in a requirement graph are refused at admission.
- The first `SubscriptionChargeCollection` implementation, populating each Subscription's status from the charges it computed.
- Database schema for subscriptions, offerings, and subscription costs.

### v0.1.0

_**February 23, 2026**_

The first release. It shipped enough to collect allocation data from OpenCost and price it, but not yet to bill a subscriber.

#### Features

- Three kinds: `CostJob`, `PriceBook`, and `FinOpsProvider`.
- A `CostJob` takes a configurable interval, and the chart can create a default `PriceBook` for a cluster to start from.
- PostgreSQL, Prometheus, and OpenCost each read their credentials from their own Secret rather than sharing one.
- Collection runs handle interruption. A run that is cut off does not lose the hours it had already written, and the next run resumes from where the last one stopped rather than starting over.

## Related

- [Uninstalling](getting-started/uninstalling.md) for the order to remove a release in, which matters more than the version you are removing.
- [Configuration reference](reference/configuration.md) for the chart values and environment variables each version reads.
