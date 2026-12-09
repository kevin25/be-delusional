# Be Delusional v2 — Extreme Software Engineering Optimization for Claude Code

> Make ambitious engineering improvements without breaking existing behavior. Measure results instead of guessing.

**Be Delusional** is a reusable Claude Code skill combining six engineering modules: extreme performance, radical simplification, historical bug regression testing, invariants, security/reliability and scalability.

**Repository:** https://github.com/kevin25/be-delusional  
**Skill:** [be-delusional/SKILL.md](be-delusional/SKILL.md)  
**Modes:** `plan`, `execute`, `full`  
**Platforms:** macOS, Linux, Windows (Claude Code required).

> [!IMPORTANT]
> 100× faster, 50% less unnecessary code and 100× higher sustainable workload are ambitious **stretch targets, not guarantees**. Claude must preserve correctness, security and compatibility and report measured evidence.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Verify](#verify)
- [Usage and modes](#usage-and-modes)
- [Ready-to-copy examples](#ready-to-copy-examples)
- [Six engineering modules](#six-engineering-modules)
- [Engineering workflow](#engineering-workflow)
- [Permissions and safety](#permissions-and-safety)
- [Update or uninstall](#update-or-uninstall)
- [Troubleshooting](#troubleshooting)
- [File structure](#file-structure)

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview), installed and signed in.
- Git or a ZIP download for installation.
- A codebase Claude Code can access, and appropriate build/test tools for execution.

The skill is Markdown instructions—not an executable optimizer—and grants no extra permissions.

## Installation

### macOS / Linux — global (recommended)

From Terminal, run:

```bash
git clone https://github.com/kevin25/be-delusional.git
mkdir -p "$HOME/.claude/skills"
if [ -d "$HOME/.claude/skills/be-delusional" ]; then
  mv "$HOME/.claude/skills/be-delusional" \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R be-delusional/be-delusional "$HOME/.claude/skills/"
ls "$HOME/.claude/skills/be-delusional/SKILL.md"
```

The repeated `be-delusional/be-delusional` is intentional: first is the cloned repository, second the installable skill folder. Copy the **whole** skill folder, including `references/`.

### Install only in a project

From your target project's root:

```bash
mkdir -p .claude/skills
git clone --depth 1 https://github.com/kevin25/be-delusional.git /tmp/be-delusional-install
# Back up an old project-level skill if present.
if [ -d .claude/skills/be-delusional ]; then
  mv .claude/skills/be-delusional \
    ".claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R /tmp/be-delusional-install/be-delusional .claude/skills/
rm -rf /tmp/be-delusional-install
```

### Install without Git

Visit [the repository](https://github.com/kevin25/be-delusional), select **Code → Download ZIP**, extract it, then copy the *inner* `be-delusional` directory (containing `SKILL.md` and `references/`) into `~/.claude/skills/` or your project's `.claude/skills/` directory. Restart Claude Code if necessary.

### Windows PowerShell — global

```powershell
git clone https://github.com/kevin25/be-delusional.git
$skills = Join-Path $HOME '.claude\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
$destination = Join-Path $skills 'be-delusional'
if (Test-Path $destination) {
    $backup = Join-Path $skills ('be-delusional-backup-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
    Move-Item -Path $destination -Destination $backup
}
Copy-Item -Recurse -Path '.\be-delusional\be-delusional' -Destination $destination
Test-Path (Join-Path $destination 'SKILL.md')
```

The last command should return `True`.

## Verify

```bash
test -f ~/.claude/skills/be-delusional/SKILL.md && echo 'Skill installed'
test -f ~/.claude/skills/be-delusional/references/07-master-prompt.md && echo 'References installed'
```

Launch Claude Code from the root of the **project you want to improve**:

```bash
cd /path/to/your/project
claude
```

Then invoke this read-only test inside Claude Code:

```text
/be-delusional plan evaluate optimization opportunities without changing code
```

## Usage and modes

| Mode | Behavior | Changes code? |
| --- | --- | --- |
| `plan [objective]` | Read-only analysis, ambitious rewritten prompt, proof bar, approval boundaries | No |
| `execute [objective]` | Implement and verify **the specified scoped objective** | Yes, when authorized |
| `full [scope]` | Evaluate and apply all six modules, with verifiable reports | Yes, when authorized |
| No explicit mode | Defaults to `plan` | No |

Quick start:

```text
/be-delusional plan make checkout faster
/be-delusional execute reduce memory allocations
/be-delusional full
/be-delusional full focus on the Rust backend
```

## Ready-to-copy examples

Every engineering module below now has **both a `plan` example and an `execute` example**. Scalability also has separate e-commerce and Rust backend examples. The complete, copyable commands are in [**READY-TO-COPY-EXAMPLES.md**](READY-TO-COPY-EXAMPLES.md).

### 1. Extreme performance optimization

```text
/be-delusional execute Make this application up to 100x faster where technically achievable. Profile actual workloads, optimize measured bottlenecks, preserve behavior and report reproducible before/after latency, CPU and memory results.
```

### 2. Radical codebase simplification

```text
/be-delusional execute Eliminate verified dead code, duplicated logic, unnecessary dependencies and redundant abstractions. Aim for up to 50% less unnecessary handwritten production code while preserving public APIs, readability, tests and existing functionality. Measure code reduction consistently.
```

### 3. Historical regression tests

```text
/be-delusional execute Review available Git history and bug fixes. Convert each discoverable reproducible bug into regression tests, add property-based tests where appropriate, and provide a bug-to-test traceability report.
```

### 4. Formal invariants

```text
/be-delusional execute Discover hidden invariants in authorization, financial calculations, concurrency and persistent state. Formally prove them where practical or find counterexamples using tests, fuzzing and analysis. Label results proven, tested, violated or unverified.
```

### 5. Security and reliability

```text
/be-delusional execute Audit and fix verified security vulnerabilities, race conditions, resource leaks, data integrity risks and failure recovery weaknesses. Add tests and preserve all security guarantees. Do not perform destructive or production operations without approval.
```

### 6. Extreme scalability

```text
/be-delusional execute Optimize this system for up to 100x its current sustainable workload, if technically achievable. Measure concurrency, throughput, P50/P95/P99 latency, errors, CPU, memory, pool utilization, backpressure and cost. Implement and verify changes with bounded tests in isolated authorized environments. Do not stress production or claim unverified gains.
```

### 7. All six modules — complete optimization

```text
/be-delusional full Apply the complete Extreme Software Engineering Optimization framework across the repository. Baseline, test, simplify, optimize, harden, scale and report verified results. Preserve behavior, compatibility, security and user changes, and stop at approval boundaries.
```

For **detailed plan and execute commands for every module**, plus specialized Rust, WooCommerce, Next.js and high-concurrency e-commerce prompts, use [READY-TO-COPY-EXAMPLES.md](READY-TO-COPY-EXAMPLES.md).

## Six engineering modules

| Module | Reference file | Objective | Ready-to-copy commands |
| --- | --- | --- | --- |
| Extreme performance | [01-performance-optimization.md](be-delusional/references/01-performance-optimization.md) | Up to 100× faster under measured workloads | [Examples §1](READY-TO-COPY-EXAMPLES.md#1-extreme-performance-optimization) |
| Radical simplification | [02-codebase-simplification.md](be-delusional/references/02-codebase-simplification.md) | Up to 50% less unnecessary handwritten production code | [Examples §2](READY-TO-COPY-EXAMPLES.md#2-radical-codebase-simplification) |
| Historical regression tests | [03-historical-bug-testing.md](be-delusional/references/03-historical-bug-testing.md) | Regression coverage for historical bugs | [Examples §3](READY-TO-COPY-EXAMPLES.md#3-historical-regression-tests-and-property-based-testing) |
| Formal invariants | [04-formal-invariants.md](be-delusional/references/04-formal-invariants.md) | Verify invariants or find counterexamples | [Examples §4](READY-TO-COPY-EXAMPLES.md#4-formal-invariants-and-correctness) |
| Security / reliability | [05-security-reliability.md](be-delusional/references/05-security-reliability.md) | Verified production hardening | [Examples §5](READY-TO-COPY-EXAMPLES.md#5-security-and-reliability) |
| Scalability | [06-scalability.md](be-delusional/references/06-scalability.md) | Up to 100× sustainable workload where justified | [Examples §6](READY-TO-COPY-EXAMPLES.md#6-extreme-scalability) |

The [master framework](be-delusional/references/07-master-prompt.md) and [SKILL.md](be-delusional/SKILL.md) govern how the modules are applied. The latter defines modes, safety boundaries and stopping conditions.

## Engineering workflow

For each opportunity, identify the **tame ceiling**, **order-of-magnitude lever**, **hard invariant**, **proof bar**, **risk boundary** and **stopping condition**.

1. **Understand and baseline:** inspect project, tests, Git history and representative measurements.
2. **Protect behavior:** identify critical invariants and historical bugs, add regression/property tests.
3. **Simplify:** remove proven unnecessary code and dependencies without changing behavior.
4. **Optimize:** profile and improve the most important measurable bottlenecks.
5. **Harden and scale:** review security, failure recovery and sustainable isolated load capacity.
6. **Verify and iterate:** run real tests and repeat until further improvement is unjustified or blocked.
7. **Report:** changed files, commands, before/after metrics, proof status, regressions, risks and rollback guidance.

Always distinguish **measured**, **projected**, **unverified**, **blocked** and **not applicable** findings.

## Permissions and safety

The skill does **not** bypass Claude Code permissions. Explicit authorization is needed for destructive operations, irreversible migrations, production deployment, remote pushes, breaking public contracts, major dependencies/platform changes, material external costs or production/third-party load testing.

Never fabricate measurements, suppress errors, remove features to inflate LOC reduction, weaken tests, expose credentials or silently overwrite unrelated work. Use sanitized data and bounded load tests in isolated environments.

## Update or uninstall

From an existing clone:

```bash
cd /path/to/cloned/be-delusional
git pull --ff-only
if [ -d ~/.claude/skills/be-delusional ]; then
  mv ~/.claude/skills/be-delusional \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R ./be-delusional ~/.claude/skills/
```

To uninstall only the global skill (not your source code):

```bash
rm -rf "$HOME/.claude/skills/be-delusional"
```

Review upstream changes before updating a skill.

## Troubleshooting

- **Command not shown:** reopen Claude Code and verify `~/.claude/skills/be-delusional/SKILL.md` or the project-local equivalent.
- **Missing references:** copy the whole skill directory, including `references/`.
- **Plan only:** specify `execute` or `full` if you want in-scope code edits.
- **Permission prompt:** expected for operations outside the authorized scope.
- **No 100× improvement:** this is a stretch target; use measured evidence instead of promised outcomes.
- **Windows/macOS cross-platform untested:** report platforms separately and mark unexecuted validation as unverified.

## File structure

```text
be-delusional/                   # GitHub repository
├── README.md                     # Installation and quick examples
├── READY-TO-COPY-EXAMPLES.md     # Full examples for all six modules
└── be-delusional/                # Skill to install
    ├── SKILL.md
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

## Attribution and limits

This is an expanded adaptation of engineering ideas shown in a social-media screenshot, not the original third-party `/be-delusional` implementation. Results depend on accessible code, tools, permissions, test hardware and evidence. Formal proof requires appropriate verification; tests alone are not formal proofs.

Contributions are welcome at [kevin25/be-delusional](https://github.com/kevin25/be-delusional).
