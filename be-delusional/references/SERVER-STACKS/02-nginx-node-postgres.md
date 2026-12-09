# Nginx + Node.js + PostgreSQL

Independent e-commerce optimization prompts for this server stack. Copy commands **into Claude Code**. Targets are stretch goals, never guarantees.

## Plan mode

```text
/be-delusional plan First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on event-loop delay, proxy buffering, keep-alive, upstream failures, query plans, connection pooling, PgBouncer and Redis if actually present. Hard invariants: Preserve cookie/security headers, websocket/SSE where used and payment endpoints; do not increase DB connections blindly. Identify bottlenecks, baseline measurements, the strongest 10x improvement candidates, compatibility risks, approval boundaries, tests and rollback plans. Read-only; do not edit.
```

## Execute mode

```text
/be-delusional execute First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on event-loop delay, proxy buffering, keep-alive, upstream failures, query plans, connection pooling, PgBouncer and Redis if actually present. Hard invariants: Preserve cookie/security headers, websocket/SSE where used and payment endpoints; do not increase DB connections blindly. Implement the highest-impact safe in-scope improvements in independently testable steps. Add regression tests. Benchmark equivalent before/after workloads in an isolated environment. Do not deploy, load-test production, perform destructive migrations or alter live infrastructure without authorization. Report measured outcomes and limits.
```

## Full mode

```text
/be-delusional full For Nginx + Node.js + PostgreSQL, First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on event-loop delay, proxy buffering, keep-alive, upstream failures, query plans, connection pooling, PgBouncer and Redis if actually present. Hard invariants: Preserve cookie/security headers, websocket/SSE where used and payment endpoints; do not increase DB connections blindly. Apply all six engineering modules: performance, simplification, regression/property tests, invariants, security and reliability, and scalability. Use realistic baselines and isolated tests. Preserve features and customer/payment integrity. Report measured versus projected results and stop at approval boundaries.
```

## Evidence to request

- Current Git revision, workload and hardware; reproducible benchmark commands.
- P50/P95/P99 latency, sustained throughput, CPU/memory, errors and DB/queue pressure where applicable.
- Safety tests for order, inventory, authentication and payment invariants.
- Measured gains, failed experiments, remaining bottlenecks and rollback instructions.
