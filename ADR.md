
# Architecture Decision Records

This directory captures architectural decisions as Nygard-format records. Each ADR is a short document describing one significant decision: the context that motivated it, the decision itself, the alternatives that were rejected, and the consequences (positive, negative, and the risks that come with them).

ADRs are the durable record of the *why* behind the code. They live alongside the source so future contributors can read them without context-switching to a separate doc system.

## Lifecycle

```
proposed → accepted → [deprecated | superseded by ADR-NNNN]
```

- **proposed** — under discussion; the matching code may not be merged yet. The PR that introduces the ADR is the review surface.
- **accepted** — in effect and being followed. Flipped from `proposed` once the matching contract / implementation lands.
- **deprecated** — no longer relevant (e.g. the feature was removed). Kept for historical record.
- **superseded** — a newer ADR replaces this one. The replacement link is mandatory.

## Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](ADR-0001-persistence-as-pluggable-log-snapshot) | Persistence as pluggable log+snapshot+LSN | accepted | 2026-05-03 |
| [0002](ADR-0002-source-sink-contract) | Source/Sink contract with BootMode trichotomy | accepted | 2026-05-03 |
| [0003](ADR-0003-mutation-feed-and-fsync) | Mutation feed: group commit + fsync policy | accepted | 2026-05-03 |
| [0004](ADR-0004-command-namespacing) | Persistence command namespacing | proposed | 2026-05-03 |
| [0005](ADR-0005-snapshot-wire-and-file-format) | Snapshot wire and file format | accepted | 2026-05-03 |
| [0006](ADR-0006-builtin-vs-third-party-transport) | Built-in vs third-party plugin transport | accepted | 2026-05-03 |
| [0007](ADR-0007-embedded-persistence-plugin-self-config) | Embedded persistence plugins self-configure via viper | superseded by ADR-0008 | 2026-05-04 |
| [0008](ADR-0008-plugin-config-and-reload-contract) | Plugin config and reload contract is library-agnostic | accepted | 2026-05-04 |
| [0009](ADR-0009-rename-evaluator-to-pipeline) | Rename evaluator to pipeline | proposed | 2026-05-19 |
| [0010](ADR-0010-direct-shard-mutex-dispatch) | Replace channel dispatch with direct shard mutex | proposed | 2026-05-19 |
| [0011](ADR-0011-default-256-shards) | Increase default shard count to 256 | accepted | 2026-05-19 |
| [0012](ADR-0012-read-lock-dispatch) | Read-lock dispatch for read-only commands | accepted | 2026-05-19 |
| [0013](ADR-0013-pipeline-batch-coalescing) | Pipeline batch coalescing | accepted | 2026-05-19 |
| [0014](ADR-0014-pipelined-performance-limits) | Pipelined performance limits audit | accepted | 2026-05-19 |
| [0015](ADR-0015-mset-allocation-reduction) | MSET allocation reduction | accepted | 2026-05-19 |
| [0016](ADR-0016-aof-wire-and-file-format) | AOF wire and file format | accepted | 2026-05-21 |
| [0017](ADR-0017-mutation-replay-execution-path) | Mutation replay execution path | accepted | 2026-05-21 |
| [0018](ADR-0018-plugin-config-autonomy) | Plugin config autonomy (BindEnv + MergeFile) | proposed | 2026-05-24 |
| [0019](ADR-0019-unified-plugin-config-delivery) | Unified plugin config delivery | proposed | 2026-05-25 |
| [0020](ADR-0020-client-push-via-gcpc) | Client Push via GCPC | accepted | 2026-05-26 |
| [0021](ADR-0021-commons-package-layer) | Introduce commons/ Package Layer | accepted | 2026-05-26 |
| [0022](ADR-0022-modular-performance-budget) | Modular Performance Budget | accepted | 2026-05-28 |
| [0023](ADR-0023-lifecycle-otlp-and-runtime-instrumentation) | Lifecycle OTLP and Runtime Instrumentation Split | accepted | 2026-05-28 |
| [0024](ADR-0024-async-event-delivery-and-command-reaction-points) | Async Event Delivery and Command Reaction Points | proposed | 2026-05-29 |
| [0025](ADR-0025-connection-evaluators-and-connection-events) | Connection Evaluators and Connection Events | proposed | 2026-05-29 |
| [0026](ADR-0026-event-traffic-classes-and-backpressure) | Event Traffic Classes and Backpressure | proposed | 2026-05-29 |
| [0027](ADR-0027-event-replay-cursors-and-gaps) | Event Replay, Cursors, and Gaps | proposed | 2026-05-29 |
| [0028](ADR-0028-operation-observability-and-log-records) | Operation Observability and Log Records | proposed | 2026-05-30 |
| [0029](ADR-0029-operationtracker-sidecar-low-overhead-telemetry) | OperationTracker Sidecar for Low-Overhead Telemetry | accepted | 2026-06-01 |
| [0030](ADR-0030-gcpc-v1-observability-context-contract) | GCPC v1 Observability Context Contract | proposed | 2026-06-01 |
| [0031](ADR-0031-operation-identity-export-contract) | Operation Identity Export Contract | proposed | 2026-06-01 |
| [0032](ADR-0032-telemetry-context-version-ownership) | Telemetry Context Version Ownership | accepted | 2026-06-01 |
| [0033](ADR-0033-common-operationtracker-sharding-contract) | Common OperationTracker Sharding Contract | accepted | 2026-06-01 |
| [0034](ADR-0034-zero-allocation-operation-telemetry-storage) | Zero-Allocation Operation Telemetry Storage | proposed | 2026-06-03 |
| [0035](ADR-0035-no-sink-fast-path-decision) | No-sink fast-path decision — always-on telemetry with measured fallback | accepted | 2026-06-05 |
| [0036](ADR-0036-batch-level-pipelined-operation-telemetry) | Batch-Level Pipelined Operation Telemetry | proposed | 2026-06-09 |
| [0037](ADR-0037-telemetry-tmpfs-shared-memory-ipc) | Telemetry tmpfs Shared-Memory IPC Architecture | proposed | 2026-06-24 |

## Writing a new ADR

1. Copy `template.md` to `NNNN-decision-title.md` (next available number, kebab-case slug)
2. Fill in every section of the template — empty sections defeat the purpose
3. Add an entry to the index above
4. Open a PR — the PR review is where `proposed` ADRs get challenged
5. Flip to `accepted` once the matching code merges (separate commit, often in the same PR as the implementation)

## When to write one

| Worth recording | Not worth recording |
|---|---|
| Choice of database, transport, framework | Variable naming, formatting |
| Architecture pattern (microkernel, layered, event-driven) | Function refactor scope |
| API shape (REST vs gRPC, command namespacing) | Local optimizations |
| Auth strategy, encryption approach | Test framework choice (unless thesis-relevant) |
| Persistence model, data layout | Build-tool flag |

If the decision will outlive the people who made it and shapes how future code gets written, it belongs here.
