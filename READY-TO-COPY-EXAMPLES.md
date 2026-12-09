# Ready-to-copy examples — Be Delusional v2

This companion guide retains all **13 original README examples**, adds **12 e-commerce examples**, and preserves the **six-module plan/execute prompts**. Paste the commands into Claude Code, not your operating-system shell.

## Original README examples (preserved)

### 1. Rust application optimization

```text
/be-delusional full Focus on Rust performance, memory efficiency, concurrency, binary size, and Apple Silicon and Intel compatibility. Preserve features and support for both architectures. Establish baselines and prove improvements with reproducible tests and benchmarks.
```

Inspect allocations, hot paths, async/threading, I/O, binary size and platform-specific differences. Verify architecture-specific builds when toolchains or test hardware are available; report any unverified platforms.

### 2. E-commerce platform optimization

```text
/be-delusional full Focus on database queries, checkout performance, caching, API latency, payment security and high concurrency. Preserve customer data, checkout behavior, payment integrity and production compatibility. Measure P50/P95/P99 latency and database load.
```

### 3. Security and reliability

```text
/be-delusional execute Audit and fix security vulnerabilities, race conditions, memory leaks, data integrity issues and failure recovery. Add regression tests for confirmed problems. Do not run destructive operations or change production infrastructure without approval.
```

### 4. Continuous codebase improvement

```text
/be-delusional full Challenge every existing architectural decision. Continue improving until further changes are not justified by measurable evidence. Preserve behavior, document tradeoffs, and stop at explicit approval boundaries.
```

### 5. WordPress / WooCommerce

```text
/be-delusional plan Analyze WordPress/WooCommerce application performance: PHP execution, database indexes, slow queries, background jobs, caching, plugin interactions and checkout. Propose a benchmark-driven plan without modifying production.
```

### 6. Next.js and backend APIs

```text
/be-delusional execute Optimize server-side rendering, API latency, duplicated fetches, database access and memory usage. Preserve SEO, routing, authentication and response contracts. Compare representative production-like workloads locally.
```

### 7. Desktop apps

```text
/be-delusional execute Investigate startup speed, scrolling responsiveness, background scan performance, memory growth, large-file handling and cancellation. Keep the desktop interface responsive and preserve platform compatibility.
```

### 8. Historical bug elimination

```text
/be-delusional execute Review accessible Git history and existing tests. Turn each discoverable historical bug into a regression test, and use property-based tests when suitable. Produce a bug-to-test traceability report.
```

### 9. Remove unnecessary complexity

```text
/be-delusional execute Simplify redundant abstractions, dead code and duplicate implementations. Target a meaningful reduction in handwritten production code while preserving readability, public APIs and all existing functionality. Report before-and-after LOC using identical counting rules.
```

### 10. Invariants and correctness

```text
/be-delusional execute Discover implicit invariants in authentication, financial calculations, concurrency and persistent state. Prove them where practical or find counterexamples, and clearly distinguish formal proof from test evidence.
```

### 11. Extreme scalability — up to 100× sustainable workload

Use this when your goal is to improve verified capacity and reliability under increasing load.

```text
/be-delusional execute Redesign and optimize this system to support up to 100x its current measured workload where technically achievable. Establish reproducible baseline capacity first. Analyze concurrent connections, throughput, P50/P95/P99 latency, database pools, caching, CPU, memory, queue backpressure, horizontal/vertical scaling and infrastructure cost. Identify and implement high-impact changes, then run bounded load, spike and failure-recovery tests in an authorized isolated environment. Preserve correctness, security, data integrity, compatibility and existing features. Report actual sustained throughput, verified gains, remaining bottlenecks, cost per successful request and unverified claims. Never stress production or third-party infrastructure without explicit authorization.
```

### 12. High-concurrency e-commerce scalability

```text
/be-delusional execute Evaluate whether this e-commerce application can sustainably handle up to 100,000 concurrent connections without compromising correctness. Baseline the current system, then investigate checkout throughput, database contention, connection pooling, inventory consistency, payment idempotency, caching, queues, backpressure and graceful degradation. Run isolated, synthetic-data load tests within authorized infrastructure limits. Report maximum verified concurrency, requests per second, P95/P99 latency, error rate, infrastructure cost and any bottleneck or assumption that prevents reaching the target. Do not access production payments or load-test live systems without approval.
```

### 13. Extreme Rust backend scalability

