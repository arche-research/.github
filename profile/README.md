# Arche Research

**Machine-Verified Post-Quantum Cryptography & Zero-Float Formal Verification**

[`Website: arche-research.org`](https://arche-research.org) · [`Enterprise & Licensing: enterprise@arche-research.org`](mailto:enterprise@arche-research.org) · [`Grants: grants@arche-research.org`](mailto:grants@arche-research.org) · [`Security & FIPS 206: security@arche-research.org`](mailto:security@arche-research.org)

> **17,577 LOC Lean 4.36.0** · **181/181 Foundationally Audited Declarations** (`{propext, Classical.choice, Quot.sound}` only) · **0 `sorry` · 0 `Float`/`Real` · 0 `native_decide`** · **8,669 LOC `#![no_std]` `#![forbid(unsafe_code)]` Rust** · **Dual-Licensed `Apache-2.0 OR MIT`**

---

## The `Arche` Post-Quantum Verification Trilogy

All three orthogonal pillars below are verified under the unified **`Arche`** zero-float verification discipline over Lean 4.36.0's standard foundational kernel, coupled horizontally via the **`Northstar` KoalaBear $\mathbb{F}_{p^{12}}$ bridge** and a shared **pure-$\mathbb{Q}$ Rényi-2 quadratic-cancellation calculus**:

| Pillar | Repository | Domain | Verified Footprint | Key Cryptographic Breakthroughs |
| :--- | :--- | :--- | :--- | :--- |
| **Pillar I** | **[`arche-fold`](https://github.com/arche-research/arche-fold)** (`v1.1.0`) | **Hash-Based IOPP & Proximity (`Folded-RS`)** | `5,465` LOC Lean 4 · `37/37` thms · [Zenodo DOI](https://doi.org/10.5281/zenodo.25309576) | Weil-6 $\mathbb{F}_{p^6}$ obstruction, contiguous power-arc Folded-RS over $\mathbb{F}_{p^{12}}$, unconditional affine-line MCA (`< 2^{-267}` at `91.96b`, `< 2^{-217}` at `100.65b`) |
| **Pillar II** | **[`arche-lat`](https://github.com/arche-research/arche-lat)** (`v1.0.0`) | **Cyclotomic Lattice Folding & Verifiable FHE** | `6,037` LOC Lean 4 (`68/68` decls) + `4,191` LOC `#![no_std]` Rust · [Zenodo DOI](https://doi.org/10.5281/zenodo.25324727) | KoalaBear wt-4 zero-divisor witness; tight `> 128b` sets `C_{64,47}` (`2.72x`) & `C_{128,31}` (`4.13x`, *Symphony* `k=3` vs `4`); pure-$\mathbb{Q}$ Rényi-2 blind folding (`k=28 -> 5`, `5.86x` faster); Rabin-certified *Northstar* $\mathbb{F}_{p^{12}}$ bridge (`> 348b` margin) |
| **Pillar III** | **[`arche-fn`](https://github.com/arche-research/arche-fn)** (`v1.0.0`) | **NIST FIPS 206 Zero-Float Signatures (`FN-DSA`)** | `6,075` LOC Lean 4 (`76/76` thms) + `4,478` LOC `#![no_std]` Rust + `821` LOC Python Oracle · [Zenodo DOI](https://doi.org/10.5281/zenodo.25324737) | Refutes `CVE-2026-77382` (`Q32.32`) & `BerExp` `s>=64->63` cliff; `1/q`-first `Q32.64 == Q64.64` parity; analytic fused `ffLDL` (`2^{96}` sigs); zero-assumption collapsed-tail Rényi; `563 us` sign / `27.5 us` verify (`54/54` blind KATs, `24/24` tamper rejects) |

---

## Forthcoming Core Engine: `Arche`

All three public repositories above are powered by **`Arche`** — our upcoming unified zero-float Lean 4.36.0 formal-verification framework and automated proof-discovery engine (architecture & kernel specification forthcoming). Every released artifact audits strictly against Lean 4's minimal foundational axioms `{propext, Classical.choice, Quot.sound}` with zero custom axioms and zero compiler-evaluation escape hatches.

---

## Enterprise Licensing, Custom Formal Verification & Grants

While our reference Lean 4 formalizations and portable scalar `#![no_std]` Rust cores remain dual-licensed under **`Apache-2.0 OR MIT`** as open public goods, **Arche Research** partners directly with enterprises, hardware/silicon vendors, protocol teams, and ecosystem foundations:

| Engagement Track | Scope & Deliverables | Target Partners |
| :--- | :--- | :--- |
| **1. Bespoke Formal Verification & Audits** | End-to-end zero-`sorry` Lean 4 mechanization for zkVM IOPPs, lattice folding circuits, FHE noise/relinearization modules, and custom post-quantum primitives. | zkVM teams, L1/L2 rollups, FHE & ZKP protocol teams |
| **2. NIST FIPS 206 (`FN-DSA`) PQ Migration** | Zero-float fixed-point integration for HSMs, hardware wallets, ARM Cortex-M4 / RISC-V / SGX-TDX / `wasm32`, higher-order side-channel masking, empirical `dudect`/TVLA, and official FIPS 206 CAVP alignment. | Silicon & HSM vendors, hardware wallets, PKI/TLS & custody providers |
| **3. Commercial Accelerated Backends & SLAs** | Production-hardened `AVX-512` / `NEON` / `Metal` / `CUDA` SIMD/GPU backends, compiler translation validation (`Rust MIR / LLVM IR <-> Lean 4`), commercial licensing, and enterprise SLAs. | Enterprise engineering teams deploying PQ crypto at scale |
| **4. Public-Goods Research Grants (`M1–M4`)** | Milestone-based co-funding for open standardization deliverables documented in `arche-fold`, `arche-lat`, and `arche-fn`. | Ecosystem foundations, public-goods grant committees & standards bodies |

**Direct Channels:**
- **Website & Structured Inquiry Intake:** [https://arche-research.org/#engage](https://arche-research.org/#engage)
- **Enterprise Licensing, Custom Audits & PQ Migration:** [`enterprise@arche-research.org`](mailto:enterprise@arche-research.org)
- **Ecosystem Grants & Academic Collaboration:** [`grants@arche-research.org`](mailto:grants@arche-research.org)
- **Security Disclosures & NIST FIPS 206 Standards:** [`security@arche-research.org`](mailto:security@arche-research.org)

---

*Lead Researcher: **Stella Tingjin Dong** · ORCID: [0009-0003-0636-4761](https://orcid.org/0009-0003-0636-4761)*
