# On the Large Davenport Constant of the Finite Heisenberg Group

**Author:** Lluis Eriksson ([ORCID: 0009-0006-7494-9040](https://orcid.org/0009-0006-7494-9040), `editor@airr.science`)  
**Licenses:** Code & Lean 4 formalization under [MIT](LICENSES/MIT.txt); manuscript under [CC-BY-4.0](LICENSES/CC-BY-4.0.txt).

## Summary of Results

Let $p$ be an odd prime and $H_{p^3} = \mathrm{UT}_3(\mathbb{F}_p)$ be the finite Heisenberg group of order $p^3$ and exponent $p$. This repository accompanies the manuscript [`paper/main.pdf`](paper/main.pdf) (`paper/main.tex`), which establishes:

1. **Sharp Bounds & Strict Loewy Separation (Theorem 1.1):** For every odd prime $p \ge 3$,
   $$3p - 1 \;\le\; \mathsf{D}(H_{p^3}) \;\le\; 4p - 4 \;<\; 4p - 3 \;=\; L(H_{p^3}) \;=\; \mathsf{D}_{\mathrm{ord}}(H_{p^3}),$$
   giving a purely conceptual, computer-free proof that $\mathsf{D}(H_{27}) = 8$, improving Grynkiewicz's general bound $\mathsf{D}(H_{p^3}) \le 5p - 4$, separating $\mathsf{D}(H_{p^3}) < L(H_{p^3})$ for all odd $p$ (contrasting with $\mathsf{D}(M_{27}) = 12 > 11 = L(M_{27})$), and constructing two $\mathrm{Aut}(H_{p^3})$-inequivalent minimal product-one families $S^{(1)}, S^{(2)}$ of length $3p-1$.
2. **Exactness Reduction to (O1)–(O2) (Theorem 1.2):** For $p \ge 5$, eliminates all sequences in $[3p, 4p-4]$ whose abelianization has $\ge 2$ noncollinear atoms at length $\ge 3p+1$ and all purely collinear-atom sequences supported on $t = 2$ or $t \ge 4$ lines at length $\ge 3p$, narrowing the remaining gap to two residual structural classes `(O1)`–`(O2)`.
3. **Fiber-Doubled Lower Bounds for $\eta$ and $\mathsf{s}$ (Theorem 1.3):** For every odd prime $p \ge 3$, $\eta(H_{p^3}) \ge 7p - 6$ and $\mathsf{s}(H_{p^3}) \ge 8p - 7$.

## Repository Layout

- [`paper/main.tex`](paper/main.tex), [`paper/main.pdf`](paper/main.pdf) — Research manuscript (*LaTeX* + compiled PDF).
- [`lean/HeisenbergDavenport.lean`](lean/HeisenbergDavenport.lean) — Zero-import Lean 4 formalization (group axioms, commutator-area product identity, Lemma 2.1 contraction shift, arithmetic pairing & constructive three-set pigeonhole, all-odd-modulus product-one proofs for $S^{(1)}, S^{(2)}$, and short-subsequence exclusion core for $T_\eta$).
- [`code/verify_heisenberg_davenport.py`](code/verify_heisenberg_davenport.py) — Exact mixed-radix DP verifier, exhaustive 80-orbit ($17{,}738$-sequence) check of length $9$ in $H_{27}$, and targeted `(O1)`–`(O2)` lift probes in $H_{125}$ and $H_{343}$.
- [`code/test_heisenberg_davenport.py`](code/test_heisenberg_davenport.py) — Parametrized pytest regression suite (18 checks).

## Reproduction

```powershell
# 1. Mechanized Lean 4.36.0 verification (zero imports, zero sorry, zero warnings)
lean -DwarningAsError=true lean\HeisenbergDavenport.lean

# 2. Exact Python verification & obstruction probes
python code\verify_heisenberg_davenport.py

# 3. Pytest suite
pytest -v code\test_heisenberg_davenport.py

# 4. Build PDF from LaTeX (run 3 passes for clean outlines/cross-refs)
cd paper
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```