```text
/be-delusional execute Optimize this Rust backend for sustainable concurrency and throughput. Baseline realistic workloads, then investigate Tokio task scheduling, async I/O, lock contention, allocations, connection pooling, backpressure, cancellation, CPU utilization and memory per connection. Compare architectural alternatives using reproducible bounded benchmarks and isolated load tests. Preserve memory safety, correctness, API behavior and error handling. Report measured throughput, P99 latency, memory per connection, maximum stable concurrency, actual improvements and remaining constraints. Never represent projections as measured capacity.
```

## Additional e-commerce examples

#### 14. WooCommerce checkout and database optimization

```text
/be-delusional execute Profile and optimize WooCommerce checkout and order creation on an isolated staging environment. Inspect HPOS order queries, indexes, PHP execution, plugins, object-cache behavior, cart fragments and Action Scheduler. Preserve tax, coupon, inventory, payment and order-status correctness. Measure checkout P50/P95/P99 latency, database query counts, CPU and memory before and after. Do not change production.
```

#### 15. Payment reliability and idempotency

```text
/be-delusional execute Audit checkout payment flows for Stripe, PayPal and asynchronous webhooks. Prevent duplicate charges, duplicate orders, lost acknowledgments and unsafe retries by verifying idempotency, transaction boundaries and state transitions. Build regression tests for delayed, duplicated, reordered and missing callbacks. Use provider test modes and synthetic payments only.
```

#### 16. Peak-season traffic and capacity planning

```text
/be-delusional plan Determine the verified sustainable order throughput and concurrent shopper capacity for a Q4 e-commerce promotion. Model browsing, add-to-cart, checkout and webhook workloads separately. Identify database, PHP worker, Redis, CDN and queue saturation, define error-rate and P99 latency budgets, and propose authorized staging-only load tests with infrastructure-cost estimates.
```

#### 17. Product catalog and variation scalability

```text
/be-delusional execute Optimize product listing, search, filters and variation loading for a large WooCommerce POD catalog. Profile metadata queries, variation expansion, taxonomy joins, image requests, pagination and cache invalidation. Preserve accurate prices, availability and personalization options. Verify representative product and category page timings before and after.
```

#### 18. Caching and CDN correctness

```text
/be-delusional execute Audit WordPress/WooCommerce full-page caching, Redis object caching, CDN behavior and cache invalidation. Speed up anonymous catalog traffic without caching or leaking carts, checkout sessions, account pages, personalized previews or private data. Add tests for logged-in/logged-out users and cache purges. Benchmark cache hit ratios, origin load and tail latency.
```

#### 19. Order fulfillment and background workers

```text
/be-delusional execute Improve e-commerce background processing for order imports, production jobs, tracking updates, email, inventory sync and webhooks. Inspect Action Scheduler or queue worker concurrency, retry backoff, dead letters, idempotency and locking. Preserve exactly-once business effects where required, even when delivery is at-least-once. Measure queue age, throughput, failure rates and recovery.
```

#### 20. POD product personalization pipeline

```text
/be-delusional execute Optimize personalized product preview and artwork generation without changing the customer's selected names, faces, fonts, colors or final output. Profile uploads, image transformation, queues, storage, rendering and thumbnail generation. Use representative synthetic images. Measure preview latency, peak memory, image correctness and throughput under concurrent demand.
```

#### 21. Next.js storefront and API throughput

```text
/be-delusional execute Profile and improve the Next.js storefront and backend API under realistic product-browsing and checkout traffic. Investigate SSR/streaming, data fetching, server components, bundle sizes, cache keys, connection pools and API hot paths. Preserve SEO, session boundaries, authorization and payment correctness. Measure Core Web Vitals where possible and backend P50/P95/P99 latency.
```

#### 22. E-commerce database growth and retention

```text
/be-delusional plan Analyze query and storage growth from orders, customers, WooCommerce metadata, session tables, logs and job history. Recommend safe indexing, archiving and retention strategies with documented data-protection constraints. Estimate migration impact and propose rollback procedures. Never purge customers, orders or financial records without explicit approval.
```

#### 23. Black Friday / Christmas failure recovery

```text
/be-delusional execute Build and test a non-production failure-recovery plan for peak-season e-commerce traffic. Simulate Redis unavailability, database failover, API timeouts, delayed payment webhooks, queue congestion and partial CDN failures. Verify no lost paid orders, no incorrect inventory mutations and no duplicate customer charges. Report RTO/RPO assumptions, actual recovery behavior and unresolved risks.
```

#### 24. Storefront conversion speed without misleading metrics

```text
/be-delusional execute Reduce measurable friction in the shopping journey by profiling mobile product pages, add-to-cart, personalization preview and checkout. Improve LCP, INP, CLS and user-perceived interaction latency without hiding required information or changing analytics definitions. Compare before/after with the same devices, network conditions and test scenarios.
```

