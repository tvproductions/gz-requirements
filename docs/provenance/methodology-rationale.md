# Methodology rationale

## Evolution of the stack

Initial six layers: intentional KAOS/iStar (why); contextual Problem Frames (what part of world changes); normative EARS (obligations); behavioral Gherkin (observable behavior); formal Alloy/TLA+ (properties); evidentiary executable tests and assurance cases (satisfaction).

Agent-oriented intermediate stack: KAOS intent → EARS obligation → JSON + JSON Schema representation → Gherkin behavior → Contracts/Alloy/TLA+ correctness → executable verification evidence.

Final seven-layer proposed GovZero flow:

```mermaid
flowchart TD
 A[Intentional: KAOS] --> B[Contextual: Problem Frames]
 B --> C[Normative: EARS]
 C --> D[Behavioral: Gherkin]
 D --> E[Contractual: JSON Schema and Design by Contract]
 E --> F[Formal: Alloy and TLA+]
 F --> G[Evidentiary: executable verification and assurance arguments]
 G --> H[Governed release authorization]
```

JSON canonical for governance representation. Human-readable Markdown, diagrams, EARS statements and Gherkin may be derived; native formal specifications and executable tests remain native. One canonical record, no dual maintenance. Do not imply all diagrams or behavioral scenarios can already be rendered automatically.

## Rules index

GZRE-001 Intent provenance; 002 Problem boundaries; 003 Goals and obstacles; 004 Approval authority; 005 Requirements identity; 006 Atomicity; 007 EARS patterns; 008 Semantic precision; 009 Design separation; 010 Canonical representation; 011 Acceptance criteria; 012 Behavioral coverage; 013 Contracts and invariants; 014 Formal assurance escalation; 015 Traceability; 016 Requirements baselining; 017 Specification drift; 018 Evidence integrity; 019 Independent review; 020 Release authorization. Normative SHALL, SHALL NOT, SHOULD, MAY. See original RULEBOOK.md for full rules.

## Skills

| Original | Proposed new name | Role | Purpose |
|---|---|---|---|
| gz-re-frame | gzr-frame | Creator | Elicit intentions, establish boundaries, assumptions, goals |
| gz-re-specify | gzr-specify | Creator | Atomic EARS, structured records, acceptance criteria |
| gz-re-challenge | gzr-challenge | Adversary | Ambiguity, omissions, contradictions, vacuous tests, counterexamples |
| gz-re-baseline | gzr-baseline | Secretary | Identity, revisions, traceability, authorized changes |
| gz-re-assure | gzr-assure | Delegated verifier | Contracts, formal methods and executable verification |
| gz-re-release | gzr-release | Release Manager | Reconcile requirements and evidence, release readiness |
| — | gzr-router | Routing | Unified entry point; preserve active consumer lifecycle |

## Traceability

```mermaid
flowchart TD
 G[Goal: GOAL-001] --> R[Requirement: REQ-001] --> A[Acceptance criteria / contracts: AC-001] --> W[Work package: WP-001] --> V[Verification procedure: VER-001] --> E[Evidence: EVD-001] --> P[Release decision: RP-001]
 P -. Traceability and change impact .-> G
```

| Assurance depth | Required techniques (proposed) |
|---|---|
| Routine | EARS, acceptance criteria, tests, traceability |
| Elevated | Routine + explicit contracts, assumptions, negative and boundary scenarios |
| Critical | Elevated + justified formal assurance, failure analysis, explicit release authority |

Independent of Lite/Heavy lanes; no blanket mandatory Alloy/TLA+. Agents reason; tools enforce; humans authorize. Evidence of passing tests is not evidence of correct problem selection.
