# Discover and prove hidden invariants

Find every discoverable implicit invariant in the codebase. Formally prove it where practical, or produce a counterexample demonstrating that it can be violated.

Analyze:

- Business rules and state transitions.
- Data integrity and database consistency.
- Authentication and authorization.
- Financial calculations and numerical precision.
- Concurrency and thread safety.
- Resource ownership and lifecycle management.
- Input validation.
- Error handling and recovery.
- API contracts.
- Cross-platform behavior.

For each invariant:

1. Describe it explicitly.
2. Identify where it is assumed or enforced.
3. Determine whether it can be violated.
4. Attempt to construct a counterexample.
5. Apply static analysis, property-based testing, fuzzing, model checking, or formal verification where appropriate.
6. Fix any verified violation.
7. Introduce automated safeguards against future violations.

Distinguish formally proven invariants from empirically tested properties and unverified assumptions.

Never claim that an invariant has been formally proven unless a valid proof or verification result exists.
