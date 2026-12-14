# GovZero ecosystem analysis

Observed 2026-12-14 from GitHub README retrieval, not a comprehensive audit or verified current branch checkout.

- [gzkit README](https://github.com/tvproductions/gzkit/blob/main/README.md), version 0.34.9, Python 3.14+, MIT, uv, Ruff, MkDocs. Describes cognitive infrastructure for human–AI collaboration; preserves intent across context boundaries, gives agents constraints, verification loops, reserves final judgment for humans. Distinguishes specification (agent-native), methodology (process-native), governance (human-native). Governance meta-harness, not agent runtime. Five gates ADR, TDD, Docs, BDD, Human. Lite 1–2, Heavy 1–4, Gate 5 applies to both per ADR-0.0.36. README still refers to ADR/OBPI; do not assume Work Package/Release Package migration has landed. Human originates intent and attests completion; agents propose and execute within constraints; artifacts survive sessions. JSON preferred for machine-readable workflow specification.
- [gz-skills README](https://github.com/tvproductions/gz-skills/blob/main/README.md), version 0.16.3. Canonical portable horizontal disciplines; tier packages own deterministic operations; active consumer workflow retains approvals, state, gates, release/handoff. `gzs-` identifies skill ownership; native harness mirrors are installation surfaces. Explicit lightweight alternative/cousin to gzkit, no designed interoperability/shared runtime; do not initialize `.gz-skills/` in `.gzkit/` project. Backplane owns mode definitions. The Backplane source itself was not inspected.
- Organization repository listing returned dvms, airlineops, flightops and gzkit; not established as exhaustive. Direct retrieval of gz-skills succeeded despite its absence from that list. Retrieval of gz-skills-first-starter failed; gzfactory returned 404. No remote repository created or modified. GZYoke, GZFactory and GZKit distinct; no claim of current implementation review of the first two.

## Conceptual boundaries

```mermaid
flowchart TD
 H[Human intention and judgment] --> R[gz-requirements: intent to obligations and acceptance]
 R --> K[gzkit: governance meta-harness]
 R --> B[Superpowers Backplane: alternative lifecycle environment]
 K --> A[Agentic engineering: harnesses, portable skills, deterministic tools]
 B --> A
 A --> E[Evidence and human attestation]
```

Conceptual only; not mandatory dependencies or shared lifecycle. Independently consumable with either environment or neither. GZ-Requirements owns vertical RE discipline; GZKit owns its covenant; gz-skills owns horizontal skills. Do not create a second lifecycle or appropriate human approval authority.

## Context inherited from earlier discussions, not independently confirmed

GovZero governance-first, differentiated Lite/Heavy, closeout ceremonies, Creator/Adversary/Secretary/Release Manager/Councils, ledger discipline, JSON-first, skill–tool pairing, strategic/operational/tactical orientation and handoff, drift prevention; reported October evolution beyond OBPI. Verify against current canon before making normative claims.
