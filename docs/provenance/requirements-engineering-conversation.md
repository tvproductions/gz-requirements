# Requirements engineering conversation — 2026-12-14

Status: reconstructed substantive conversation record, not a verbatim export or ratified canon. This supplements the original two-commit Git bundle, which retains the generated rulebook, skills, schemas and examples. Consult those originals as well. Presentation-only UI is translated to Markdown/Mermaid; see companion files for examples, decisions and diagrams.

## Turn 1 — Requirements engineering

User: Requirements engineering

Requirements engineering (RE) is the systematic discipline of discovering, negotiating, specifying, validating, and managing what a system must accomplish and the constraints under which it must operate. It is distinct from requirements gathering. Gathering implies that requirements already exist and merely need to be collected. Engineering recognizes that requirements must often be discovered, constructed, reconciled, and refined.

| Activity | Central question |
|---|---|
| Elicitation | What do stakeholders actually need? |
| Analysis and negotiation | What is feasible, necessary, and mutually consistent? |
| Specification | How do we express the requirements precisely? |
| Validation | Have we specified the right system? |
| Management | How do we govern requirements as understanding changes? |

```mermaid
flowchart TD
 P[Problem domain] --> N[Stakeholder needs] --> R[Requirements] --> A[Architecture and design] --> I[Implementation] --> V[Verification and validation]
 V -. Learning and feedback .-> P
```

RE is iterative, not merely an upstream development phase. Foundational scholarship: Michael Jackson (Problem Frames; machine/world distinction); Axel van Lamsweerde (KAOS); Klaus Pohl (systematic RE frameworks); Ian Sommerville (software and systems engineering); Karl Wiegers (practical specifications); Pamela Zave (formal foundations). Zave–Jackson: K,S ⊨ R, where K is domain knowledge/assumptions, S is system specification, and R is requirements. The specification operating within the known domain must satisfy requirements.

As implementation becomes increasingly automated, responsibilities remain: discovering and framing the right problem; establishing domain assumptions and invariants; reconciling conflicting stakeholder intentions; defining acceptable evidence of correctness; maintaining traceability between intention and implementation; governing change without permitting specification drift. Governance without sound RE risks procedural compliance without semantic correctness. Specification-driven development is not requirements engineering: it presupposes the intellectual work necessary to produce a defensible specification. As generation costs fall, determining what software ought to do may increase in relative importance. Restore RE to a central position in computing education and practice.

## Turn 2 — Notations?

User: Notations?

Requirements engineering has a rich family of notations, ranging from informal natural language to mathematically formal specifications. Not all describe the software itself; some describe intentions, obligations, domain relationships, environmental assumptions, and desired outcomes. See notation-catalog.md and notation-examples.md for the full tables, release example, and diagrams. The proposed layered stack: intentional KAOS/iStar; contextual Problem Frames; normative EARS; behavioral Gherkin; formal Alloy/TLA+; evidentiary executable tests and assurance cases. Prioritize van Lamsweerde and Michael Jackson for foundations, EARS for daily practice, Alloy for computationally verifiable specifications. Contemporary specification-driven development has established scholarly antecedents stretching back decades.

## Turn 3 — Which for agents?

User: Which for agents?

Prioritize EARS, Gherkin, selectively Alloy for coding agents. For engineering agentic systems themselves, add KAOS and TLA+. Criteria: low semantic ambiguity; explicit obligations/prohibitions; machine-readable structure; traceability to implementation and evidence; independent verification; resistance to drift. See notation-catalog.md for relative suitability. Layered combination: KAOS intent; EARS obligation; JSON + JSON Schema representation; Gherkin behavior; Contracts/Alloy/TLA+ correctness; executable verification evidence. EARS is the proposed normative language, JSON canonical. Render EARS deterministically; human and agent share one record, not separate maintained versions. See first JSON example in notation-examples.md. EARS is between unrestricted prose and formal mathematics, accessible to human review and negotiation. Creator formulates requirements and implements; Adversary challenges completeness, consistency and assumptions; Secretary maintains canon and traceability; Release Manager establishes satisfaction evidence. Introduce formal methods selectively according to consequence. Start with EARS for high return without excessive burden. Make requirements first-class addressable traceable governance objects, not prose embedded in specifications. This moves specification-driven development toward requirements-driven engineering.

## Turn 4 — Rulebook and skills

User: Make me a mix, for GovZero. I like your flow. Make me a rule book and maybe some agent skills

