# GovZero Requirements Engineering Rulebook

**Proposed standard — v0.1.0** | Status: draft for adoption

## 1. Charter

GovZero SHALL govern the transformation of stakeholder intent into independently verifiable system obligations. Requirements engineering precedes and continues through implementation. A passing test suite does not establish that the right problem was solved.

The normative terms SHALL, SHALL NOT, SHOULD and MAY express obligation, prohibition, recommendation and permission. This draft introduces a requirements layer; it does not supersede the existing charter, gate definitions, release ceremonies or ledger policies. Integrate through an approved governance change.

## 2. Notation stack

| Layer | Notation | Canonical artifact | Purpose |
|---|---|---|---|
| Intent | KAOS-inspired goal decomposition | Goal records | Why; goals, obstacles, responsibility |
| Context | Jackson-inspired problem framing | Context records | World, machine, assumptions, interfaces |
| Obligation | EARS | Requirement records | What must or must not occur |
| Behavior | Gherkin | Acceptance records | Observable examples and boundaries |
| Contract | JSON Schema / Design by Contract | Schemas and contracts | Structure, preconditions, postconditions, invariants |
| Formal assurance | Alloy / TLA+ | Versioned models and check results | Relational or temporal properties where warranted |
| Evidence | Executable verification / assurance argument | Evidence records | Why satisfaction is credible |

JSON is canonical for governance records; Markdown, diagrams and rendered EARS/Gherkin are derived review views. Formal models, test source and raw tool outputs remain native versioned artifacts referenced by JSON. JSON is not a substitute for semantic formalism. No YAML governance records, environment-variable configuration or Make dependency is introduced.

## 3. Rules

### Intent and scope

- **GZRE-001 — Provenance.** Each goal SHALL identify its originating stakeholder or authoritative source, intended outcome, and accountable owner. Agents SHALL distinguish stated intent from inference and proposal.
- **GZRE-002 — Problem boundary.** Before approving requirements, identify the machine, relevant world domains, controlled and observed phenomena, domain assumptions, exclusions and external dependencies. Unknowns SHALL be explicit.
- **GZRE-003 — Goals and obstacles.** Decompose goals into necessary subgoals, document AND/OR semantics where material, identify obstacles and assign ownership. A goal is not satisfied merely because a child requirement exists.
- **GZRE-004 — Authority.** Agents MAY propose goals, assumptions and requirements; only delegated authority MAY approve them. Conflicts and consequential uncertainty SHALL be escalated, not resolved silently.

### Normative requirements

- **GZRE-005 — Identity.** Each requirement SHALL have a stable ID, revision, owner, lifecycle status, origin and links to goals. IDs SHALL NOT be recycled. Material changes create a new revision; preserve superseded history.
- **GZRE-006 — Atomicity.** Each requirement SHALL express one independently assessable obligation or prohibition, using EARS. Split independent obligations; keep compound conditions where necessary to preserve meaning.
- **GZRE-007 — EARS patterns.** Use ubiquitous (The system SHALL...), event (WHEN...), state (WHILE...), unwanted behavior (IF... THEN...), optional feature (WHERE...), or explicit combinations. Do not use pattern keywords as substitutes for precise conditions.
- **GZRE-008 — Precision.** Define terms, units, thresholds, time bounds, relevant actors and observability. Avoid subjective adjectives, hidden quantifiers and ambiguous pronouns. Prohibitions SHALL be explicit. Do not invent thresholds to resolve ambiguity.
- **GZRE-009 — Design separation.** State desired outcomes and constraints before prescribing solutions. Mandated implementation constraints SHALL cite their authority; architecture choices SHALL trace to requirements, not masquerade as stakeholder needs.
- **GZRE-010 — Canonicality.** Store EARS components in JSON and derive the readable statement deterministically. Do not maintain independent normative prose. JSON Schema validation establishes shape only; semantic review remains mandatory.

### Behavior and contracts

