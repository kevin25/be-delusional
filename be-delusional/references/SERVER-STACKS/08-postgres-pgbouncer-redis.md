# PostgreSQL / PgBouncer / Redis

Independent e-commerce optimization prompts for this server stack. Copy commands **into Claude Code**. Targets are stretch goals, never guarantees.

## Plan mode

```text
/be-delusional plan First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on pg_stat_statements, transaction vs session pooling, VACUUM, indexing, slow query plans, Redis evictions, cache correctness and queue patterns. Hard invariants: Preserve transactions, backups, durability and financial records; no destructive SQL. Identify bottlenecks, baseline measurements, the strongest 10x improvement candidates, compatibility risks, approval boundaries, tests and rollback plans. Read-only; do not edit.
```

## Execute mode

```text
/be-delusional execute First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on pg_stat_statements, transaction vs session pooling, VACUUM, indexing, slow query plans, Redis evictions, cache correctness and queue patterns. Hard invariants: Preserve transactions, backups, durability and financial records; no destructive SQL. Implement the highest-impact safe in-scope improvements in independently testable steps. Add regression tests. Benchmark equivalent before/after workloads in an isolated environment. Do not deploy, load-test production, perform destructive migrations or alter live infrastructure without authorization. Report measured outcomes and limits.
```

## Full mode

```text
/be-delusional full For PostgreSQL / PgBouncer / Redis, First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on pg_stat_statements, transaction vs session pooling, VACUUM, indexing, slow query plans, Redis evictions, cache correctness and queue patterns. Hard invariants: Preserve transactions, backups, durability and financial records; no destructive SQL. Apply all six engineering modules: performance, simplification, regression/property tests, invariants, security and reliability, and scalability. Use realistic baselines and isolated tests. Preserve features and customer/payment integrity. Report measured versus projected results and stop at approval boundaries.
```

## Evidence to request

- Current Git revision, workload and hardware; reproducible benchmark commands.
- P50/P95/P99 latency, sustained throughput, CPU/memory, errors and DB/queue pressure where applicable.
- Safety tests for order, inventory, authentication and payment invariants.
- Measured gains, failed experiments, remaining bottlenecks and rollback instructions.