#### 25. Multi-store architecture and infrastructure cost

```text
/be-delusional plan Review performance and operational complexity across multiple WooCommerce storefronts sharing infrastructure. Analyze tenant isolation, database contention, PHP-FPM pools, Redis namespaces, deployment blast radius, backups and capacity per store. Propose measurable optimization priorities and staged rollout with rollback, without changing production.
```


## Six engineering modules — detailed plan and execute examples

## 1. Extreme performance optimization

### Plan: discover the largest bottlenecks

```text
/be-delusional plan Profile the critical paths in this codebase and design an ambitious performance optimization strategy. Establish reproducible baseline benchmarks for latency, throughput, CPU, memory, allocations and I/O. Identify architectural and algorithmic changes with potential order-of-magnitude gains. Preserve existing behavior, security and compatibility. Specify acceptance criteria and measurement methodology without editing code.
```

### Execute: optimize actual bottlenecks

```text
/be-delusional execute Make this application up to 100x faster where technically achievable. First measure realistic workloads and identify the dominant bottlenecks. Prioritize algorithmic complexity, database queries, caching, concurrency and memory allocations over cosmetic micro-optimizations. Implement and benchmark one safe change at a time. Preserve correctness and all existing features. Report before/after numbers and explain any limits that prevent a 100x gain.
```

## 2. Radical codebase simplification

### Plan: identify unnecessary complexity

```text
/be-delusional plan Identify redundant abstractions, duplicate logic, dead code, overengineered modules, unused dependencies and unnecessary boilerplate. Estimate how much handwritten production code could safely be removed. Exclude generated, vendor and test code from the reduction metric. Preserve readability, functionality, public APIs and compatibility. Propose an evidence-driven refactoring plan without editing files.
```

### Execute: remove unnecessary code safely

```text
/be-delusional execute Challenge the architecture and aim to eliminate up to 50% of unnecessary handwritten production code. Remove verified dead code, duplicated implementations and redundant dependencies. Do not minify code, delete tests, obscure logic or remove features to hit a number. Preserve existing behavior, API contracts, database formats and platforms. Run tests after each meaningful refactor and report comparable before/after LOC, complexity and dependency metrics.
```

## 3. Historical regression tests and property-based testing

### Plan: map historical bugs

```text
/be-delusional plan Analyze available Git history, issue discussions, changelogs and test coverage. Discover historical bugs, determine their root causes and identify violated invariants. Prepare a bug-to-regression-test coverage map, recommending property-based tests and fuzzing where appropriate. Do not modify the repository.
```

### Execute: convert past bugs into tests

```text
/be-delusional execute Turn every discoverable historical bug into a meaningful automated regression test where reproducible. Inspect Git history and existing tests, reconstruct failing scenarios, derive more general properties and test boundary cases, malformed inputs, concurrency and recovery. Validate that tests detect the old behavior when feasible. Do not fabricate unavailable bug history or weaken assertions. Report a traceability matrix listing covered, unverified and blocked cases.
```

## 4. Formal invariants and correctness

### Plan: enumerate invariants

```text
/be-delusional plan Identify implicit invariants governing authorization, business rules, data integrity, state transitions, numeric precision, concurrency and lifecycle management. For each, define a potential counterexample and the appropriate verification method. Clearly distinguish properties that can be formally proven from those that can only be tested. Do not edit code.
```

### Execute: test, prove or find counterexamples

```text
/be-delusional execute Discover critical hidden invariants throughout this codebase. Attempt formal verification where practical, otherwise use property-based testing, fuzzing, static analysis and model checking to find counterexamples. Fix proven violations and add permanent regression tests. For every invariant label its status as formally proven, empirically tested, violated or unverified; never claim a proof solely because tests passed.
```

## 5. Security and reliability

### Plan: threat model and risk assessment

```text
/be-delusional plan Perform a read-only security and reliability review of this repository. Map trust boundaries, authentication and authorization flows, input handling, dependency risk, concurrency, resource management, failure recovery and data integrity. Rank findings by severity, likelihood and impact. Define safe fixes and verification steps without making changes or testing live services.
```

### Execute: harden the system

```text
/be-delusional execute Audit and fix confirmed security and reliability weaknesses, including authorization flaws, injection risks, dependency vulnerabilities, race conditions, deadlocks, leaks, unsafe retries, data corruption and poor failure recovery. Add meaningful regression tests and verify mitigations. Preserve all security checks and public behavior. Use isolated synthetic test data; never stress production, expose secrets or perform irreversible operations without explicit approval. Report verified fixes and unresolved risks.
```

