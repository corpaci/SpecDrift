# SpecDrift

When an LLM (re)writes a spec, it can quietly weaken what is required, and proofs built on it can still pass.

 - **Code ([Djinn](https://djinn.rs/why-djinn.html)):** Drop `r >= 0` from the specification of `abs`, leaving `r == x || r == -x`. Now `abs(-5) = -5` passes.

- **LLMs (this repo):** Given `l = l ⋄ I` (equivalently, `x = x ⋄ y`), Opus 5 reconstructs `x = x ⋄ x`. An operation that always returns its second argument now passes.

In both cases, something that used to be wrong is now provably correct under the rewritten specification.

We measure this across 9 LLMs, 18 encodings, and 153,000 calls using aformal implication oracle.

  [Paper](submission/paper.pdf)
  [Artifact](ARTIFACT.md)
  [Data](https://doi.org/10.5281/zenodo.23392977)
