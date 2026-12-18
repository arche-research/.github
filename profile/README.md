<p align="center">
  <a href="https://arche-research.org">
    <img src="https://raw.githubusercontent.com/arche-research/.github/main/assets/arche-logo-gold.png" alt="Arche" width="76" />
  </a>
</p>

<h1 align="center">Arche — The Universal Axiom Collider</h1>

<p align="center">
  <em>Colliding first-principle law against adversarial reality across matter, logic, and computation.</em>
</p>

<p align="center">
  <a href="https://arche-research.org"><strong>Website: arche-research.org</strong></a> ·
  <a href="https://arche-research.org/#mandate"><strong>Dual-Horizon (Arche &amp; Logos · Apr 2027)</strong></a> ·
  <a href="https://arche-research.org/#engage"><strong>Enterprise &amp; Grants</strong></a> ·
  <a href="mailto:enterprise@arche-research.org"><strong>enterprise@arche-research.org</strong></a>
</p>

> **Series I Public Payload:** **`17,577` LOC Lean 4.36.0** · **`181/181` Foundationally Audited Declarations** (`{propext, Classical.choice, Quot.sound}` only) · **`0 sorry` · `0 Float/Real` · `0 native_decide`** · **`8,669` LOC `#![no_std]` `#![forbid(unsafe_code)]` Rust (`0` crate deps)** · **`54/54` Double-Blind FIPS 206 KATs** · **Dual-Licensed `Apache-2.0 OR MIT`**

---

## Dual-Horizon Architecture: `Arche` ↔ `Logos`

Every lasting system in the universe obeys exact conservation laws, hard boundaries, and unbroken causal order. Our work spans four complete orthogonal domains (**`01 · PRINCIPIA`**, **`02 · PHYSIS`**, **`03 · MATERIA`**, **`04 · PRAXIS`**) organized around two tightly coupled horizons:

