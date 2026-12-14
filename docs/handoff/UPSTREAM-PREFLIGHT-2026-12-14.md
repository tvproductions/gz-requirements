# Upstream establishment handoff — 2026-12-14

## Resume point

Upstream establishment is complete. The maintainer approved MIT licensing and Git sync of the complete inherited `main` history. The root [LICENSE](../../LICENSE) uses the 2026 `tvproductions` attribution from GZLite. The inherited [product proposal](../design/PRODUCT-PROPOSAL.md#identity) preserves the earlier license proposal as provenance.

On resume, fetch `origin` and compare GitHub `main` with the local checkpoint. Read [Addendum 001](../design/ADDENDUM-001.md), [Addendum 002](../design/ADDENDUM-002.md), and [Addendum 004](../design/ADDENDUM-004.md) before preparing any foundation work. The next decision is whether to authorize a bounded GZLite adoption assessment and foundation scope. If authorized, compare the existing seed with the selected GZLite release and present the proposed mapping for review before applying it. Begin with the original [onboarding handoff](ONBOARD.md) and [provenance archive](../provenance/ONBOARD-SUPPLEMENT.md).

The owner requested a handoff and ordinary Git sync of the documentation checkpoint. At 23:05 UTC on 2026-12-14, before this handoff update, the worktree was clean and local `main` at `4004fc2a25c07d9fd3f5771c1ed7c88d50d26cd8` was one commit ahead of fetched `origin/main` at `86afb64a242ab5b8994728d36edfccf60932228e`. That commit records Addendum 002 and links it from the governing entry point and this handoff. The sync authorization covers those documentation changes and this resume record. Product formation, starter adoption, and implementation require their own authorization.

## Addendum 001

### Strategic

The project owner made EARS and Gherkin foundational, designated Pydantic v2 a production dependency from the first domain-model implementation, and retained JSON as the canonical persisted representation. JSON Schema is a published contract for interoperability. GZLite governs development, and the product core must support GZLite, GZKit, and standalone use without importing either governance lifecycle. The seven-layer method still governs how assurance deepens with complexity and risk.

### Operational

Carry these directions into the foundation PRD, domain model, proposed roadmap, and architectural decision process. Model the five fundamental EARS patterns and design combined patterns explicitly. Resolve native Gherkin ownership, synchronization, and requirements-to-scenario-to-evidence traceability. Review the preferred Pydantic-to-JSON-Schema generation approach, including dialect, versioning, migration, stability, and drift checks. Account for runtime invariants that the published schema cannot express. A Gherkin execution framework and the final CLI signatures remain design decisions. Structural checks, semantic review, executable evidence, and human acceptance each retain their own purpose.

### Tactical

The project owner issued the [original assignment](../provenance/ORIENTATION-AND-UPSTREAM-ESTABLISHMENT.md) on 2026-12-14 at 22:42 UTC and [Addendum 001](../design/ADDENDUM-001.md) at 22:58 UTC in the same session. The original message carried two identical copies of the assignment. The archive keeps one copy of its text and the full addendum. The addendum supersedes conflicting seed proposals while retaining the original assignment's scope and stop condition. The inherited rulebook, product proposal, decision register, and provenance files remain historical records. This local checkpoint records product direction and does not constitute ADR approval, implementation, starter adoption, or another publication.

## Addendum 002

### Strategic

The project owner directed GZ-Requirements to use the established GovZero PRD discipline. The canonical PRD will own what the product must accomplish and why. The charter, rulebook, ADRs, architecture, roadmap, work packages, and verification artifacts retain their separate responsibilities.

### Operational

During authorized formation, review current authoritative GZLite and GovZero templates, skills, and examples before establishing the canonical PRD. Reconcile the [inherited product proposal](../design/PRODUCT-PROPOSAL.md) with the original assignment, onboarding, Addendum 001, and subsequent owner decisions. Use the PRD to demonstrate explicit intentions, stable requirement IDs, EARS, Gherkin, traceability, explicit assumptions, verifiable success conditions, and governed change. Maintain these practices manually until the tooling exists.

### Tactical

The [owner's addendum](../design/ADDENDUM-002.md) preserves the methodological direction as issued. The inherited product proposal remains at its original path as historical source material. The [original stop condition](../provenance/ORIENTATION-AND-UPSTREAM-ESTABLISHMENT.md#17-stop-condition) still governs. Starter adoption, PRD formation, architectural ratification, and implementation await separate authorization.

## Addendum 004

### Strategic

The project owner placed architecture decision engineering and architecture management outside the product scope. GZ-Requirements retains responsibility for quality attribute scenarios, imposed constraints, and the identification of potentially architecturally significant requirements. The proposed future `gz-architecture` package is independent of GZ-Requirements development and use. The project continues to use its own ADRs under GZLite.

### Operational

During authorized formation, carry the architecture non-goals and typed external artifact references into the canonical PRD. The domain model should support relationships between requirements and externally owned ADRs, architecture descriptions, architectural drivers, and verification evidence. Preserve governance and architecture-tool independence, and keep the original architectural material available as provenance.

### Tactical

[Addendum 004](../design/ADDENDUM-004.md) preserves the owner's directive as issued. It cites Addendum 003, whose text was absent from the checkout and fetched `origin/main` when this direction was recorded. Reconcile that text with the other directives when available. The [original stop condition](../provenance/ORIENTATION-AND-UPSTREAM-ESTABLISHMENT.md#17-stop-condition) still governs product formation and implementation.

## Verified first publication

| Item | Observation |
| --- | --- |
| GitHub repository | [tvproductions/gz-requirements](https://github.com/tvproductions/gz-requirements), public, default branch `main`, MIT detected, exact requested description and all ten topics verified. |
| First published commit | [`203831ed961c13ff8575e74d80ec59a82678b6cd`](https://github.com/tvproductions/gz-requirements/commit/203831ed961c13ff8575e74d80ec59a82678b6cd). Local `main`, fetched `origin/main`, and the GitHub branch ref matched. |
| Local tracking | `main` tracks `origin/main`. The original bundle remote is `seed-bundle`, with `seed-bundle/main` at `9e5a68d16ce2fc6735dad0cff95109b3c9fe4146`. |
| Original seed | `6e9ead211b02d93c51a372024021d4d38ee5ebd7`, reachable from `main` |
| Worktree and refs | Clean after the first push, zero commits ahead or behind. The only hosted head was `main`. GitHub listed no tags, releases, or CI runs. |

The bundle contains the first two commits. The third adds nine committed provenance files. All three commits and all 24 inherited tracked files were verified on fetched `origin/main`. The rulebook, schema, and examples match the original seed. The second commit changed the six `gz-re-*` names to `gzr-*` and added `gzr-router`. The supplemental conversation describes itself as a reconstruction, so completeness against the original chat cannot be verified from Git.

## Evidence and governing sources

- `gh --version` reported 2.107.0. `gh auth status`, `gh repo view`, and authenticated `gh api` calls established account access and organization membership. Before creation, the target returned HTTP 404 and the organization listing contained zero exact matches.
- After the maintainer clarified the creation instruction, `gh repo create --public` created the empty repository with the exact description, and `gh repo edit --add-topic` applied the requested topics. No generated README or license created an independent GitHub history.
- `git bundle verify`, `git fsck --full`, and `git diff --check` passed. An ordinary `git push --set-upstream origin main` published the branch. `git fetch origin`, `git ls-remote --heads --tags origin`, `git rev-parse`, `git ls-tree`, and `git merge-base --is-ancestor` verified the hosted revision, inherited files, and ancestry. `gh repo view` and `gh release list` verified metadata and release state.
- `gitleaks git --log-opts='--all --full-history'` scanned all three inherited commits. `gitleaks dir` scanned the working directory. Both exited 0 with no findings. Manual review found bibliographic references, upstream links, and illustrative material, with no evident copied third-party source or credentials. The historical commit email fields use local placeholders or GitHub noreply addresses.
- An isolated `uv run --no-project --with jsonschema==4.25.1` check parsed all four inherited JSON files and validated the Draft 2020-12 schema and its requirement example. The trace is illustrative. The seed has no graph validator, executable product, CI workflow, or product test suite.
- `tvproductions/gzlite` is canonical. GitHub redirects the historical repository name in the inherited archive to `gzlite`. Latest release `v0.25.0` resolves to `85e4d3195b6a962c2ea8508da321b228c9ef44d6`. Inspected `main` at `835d85b6fdfce19e284c80e7291dddaf4ce3cd87`. It selects Superpowers `v7.1.0` and GZ-Skills `v0.16.3`, and records Backplane `v0.4.0` as deferred and disabled by default. The session had GZ-Skills `0.15.1` and Superpowers `7.0.2` installed. No project activation or migration was performed. [GZLite adoption](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/docs/adoption-workflow.md) · [Bundle](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/bundle.json)
- GZLite supplies project-level scope, requirements, and verification policy. Superpowers supplies the development workflow. GZ-Skills supplies portable disciplines, while Backplane owns native issue-backed product continuity where adopted. GZKit `v0.34.9` has its own ADR/OBPI covenant and universal human attestation. Its lane terminology should be interpreted under its own covenant. [GZLite architecture](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/docs/architecture.md) · [GZ-Skills ownership](https://github.com/tvproductions/gz-skills/blob/48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b/README.md#boundary) · [Backplane modes](https://github.com/tvproductions/superpowers-backplane/blob/787091a145b200086a609e45c07bbe1875e139c3/docs/superpowers-backplane/modes.md) · [GZKit gates](https://github.com/tvproductions/gzkit/blob/75dcf626f7ae5888a1ff950533a6acd4c0f30c25/README.md#five-gates)

## Next boundary

GZLite adoption and product formation require a separate human decision. The rulebook, skill contracts, Python package and CLI, typed JSON graph, assurance tiers, integration contracts, and release roadmap are inherited proposals. The seven-layer requirements methodology is a human-endorsed direction. See the [decision register](../provenance/decision-register.json).
