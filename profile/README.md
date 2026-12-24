<p align="center">
  <a href="https://arche-research.org">
    <img src="https://raw.githubusercontent.com/arche-research/.github/main/assets/arche-logo-gold.png" alt="Arche Research" width="76" />
  </a>
</p>

<h1 align="center">Arche Research</h1>

<p align="center">
  <strong>Arche — The Universal Axiom Collider</strong><br />
  <em>Colliding first-principle law against adversarial reality across matter, logic, and computation.</em>
</p>

<p align="center">
  <a href="https://arche-research.org"><strong>Website: arche-research.org</strong></a> ·
  <a href="https://arche-research.org/#trilogy"><strong>Series I Artifacts</strong></a> ·
  <a href="https://arche-research.org/#engage"><strong>Enterprise &amp; Grants</strong></a> ·
  <a href="mailto:enterprise@arche-research.org"><strong>enterprise@arche-research.org</strong></a>
</p>

> **Series I Public Payload:** **`53,433` LOC Lean 4.36.0** (`44` files) · **`617/617` Foundationally Audited Public Theorems** (`104` pure-`Init` zero-axiom `[]`, `1,706` total; `{propext, Classical.choice, Quot.sound}` only) · **`0 sorry` · `0 Float/Real` · `0 native_decide`** · **`24,759` LOC `#![no_std]` `#![forbid(unsafe_code)]` Rust (`0` crate deps)** · **`5,101` LOC Zero-Float Python Verifiers** · **`114/114` Dual-Profile FIPS 206 KATs** · **Dual-Licensed `Apache-2.0 OR MIT`**

---

## Series I: Machine-Verified Post-Quantum Cryptography & Zero-Float Formal Verification

<p align="center">
  <a href="https://arche-research.org/#trilogy">
    <img src="https://raw.githubusercontent.com/arche-research/.github/main/assets/arche-trilogy-architecture.svg" alt="Arche Series I Orthogonal Verification Topology and Heterogeneous Crypto-Agility" width="100%" />
  </a>
</p>

### Headline Breakthroughs (`Legacy / Baseline → Arche`)

