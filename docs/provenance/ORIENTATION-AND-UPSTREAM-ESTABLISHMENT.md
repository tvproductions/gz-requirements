# GZ-Requirements — Project Orientation and Upstream Repository Establishment

## 1. Mission

You are operating in the local `gz-requirements` repository, initialized from a Git bundle containing substantial prior human–AI collaboration, requirements engineering methodology, foundational product artifacts, agent skills, schemas, examples, architectural recommendations, and intellectual provenance.

Your immediate mission is to orient yourself to this work, establish the canonical upstream GitHub repository, preserve the complete intellectual inheritance, and prepare the project for subsequent governed product formation.

This is not a greenfield design exercise. Substantial intellectual work has already occurred. Preserve it, understand it, challenge it where appropriate, and build upon it.

## 2. GovZero lineage and methodological alignment

GZ-Requirements belongs to the GovZero family of projects.

Understand the distinctions among these initiatives:

- **GovZero:** The overarching philosophy of governed human–AI collaboration and software engineering.
- **GZLite:** The author's lightweight, practical methodology for governed human–AI software engineering.
- **GZKit:** The author's magnum opus — a substantially more ambitious and comprehensive realization of the GovZero philosophy as cognitive and governance infrastructure.
- **GZ-Skills:** The canonical library of portable engineering disciplines expressed through agent skills.
- **Superpowers Backplane:** Supporting infrastructure for lifecycle coordination and continuity, whose precise responsibilities shall be established from its current canon.
- **GZ-Requirements:** A specialized, vertical discipline package for requirements engineering.

**GZ-Requirements shall be developed using GZLite and shall be designed to be usable with either GZLite or GZKit, as well as independently of both.**

Do not characterize GZLite as merely a configuration, reduced operating mode, or implementation variant of GZKit. They represent distinct levels of methodological and architectural ambition within the broader GovZero philosophy.

GZ-Requirements must not depend on the completion or maturity of GZKit.

The development governance of GZ-Requirements and the governance environments in which it may be consumed are separate architectural concerns.

## 3. Ecosystem orientation

Inspect the current authoritative repositories and documentation within:

https://github.com/orgs/tvproductions/repositories

Pay particular attention to:

- GZLite.
- GZKit.
- `tvproductions/gz-skills-first-starter`.
- `tvproductions/gz-skills`.
- `tvproductions/superpowers-backplane`.
- Superpowers and its applicable engineering disciplines.

Discover exact repository locations and current versions where necessary.

Do not rely exclusively on historical descriptions contained in the inherited provenance archive. The ecosystem continues to evolve.

Establish the current conventions for:

- Skills-first repository initialization.
- Agent skill ownership and naming.
- Skill routing and discovery.
- Deterministic skill–tool pairing.
- Project governance.
- Architectural decisions.
- Product requirements documents.
- Quality and verification obligations.
- Release management.
- Human authorization.
- Session continuity and handoff.

Use the applicable GZLite methodology and installed GovZero skills when performing this task.

Do not initialize GZKit or introduce a competing governance lifecycle into this repository.

## 4. Intellectual inheritance

Read and understand the complete inherited repository.

Begin with:

- `AGENTS.md`
- `README.md`
- `RULEBOOK.md`
- `docs/handoff/ONBOARD.md`
- `docs/provenance/ONBOARD-SUPPLEMENT.md`
- Every file under `docs/provenance/`
- All existing schemas.
- All existing examples.
- All existing agent skills.
- All architectural, product, and roadmap proposals.

Reconcile these paths against the actual repository contents.

The supplemental provenance archive preserves the intellectual rationale, notation examples, conceptual diagrams, ecosystem analysis, architecture recommendations, proposed decisions, scholarly foundations, and substantive conversations that originated this project.

Treat the archive as intellectual inheritance, not automatically ratified canon.

Distinguish among:

