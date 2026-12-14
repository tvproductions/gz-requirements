# Release integrity: notation examples

All examples are illustrative, not approved requirements or complete executable formal models.

## EARS

| Pattern | Keywords |
|---|---|
| Ubiquitous | SHALL |
| Event-driven | WHEN |
| State-driven | WHILE |
| Unwanted behavior | IF–THEN |
| Optional feature | WHERE |

```text
REQ-001
WHEN a release is requested,
the governance system SHALL verify
all mandatory quality gates.

IF any mandatory quality gate fails,
THEN the governance system SHALL
prevent the release.
```

## Gherkin

```gherkin
Feature: Release governance
  Scenario: Failed quality gate
    Given a release candidate
    And a mandatory quality gate has failed
    When release authorization is requested
    Then authorization is denied
```

Concrete behavioral scenarios lend themselves to executable acceptance testing.

## KAOS-inspired goal decomposition

```mermaid
flowchart TD
 G[Achieve release integrity] --> A[Verify quality gates]
 G --> B[Establish traceability]
 G --> C[Authorize release]
 A -.-> V([Verifier])
 B -.-> S([Secretary])
 C -.-> R([Release manager])
```

KAOS also addresses obstacles and responsibility assignment to human or computational agents. Diagram simplified, not full KAOS syntax.

## Problem Frames

```mermaid
flowchart LR
 M[[Governance machine]] --- Q[Quality gates]
 M --- P[Release process]
 R([Release integrity]) -.- Q
 R -.- P
```

Illustrative problem diagram, not full Problem Frames syntax. Requirements concern effects in the world, not simply behaviors inside the machine.

## OCL

```ocl
context Release
inv AllGatesPassed:
    self.authorized implies
    self.gates
        ->select(g | g.mandatory)
        ->forAll(g | g.passed)
```

## Alloy

```alloy
sig Gate {}
sig Release {
    mandatory: set Gate,
    passed: set Gate
}
sig Authorized in Release {}
assert ReleaseIntegrity {
    all r: Authorized |
        r.mandatory in r.passed
}
check ReleaseIntegrity for 5
```

Without additional constraints, Alloy can find a counterexample. Bounded checking is not proof of an implementation.

## TLA+

```tla
ReleaseIntegrity ==
    [](authorized =>
        mandatoryGates \subseteq passedGates)
```

Useful for concurrent processes, distributed systems and agent orchestration. This is a property fragment, not a complete module.

## Temporal logic

Safety: □(Released ⇒ GatesPassed). Something undesirable never happens.
Liveness: □(Requested ⇒ ◇Resolved). Something desirable eventually happens.

## Early proposed JSON representation (superseded by seed schema, retained for provenance)

```json
{
  "id": "REQ-001",
  "type": "unwanted_behavior",
  "condition": "Any mandatory quality gate fails",
  "subject": "Governance system",
  "obligation": "Prevent release authorization",
  "priority": "mandatory",
  "traces_to": ["GOAL-001"],
  "acceptance_criteria": ["AC-001"],
  "verification": ["TEST-001"]
}
```

Rendered: IF any mandatory quality gate fails, THEN the governance system SHALL prevent release authorization.

## Seed representation

```json
{
  "id": "REQ-RELEASE-001",
  "revision": 1,
  "status": "proposed",
  "owner": "Release Manager",
  "origin": "Illustrative release integrity goal; not ratified",
  "goals": ["GOAL-RELEASE-001@1"],
  "assumptions": ["ASM-GATE-001@1"],
  "pattern": "unwanted",
  "fault": "any mandatory quality gate for the candidate has failed",
  "subject": "the governance system",
  "modality": "SHALL",
  "response": "deny release authorization for that candidate",
  "priority": "mandatory",
  "acceptance": ["AC-RELEASE-001@1"],
  "verification": ["VER-RELEASE-001@1"]
}
```

Rendered: IF any mandatory quality gate for the candidate has failed, THEN the governance system SHALL deny release authorization for that candidate.
