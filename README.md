# An improved universal lower bound for the independence number of penny graphs

**Erdős problem #1066 · Version 3**  
Project directed by Alfonso Riquelme

[Read the paper (PDF)](manuscript.pdf) · [Download the complete submission (ZIP)](1066-v3.zip) · [Read the verification report](https://erdosproblemaday.com/submission/ai1rdq)

## Result

Every set of $n$ points in the plane with pairwise distances at least 1 contains at least $\lceil 0.27880292303 n \rceil$ points whose pairwise distances are strictly greater than 1.

Writing $g(n)$ for the minimum independence number of a penny graph on $n$ vertices, this gives

$$
\lim_{n \to \infty} \frac{g(n)}{n} > 0.27880292303.
$$

This bound leaves the exact value of the limit undetermined.

## Verification and reproduction

On 29 December 2026, Erdős Problem a Day reported a successful rebuild of the 996 Lean modules required by `Statement105`. Its AI reviewer checked the formal statement and its connection to the stated geometric bound. The verdict covers the Lean proof. Only selected sections of the written manuscript were reviewed.

The ZIP contains the original review copy, LaTeX source, Lean sources, verification scripts, certificates and build instructions. Extract the archive and start with `submission/README.md`. The finite statement and limit theorem are in `submission/lean/Statement105.lean`.

## Contributions

Alfonso Riquelme selected the problem, directed the project and requested critical reviews. AI agents, including OpenAI Codex and Claude, carried out most of the mathematical research, proof development, formalization and programming, and wrote the manuscript. The article and the README inside the archive detail the contributions and credit the underlying work.

## File integrity

The standalone PDF is the same file as the manuscript inside the archive. The SHA-256 digests are shown below.

```text
c40c68601cde1e990736a0f65b545e03850a25699656c16f2e3c21dd8ba433cc  1066-v3.zip
337fbc59e86e78bbfba326c731a0d818fc87efa8464c1a0688bd610cd60433f1  manuscript.pdf
```
