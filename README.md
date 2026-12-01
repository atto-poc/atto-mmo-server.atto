# atto-mmo-server.atto

Authoritative multiplayer world with actor-owned regions and entities, tick scheduling, persistence and reconnect.

## Proof of concept

Move a player across regions under simulated lag and reconnect to the same authoritative state.

## Related proposals

This project covers the scope proposed under `atto-multiplayer-game.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Move simulated players between zones and publish scoped updates.

### Architecture
- world shard
- player actors
- interest index
- message adapter

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Single shard ownership per epoch; bounded fan-out.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** World shard actor, entity registry, interest index, session adapter. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Use local synthetic clients; fixed-tick world simulation, spatial grid for interest management, bounded outgoing updates, stable entity IDs and shard epochs.

### Executable acceptance workload
Simulate 100 clients crossing shard boundary, disconnect and reconnect, compare ownership and visible entity set to oracle.

### Formal obligations
Unique active entity owner, no cross-session leakage and bounded queues. Document bounds, assumptions and counterexamples.

### Benchmark
Tick latency, concurrent clients, update bandwidth and memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
