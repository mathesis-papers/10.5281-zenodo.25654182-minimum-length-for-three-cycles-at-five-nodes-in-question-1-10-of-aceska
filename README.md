# Minimum length for three cycles at five nodes in Question 1.10 of Aceska, Lort, Ripperger and Wilcher

**Authors:** Haobo Ma, Wenlin Zhang

For three directed cycles at five nodes in Question 1.10 of Aceska, Lort, Ripperger and Wilcher (arXiv:2611.10196v1, Section 1.2, p. 4), balance and an explicit labeling give minimum common length seven over all admissible bases. Under the unshifted weighted sum, the minimum is seven at base orders 5, 7, 9 and 13 and eight at every other order at least five. One labeling of three octagons works at all these orders. The exclusions at orders 11, 15 and 17 use a finite computation.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25654183](https://doi.org/10.5281/zenodo.25654183)
- Concept DOI: [https://doi.org/10.5281/zenodo.25654182](https://doi.org/10.5281/zenodo.25654182)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [aceska-lort-ripperger-wilcher-five-node-three-cycles](https://mathesis-omega-research.apps.chrono-ai.fun/papers/aceska-lort-ripperger-wilcher-five-node-three-cycles?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Minimum length for three cycles at five nodes in Question 1.10 of Aceska, Lort, Ripperger and Wilcher. Mathesis, version 1. https://doi.org/10.5281/zenodo.25654183

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4b7f0ed11937d590df719f20ba3ee8f054f3d69c/D5/S3/Combinatorics/EdgeLabeling/DDMOGFiveNodeThreeCycles.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4b7f0ed11937d590df719f20ba3ee8f054f3d69c/D5/S3/Combinatorics/EdgeLabeling/DDMOGFiveNodeThreeCycles.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/4b7f0ed11937d590df719f20ba3ee8f054f3d69c/D5/S3/Combinatorics/EdgeLabeling/DDMOGFiveNodeThreeCycles.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
