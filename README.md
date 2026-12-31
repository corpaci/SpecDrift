When an LLM (re)writes a spec, it can quietly weaken what is required, and proofs built on it can still pass.
  - **Code ([djinn](https://djinn.rs/why-djinn.html)):** drop `r >=
      0;` from `abs` (`r == x || r == -x`) and `fn abs(x) { x }` passes.
  - **LLMs (this repo):** `l = l ⋄ I` (`x = x ⋄ y`) → Opus 5 outputs
      `x = x ⋄ x` (valid, but strictly weaker).


  We measure this across 9 LLMs, 18 encodings, and 153,000 calls using aformal implication oracle.

  [Paper](submission/paper.pdf)
  [Artifact](ARTIFACT.md)
  [Data](https://doi.org/10.5281/zenodo.23392977)
