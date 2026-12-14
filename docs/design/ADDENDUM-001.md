# ADDENDUM 001 — Foundational Requirements Engineering and Technology Decisions

## Status and authority

This is a human-authorized addendum to the previously issued prompt entitled:

**GZ-Requirements — Project Orientation and Upstream Repository Establishment**

This addendum supplements that prompt. It does not replace, restart, or invalidate the original assignment.

All prior instructions, architectural boundaries, intellectual inheritance, repository establishment objectives, governance obligations, and stop conditions remain in force unless explicitly amended herein.

Where earlier proposals conflict with this addendum, this addendum takes precedence.

## 1. Human-authorized product direction

The following decisions are now explicitly endorsed by the human project owner:

- EARS shall be a foundational requirements engineering notation.
- Gherkin shall be a foundational behavioral acceptance notation.
- Pydantic v2 shall be a foundational production dependency from the first implementation.
- JSON Schema shall complement Pydantic as a published structural and interoperability contract.
- JSON shall remain the canonical persisted structured representation.
- GZLite shall govern the development of GZ-Requirements.
- GZ-Requirements shall be usable with either GZLite or GZKit, as well as independently of both.

Record these as human-authorized product directions rather than speculative agent recommendations.

Their detailed architectural realization remains subject to the applicable GZLite decision and documentation processes.

## 2. Mandatory operational core

The operational core of GZ-Requirements shall comprise:

| Component | Responsibility |
|---|---|
| EARS | Normative requirements |
| Gherkin | Behavioral acceptance specifications |
| Pydantic v2 | Strongly typed executable domain models |
| JSON Schema | Published structural contracts |
| JSON | Canonical persisted representation |
| Python | Deterministic tooling |
| Agent skills | Semantic requirements engineering |
| Traceability | Explicit relationships among requirements and assurance artifacts |
| Executable verification | Evidence of requirements satisfaction |

EARS and Gherkin are not optional future integrations.

Pydantic is not a convenience wrapper to be introduced after the domain model has been implemented.

These capabilities shall inform the foundational PRD, architectural decisions, domain model, and implementation roadmap from their inception.

## 3. EARS doctrine

EARS shall serve as the principal controlled natural language for normative requirements.

Support the five fundamental patterns:

- Ubiquitous.
- Event-driven.
- State-driven.
- Unwanted behavior.
- Optional feature.

Support combined patterns through explicitly designed and validated structures.

Requirements shall possess stable identity, revision semantics, provenance, explicit obligations, and traceability.

Favor strongly typed representations and deterministic EARS rendering.

## 4. Gherkin doctrine

Gherkin shall serve as the principal behavioral acceptance notation.

Support native `.feature` artifacts and establish explicit architectural decisions concerning canonical ownership, parsing, rendering, synchronization, and traceability.

A requirement may have multiple acceptance scenarios covering nominal behavior, undesirable behavior, boundary conditions, and failure conditions.

Establish traceability among:

- Requirements.
- Acceptance criteria.
- Gherkin scenarios.
- Executable verification.
- Evidence.

Do not confuse the existence or successful parsing of a Gherkin scenario with demonstrated requirements satisfaction.

Do not select a specific Gherkin execution framework without an appropriate architectural decision.

## 5. Pydantic and JSON Schema doctrine

Pydantic v2 shall be adopted from the first implementation of the requirements engineering domain model.

Favor:

- Strict validation where appropriate.
- Explicit types, enumerations, and literals.
- Discriminated unions.
- Immutable value objects where appropriate.
- Stable identifiers.
- Explicit revision semantics.
- Typed traceability relationships.
- Rejection of unexpected fields.
- Explicit serialization contracts.
- Composable validation.
- Deliberate schema evolution.

Consider distinct Pydantic models for the fundamental EARS patterns rather than a single permissive model containing numerous optional fields.

The preferred architectural direction is:

**Pydantic executable models → generated JSON Schema → published, versioned structural contracts.**

Establish this direction through the appropriate foundational architectural decisions.

Avoid independently maintained, competing structural definitions.