Generated GovZero Requirements Engineering Rulebook v0.1.0, six skills, JSON schema and example trace. Governing doctrine: Requirements engineering precedes and continues through implementation. A passing test suite does not establish that the right problem was solved. Seven-layer flow and skill mappings in methodology-rationale.md. Original artifacts in first bundle commit; 20 rules and original skills preserved there. GZRE-017 drift: changes to meaning, scope, constraints or acceptance obligations require explicit change proposal, impact analysis, authorized rebaseline; implementation difficulty is not permission to weaken requirements. Each skill has role, procedure, output and stop conditions; invocation grants no approval authority. Example JSON validated against schema (not the entire trace graph). Trace goal → requirement → acceptance/contract → work package → verification → evidence → release decision, with reverse impact. Every released capability traceable upward to intention and downward to evidence. Routine/elevated/critical assurance, separate from Lite/Heavy. Proposed Python CLI: gz re validate/render/trace/coverage/baseline/impact REQ-001/verify/audit. Agents reason; tools enforce; humans authorize. No charter changes, CLI implementation or gate changes; portable skill drafts only. Adoption ADR next.

## Turn 5 — So you know GovZero

User: So you know GovZero

Prior conversation understanding: governance-first engineering; differentiated Lite and Heavy gates and Gate 5 closeout; Creator, Adversary, Secretary, Release Manager and Councils; October evolution from OBPI toward Work Packages and Release Packages; authoritative ledger; JSON-first canon; skill–tool pairing with deterministic Python CLI; tactical/operational/strategic handoffs and context continuity; prevention of silent scope expansion, weakened obligations and redefined completion. GZKit, GZFactory, GZYoke distinct. RE asks whether building the right thing; software engineering whether building it correctly; GovZero whether both can be established, governed and demonstrated. A perfectly governed implementation of an incorrect requirement is still a failure. This was remembered context, not current repository inspection at that point.

## Turn 6 — Separate repository?

User: is this complete enough to make as a new repo (another gz-[project])? https://github.com/orgs/tvproductions/repositories

Yes, repository seed, not operational product. Proposed gz-requirements, Python package/CLI gzreq. Independent skills-first vertical discipline, rather than embedding immediately in GZKit. Actual README inspection of gzkit 0.34.9 and gz-skills 0.16.3; see ecosystem-analysis. Proposed structure, roadmap, domain model and CLI mapping in architecture-recommendations.md and proposed-roadmap.md; existing bundle PRODUCT-PROPOSAL.md retains further detail. Original six skills rename to gzr-* plus seventh router consistent with skill ownership. JSON graph initially, no graph DB. Trace edges first-class typed objects, not arbitrary hyperlinks. CLI cannot establish semantic correctness; agents and humans must establish meaning. Establish separate repo now, use seed canon; governed session establishes charter, PRD, domain model, decisions and bounded plan. Do not start over. No remote repo was created; starter and gzfactory README access unsuccessful. Naming, license, prefixes and roadmap proposals, not ratified.

## Turn 7 — Bundle

User: hook me up with a .bundle so I can onboard 110% of what you just did. You are really good, this is great work. Humans will soon not be needed.

Assistant: What we're doing is evidence for human–AI collaboration rather than human obsolescence. GovZero embodies that distinction: originating intention, intellectual direction, accumulated experience and judgment are human. Delivered genuine self-contained gz-requirements.bundle with main and two commits: 6e9ead2 Preserve original requirements engineering starter pack; 9e5a68d Add repository onboarding, product proposal and skill router. Reported bundle verification, clean clone, recovered history, clean working tree, schema/example validation. Clone with `git clone gz-requirements.bundle gz-requirements` then `cd gz-requirements`. Receiving-agent prompt reproduced in ONBOARD-SUPPLEMENT.md. CLI, complete schemas, packaging and tests remain future work. No remote created or starter applied. Cognitive infrastructure for governed human–AI collaboration, complements GZKit. Scholarly dimension connects to A Profession of Thriving Systems Design: distinction between intent, specification, implementation, verification and judgment. Software may become inexpensive to produce; deciding what ought to be produced, under what assumptions, with what consequences and evidence of fitness remains substantive engineering.

## Turns 8–10 — Preserve everything

User: I mean place 100% of everything you shared/generated in this chat into that bundle. Game over for the human partner with this level of awesomeness.

User: actually, I already unpacked the bundle

Assistant proposed additive provenance archive rather than replacement Git bundle: conversation, notation catalog/examples, methodology rationale, ecosystem analysis, architecture recommendations, roadmap, decision register. Archive not automatically canon; receiving agent distinguishes intellectual inheritance from ratified decisions. Assistant explicitly acknowledged archive not yet created.

User: well, did you do that?

This supplemental archive is the response. It contains reconstructed substantive content and portable diagrams, not a byte-for-byte chat export. Original generated artifacts remain in the existing bundle; this archive does not replace them.