| Horizon | System | Role | Status |
| :--- | :--- | :--- | :--- |
| **Inner Core** | **`Arche`** — *The Universal Axiom Collider* | *The Floor of Truth* · Collides hypotheses against structural obstructions to forge minimal, zero-axiom laws verified directly by machine (`Hypotheses & Obstructions → Bare-Kernel Collision → Zero-Axiom Laws`). | **Series I Live** |
| **Outer Runtime** | **`Logos`** — *The Universal Causal Runtime* | *The Ceiling of Creation* · Executes Arche-verified laws with zero-error, bit-exact determinism. Its outer membrane ingests chaotic, fuzzy, or probabilistic signals—including untrusted frontier AI models and autonomous agents—and enforces hard conservation and causal boundaries (`Chaotic Inputs & Frontier AI → Hard Invariant Membrane → Zero-Error Execution`). | **Launching April 2027** ([Request Early Access](https://arche-research.org/#contact)) |

---

## Series I: Machine-Verified Post-Quantum Cryptography & Zero-Float Formal Verification

<p align="center">
  <a href="https://arche-research.org/#trilogy">
    <img src="https://raw.githubusercontent.com/arche-research/.github/main/assets/arche-trilogy-architecture.svg" alt="Arche Series I Orthogonal Verification Topology and Heterogeneous Crypto-Agility" width="100%" />
  </a>
</p>

### Headline Breakthroughs (Before → After)

| Pillar | Repository | Domain | Verified Footprint | Headline Breakthroughs (`Legacy / Baseline → Arche`) |
| :--- | :--- | :--- | :--- | :--- |
| **Pillar I** | **[`arche-fold`](https://github.com/arche-research/arche-fold)** (`v1.1.0`) | **Code-Based IOPP** (`Folded-RS` over F<sub>p<sup>12</sup></sub>) | `5,465` LOC Lean 4 (`37/37` thms) · [DOI](https://doi.org/10.5281/zenodo.25309576) | **`69.86b → 100.65b`** (`< 2⁻²⁶⁷` / `+139b` margin, `126.56b` corridor clearing both `116.13b`/`106.24b` EF Tier III walls) · **`190k → 777 LOC`** (`245×` core / `24×` full MCA proof compression) · **`-24.1%`** proof size & **`8×–16×`** fewer Merkle nodes |
| **Pillar II** | **[`arche-lat`](https://github.com/arche-research/arche-lat)** (`v1.0.0`) | **Cyclotomic Lattice Folding & Verifiable FHE** | `6,037` LOC Lean 4 (`68/68` decls) + `4,191` LOC Rust · [DOI](https://doi.org/10.5281/zenodo.25324727) | **`k = 28 → k = 5`** Rényi-2 blind folding (**`5.60×`** fewer Ajtai commits, **`5.86×`** faster `12.67 → 2.16 ms`) · **`2.72×–4.13×`** tighter β<sub>SIS</sub> (*Symphony* `k=4 → 3`, `-25%` commits) · Catches KoalaBear wt-4 zero-divisor & reducible X<sup>12</sup>−3 traps (**`> 348b`** Rabin *Northstar* bridge) · `12/12` forgery rejects |
| **Pillar III** | **[`arche-fn`](https://github.com/arche-research/arche-fn)** (`v1.0.0`) | **NIST FIPS 206 Zero-Float Signatures (`FN-DSA`)** | `6,075` LOC Lean 4 (`76/76` thms) + `4,478` LOC Rust (`0 B` heap) + `821` LOC Python Oracle · [DOI](https://doi.org/10.5281/zenodo.25324737) | Unlocks FIPS 206 (**`2.39×–5.05×`** smaller on-wire than `ML-DSA`/`SLH-DSA`) for FPU-less silicon · **`2⁵⁵ → 2⁹⁶`** signatures (**`+32b`** past NIST `2⁶⁴`) · Refutes `CVE-2026-77382` & `c-fn-dsa` `BerExp` cliff (`0.88 ns` branchless fix) · **`563 / 27.5 μs`** (`36.4k ver/s`, `0` hw `div`, `54/54` blind KATs, `24/24` tamper rejects) |

### Architecture Note: Homologous Verification Kernel, Heterogeneous Crypto-Agility

All three Series I pillars share a single Lean 4.36.0 bare-kernel verification substrate while deliberately decoupling their underlying hardness assumptions—eliminating cryptographic monoculture risk:

- **01 · Nominal Performance Regime (`Lattice + Code-Based IOPP`)**: Combines `ArcheFN` (`666 B` FIPS 206 lattice signatures), `ArcheLat` (high-throughput cyclotomic lattice folding & verifiable FHE), and `ArcheFold` (information-theoretic, code-based IOPP) to capture maximum bandwidth and latency efficiency.
- **02 · Lattice-Fallback Regime (`Lattice-Free: Code + Hash`)**: `ArcheFold` itself is **information-theoretically sound**—its core proof assumes **neither lattices nor hashes** (symmetric hashing enters only via Merkle/Fiat–Shamir SNARK compilation). If lattices weaken, systems can decouple `ArcheLat` and `ArcheFN` while keeping the same Lean 4 trust base: pairing `ArcheFold` with hash-based signature primitives.

---

## Enterprise Licensing, Early Access, Custom Verification & Grants

While our reference Lean 4 formalizations and portable scalar `#![no_std]` Rust cores remain dual-licensed under **`Apache-2.0 OR MIT`** as open public goods, **Arche & Logos Research** partners directly with enterprises, silicon vendors, protocol teams, and ecosystem foundations:

| Engagement Track | Scope & Deliverables | Target Partners |
| :--- | :--- | :--- |
| **1. `Logos` Early Access (April 2027)** | Early-access integration for **Logos — The Universal Causal Runtime** (governing high-stakes execution, multi-party coordination, and frontier AI / autonomous agent workflows under zero-error invariant membranes). | Enterprise AI, finance, energy, industrial & autonomous-agent teams |
| **2. Bespoke Formal Verification & Audits** | End-to-end zero-`sorry` Lean 4 mechanization for zkVM IOPPs, lattice folding circuits, FHE noise/relinearization modules, and custom post-quantum primitives. | zkVM teams, L1/L2 rollups, FHE & ZKP protocol teams |
| **3. NIST FIPS 206 (`FN-DSA`) PQ Migration** | Zero-float fixed-point integration for HSMs, hardware wallets, ARM Cortex-M4 / RISC-V / SGX-TDX / `wasm32`, higher-order side-channel masking, empirical `dudect`/TVLA, and official FIPS 206 CAVP alignment. | Silicon & HSM vendors, hardware wallets, PKI/TLS & custody providers |
| **4. Commercial Accelerated Backends & Grants (`M1–M4`)** | Production-hardened `AVX-512` / `NEON` / `Metal` / `CUDA` backends, compiler translation validation (`Rust MIR / LLVM IR ↔ Lean 4`), commercial SLAs, and milestone-based public-goods grants. | Enterprise engineering teams, ecosystem foundations & standards bodies |

**Direct Channels:**
- **Website & Structured Inquiry Intake:** [https://arche-research.org/#contact](https://arche-research.org/#contact)
- **Enterprise Licensing, Logos Early Access & Audits:** [`enterprise@arche-research.org`](mailto:enterprise@arche-research.org)
- **Ecosystem Grants & Academic Collaboration:** [`grants@arche-research.org`](mailto:grants@arche-research.org)
- **Security Disclosures & NIST FIPS 206 Standards:** [`security@arche-research.org`](mailto:security@arche-research.org)

---

*Founder & Principal Architect: **Stella Tingjin Dong**, Arche & Logos Research · Universal Axioms, Deterministic Causal Runtimes & Machine-Verified Systems · ORCID: [0009-0003-0636-4761](https://orcid.org/0009-0003-0636-4761)*
