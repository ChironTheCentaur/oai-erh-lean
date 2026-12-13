# oai-erh-lean

Mathlib-only Lake package mirror of the **Extended Riemann Hypothesis (ERH)** Lean 4 formalization closure from [openai/math](https://github.com/openai/math) (Apache License 2.0), pinned at upstream commit [`0a7d702ba75db81ba09de7600adeefcd637588c1`](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1).

Full upstream fork mirror: [ChironTheCentaur/math](https://github.com/ChironTheCentaur/math).

> **Attribution & Status Notice**
> - All 1,081 files under `OAI/` and `ComparatorChallenges/` are **bit-for-bit unmodified** copies from [`openai/math`](https://github.com/openai/math) at commit `0a7d702ba75db81ba09de7600adeefcd637588c1` under the Apache License 2.0 (see `LICENSE` and `SHA256SUMS.txt`).
> - This mirror adds only `lakefile.toml`, `OAIERH.lean`, `SHA256SUMS.txt`, `.gitignore`, and this `README.md` so downstream Lean 4 packages can `require` the ERH/GRH/RH theorems without cloning the ~1.08 GB `preprints/` directory or the 28 unrelated external dependencies/patches in the monorepo `lean/lakefile.lean`.
> - **Peer-review status:** OpenAI's Dec 11–12, 2026 release has **not yet undergone formal peer review**. Independent Lean kernel / comparator checks were reported by Andrew Sutherland (MIT). Downstream packages importing `OAIERH` inherit the exact trust status of the upstream formalization.

## Exported Theorems (`OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures`)

1. `OAI.NumberTheory.ExtendedRiemannHypothesis.riemannHypothesis : RiemannHypothesis` (Mathlib's `RiemannHypothesis`)
2. `OAI.NumberTheory.GRH.generalized_riemann_hypothesis` (primitive Dirichlet characters `DirichletCharacter.LFunction`)
3. `OAI.NumberTheory.ERH.extended_riemann_hypothesis` (Dedekind zeta functions `IsDedekindZeta K Z` for every `NumberField K`)

## Closure Statistics

- **Toolchain:** `leanprover/lean4:v4.34.1`
- **External dependency:** `mathlib` @ `d13f23b723b8a846827a245b89c10fc7d3f11612` only (zero other external packages)
- **Local modules:** 1081 `.lean` files (~199,784 lines, 8.00 MB)

## Verification

Verify bit-for-bit parity against a checkout of `openai/math @ 0a7d702ba75db81ba09de7600adeefcd637588c1`:

```bash
cd /path/to/openai-math
sha256sum -c /path/to/oai-erh-lean/SHA256SUMS.txt
```

Build (note upstream `lean/README.md`: on Linux with large builds, set `GLIBC_TUNABLES=glibc.malloc.mmap_max=0:glibc.malloc.arena_max=1` if `vm.max_map_count` is low):

```bash
lake exe cache get
lake build OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures
```
