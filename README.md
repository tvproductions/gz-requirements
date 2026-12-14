# GovZero RE starter pack

Proposed v0.1.0. Start with RULEBOOK.md. Install or adapt the individual skills directories in a skills-capable harness after reviewing against existing GovZero policy. The skills use conventional SKILL.md metadata (YAML front matter solely for skill discovery, not canonical governance data). They require no particular harness or tool. This is a standalone proposal, not a repository patch.

## Rendering EARS

Render prefixes in order WHERE feature, WHILE state, WHEN trigger or IF fault. If fault is present, add THEN before subject. Append subject + modality + response + period. Omit absent prefixes. Preserve all clauses and punctuation; do not paraphrase. For the example: IF any mandatory quality gate for the candidate has failed, THEN the governance system SHALL deny release authorization for that candidate.

The example trace deliberately contains no fabricated test result or release approval. Acceptance and verification IDs resolve within the example trace, while the actual requirement is in requirement.json. Only the requirement schema is implemented; schemas for other record types, graph validation, rendering tooling and integration with existing gate commands are follow-on implementation work.

## Repository onboarding
Read [AGENTS.md](AGENTS.md), [handoff](docs/handoff/ONBOARD.md) and [product proposal](docs/design/PRODUCT-PROPOSAL.md). Skills now use the proposed `gzr-` prefix and include `gzr-router`. This seed is not yet a released Python package. Original starter material remains in the first Git commit.