- Established intellectual foundations.
- Existing implemented artifacts.
- Proposed architectural decisions.
- Human-endorsed product directions.
- Unratified recommendations.
- Illustrative examples.
- Unimplemented capabilities.
- Open questions.
- Historical assumptions requiring contemporary verification.

Do not discard, overwrite, or summarize away the original intellectual inheritance.

Do not restart the product design from first principles.

Preserve the original Git history and the provenance of all inherited work.

## 5. Product identity

The canonical repository identity shall be:

| Attribute | Value |
|---|---|
| Organization | `tvproductions` |
| Repository | `gz-requirements` |
| Product name | GZ-Requirements |
| Description | Requirements engineering as cognitive infrastructure for governed human–AI collaboration. |
| Visibility | Public |
| Default branch | `main` |
| License | MIT, subject to verification of inherited licensing |
| Primary language | Python |
| Package manager | uv |
| Proposed Python package | `gzreq` |
| Proposed CLI | `gzreq` |
| Proposed skill prefix | `gzr-` |
| Development governance | GZLite |
| Development methodology | Skills-first |
| Product interoperability | GZLite, GZKit, and standalone consumption |
| Canonical structured representation | JSON |

Preserve the repository description exactly:

**Requirements engineering as cognitive infrastructure for governed human–AI collaboration.**

This description expresses the project's intellectual identity, not merely its implementation characteristics.

GZ-Requirements is not simply a requirements management application, a specification generator, a collection of prompts, or an agent wrapper.

It is intended to become a substantive requirements engineering discipline package for the agentic computing era.

## 6. Intellectual and methodological foundations

Preserve and develop the seven-layer requirements engineering methodology established in the inherited work.

| Layer | Principal notation or technique | Governing concern |
|---|---|---|
| Intentional | KAOS, selectively iStar | Goals, obstacles, responsibilities, and intentions |
| Contextual | Michael Jackson's Problem Frames | Problem boundaries, domain knowledge, environmental assumptions |
| Normative | EARS | Explicit obligations and prohibitions |
| Behavioral | Gherkin | Observable behavior and acceptance criteria |
| Contractual | JSON Schema and Design by Contract | Structural contracts, preconditions, postconditions, invariants |
| Formal | Alloy, TLA+, temporal logic | Relational correctness, safety, liveness, concurrency |
| Evidentiary | Executable verification and assurance arguments | Independently reviewable evidence of requirements satisfaction |

The methodology draws upon established requirements engineering scholarship rather than presenting established disciplines as novel inventions of agentic software development.

Preserve the scholarly foundations associated with:

- Michael Jackson.
- Pamela Zave.
- Axel van Lamsweerde.
- Klaus Pohl.
- Ian Sommerville.
- Karl Wiegers and Joy Beatty.
- Daniel Jackson.
- Leslie Lamport.
- The developers of EARS.

Preserve the Zave–Jackson formulation:

`K, S ⊨ R`

The system specification, in conjunction with the domain knowledge and assumptions, must satisfy the requirements.

Requirements engineering is not merely requirements gathering.

Specification-driven development is not, by itself, requirements engineering.

A specification presupposes that intellectual work has already occurred to discover, negotiate, reconcile, and articulate defensible requirements.

A passing test suite does not establish that the right problem was solved.

A perfectly governed implementation of an incorrect requirement is still a failure.

## 7. Foundational architectural boundaries

Preserve the following product boundary:

> GZ-Requirements owns requirements engineering methodology, representations, traceability, and associated assurance tooling. It does not own the consuming project's development lifecycle, governance authority, agent execution, or release authorization.

GZ-Requirements shall be a vertical discipline package rather than another general-purpose governance framework or agent harness.

Its architecture should support:

- Consumption within GZLite-governed projects.
- Consumption within GZKit-governed projects.
- Independent consumption outside the GovZero ecosystem.
- Agent-assisted requirements engineering.
- Human-led requirements engineering.
- Deterministic verification of structural and referential integrity.