- **GZRE-011 — Acceptance.** Each approved requirement SHALL identify a verification method and at least one acceptance criterion or justified non-scenario criterion. Gherkin scenarios describe externally observable behavior, not incidental internals unless required.
- **GZRE-012 — Coverage.** Consider nominal, boundary, failure, forbidden and recovery behavior where applicable. Record justified exclusions. Examples do not prove universal properties.
- **GZRE-013 — Contracts.** Specify interface schemas, semantic invariants, preconditions, postconditions and failure semantics as applicable. A structurally valid payload can still be semantically invalid.
- **GZRE-014 — Formal escalation.** For high-consequence relational constraints, consider Alloy; for concurrency, authorization protocols, retries, deadlocks and temporal obligations, consider TLA+. Record the chosen assurance method or waiver. A bounded check SHALL disclose scope; a model result SHALL NOT be presented as proof of implementation correctness.

### Traceability and change

- **GZRE-015 — Trace chain.** Maintain goal → requirement → acceptance/contract → work package → verification → evidence → release decision. Links SHALL resolve to exact revisions or immutable artifacts. Reverse links MAY be derived.
- **GZRE-016 — Baseline.** Freeze approved requirement revisions in a versioned baseline before governed implementation. Exploratory work MAY precede approval but SHALL NOT be represented as approved delivery.
- **GZRE-017 — Drift.** Changes to meaning, scope, constraints or acceptance obligations require an explicit change proposal, impact analysis and authorized rebaseline. Implementation difficulty is not permission to weaken a requirement. Formatting-only changes remain auditable.
- **GZRE-018 — Evidence.** Evidence SHALL identify the requirement revision, verification procedure, result, artifact or commit, execution context and limitations. Planned, skipped or stale checks SHALL NOT count as passed.
- **GZRE-019 — Independent review.** The Adversary SHALL challenge assumptions, omissions, circular or vacuous criteria, trace coverage, and evidence sufficiency independently of the Creator. Review findings SHALL remain attributable and unresolved findings visible.
- **GZRE-020 — Release.** Release Manager SHALL assess the baseline and evidence, distinguish satisfied/failed/not assessed/waived, and block authorization for unresolved mandatory obligations unless an explicitly authorized exception is permitted by existing governance. Exceptions are not passes.

## 4. Operating protocol

| Stage | Responsible role | Required output / exit condition |
|---|---|---|
| Frame | Creator + stakeholder | Goal/context/assumption records; open questions |
| Specify | Creator | EARS records, acceptance and assurance plan |
| Challenge | Adversary | Findings, counterexamples, unresolved risks |
| Baseline | Secretary + designated approver | Versioned manifest, approval and trace validation |
| Build | Creator | Work package references exact approved revisions |
| Verify | Independent reviewer or delegated verifier | Evidence and satisfaction assessment |
| Close | Release Manager / Council as applicable | Release decision and existing closeout ceremony |

Proposed gate mapping (not a modification of existing gate definitions): Lite uses lightweight framing, EARS, acceptance and evidence across Gates 1–2; Heavy incorporates full framing and assurance planning early, independent challenge and baseline before governed implementation, verification before release, and evidence reconciliation at the existing Gate 5 closeout. Exact placement must be ratified against the current charter.

## 5. Assurance tiers

- **Routine:** EARS, goal trace, acceptance criteria, relevant automated tests, independent review proportional to risk.
- **Elevated:** Routine plus explicit contracts, negative/boundary scenarios, documented domain assumptions and independent evidence review.
- **Critical:** Elevated plus a justified formal assurance plan (model checking, proof or equivalent), failure/recovery analysis and explicit release authority. Formalism is selected by property, not mandated indiscriminately.

These tiers are proposed assurance depth, not replacements for Lite/Heavy lanes.

## 6. Agent interaction contract

Agents SHALL read the approved baseline and governing charter before acting. They SHALL state whether they are operating tactically, operationally or strategically when required by existing GovZero protocol. They SHALL not self-authorize new scope, invent stakeholder intent, fabricate evidence, silently repair the ledger or conflate a suggested edit with an approved change. When blocked, report the unresolved question, impact, options and required authority. Preserve separation between Creator and Adversary reviews; separate sessions or contexts are preferable where practical but do not guarantee independence.

## 7. Adoption

Start with EARS + JSON + acceptance records on one work package. Measure ambiguity findings, trace gaps, rework and evidence coverage. Introduce goal/context artifacts and contracts proportionally; add Alloy or TLA+ when the assurance case warrants it. The bundled example is illustrative and not an approved GovZero requirement. The bundled schema validates requirement record shape, not the full graph or release authorization. No production integration is claimed.
