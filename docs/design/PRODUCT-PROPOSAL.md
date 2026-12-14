# Product proposal — gz-requirements
Status: proposed; not an approved PRD.

## Mission and boundaries
Requirements engineering for governed human–AI collaboration: intent to independently verifiable obligations. Own methodology, canonical representations, traceability and associated assurance tooling. Do not own the consuming project's lifecycle, governance authority, agent execution or release authorization. Standalone vertical discipline package, usable independently of GZKit or lightweight GovZero; no mandatory dependency or implied interoperability. gz-skills owns portable horizontal disciplines; tier packages own deterministic operations. Avoid duplicate workflow ownership.

## Identity
Proposed repository tvproductions/gz-requirements; Python package and CLI gzreq; skills prefix gzr-; initial milestone 0.1.0; MIT proposed, not granted; use skills-first starter, uv, unittest, JSON canonical. Markdown/diagrams/rendered EARS and Gherkin derived from canonical records; native models/tests/raw evidence retained by reference. YAML front matter only for skill discovery. No ENV configuration, Make, TypeScript. Confirm Python version from starter policy (GZKit README currently says 3.14+).

## Notation stack
KAOS (goals, obstacles, responsibility); Jackson Problem Frames (machine/world, assumptions); EARS (atomic normative obligations); Gherkin (observable acceptance); JSON Schema and Design by Contract (structural and semantic constraints); selective Alloy (relational properties) and TLA+ (temporal/concurrent behavior); executable evidence and assurance arguments. Zave–Jackson K,S entails R: specification and domain assumptions must satisfy requirements. Structural validation is not semantic validation; bounded models are not implementation proofs. Routine assurance uses EARS/acceptance/tests/traceability; elevated adds assumptions, contracts, negative/boundary scenarios; critical adds justified formal assurance and explicit authority. Assurance depth is independent of governance lanes.

## Domain model candidates
Intent, goal, obstacle, context, domain assumption, requirement, acceptance criterion, contract, formal property, verification, evidence, baseline, change proposal, review finding, responsibility assignment, external reference and typed trace edges. Stable identity, exact revisions, immutable artifact references, lifecycle and ownership. Define cardinalities, permitted edge types and lifecycle transitions before implementation. Goal decomposition needs AND/OR semantics. Trace graph: goal → requirement → acceptance/contract → work package → verification → evidence → release decision. External work/release packages are references, not owned lifecycle entities. Reverse links derivable. JSON graph initially, no graph database required. Preserve superseded revisions. Missing, stale, skipped evidence is not passing evidence. Exceptions distinct from passes.

## Skills and proposed tools
| Skill | Command candidates |
|---|---|
| gzr-router | gzreq status |
| gzr-frame | gzreq validate context |
| gzr-specify | gzreq validate requirements; gzreq render ears |
| gzr-challenge | gzreq audit |
| gzr-baseline | gzreq baseline; gzreq impact |
| gzr-assure | gzreq coverage; gzreq trace |
| gzr-release | gzreq readiness |
Creator frames/specifies; Adversary independently challenges; Secretary maintains revisions and trace; delegated verifier assures; Release Manager evaluates readiness under consumer authority. Humans authorize. Commands are proposals only. CLI can check identity, shape, graph integrity, coverage, stale evidence and baseline consistency; cannot establish correctness of human intent or confer authority. Baseline authorization must be externally grounded, not inferred from a JSON flag.

## Target structure
AGENTS.md, README.md, LICENSE (after approval), CHANGELOG.md, pyproject.toml, uv.lock, .python-version; docs/canon/{charter,rulebook}.md, docs/design/{PRD,architecture,domain-model,roadmap}.md, docs/adr/, docs/methodology/, docs/evidence/, skills/, schemas/, examples/, src/gzreq/, tests/, .github/workflows/. Adopt actual starter structure rather than blindly creating placeholders.

## Proposed roadmap (not commitments)
- 0.1.0 Foundation: charter, rulebook, PRD, seven skills, schemas/examples and boundaries.
- 0.2.0 Deterministic core: domain model, schema validation, EARS renderer, identity and references.
- 0.3.0 Traceability: graph, coverage, impact, orphan detection and baselines.
- 0.4.0 Agent-native workflows: plugin packaging, routing, adversarial review and cross-harness tests.
- 0.5.0 Assurance: Gherkin, contracts, evidence binding, selective Alloy/TLA+ integration.
- 0.6.0 GovZero alignment: explicit optional adoption contracts for GZKit and lightweight ecosystem.
- 1.0.0 Stable contracts, reproducible verification and demonstrated adoption.

## Foundation exit criteria (proposed)
Human-approved charter and PRD; reviewed domain model and ADRs; coherent skill names and packaging plan; example and schema validation; documented semantic limitations; no false readiness claims. Subsequent releases require actual executable evidence and adoption under consumer policy.