Neither GZLite nor GZKit should be a mandatory runtime dependency.

Do not require GZLite and GZKit to interoperate with each other.

Maintain:

- One canonical requirements engineering methodology.
- One normative requirements engineering rulebook.
- One canonical domain model.
- One canonical skill catalog.
- One deterministic tooling implementation.
- Explicit and justified integration boundaries.

Avoid separate product forks for GZLite and GZKit.

Where integration-specific behavior is necessary, establish explicit contracts or adapters outside the governance-independent core.

Respect the consuming project's authority, lifecycle, gates, evidence policies, and human attestation requirements.

Do not duplicate the responsibilities of GZLite, GZKit, GZ-Skills, Superpowers Backplane, or the consuming agent harness.

## 8. Engineering philosophy

Preserve the established GovZero division of responsibility:

**Agents reason. Deterministic tools enforce. Humans authorize.**

Agent skills perform semantic and intellectual work, including:

- Elicitation.
- Problem framing.
- Goal decomposition.
- Specification.
- Negotiation support.
- Adversarial challenge.
- Identification of ambiguities.
- Requirements impact analysis.
- Assurance reasoning.

Deterministic tools enforce machine-checkable obligations, including:

- Schema validity.
- Identifier uniqueness.
- Referential integrity.
- Revision discipline.
- Baseline integrity.
- Traceability.
- Coverage.
- Evidence binding.
- Reproducible reporting.

Humans retain authority over intention, judgment, acceptable risk, approval, and attestation.

Deterministic tooling must not claim that structural validity establishes semantic correctness.

An agent must not acquire approval authority merely by invoking a skill.

The product shall preserve the distinction between evidence generation, evidence evaluation, and authorized acceptance.

## 9. Inherited product direction

Preserve the original rulebook and its twenty governance concerns:

- Intent provenance.
- Problem boundaries.
- Goals and obstacles.
- Approval authority.
- Requirements identity.
- Atomicity.
- EARS patterns.
- Semantic precision.
- Design separation.
- Canonical representation.
- Acceptance criteria.
- Behavioral coverage.
- Contracts and invariants.
- Formal assurance escalation.
- Traceability.
- Requirements baselining.
- Specification drift.
- Evidence integrity.
- Independent review.
- Release authorization.

Preserve the seven proposed agent skills:

| Skill | Responsibility |
|---|---|
| `gzr-router` | Route requirements engineering work |
| `gzr-frame` | Elicit and frame intentions, goals, assumptions, and problem boundaries |
| `gzr-specify` | Construct atomic requirements and acceptance criteria |
| `gzr-challenge` | Independently challenge requirements and assurance claims |
| `gzr-baseline` | Govern requirements identity, revisions, baselines, and changes |
| `gzr-assure` | Establish contracts, formal properties, verification, and evidence |
| `gzr-release` | Reconcile requirements satisfaction with release readiness |

Reconcile the proposed skill naming with the inherited files and current ecosystem conventions. Do not silently rename or discard artifacts during repository establishment.

The receiving agent shall preserve the proposed direction of requirements as first-class, independently addressable, versioned governance objects.

The eventual domain model should consider:

- Intentions.
- Goals.
- Obstacles.
- Domain assumptions.
- Requirements.
- Acceptance criteria.
- Contracts.
- Formal properties.
- Verification procedures.
- Evidence.
- Baselines.
- Change proposals.
- Review findings.
- Responsibility assignments.
- External governance references.
- Typed traceability relationships.

The resulting requirements knowledge graph should initially be representable in JSON without requiring a graph database.

These are inherited product directions, not authorization to implement the entire domain model now.

## 10. Deterministic tooling direction

Follow the established GovZero preference for pairing agent skills with deterministic Python CLI capabilities.

Preserve the proposed `gzreq` command surface, including:

