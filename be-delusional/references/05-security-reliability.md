# Production-grade security and reliability

Audit and improve this codebase as if it were a mission-critical system serving millions of users.

Assume that every external input may be malformed, every dependency may fail, every network request may time out, and every concurrent operation may execute in an unexpected order.

Identify and address:

- Security vulnerabilities.
- Authentication and authorization flaws.
- Memory and resource leaks.
- Race conditions and deadlocks.
- Data corruption risks.
- Unhandled exceptions and panics.
- Dependency vulnerabilities.
- Denial-of-service risks.
- Unsafe retry mechanisms.
- Inconsistent state transitions.
- Missing observability.
- Failure recovery weaknesses.

Use threat modeling, static analysis, dependency auditing, fuzz testing, fault injection, and stress testing where appropriate.

Prioritize findings by severity, exploitability, probability, and business impact.

Preserve backward compatibility and existing security boundaries. Never disable security checks to improve performance.

For every fix, provide evidence that the original problem has been addressed and that no new regression has been introduced.

The objective is measurable production readiness, not merely passing compilation.
