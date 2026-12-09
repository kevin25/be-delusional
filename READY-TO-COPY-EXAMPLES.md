# Ready-to-copy examples — Be Delusional v2

> Run these commands **inside Claude Code**, from the root of the repository to be optimized. Targets such as 100× are stretch goals, not guarantees. Benchmarks and security claims require objective evidence. `plan` is read-only; `execute` and `full` can edit in-scope code, subject to permissions.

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