JSON Schema must remain independently consumable by systems that do not use Python or Pydantic.

Explicitly address:

- Schema generation and reproducibility.
- Schema identifiers and versions.
- JSON Schema dialect.
- Serialization stability.
- Compatibility and migration.
- External validation.
- Schema drift detection.
- Differences between runtime validation and published schema validation.
- Domain constraints that cannot be represented in JSON Schema.

Do not assume that custom Pydantic validators are automatically represented in generated JSON Schema.

Pydantic AI is not implied by the adoption of Pydantic. GZ-Requirements does not require an agent execution framework.

## 6. Architectural separation

Maintain clear boundaries among:

1. Typed requirements engineering models.
2. Domain invariants and services.
3. Persistence and serialization.
4. JSON Schema generation and validation.
5. EARS validation and rendering.
6. Gherkin parsing, representation, and rendering.
7. Traceability graph operations.
8. Baseline and change integrity.
9. Verification and evidence binding.
10. CLI application services.
11. Governance-specific integration adapters.
12. Agent skills.

Preserve the governance-independent core.

Neither GZLite nor GZKit shall become a mandatory product runtime dependency.

## 7. Progressive assurance

Preserve the complete seven-layer requirements engineering methodology inherited from the original prompt.

However, distinguish the mandatory operational core from progressive assurance capabilities.

KAOS, Problem Frames, iStar, Design by Contract, Alloy, TLA+, temporal logic, and other established requirements engineering techniques shall be introduced proportionally where justified by complexity, uncertainty, concurrency, or risk.

Do not mandate every notation for every engineering task.

Do not allow the breadth of the intellectual framework to produce uncontrolled implementation scope.

Establish a narrow, coherent, useful operational core before expanding the assurance capabilities.

## 8. Deterministic tooling implications

Preserve the previously proposed CLI capabilities and consider the following additional command surfaces during governed architectural design:

- `gzreq schema generate`
- `gzreq schema check`
- `gzreq schema diff`
- `gzreq schema validate`
- `gzreq validate requirements`
- `gzreq validate acceptance`
- `gzreq render ears`
- `gzreq render gherkin`

These are proposed capability boundaries, not ratified command signatures.

Establish deterministic verification of:

- Schema generation.
- Runtime validation.
- Published schema validation.
- Round-trip serialization.
- Malformed input rejection.
- Schema compatibility.
- Generated artifact drift.
- Reference integrity.
- Requirements-to-acceptance traceability.

Follow the established Python, uv, unittest, skills-first, and GZLite engineering conventions.

## 9. Assurance boundaries

Pydantic validation and JSON Schema validation establish selected structural properties. Neither establishes semantic correctness, requirements completeness, adequate acceptance coverage, or fitness for purpose.

Preserve the distinction among:

- Structural validity.
- Semantic validity.
- Behavioral correctness.
- Formal assurance.
- Executable evidence.
- Human authorization.

The governing principle remains:

**Agents reason. Deterministic tools enforce. Humans authorize.**

## 10. Continuity and incorporation

Incorporate this addendum into the project's persistent intellectual and governance records using the applicable GZLite conventions.

Preserve the original prompt and inherited provenance artifacts.

Do not rewrite historical materials as though these decisions had already been made when those materials were created.

Record the addendum's provenance, authority, relationship to the original prompt, and implications for subsequent product formation.

If the original task has already been completed, do not repeat repository creation or publication. Incorporate the addendum through the appropriate governed continuity process.

If the original task remains in progress, continue from the current verified state.

## 11. Scope and stop condition

This addendum establishes binding product direction. It does not expand the immediate implementation authorization.

Do not prematurely implement the Pydantic models, EARS engine, Gherkin subsystem, schema infrastructure, CLI, or assurance engine.

The original repository establishment task and its stop condition remain in force.

Upon completion, explicitly acknowledge this addendum in the strategic, operational, and tactical handoff.

Ensure the next governed product formation session inherits these decisions.

---

**END OF ADDENDUM 001**

The original assignment remains authoritative except where explicitly supplemented above. Continue from the current state. Do not restart.
