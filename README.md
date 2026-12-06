<div align="center">

# Serhat Tuna Atalay

**Independent Researcher** — Boolean Function Complexity · Fast Matrix Multiplication · Byte-Level Transformers · C++17 Systems

[![GitHub](https://img.shields.io/badge/GitHub-serhattunaatalay1-181717?style=flat-square&logo=github)](https://github.com/serhattunaatalay1)
[![Focus](https://img.shields.io/badge/Focus-Exact%20Proofs%20%26%20Fast%20Kernels-0A66C2?style=flat-square)](#selected-work)
[![Philosophy](https://img.shields.io/badge/Verification-Zero--Dep%20%26%20Reproducible-2EA043?style=flat-square)](#verify-in-5-seconds)

</div>

---

## Selected Work

### Complexity Theory & Algebraic Algorithms

| Repository | Headline Result | Verification |
|---|---|---|
| **[bs-lambda-drt-record](https://github.com/serhattunaatalay1/bs-lambda-drt-record)** | Asymptotic separation $\mathrm{bs}(f_t) \ge \lambda(f_t)^{2.12814515}$ via Paley DRT ($k=16{,}007, w=48, n=768{,}336$). | 60-digit `Decimal` ALLL + Schur + `>4.3M`-node audit |
| **[boolean-block-sensitivity-bounds](https://github.com/serhattunaatalay1/boolean-block-sensitivity-bounds)** | Universal bounds $\mathrm{bs}(f) \le \frac{2}{3}\deg(f)^2 + 1$ and $\mathrm{bs}(f) \le \frac{15}{4}\widetilde{\deg}_{1/3}(f)^2 \le 15\,Q(f)^2$ for all total Boolean functions $f$. | Exact `Fraction` ($d \le 300/100$) + 60-digit `Decimal` ($d \to \infty$), `<3s` |
| **[proskurin-deg4-refutation](https://github.com/serhattunaatalay1/proskurin-deg4-refutation)** | Exact proof that $\max_{\deg(f) \le 4} s(f) = \max_{\deg(f) \le 4} \mathrm{bs}(f) = 9$ (resolving Proskurin 2021, *arXiv:2101.08600*) and $\max_{\deg(f) \le 5} \mathrm{bs}(f) \le 14$. | 100% exact `Fraction` Farkas certificates, `<1s` |
| **[structured-matmul-schemes](https://github.com/serhattunaatalay1/structured-matmul-schemes)** | 16 curated exact $\mathbb{Z}$, $\mathbb{Z}[1/2]$, and $\mathbb{Q}$ bilinear schemes (`ss_5x5=61`, `ss_4x4=31`, `gt_5x5=65`, `gt_4x4=34`, `skew_3x3=14`, `uu_6x6=51`). | 16/16 exact `Fraction` tensor identity (`0` mismatches) |

### ML Architectures & Systems Tooling

| Repository | Summary | Stack |
|---|---|---|
| **[slim-conv-gate-gpt](https://github.com/serhattunaatalay1/slim-conv-gate-gpt)** | Multi-scale dilated QKV + hidden-MLP causal DW-Conv1d with a zero-transpose fused Triton kernel (`1.60x` step-time speedup) for byte-level `enwik8` Transformers. | PyTorch · Triton · CUDA |
| **[ctxpack](https://github.com/serhattunaatalay1/ctxpack)** | Single-file CLI that extracts compact symbol maps (`~90%` fewer tokens) and context packs from source trees in `<30 ms`. | C++17 (zero deps) |
| **[clean-pdf](https://github.com/serhattunaatalay1/clean-pdf)** | Lightweight, minimal PDF cleaning utility. | Systems Utility |

---

## Verify in 5 Seconds

Every mathematical result above ships with a standalone, zero-dependency Python 3 verifier:

```bash
git clone https://github.com/serhattunaatalay1/boolean-block-sensitivity-bounds && \
  python3 boolean-block-sensitivity-bounds/prove_bs_deg2_theorem.py && \
  python3 boolean-block-sensitivity-bounds/prove_quantum_bs_theorem.py
```

---

<div align="center">
<sub>Every claim backed by runnable code, exact arithmetic, and transparent limitations.</sub>
</div>
