# Radical codebase simplification

Challenge yourself to eliminate up to 50% of the handwritten production codebase without removing functionality or introducing regressions.

Analyze the entire repository for:

- Duplicate implementations.
- Unnecessary abstraction layers.
- Dead and unreachable code.
- Redundant dependencies.
- Overengineered architecture.
- Legacy compatibility code that is no longer required.
- Repeated business logic.
- Unnecessary state management.
- Excessive configuration and boilerplate.

Replace complexity with simpler, maintainable, idiomatic implementations.

Hard constraints:

- Preserve all existing features and supported platforms.
- Preserve public APIs, database compatibility, security, and observable behavior.
- Do not delete tests to achieve the reduction target.
- Do not artificially compress code or sacrifice readability.
- Do not hide complexity inside unnecessary dependencies.
- Verify every meaningful change through automated tests.

Provide before-and-after metrics for lines of code, dependencies, complexity, build time, binary size where applicable, and runtime performance.

Treat the 50% reduction as an ambitious target, not permission to compromise software quality.
