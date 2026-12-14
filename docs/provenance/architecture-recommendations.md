# Architecture recommendations — proposals only

Repository: tvproductions/gz-requirements. Title: GovZero Requirements Engineering. Description: Requirements engineering for governed human–AI collaboration. Skills, canonical specifications, traceability, and deterministic assurance tooling.

Proposed Python package and CLI `gzreq`, skill prefix `gzr-`, MIT license (requires approval), 0.1.0 initial milestone, JSON canon, skills-first. Confirm actual starter and project conventions rather than blindly imposing layout. No mandatory GZKit dependency. Earlier CLI example used `gz re`; later standalone CLI supersedes this as a proposal, not a ratified choice.

## Target tree

```text
gz-requirements/
├── AGENTS.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── pyproject.toml
├── uv.lock
├── .python-version
├── docs/
│   ├── canon/{charter,rulebook}.md
│   ├── design/{PRD,architecture,domain-model,roadmap}.md
│   ├── adr/
│   ├── methodology/
│   └── evidence/
├── skills/
│   ├── gzr-router/
│   ├── gzr-frame/
│   ├── gzr-specify/
│   ├── gzr-challenge/
│   ├── gzr-baseline/
│   ├── gzr-assure/
│   └── gzr-release/
├── schemas/
├── examples/
├── src/gzreq/
├── tests/
└── .github/workflows/
```

## Conceptual domain model

```mermaid
flowchart TD
 I[Intent] --> G[Goal]
 O[Obstacle] --- G
 G --> R[Requirement]
 D[Domain assumption] --> R
 R --> A[Acceptance criterion]
 R --> C[Contract]
 R --> F[Formal property]
 A --> V[Verification]
 C --> V
 F --> V
 V --> E[Evidence]
```

Additional entities: baseline, change proposal, review finding, responsibility assignment, external reference, context and trace edges. Versioned stable identity, independently addressable objects. Typed edge semantics, cardinality, lifecycle transitions unresolved. External work/release packages references rather than owned entities. JSON graph first, no graph database needed. Reverse links derivable. Missing/stale/skipped evidence not passing evidence; exceptions distinct from passes.

## Skill–tool pairing

| Skill | Proposed command |
|---|---|
| gzr-router | gzreq status |
| gzr-frame | gzreq validate context |
| gzr-specify | gzreq validate requirements; gzreq render ears |
| gzr-challenge | gzreq audit |
| gzr-baseline | gzreq baseline; gzreq impact |
| gzr-assure | gzreq coverage; gzreq trace |
| gzr-release | gzreq readiness |

Earlier `gz re` command set: validate, render, trace, coverage, baseline, impact REQ-001, verify, audit. CLI candidates check structure, identity, reference integrity, orphan requirements, missing acceptance, unauthorized changes, stale evidence. Cannot determine semantic correctness or confer approval. Agent reasoning, deterministic enforcement, human judgment.

## Boundary statement

GZ-Requirements owns requirements engineering methodology, representations, traceability, and associated assurance tooling. It does not own the consuming project's development lifecycle, governance authority, agent execution, or release authorization.