```text
gzreq status
gzreq validate context
gzreq validate requirements
gzreq render ears
gzreq audit
gzreq baseline
gzreq impact
gzreq coverage
gzreq trace
gzreq readiness
```

These commands represent proposed capability boundaries. Their final syntax, contracts, semantics, architecture, and implementation shall be established through governed product formation.

Favor JSON as the canonical structured representation.

Human-readable Markdown, EARS statements, diagrams, and appropriate behavioral representations may be generated from canonical structured records.

Formal specifications and executable verification artifacts may retain their appropriate native representations.

Do not introduce unnecessary configuration languages, runtime dependencies, databases, orchestration frameworks, or agent harness dependencies.

Do not implement the CLI during upstream repository establishment.

## 11. Immediate task — repository preflight

Before creating or publishing the upstream repository:

1. Verify GitHub CLI availability and authentication.

```bash
gh --version
gh auth status
```

2. Verify the local repository identity and state.

```bash
git rev-parse --show-toplevel
git status
git branch --show-current
git remote -v
git log --oneline --decorate -10
```

3. Check whether the intended upstream repository already exists.

```bash
gh repo view tvproductions/gz-requirements
```

Distinguish a genuinely nonexistent repository from authentication, authorization, connectivity, or other API failures.

4. Inspect the repository for credentials, secrets, private information, inappropriate personal material, and third-party content that may not be suitable for public publication.

Inspect relevant Git history as well as the current working tree.

5. Confirm that the original seed artifacts and supplemental intellectual provenance archive are present.

6. Verify that inherited licensing is compatible with the intended MIT-licensed public project. Do not silently relicense third-party material.

7. Review pending working-tree changes and identify any uncommitted provenance materials.

8. Preserve all existing commits and establish that the intended publication includes the inherited intellectual work.

9. Identify applicable GZLite procedures and relevant installed skills for repository establishment, Git synchronization, and public publication.

If preflight identifies a material conflict, stop at the appropriate authority boundary and report it.

Do not silently remove or rewrite historical artifacts to resolve publication concerns.

## 12. Establish the canonical upstream repository

If the intended repository does not already exist and preflight succeeds, create it using the authenticated GitHub CLI.

The intended operation is:

```bash
gh repo create tvproductions/gz-requirements \
  --public \
  --description "Requirements engineering as cognitive infrastructure for governed human–AI collaboration." \
  --source=. \
  --remote=origin \
  --push
```

Adapt the command to the actual host shell and observed repository state.

If an `origin` remote already exists, inspect it before taking action.

A repository cloned from a Git bundle may already have an `origin` pointing to the local bundle file. If so, preserve the provenance of that remote and deliberately establish the canonical GitHub tracking relationship. Rename the existing remote if appropriate rather than blindly overwriting it.

If the upstream repository already exists:

- Inspect its configuration.
- Inspect its history.
- Compare local and remote ancestry.
- Establish the correct tracking relationship.
- Reconcile differences through appropriate governed Git procedures.

Do not force-push.

Do not discard historical commits.

Do not overwrite unrelated upstream work.

Do not initialize an unrelated remote history through unnecessary README or license generation.

Preserve the original seed commits and all subsequent legitimate provenance commits.

## 13. Configure upstream repository metadata

Apply the following GitHub topics:

```bash
gh repo edit tvproductions/gz-requirements \
  --add-topic govzero,gzlite,gzkit,requirements-engineering,agentic-engineering,formal-methods,traceability,human-ai-collaboration,software-engineering,agent-skills
```

Ensure that the repository description and visibility match the established identity.

Verify that `main` is the default branch. Correct it where necessary and authorized.

Do not create a GitHub release or version tag.

The inherited starter pack contains preliminary version designations. These do not constitute a ratified product release.

The `0.1.0` foundation release remains a subsequent governed product formation objective.

## 14. Verify upstream publication

Use the authenticated GitHub CLI and Git to verify the result.

