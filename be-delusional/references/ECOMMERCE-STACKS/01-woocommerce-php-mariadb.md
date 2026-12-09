# WooCommerce / PHP / MySQL or MariaDB

Independent e-commerce optimization prompts for this application stack. Copy commands **into Claude Code**. Targets are stretch goals, never guarantees.

## Plan mode

```text
/be-delusional plan First detect the actual application stack technologies, versions, deployment model, repository configuration and available test environment. Focus on WordPress hooks, WooCommerce HPOS, Action Scheduler, PHP-FPM, slow SQL, object caching, product variations, checkout, taxes, shipping, coupon rules and payment webhooks. Hard invariants: Do not cache carts or checkout, modify order/payment semantics, or assume PostgreSQL, Node.js or Rust internals. Identify bottlenecks, baseline measurements, the strongest 10x improvement candidates, compatibility risks, approval boundaries, tests and rollback plans. Read-only; do not edit.
```

## Execute mode

```text
/be-delusional execute First detect the actual application stack technologies, versions, deployment model, repository configuration and available test environment. Focus on WordPress hooks, WooCommerce HPOS, Action Scheduler, PHP-FPM, slow SQL, object caching, product variations, checkout, taxes, shipping, coupon rules and payment webhooks. Hard invariants: Do not cache carts or checkout, modify order/payment semantics, or assume PostgreSQL, Node.js or Rust internals. Implement the highest-impact safe in-scope improvements in independently testable steps. Add regression tests. Benchmark equivalent before/after workloads in an isolated environment. Do not deploy, load-test production, perform destructive migrations or alter live infrastructure without authorization. Report measured outcomes and limits.
```

## Full mode

```text
/be-delusional full For WooCommerce / PHP / MySQL or MariaDB, First detect the actual application stack technologies, versions, deployment model, repository configuration and available test environment. Focus on WordPress hooks, WooCommerce HPOS, Action Scheduler, PHP-FPM, slow SQL, object caching, product variations, checkout, taxes, shipping, coupon rules and payment webhooks. Hard invariants: Do not cache carts or checkout, modify order/payment semantics, or assume PostgreSQL, Node.js or Rust internals. Apply all six engineering modules: performance, simplification, regression/property tests, invariants, security and reliability, and scalability. Use realistic baselines and isolated tests. Preserve features and customer/payment integrity. Report measured versus projected results and stop at approval boundaries.
```

## Evidence to request

- Current Git revision, workload and hardware; reproducible benchmark commands.
- P50/P95/P99 latency, sustained throughput, CPU/memory, errors and DB/queue pressure where applicable.
- Safety tests for order, inventory, authentication and payment invariants.
- Measured gains, failed experiments, remaining bottlenecks and rollback instructions.
