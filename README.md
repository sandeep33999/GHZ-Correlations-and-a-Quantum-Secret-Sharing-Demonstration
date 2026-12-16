# GHZ Correlations and a Quantum Secret-Sharing Demonstration

**Group 12** — Sandeep Prasad Gond (`B23PH1019`), Monu Jha (`B23PH1013`), Amee Ghai (`B23PH1003`)

An analytical and Qiskit-based study of three-qubit Greenberger–Horne–Zeilinger (GHZ) correlations for quantum secret sharing (QSS), security under an intercept–resend attack, $n$-qubit generalization, and comparison with an incoherent classical mixture.

---

## Repository Contents

- [`Group_12.ipynb`](Group_12.ipynb) — Complete Qiskit implementation, exact statevector/density-matrix checks, finite-shot simulations, statistical tests, and plots.
- [`Group_12.pdf`](Group_12.pdf) — Written project report summarizing derivations, results, and security discussion.

---

## Protocol & Conventions

- **Qubit Mapping:** $q_0$ = Alice, $q_1$ = Bob, $q_2$ = Charlie (Qiskit bit ordering $|q_2 q_1 q_0\rangle$; outcomes $+1 \leftrightarrow 0$, $-1 \leftrightarrow 1$).
- **Resource State:** $|\mathrm{GHZ}_3\rangle = \frac{1}{\sqrt{2}}(|000\rangle + |111\rangle)$, prepared via `H(0)` followed by `CX(0,1)` and `CX(1,2)`.
- **Basis Selection & Sifting:** Each party independently measures in $\{X, Y\}$. Only settings with an even number $k \in \{0, 2\}$ of $Y$ bases (`XXX`, `XYY`, `YXY`, `YYX`) are retained (4 of 8 settings; sifted fraction $= 0.5$).
- **Parity Rule:** For retained rounds, $\langle M \rangle = \cos(k\pi/2) = (-1)^s$ where $s = (k/2) \bmod 2$ (`0` for `XXX`, `1` for `XYY`/`YXY`/`YYX`), giving the deterministic relation:
  $$a \oplus b \oplus c = s \implies a = b \oplus c \oplus s$$

---

## Summary of Results

| Section | Method | Key Findings |
| :--- | :--- | :--- |
| **(a) Exact Derivation** | `Statevector`, `Pauli` | Exact $\langle M \rangle = \cos(k\pi/2)$ verified across all 8 $X/Y$ settings; $P(a \oplus b \oplus c = s) = 1.0$ on all 4 retained settings. |
| **(b) Reduced States** | `DensityMatrix`, `partial_trace` | $\rho_{AB} = \rho_{AC} = \frac{1}{2}(|00\rangle\langle 00| + |11\rangle\langle 11|)$ and $\rho_A = I/2$. Pairwise outcomes are uniform ($0.25$) with $I(a;\text{other}) = 0$ bits; Bob and Charlie must cooperate to recover $a$. |
| **(c) 2000-Round Simulation** | `StatevectorSampler` (`SEED = 2025`) | **980** sifted rounds ($0.490$); **0/245** test parity errors (95% Wilson CI `[0.0000, 0.0154]`). Bob + Charlie recover **735/735 (100%)** of Alice's raw bits; single-party predictors remain near 50% (`0.4776`–`0.5279`), with all 8 $\chi^2$ independence tests above the Bonferroni threshold (`0.00625`). |
| **(d) Intercept–Resend Attack** | `AerSamplerV2` (`SEED + 1 = 2026`) & channel model | Charlie intercepting Bob's qubit in a random basis $\kappa \in \{X, Y\}$ induces exact error probability $0.25$ ($0$ if $\kappa = \beta_B$, $0.5$ if $\kappa \neq \beta_B$). Single run: **71/260** errors (**27.31%**, CI `[0.2225, 0.3302]`); 200 runs: mean **24.94%** (std `0.0142`). Finite-sample detection follows $1 - 0.75^m$, exact binomial tails, and Hoeffding bounds. |
| **(e) $n$-Party GHZ** | `Statevector` ($n = 3, 4, 5$) | $\langle M \rangle = \cos(k\pi/2)$ holds for general $n$; $2^{n-1}$ settings are retained (50%), **0** proper-subset $X/Y$ correlators are nonzero, and all $n - 1$ receivers are required to reconstruct Alice's bit. |
| **(Optional) GHZ vs. Mixture** | `AerSamplerV2` (`if_test` ancilla coin) | Comparing GHZ to $\rho_{\mathrm{mix}} = \frac{1}{2}(|000\rangle\langle 000| + |111\rangle\langle 111|)$: $Z$-basis counts (4000 shots each) are indistinguishable ($\chi^2$ $p = 0.336$) and $\rho_{AB}$ is identical, but the mixture gives $\langle M \rangle = 0$ and a **51.02%** retained parity-error rate (CI `[0.4797, 0.5408]`), proving genuine coherence is required. |

> **Scope Note:** Marginal secrecy in (b) assumes an ideal GHZ source, honest announcements, no side channels, and a passive single-party adversary; it does not constitute a full device-independent or malicious-party security proof.

---

## Requirements & Running

Tested on **Python 3.13.11** with:
- `qiskit` (`2.6.2`)
- `qiskit-aer` (`0.18.4`)
- `numpy` (`2.4.0`)
- `scipy` (`1.17.1`)
- `pandas` (`3.1.0`)
- `matplotlib` (`3.11.2`)

Install dependencies and run the notebook locally:

```bash
pip install qiskit qiskit-aer numpy scipy pandas matplotlib jupyter
jupyter notebook Group_12.ipynb
```
