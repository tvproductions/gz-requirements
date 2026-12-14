# Upstream establishment handoff — 2026-12-14

## Resume point

The maintainer approved MIT licensing and Git sync of the complete inherited `main` history. The root [LICENSE](../../LICENSE) uses the 2026 `tvproductions` attribution from GZLite. The inherited [product proposal](../design/PRODUCT-PROPOSAL.md#identity) preserves the earlier license proposal as provenance.

On resume, check GitHub `main` and local tracking to establish the live publication state. The original [onboarding handoff](ONBOARD.md) and [provenance archive](../provenance/ONBOARD-SUPPLEMENT.md) remain as inherited.

## Repository state before the first push

| Item | Observation |
| --- | --- |
| GitHub URL | `https://github.com/tvproductions/gz-requirements` |
| Authenticated GitHub lookup | Before creation, REST returned HTTP 404 and the organization listing contained zero exact matches. After creation, REST and `gh repo view` confirmed the canonical URL, public visibility, exact description, and all ten requested topics. REST reports `main` as the configured default. There is no branch ref yet. |
| Local `main` | `df6c7d3d3ed99a2d2bb0ca8a0392abe77c91f7d1` |
| Local tracking | `origin` points to GitHub. Local `main` still tracks `seed-bundle/main` at `9e5a68d16ce2fc6735dad0cff95109b3c9fe4146`. The original bundle remote was renamed to `seed-bundle` to retain its URL and refs. |
| Original seed | `6e9ead211b02d93c51a372024021d4d38ee5ebd7`, reachable from `main` |
| Working tree | Tracked tree and index were clean at preflight. The license and this handoff form the added publication commit. |
| Publication baseline | GitHub repository and metadata created. `git fetch origin` succeeded. `git ls-remote --heads --tags origin` returned no refs. `gh release list` returned `[]`. |

The bundle contains the first two commits. Local `main` adds nine committed provenance files and holds all 24 inherited tracked files. The rulebook, schema, and examples match the original seed. The second commit changed the six `gz-re-*` names to `gzr-*` and added `gzr-router`. The supplemental conversation describes itself as a reconstruction, so completeness against the original chat cannot be verified from Git.

## Evidence and governing sources

- `gh --version` reported 2.107.0. `gh auth status`, `gh repo view`, and authenticated `gh api` calls established account access, organization membership, and the target repository lookup above.
- After the maintainer clarified the creation instruction, `gh repo create --public` created the empty repository with the exact description, and `gh repo edit --add-topic` applied the requested topics. No generated README or license created an independent GitHub history.
- `git rev-parse`, `git status`, `git remote -v`, `git log --all`, `git for-each-ref`, `git ls-tree`, `git merge-base --is-ancestor`, `git bundle verify`, `git fsck --full`, `git diff --check`, and `git tag --list` established the local state and preserved ancestry. Both bundle commits are ancestors of `HEAD`.
- `gitleaks git --log-opts='--all --full-history'` scanned all three inherited commits. `gitleaks dir` scanned the working directory. Both exited 0 with no findings. Manual review found bibliographic references, upstream links, and illustrative material, with no evident copied third-party source or credentials. The historical commit email fields use local placeholders or GitHub noreply addresses.
- An isolated `uv run --no-project --with jsonschema==4.25.1` check parsed all four inherited JSON files and validated the Draft 2020-12 schema and its requirement example. The trace is illustrative. The seed has no graph validator, executable product, CI workflow, or product test suite.
- `tvproductions/gzlite` is canonical. GitHub redirects the historical repository name in the inherited archive to `gzlite`. Latest release `v0.25.0` resolves to `85e4d3195b6a962c2ea8508da321b228c9ef44d6`. Inspected `main` at `835d85b6fdfce19e284c80e7291dddaf4ce3cd87`. It selects Superpowers `v7.1.0` and GZ-Skills `v0.16.3`, and records Backplane `v0.4.0` as deferred and disabled by default. The session had GZ-Skills `0.15.1` and Superpowers `7.0.2` installed. No project activation or migration was performed. [GZLite adoption](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/docs/adoption-workflow.md) · [Bundle](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/bundle.json)
- GZLite supplies project-level scope, requirements, and verification policy. Superpowers supplies the development workflow. GZ-Skills supplies portable disciplines, while Backplane owns native issue-backed product continuity where adopted. GZKit `v0.34.9` has its own ADR/OBPI covenant and universal human attestation. Its lane terminology should be interpreted under its own covenant. [GZLite architecture](https://github.com/tvproductions/gzlite/blob/835d85b6fdfce19e284c80e7291dddaf4ce3cd87/docs/architecture.md) · [GZ-Skills ownership](https://github.com/tvproductions/gz-skills/blob/48c49e40ed894ca0e781d2ab8b5b8e9a62cf5c0b/README.md#boundary) · [Backplane modes](https://github.com/tvproductions/superpowers-backplane/blob/787091a145b200086a609e45c07bbe1875e139c3/docs/superpowers-backplane/modes.md) · [GZKit gates](https://github.com/tvproductions/gzkit/blob/75dcf626f7ae5888a1ff950533a6acd4c0f30c25/README.md#five-gates)

## Publication verification and next boundary

Verify GitHub metadata, hosted `main`, the absence of tags and releases, local tracking and matching SHAs, and reachability of all inherited commits and files from the fetched upstream.

GZLite adoption and product formation require a separate human decision. The rulebook, skill contracts, Python package and CLI, typed JSON graph, assurance tiers, integration contracts, and release roadmap are inherited proposals. The seven-layer requirements methodology is a human-endorsed direction. See the [decision register](../provenance/decision-register.json).