| ID | Repository | Domain | Verified Footprint | Headline Breakthroughs (`Legacy / Baseline → Arche`) |
| :--- | :--- | :--- | :--- | :--- |
| **`I-01`** | **[`arche-fold`](https://github.com/arche-research/arche-fold)** (`v1.2.0`) | **Code-Based IOPP** (`Folded-RS` over F<sub>p<sup>12</sup></sub> / F<sub>p<sup>9</sup></sub>) | `12,401` LOC Lean 4 (`123/123` [`20` `[]`]) + `4,794` LOC Rust + `1,895` LOC Python · [DOI](https://doi.org/10.5281/zenodo.25309576) | **`70.59b → 122.32b`** (`< 2⁻²⁹⁹` @ `91.96b`, `< 2⁻¹³⁸` @ `122.32b`, clearing BOTH `106.24b`/`116.13b` EF Tier III walls) · **`611k → 12.4k LOC`** (`49×` repo / `115×` core) · Real-adversary `r=8/9` IOP + 3-regime `Q_FS = 2⁶⁴` Ville grinding · Full `H=15` `AF-64` dedup **`86.05 KB / 3.99 ms`** |
| **`I-02`** | **[`arche-lat`](https://github.com/arche-research/arche-lat)** (`v1.1.0`) | **Cyclotomic Lattice Folding & Verifiable FHE** | `19,221` LOC Lean 4 (`155/155` [`21` `[]`]) + `8,906` LOC Rust + `1,270` LOC Python · [DOI](https://doi.org/10.5281/zenodo.25324727) | **`k = 28 → 4 / 6 / 7`** unconditional discrete-PMF Rényi-2 blind folding (**`4.31×` smaller / `2.85×` faster IVC**; **`2.77×` smaller / `2.11×` faster PCD** vs. matched HVZK; `< 2⁻³⁹⁹` MGF; `H=6.04×10⁹` Ville) · Unconditional `Q48/Q50/Q60` `[LS18]` `IsUnit` · **`4.13×`** tighter β<sub>SIS</sub> · `9/9` ASM CT kernels & `16`-arm Ville CT |
| **`I-03`** | **[`arche-fn`](https://github.com/arche-research/arche-fn)** (`v1.1.0`) | **Draft NIST FIPS 206 Zero-Float Signatures (`FN-DSA`)** | `21,811` LOC Lean 4 (`339/339` [`63` `[]`]) + `11,059` LOC Rust (`0 B` heap) + `1,936` LOC Python · [DOI](https://doi.org/10.5281/zenodo.25324737) | Unlocks FIPS 206 (**`1,563 B`** wire, `< 256 / 128 KiB` Mode C1/S1 SRAM) for FPU-less silicon · **`R₂₅₆/R₅₁₂ < 2`**, **`2⁵⁵ → 2⁹⁶`** sigs (`+32b` past `2⁶⁴`) · **`391.04 / 13.54 μs`** (`2.82×` `FPEMU`, `73.8k ver/s`) · `51/51` SSOT, `256`-box interval cert, `114/114` KATs, `8/8` ASM CT & `16`-arm Ville CT |

### Architecture Note: Homologous Verification Kernel, Heterogeneous Crypto-Agility

All three Series I artifacts share a single Lean 4.36.0 bare-kernel verification substrate (`104` pure-`Init` `[]` theorems) while deliberately decoupling their underlying hardness assumptions—eliminating cryptographic monoculture risk:

- **01 · Nominal Performance Regime (`Lattice + Code-Based IOPP`)**: Combines `ArcheFN` (`666 B` FIPS 206 lattice signatures), `ArcheLat` (high-throughput cyclotomic lattice folding & verifiable FHE), and `ArcheFold` (information-theoretic, code-based IOPP) to capture maximum bandwidth and latency efficiency.
- **02 · Minimal-Assumption Regime (`Lattice-Free: Code + Hash`)**: `ArcheFold` itself is **information-theoretically sound**—its core proof assumes **neither lattices nor hashes** (symmetric hashing enters only via Merkle/Fiat–Shamir SNARK compilation). For maximum cryptographic conservatism—or instant isolation if structured lattice assumptions weaken—systems cleanly decouple `ArcheLat` and `ArcheFN` while keeping the exact same Lean 4 trust base, pairing `ArcheFold` with stateless hash-based signatures (NIST FIPS 205 / SLH-DSA).

---

## Forthcoming Core Engine: `Arche`

Series I (`ArcheFold`, `ArcheLat`, and `ArcheFN`) is the inaugural public proof payload of **`Arche`** — our upcoming **Universal Axiom Collider** and automated counterexample-and-proof discovery engine spanning four complete orthogonal domains (`Principia`, `Physis`, `Materia`, `Praxis`). Every released artifact audits strictly against Lean 4's minimal foundational axioms `{propext, Classical.choice, Quot.sound}` with zero custom axioms and zero compiler-evaluation escape hatches.

---

## Enterprise Licensing, Custom Formal Verification & Grants

While our reference Lean 4 formalizations and portable scalar `#![no_std]` Rust cores remain dual-licensed under **`Apache-2.0 OR MIT`** as open public goods, **Arche Research** partners directly with enterprises, silicon vendors, protocol teams, and ecosystem foundations:

| Engagement Track | Scope & Deliverables | Target Partners |
| :--- | :--- | :--- |
| **1. Bespoke Formal Verification & Audits** | End-to-end zero-`sorry` Lean 4 mechanization for zkVM IOPPs, lattice folding circuits, FHE noise/relinearization modules, and custom post-quantum primitives. | zkVM teams, L1/L2 rollups, FHE & ZKP protocol teams |
| **2. NIST FIPS 206 (`FN-DSA`) PQ Migration** | Zero-float fixed-point integration for HSMs, hardware wallets, ARM Cortex-M4 / RISC-V / SGX-TDX / `wasm32`, higher-order side-channel masking, empirical `dudect`/TVLA, and official FIPS 206 CAVP alignment. | Silicon & HSM vendors, hardware wallets, PKI/TLS & custody providers |
| **3. Commercial Accelerated Backends & SLAs** | Production-hardened `AVX-512` / `NEON` / `Metal` / `CUDA` SIMD/GPU backends, compiler translation validation (`Rust MIR / LLVM IR ↔ Lean 4`), commercial licensing, and enterprise SLAs. | Enterprise engineering teams deploying PQ crypto at scale |
| **4. Public-Goods Research Grants (`M1–M4`)** | Milestone-based co-funding for open standardization deliverables documented in `arche-fold`, `arche-lat`, and `arche-fn`. | Ecosystem foundations, public-goods grant committees & standards bodies |

**Direct Channels:**
- **Website & Structured Inquiry Intake:** [https://arche-research.org/#engage](https://arche-research.org/#engage)
- **Enterprise Licensing, Custom Audits & PQ Migration:** [`enterprise@arche-research.org`](mailto:enterprise@arche-research.org)
- **Ecosystem Grants & Academic Collaboration:** [`grants@arche-research.org`](mailto:grants@arche-research.org)
- **Security Disclosures & NIST FIPS 206 Standards:** [`security@arche-research.org`](mailto:security@arche-research.org)

---

*Founder & Chief Scientist: **Stella Tingjin Dong**, Arche Research · Universal Axioms, Formal Verification & Machine-Verified Systems · ORCID: [0009-0003-0636-4761](https://orcid.org/0009-0003-0636-4761)*