## 6. Extreme scalability

### Plan: assess capacity and growth limits

```text
/be-delusional plan Determine the current architecture's realistic scalability limits. Establish a benchmark plan covering sustainable concurrency, throughput, P50/P95/P99 latency, error rates, memory, CPU, database connections, cache effectiveness, queue backpressure and operating cost. Propose architectural changes that could support up to 100x workload if technically justified. Include safe isolated load tests and a cost-aware stopping condition. Do not edit code or stress live services.
```

### Execute: increase sustainable workload

```text
/be-delusional execute Redesign and optimize this system to support up to 100x its current measured workload where technically achievable. First measure baseline sustained throughput and latency. Investigate connection pooling, database contention, caching, asynchronous I/O, queue backpressure, failure isolation, horizontal scaling and cost per request. Implement changes in testable batches, perform bounded load and failure tests in isolated authorized environments, and verify correctness and security. Report actual sustainable concurrency, throughput, P95/P99 latency, errors, resource usage and cost. Distinguish measured outcomes from projections. Never load-test production or third-party services without permission.
```

### E-commerce specialization

```text
/be-delusional execute Optimize this e-commerce system for up to 100,000 concurrent connections where feasible. Focus on checkout throughput, inventory consistency, payment idempotency, database locks and pool sizing, caching, background jobs and queue backpressure. Benchmark with synthetic shoppers and payment mocks in an isolated environment. Preserve transaction correctness. Report the maximum verified concurrency, requests per second, P95/P99 latency, error rates and infrastructure costs. Do not claim this concurrency target was reached without actual measurement.
```

### Rust backend specialization

```text
/be-delusional execute Optimize this Rust backend for maximum sustainable throughput and concurrency. Profile Tokio scheduling, task lifetimes, lock contention, allocations, async I/O, database pools, connection handling and backpressure. Benchmark with realistic isolated workloads and representative hardware. Preserve Rust safety, API behavior and recovery guarantees. Report verified requests per second, P99 latency, memory per connection, stable concurrency and remaining bottlenecks.
```

## 7. Full framework — all six modules

```text
/be-delusional full Apply the complete Extreme Software Engineering Optimization framework to this repository. Cover performance, simplification, historical regression testing, formal invariants, security/reliability and scalability. Establish safe baselines, protect behavior with tests, implement high-impact changes incrementally and verify before/after evidence. Never sacrifice correctness, security or maintainability to reach ambitious numerical targets. Document blocked or inapplicable modules, remaining risks and the precise stopping criteria.
```

## 8. Project-specific full-mode examples

### Rust desktop / Universal macOS

```text
/be-delusional full Focus on Rust performance, memory efficiency, concurrency, startup speed, disk scanning, UI responsiveness, binary size and Apple Silicon/Intel compatibility. Preserve all features. Benchmark on supported hardware and clearly label untested architectures.
```

### WordPress / WooCommerce

```text
/be-delusional full Focus on PHP execution, slow database queries, checkout throughput, object caching, plugin compatibility, background jobs, authorization and payment integrity. Use staging or synthetic workloads, never live customer payment operations. Measure latency, CPU, database load and throughput.
```

### Next.js/API services

```text
/be-delusional full Optimize server rendering, API response latency, N+1 queries, caching, bundle size, memory use and scalability. Preserve authentication, SEO, routing and API contracts. Report measured before/after P50/P95/P99 latency and throughput.
```

### Continuous architectural improvement

```text
/be-delusional full Challenge every major existing architectural decision. Seek higher-leverage algorithms and simpler components, improve verified bottlenecks, and stop when further changes are no longer justified by measurable gains, risk or scope. Preserve behavior and provide a complete engineering evidence report.
```

## Recommended workflow

1. **Start with `plan`** on large or production-facing repositories.
2. **Run targeted `execute` tasks** for the highest-impact modules, especially safety-net tests before invasive refactoring.
3. **Use `full`** for an authorized end-to-end review and incremental optimization.
4. Require measured before/after results. Label untested or projected claims clearly.
5. Obtain explicit approval for deployments, destructive operations, Git pushes, public-contract changes, external costs and production load tests.

For installation, updates, permissions and troubleshooting see the [repository README](README.md).

## Stack-specific ready-to-copy examples

See [the stack index](be-delusional/references/STACK-INDEX.md) for 13 application frameworks and 9 server stacks with dedicated `plan`, `execute`, and `full` commands. This section complements all previously supplied examples rather than replacing them.
