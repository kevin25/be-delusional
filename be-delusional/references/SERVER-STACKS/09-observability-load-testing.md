# Observability / OpenTelemetry / Prometheus / k6

Independent e-commerce optimization prompts for this server stack. Copy commands **into Claude Code**. Targets are stretch goals, never guarantees.

## Plan mode

```text
/be-delusional plan First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on traces, request/queue SLIs, reproducible representative load tests, P50/P95/P99, error budgets and cost per successful checkout. Hard invariants: No stress testing of production/third-party services; exclude private customer/card data from telemetry. Identify bottlenecks, baseline measurements, the strongest 10x improvement candidates, compatibility risks, approval boundaries, tests and rollback plans. Read-only; do not edit.
```

## Execute mode

```text
/be-delusional execute First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on traces, request/queue SLIs, reproducible representative load tests, P50/P95/P99, error budgets and cost per successful checkout. Hard invariants: No stress testing of production/third-party services; exclude private customer/card data from telemetry. Implement the highest-impact safe in-scope improvements in independently testable steps. Add regression tests. Benchmark equivalent before/after workloads in an isolated environment. Do not deploy, load-test production, perform destructive migrations or alter live infrastructure without authorization. Report measured outcomes and limits.
```

## Full mode

```text
/be-delusional full For Observability / OpenTelemetry / Prometheus / k6, First detect the actual server stack technologies, versions, deployment model, repository configuration and available test environment. Focus on traces, request/queue SLIs, reproducible representative load tests, P50/P95/P99, error budgets and cost per successful checkout. Hard invariants: No stress testing of production/third-party services; exclude private customer/card data from telemetry. Apply all six engineering modules: performance, simplification, regression/property tests, invariants, security and reliability, and scalability. Use realistic baselines and isolated tests. Preserve features and customer/payment integrity. Report measured versus projected results and stop at approval boundaries.
```

## Evidence to request

- Current Git revision, workload and hardware; reproducible benchmark commands.
- P50/P95/P99 latency, sustained throughput, CPU/memory, errors and DB/queue pressure where applicable.
- Safety tests for order, inventory, authentication and payment invariants.
- Measured gains, failed experiments, remaining bottlenecks and rollback instructions.