```bash
gh repo view tvproductions/gz-requirements \
  --json nameWithOwner,description,visibility,url,defaultBranchRef,repositoryTopics

git remote -v
git fetch origin
git status
git log --oneline --decorate -10
git ls-remote --heads origin
git rev-parse HEAD
git rev-parse origin/main
```

Adapt these commands if the verified branch or remote state requires it.

Establish that:

- The upstream repository exists.
- Its canonical URL is correct.
- Its description is exact.
- Its visibility is public.
- Its default branch is correct.
- Its topics are correct.
- Local and upstream histories agree.
- Local tracking is configured correctly.
- All intended seed and provenance artifacts are present upstream.
- The original historical commits remain reachable.
- The working tree is clean, or any remaining changes are explicitly reported.
- No unintended release or tag was created.

Collect actual command results as evidence. Do not manufacture or infer successful publication from the absence of an error message.

## 15. Subsequent governed product formation

The immediate task is repository orientation, preservation, and upstream establishment.

The following work is anticipated but not yet authorized for implementation:

- GZLite alignment and skills-first starter adoption.
- Project charter.
- Product requirements document.
- Foundational architectural decisions.
- Requirements engineering domain model.
- Canonical schemas and traceability semantics.
- Rulebook refinement.
- Skill ownership and routing.
- Deterministic CLI contracts.
- Governance-independent core architecture.
- GZLite interoperability.
- GZKit interoperability.
- Standalone consumption.
- Plugin and distribution packaging.
- Automated verification.
- Foundation-release scope.
- Acceptance and assurance obligations.
- Demonstration through real project adoption.

Preserve the inherited proposed roadmap:

| Release | Proposed objective |
|---|---|
| 0.1.0 | Intellectual and architectural foundation |
| 0.2.0 | Deterministic requirements core |
| 0.3.0 | Traceability, coverage, and impact analysis |
| 0.4.0 | Agent-native workflows and distribution |
| 0.5.0 | Contracts, formal assurance, and evidence binding |
| 0.6.0 | Explicit GovZero interoperability |
| 1.0.0 | Stable contracts and demonstrated maturity |

Treat this roadmap as inherited planning material, not as ratified commitments.

Do not implement the entire roadmap at once.

Do not expand the product scope without authorization.

Apply GZLite proportionally and preserve the lightweight character of the development methodology.

## 16. Completion report and handoff

Conclude the immediate task with an evidence-based report organized at three levels.

### Strategic

- Your understanding of GZ-Requirements.
- Its intellectual identity.
- Its relationship to GovZero, GZLite, GZKit, and the surrounding ecosystem.
- Its principal architectural boundaries.

### Operational

- Repository establishment outcome.
- Observed GZLite conventions.
- Applicable skills and tools.
- Intellectual inheritance preservation.
- Any ecosystem alignment concerns.
- Recommended next governed action.

### Tactical

- Repository URL.
- Local and remote commit identifiers.
- Verified GitHub metadata.
- Branch and remote configuration.
- Working-tree state.
- Publication evidence.
- Provenance verification results.
- Commands executed.
- Any discrepancies, blockers, corrective actions, or unresolved concerns.

Explicitly identify inherited proposals that remain unratified.

Record any deviations from this prompt and explain their justification.

Establish an appropriate handoff using the current GZLite and GovZero continuity conventions.

## 17. Stop condition

Stop after orientation, preservation, upstream establishment, verification, and completion reporting.

Await human direction before undertaking product formation, architectural ratification, starter adoption, or implementation.

Execute the authorized repository establishment task rather than merely recommending commands.

Do not confuse initiative with authority.

Do not confuse artifact creation with requirements satisfaction.

Do not confuse successful publication with product maturity.

Preserve the intellectual inheritance and prepare the project for disciplined evolution.

---

**GZ-Requirements: Requirements engineering as cognitive infrastructure for governed human–AI collaboration.**

Developed under GZLite. Complementary to GZKit. Independently useful. Faithful to GovZero.
