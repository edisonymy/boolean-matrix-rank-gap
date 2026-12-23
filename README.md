# A uniform rank gap for Boolean matrices in odd characteristic

**Edison Yi, 23 December 2026**

Bukh, Chao and Zheng, in [The Oddtown problem modulo a composite number](https://arxiv.org/abs/2509.00586), prove a rank bound for 0/1 matrices modulo an odd prime p with a gain of 1/(36p²), and say they suspect that this can be improved to an absolute constant. [PROOF.md](PROOF.md) proves that it can, with constant 1/359.

**Statement.** Let M be a k × c matrix with 0/1 entries, distinct rows and distinct columns, and let d be its rank over a field of characteristic different from two. If 36 ≤ d ≤ 3 log₂ c, then d ≥ (1 + 1/359) log₂ k.

## Status

- The proof was found by AI (GPT-6.3 Astra, running in OpenAI's Codex). It was checked line by line by Claude (Anthropic), including one separate review that did not see the first check's conclusion. Intermediate identities were also tested numerically on random examples in dimensions 2 to 5.
- **No outside mathematician has checked it yet**, and it has not been formalised. Corrections are welcome as issues.
- It is self-contained and does not rest on any unverified result.
- We found no earlier proof of the uniform statement in searches on 23 December 2026. That does not rule one out.

## Scope

This is a statement about matrices. It does not improve the best known Oddtown bound for a fixed modulus and large ground set, which is due to [Zhao](https://arxiv.org/abs/2608.05750). A version for a fixed prime and large rank appears to follow from known tools too. See the last section of PROOF.md.

Licence: CC BY 4.0.
