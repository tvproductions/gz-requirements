# ADDENDUM 004 — Requirements Engineering and Software Architecture Boundary

## Authority and continuity

This addendum supplements the original assignment and ADDENDA 001–003.

All previously authorized product directions remain in force except where explicitly refined herein.

## 1. Disciplinary boundary

GZ-Requirements shall remain a requirements engineering discipline package.

Architectural decision engineering and architecture management are outside its product scope.

A separate future GovZero discipline package, provisionally named `gz-architecture`, is anticipated to address software architecture.

The existence or completion of GZ-Architecture shall not be a prerequisite for the development or use of GZ-Requirements.

## 2. GZ-Requirements responsibilities

GZ-Requirements shall retain ownership of:

- Stakeholder intentions.
- Goals and obstacles.
- Problem framing.
- Domain knowledge and assumptions.
- Functional requirements.
- Non-functional requirements.
- Quality attribute scenarios.
- Imposed constraints.
- Acceptance criteria.
- Requirements baselines.
- Requirements change management.
- Requirements traceability.
- Requirements satisfaction and associated evidence.

Support the identification of potentially architecturally significant requirements.

## 3. Explicit product non-goals

GZ-Requirements shall not implement:

- ADR authoring or lifecycle management.
- Architectural alternative generation and evaluation.
- Architectural tradeoff analysis.
- Architecture description management.
- Architectural viewpoint management.
- Architectural pattern selection.
- Architecture conformance tooling.
- Architectural fitness function design and management.

These concerns belong to a separate architectural discipline or the consuming project's existing architecture practices.

## 4. Interoperability

Support typed external references to architectural artifacts, including ADRs, architectural descriptions, architectural drivers, and architectural verification evidence.

An ADR may reference one or more requirements.

A requirement may reference one or more architectural decisions or external assurance artifacts.

Do not require GZ-Requirements to own, parse, or manage the complete internal representation of those artifacts.

Maintain governance-independent and architecture-tool-independent requirements engineering capabilities.

## 5. Development versus product scope

This boundary does not prohibit GZ-Requirements from using ADRs in its own development under GZLite.

Distinguish between:

- ADRs used to govern the architecture of GZ-Requirements itself.
- ADR management as a capability offered by the GZ-Requirements product.

The former remains appropriate and necessary. The latter is explicitly outside product scope.

## 6. Scope control

Record this boundary in the canonical PRD, particularly its non-goals and interoperability requirements.

Preserve references to architectural concerns in the inherited intellectual provenance.

Do not delete historical material merely because it describes capabilities now assigned to a different disciplinary package.

Do not initialize or implement GZ-Architecture as part of this assignment.

The original repository establishment scope and stop condition remain in force.

END OF ADDENDUM 004.
