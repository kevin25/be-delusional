# Be Delusional v2 — Extreme Software Engineering Optimization for Claude Code

> Think bigger than incremental refactors. Set ambitious targets, protect what must never break, and demand evidence that the result is better.

**Be Delusional** is a reusable [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that turns everyday engineering requests into evidence-driven optimization work. It combines six engineering disciplines in one workflow: performance, simplification, historical bug regression testing, invariant verification, security/reliability, and scalability.

**Repository:** https://github.com/kevin25/be-delusional  
**Skill location:** [`be-delusional/SKILL.md`](be-delusional/SKILL.md)  
**Supported modes:** `plan`, `execute`, `full`  
**Platforms:** macOS, Linux, Windows (PowerShell example below; Claude Code installation required).

> [!IMPORTANT]
> “100× faster”, “50% smaller”, and “100× scale” are **stretch goals, not promises**. Claude should measure existing behavior, preserve correctness, and report verified results and limitations.

## Table of contents

- [Prerequisites](#prerequisites)
- [Quick installation](#quick-installation)
- [Other installation options](#other-installation-options)
- [Verify installation](#verify-installation)
- [Quick start](#quick-start)
- [Execution modes](#execution-modes)
- [Ready-to-copy examples](#ready-to-copy-examples)
- [Stack-aware e-commerce and server guides](#stack-aware-e-commerce-and-server-guides-v3)
- [Six engineering modules](#six-engineering-modules)
- [How the skill works](#how-the-skill-works)
- [Safe use and approval boundaries](#safe-use-and-approval-boundaries)
- [Updating and uninstalling](#updating-and-uninstalling)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Limitations](#limitations)

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) installed and authenticated.
- [Git](https://git-scm.com/downloads) for the clone-based installation, or download the repository ZIP from GitHub.
- Access to the source-code project you want Claude to inspect.
- Permission to run the project's test/build tools if using `execute` or `full`.

The skill consists of Markdown instructions; it does not install a binary, require an API key of its own, or grant Claude additional system permissions. Benchmarking, builds, fuzzing, and load testing may need your project's existing toolchain.

## Quick installation

### macOS / Linux — global installation (recommended)

This makes `/be-delusional` available in **all Claude Code projects** for your OS user.

Open Terminal and paste:

```bash
# 1. Download the skill repository.
git clone https://github.com/kevin25/be-delusional.git

# 2. Create the global Claude Code skills directory.
mkdir -p ~/.claude/skills

# 3. Back up any existing installation.
if [ -d ~/.claude/skills/be-delusional ]; then
  cp -R ~/.claude/skills/be-delusional \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi

# 4. Copy the skill folder AND its references.
cp -R be-delusional/be-delusional ~/.claude/skills/

# 5. Verify that the entry point is installed.
ls -l ~/.claude/skills/be-delusional/SKILL.md
```

**Important:** The repeated `be-delusional/be-delusional` path is intentional: the first is the cloned **repository**, and the second is the **skill folder** within it. The expected final path is `~/.claude/skills/be-delusional/SKILL.md`, with a sibling `references/` directory.

If you are already inside the repository directory, the copy command becomes:

```bash
cp -R ./be-delusional ~/.claude/skills/
```

### macOS / Linux — one command for a fresh or updated install

The following commands create a temporary checkout and **replace** the installed skill after backing up any existing version. Review the repository before installing external skills.

```bash
TMP_DIR="$(mktemp -d)"
git clone --depth 1 https://github.com/kevin25/be-delusional.git "$TMP_DIR/repo"
mkdir -p "$HOME/.claude/skills"
if [ -d "$HOME/.claude/skills/be-delusional" ]; then
  mv "$HOME/.claude/skills/be-delusional" \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R "$TMP_DIR/repo/be-delusional" "$HOME/.claude/skills/be-delusional"
rm -rf "$TMP_DIR"
ls "$HOME/.claude/skills/be-delusional/SKILL.md"
```

> This snippet deletes only the temporary directory it creates, not your project repository. The backup is retained.

## Other installation options

### Install for one project only (macOS / Linux)

Choose this when you want the skill accessible only while working in a particular repository.

```bash
# Run from your target project's root directory.
mkdir -p .claude/skills

git clone --depth 1 https://github.com/kevin25/be-delusional.git /tmp/be-delusional-install
cp -R /tmp/be-delusional-install/be-delusional .claude/skills/
rm -rf /tmp/be-delusional-install

ls .claude/skills/be-delusional/SKILL.md
```

If a project-scoped copy already exists, back it up before copying or use the global installation instead. Add `.claude/skills/be-delusional/` to your Git repository only if you intend to share the skill with your team.

### Download the ZIP (no Git required)

1. Open [github.com/kevin25/be-delusional](https://github.com/kevin25/be-delusional).
2. Click **Code → Download ZIP**.
3. Extract the archive.
4. Inside the extracted folder, locate `be-delusional/SKILL.md` and `be-delusional/references/`.
5. Copy that **inner `be-delusional` folder**, not the entire outer ZIP folder, into `~/.claude/skills/` (global) or `<your-project>/.claude/skills/` (project-only).
6. Restart or reopen Claude Code if the command is not listed.

### Windows — PowerShell global installation

Run in PowerShell with Git installed:

```powershell
git clone https://github.com/kevin25/be-delusional.git
$skills = Join-Path $HOME '.claude\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
$destination = Join-Path $skills 'be-delusional'
if (Test-Path $destination) {
    $backup = Join-Path $skills ("be-delusional-backup-" + (Get-Date -Format 'yyyyMMdd-HHmmss'))
    Move-Item -Path $destination -Destination $backup
}
Copy-Item -Recurse -Path '.\be-delusional\be-delusional' -Destination $destination
Test-Path (Join-Path $destination 'SKILL.md')
```

The last line should return `True`.

## Verify installation

Check the entry point and references:

```bash
test -f ~/.claude/skills/be-delusional/SKILL.md && echo 'SKILL.md found'
test -f ~/.claude/skills/be-delusional/references/07-master-prompt.md && echo 'Master framework found'
```

Then open Claude Code in your project, type `/be-delusional`, and check that the command is available. Test the non-mutating mode first:

```text
/be-delusional plan optimize this project without changing code
```

Expected behavior: Claude inspects available context, identifies measurable opportunities, produces a rewritten engineering prompt and verification plan, **then stops** without editing files. It may request permission to read local files under your configured Claude Code permissions.

## Quick start

```text
/be-delusional plan make this application faster
/be-delusional execute reduce unnecessary memory allocations
/be-delusional full
/be-delusional full focus on the Rust backend
```

**Where to run it:** Open Claude Code from your target project's root folder, e.g.:

```bash
cd /path/to/your/project
claude
```

Replace `/path/to/your/project` with your real local checkout. The skill does not automatically clone or open the codebase you want optimized.

## Execution modes

| Mode | What Claude does | Writes code? | Best for |
| --- | --- | --- | --- |
| `plan [objective]` | Read-only analysis; ambitious rewritten prompt, prioritized plan, measurable proof bar | **No** | Exploration, high-risk systems, scoping work |
| `execute [objective]` | Perform scoped analysis, edits, tests, benchmarks and report results | **Yes**, within permission/scope | Targeted improvements |
| `full [optional scope]` | Apply the entire engineering framework and evaluate all six modules | **Yes**, within permission/scope | Repository-wide audit and optimization |
| No recognized mode | Defaults to `plan` using the text as the objective | **No** | Safe ad hoc requests |

**Examples:**

```text
/be-delusional plan improve WooCommerce checkout latency
/be-delusional execute eliminate duplicate database queries in checkout
/be-delusional full audit the whole repository
/be-delusional improve Rust startup time
```

In the final example, `improve Rust startup time` is interpreted as a **plan**, not permission to change code. In `execute`, supply a concrete objective; if one is missing, the skill asks for it.

## Ready-to-copy examples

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


### More e-commerce examples (14–25)

These supplement—not replace—the original 13 ready-to-copy examples above. Use `plan` first for changes affecting live payments, customer data or production capacity.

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

For additional module-specific `plan` and `execute` prompts, see [READY-TO-COPY-EXAMPLES.md](READY-TO-COPY-EXAMPLES.md).

## Stack-aware e-commerce and server guides (v3)

This release automatically detects repository technologies and loads only applicable reference guides. You can browse the complete [stack index](be-delusional/references/STACK-INDEX.md) for the 13 application stacks and 9 server/infrastructure stacks.

**Priority guides:**
- [WooCommerce / PHP / MySQL–MariaDB](be-delusional/references/ECOMMERCE-STACKS/01-woocommerce-php-mariadb.md) with [Nginx / PHP-FPM / MariaDB / Redis](be-delusional/references/SERVER-STACKS/01-nginx-php-fpm-mariadb-redis.md).
- [Next.js / Node.js / PostgreSQL](be-delusional/references/ECOMMERCE-STACKS/02-nextjs-node-postgres.md) with [Nginx / Node.js / PostgreSQL](be-delusional/references/SERVER-STACKS/02-nginx-node-postgres.md) if that infrastructure is deployed.
- [Rust / Tokio / Axum–Actix](be-delusional/references/ECOMMERCE-STACKS/03-rust-commerce.md) with [Nginx / Rust / PostgreSQL](be-delusional/references/SERVER-STACKS/03-nginx-rust-postgres.md) when relevant.

Each stack guide includes independent `plan`, `execute`, and `full` examples. The existing original examples and all six engineering modules remain included. A stack guide is not authority to modify production, load test public services, or assume undeployed components.

## Six engineering modules

| Module | Reference file | Engineering objective |
| --- | --- | --- |
| Extreme performance | [`01-performance-optimization.md`](be-delusional/references/01-performance-optimization.md) | Up to 100× faster under **measured** representative workloads |
| Radical simplification | [`02-codebase-simplification.md`](be-delusional/references/02-codebase-simplification.md) | Up to 50% reduction in **unnecessary handwritten production** code |
| Historical regression tests | [`03-historical-bug-testing.md`](be-delusional/references/03-historical-bug-testing.md) | Trace discoverable past bugs to automated tests |
| Formal invariants | [`04-formal-invariants.md`](be-delusional/references/04-formal-invariants.md) | Prove an invariant when possible, or find counterexamples |
| Security / reliability | [`05-security-reliability.md`](be-delusional/references/05-security-reliability.md) | Identify and mitigate production risks |
| Scalability | [`06-scalability.md`](be-delusional/references/06-scalability.md) | Up to 100× sustainable workload where technically justified |

The unified master prompt is in [`07-master-prompt.md`](be-delusional/references/07-master-prompt.md). `full` reads all six modules; `execute` focuses on relevant modules; `plan` uses the relevant instructions to produce a reviewed proposal. The skill implementation in [`SKILL.md`](be-delusional/SKILL.md) governs authorization, sequencing and stopping criteria.

## How the skill works

### The six-question challenge

For each major improvement, Claude should articulate:

1. **Tame ceiling:** What modest improvement would a conventional approach settle for?
2. **Order-of-magnitude lever:** What structural or algorithmic change could produce much greater gains?
3. **Hard invariant:** Which behavior, compatibility, data integrity or security guarantee must not break?
4. **Proof bar:** What tests, reproducible benchmarks, or verification evidence will prove success?
5. **Risk boundary:** Which actions require explicit approval?
6. **Stopping condition:** When are the gains no longer justified or the task blocked?

### Full-mode execution sequence

1. **Inspect and baseline:** Repository guidance, Git status/history, critical flows, existing tests, baseline measurements.
2. **Build a safety net:** Invariants, regression and property tests; immediately prioritize critical security issues.
3. **Simplify:** Remove proven dead/duplicate code without erasing features.
4. **Optimize:** Profile representative workflows and address measurable bottlenecks.
5. **Harden and scale:** Audit security, concurrency, failure recovery and bounded load behavior.
6. **Verify and iterate:** Repeat until criteria are met, gains no longer justify risk, or approval is needed.
7. **Report:** Measurements, files changed, tests performed, limitations and next steps.

### What a good final report contains

| Area | Evidence to expect |
| --- | --- |
| Benchmark | Before/after values, reproducible commands, hardware/environment, workloads |
| Correctness | Tests run, actual outcomes, any failures or omissions |
| Code reduction | Comparable LOC metrics; exclusions for generated/vendor/test code |
| Security | Findings, severity, mitigation, unresolved risks |
| Historical bugs | Bug → regression/property test mapping |
| Invariants | Explicit labels: proven, tested, violated, unverified |
| Scalability | Measured capacity vs projections; load-test conditions |
| Scope | Changed files, compatibility impact, rollback considerations |

Use the labels **measured**, **projected**, **unverified**, **blocked**, and **not applicable**. A plausible estimate is not a benchmark.

## Safe use and approval boundaries

The skill never authorizes unlimited file edits or system access. Your Claude Code permission settings remain in effect. For `execute` and `full`, the skill specifically requires approval before destructive operations, irreversible schema migrations, production deployments, Git pushes, public contract changes, major dependency/platform changes, material external costs, or load-testing a live/third-party service.

Additional safeguards:

- Preserve unrelated local changes and existing business requirements.
- Never disable security checks, weaken tests or fabricate measurements.
- Use isolated, synthetic or sanitized environments for testing sensitive workloads.
- Never stress production systems without explicit permission.
- Report missing tools, inaccessible history, unmeasured platforms and incomplete validation.

**Recommendation:** Run `plan` first on production-facing systems, then use a narrowly scoped `execute` task in a test branch before attempting `full`.

## Updating and uninstalling

### Update from GitHub (macOS / Linux)

To receive newer instructions, update a local clone and refresh the global skill:

```bash
cd /path/to/cloned/be-delusional
git pull --ff-only

# Preserve the previously installed version.
if [ -d ~/.claude/skills/be-delusional ]; then
  mv ~/.claude/skills/be-delusional \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R ./be-delusional ~/.claude/skills/
```

Replace `/path/to/cloned/be-delusional` with your actual cloned repository. Review the changed files before running an updated third-party skill.

### Uninstall global skill

```bash
rm -rf "$HOME/.claude/skills/be-delusional"
```

This removes only the global skill folder at the exact named path; it does **not** remove the GitHub checkout, project code, or backups. For a project-specific install, remove `<project>/.claude/skills/be-delusional` instead after checking the path.

## Troubleshooting

**`/be-delusional` is not recognized** — Confirm you are using Claude Code, not just a regular terminal or chat interface; check the `SKILL.md` path; restart Claude Code or reopen the project.

**The skill appears but cannot find the master prompt** — Copy the entire `be-delusional/` skill directory including `references/`, not only `SKILL.md`.

**`git: command not found`** — Install Git or use **Code → Download ZIP**.

**`destination exists` or an old skill remains** — Back up and move the old `~/.claude/skills/be-delusional` directory, then copy the new one. Avoid merging folders with stale reference files.

**Claude creates a plan but does not edit code** — You likely invoked `plan` (or omitted the mode, which defaults to `plan`). Use `execute` with a specific objective or `full` with an appropriate scope.

**Claude asks for permission** — Expected for actions beyond the configured permission scope. Explicitly authorize only operations you understand and intend.

**No performance gains shown** — Representative benchmarks may be missing, the task may be blocked, or the architecture may already be near the measured limit. Ask Claude to document the measurement setup and bottleneck evidence rather than promising a particular multiplier.

**Cross-platform compatibility not verified** — Actual validation may require each target architecture or compatible cross-compilation/test environments. An untested platform must be marked unverified.

## Repository layout

```text
be-delusional/                   # GitHub repository root
├── README.md                     # This installation and usage guide
└── be-delusional/                # Claude Code skill folder (copy this)
    ├── SKILL.md                  # Skill entry point, modes and safety rules
    └── references/
        ├── 00-original-text.md
        ├── 01-performance-optimization.md
        ├── 02-codebase-simplification.md
        ├── 03-historical-bug-testing.md
        ├── 04-formal-invariants.md
        ├── 05-security-reliability.md
        ├── 06-scalability.md
        └── 07-master-prompt.md
```

## Limitations

This is a **prompt/instruction skill**, not a guarantee of autonomous software optimization. Actual results depend on Claude Code capabilities and permissions, available repository history, build/test dependencies, access to representative workloads, and hardware/test infrastructure. Ambitious numerical targets must be validated, and formal proofs require suitable verification techniques.

The framework expands on the four ideas shown in a social-media screenshot; it is **not** the original third-party `/be-delusional` implementation. It has not been independently runtime-tested or benchmarked against every supported repository type.

---

**Contributions:** Issues and pull requests are welcome at [kevin25/be-delusional](https://github.com/kevin25/be-delusional). Please include reproducible steps, environment details and benchmark evidence for reported bugs or performance claims.
