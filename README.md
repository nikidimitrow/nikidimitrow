<div align="center">
  <h1>Nikolay Dimitrow (<code>nikidimitrow</code>)</h1>
  <p><strong>Principal Software &amp; Systems Architect · Safety-Critical Embedded Systems, Rust &amp; Scientific ML</strong></p>
  <p>
    <a href="https://nikidimitrow.com"><img src="https://img.shields.io/badge/Portfolio-nikidimitrow.com-0369A1?style=flat-square" alt="Portfolio"/></a>
    <a href="https://orcid.org/0009-0007-4624-1087"><img src="https://img.shields.io/badge/ORCID-0009--0007--4624--1087-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
    <a href="https://huggingface.co/geo-microanalysis"><img src="https://img.shields.io/badge/Hugging_Face-geo--microanalysis-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
    <a href="https://doi.org/10.5281/zenodo.25277275"><img src="https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.25277275-1682D4?style=flat-square" alt="Zenodo DOI"/></a>
  </p>
</div>

15+ years architecting safety-critical automotive systems (**ISO 26262 ASIL B/D**, **QNX**, **Classic/Adaptive AUTOSAR**, **POSIX**, multi-core **C/C++**, **ASPICE**). In open-source R&amp;D, I build deterministically verified scientific measurement software (**Rust**, **ONNX**, **Python**), license-isolated ML pipelines, and embedded security/safety reference architectures.

---

### Featured Verified Case Study · `geo-microanalysis` Open SEM-EDS Stack (`v0.2`)

> **[Read Full Case Study: Catching a 1,611× Shot-Noise Failure — Count-Invariant Single-Pixel OOD Detection in Fast SEM-EDS Maps](https://nikidimitrow.com/projects/sem-eds-ood-v02/)**
> · **[Try Live 100% Client-Side Browser Demo (0 bytes uploaded)](https://huggingface.co/spaces/geo-microanalysis/sem-eds-phase-demo)**

| Component | License | Highlights &amp; Independent Verification |
| :--- | :--- | :--- |
| **[`semeds-core`](https://github.com/nikidimitrow/semeds-core)** (Rust) | `Apache-2.0` | Zero-C++-dependency ISO 22029 `.msa`/`.csv`/TIFF readers + pure-Rust `ood_nb` (`v0.2`) &amp; `phase_classifier` (`v0.1`); `28/28` tests, `clippy -D warnings`, `7/7` NIST probe parity vs ONNX Runtime. |
| **[`sem-eds-pipeline`](https://github.com/nikidimitrow/sem-eds-pipeline)** (Python) | `Apache-2.0` | Reproducible curation, `xraydb` calibration drift QA, Binomial Poisson Thinning, pure-ONNX `opset 15` export (`55.4 KiB`), and zero-shot NIST PGM (`doi:10.18434/mds2-2471`) single-pixel validation (**`1.0000`** Chromite AUROC @ `0.00%` FPR, blind Fluorite `CaF₂` discovery). |
| **[`sem-eds-phase-classifier-v0.2`](https://huggingface.co/geo-microanalysis/sem-eds-phase-classifier-v0.2)** (ONNX) | `Apache-2.0` | Count-invariant Overdispersed-Poisson (Negative Binomial) KL-NMF OOD (`±2.6%` flat across `3,410×` photon counts, `0.182 ms` CPU batch=1) with zero-database unexplained X-ray peak attribution (`peak_energy_keV`). |
| **[`sem-eds-phase-demo`](https://huggingface.co/spaces/geo-microanalysis/sem-eds-phase-demo)** (Static Space) | `Apache-2.0` | `$0` browser-local demo over 5 real public NIST 2018 4-SDD spectra — toggle `v0.2` vs `v0.1` live at `0.1%` counts and inspect automatic unexplained peak markers. |
| **[`jeol-sp3-export`](https://github.com/nikidimitrow/jeol-sp3-export)** (Isolated CLI / Space) | `GPL-3.0-or-later` | Lossless JEOL `.asw`/`.SP3`/`.BMP` exporter ([Zenodo DOI](https://doi.org/10.5281/zenodo.25277275)) + bounded-NNLS residual scanner (`eds_scan`), isolated strictly across a file boundary from all `Apache-2.0` downstream code. |

Full Hugging Face Collection: **[JEOL SEM-EDS Open Microanalysis Stack](https://huggingface.co/collections/geo-microanalysis/jeol-sem-eds-open-microanalysis-stack-6b261089240dc30859478e39)**

---

### Core Engineering Focus

- **Safety-Critical Embedded Architecture:** ISO 26262 (ASIL B/D), QNX, Classic &amp; Adaptive AUTOSAR, POSIX, ASPICE, multi-core C/C++ integration and requirements engineering.
- **Deterministic Scientific ML &amp; Verification:** Physics-grounded counting statistics (Binomial Poisson Thinning, Negative Binomial deviance), cross-runtime parity (Python `onnxruntime` ↔ pure Rust ↔ client-side JS), CI-enforced GPL/Apache-2.0 boundaries, and zero-leakage external benchmarks.
- **Embedded Security &amp; Real-Time Safety (Active Reference Stacks):** EU CRA / EN 40000 embedded Linux DevSecOps (Yocto, `dm-verity`, signed FIT, RAUC A/B OTA, SBOM/OpenVEX) and LF Energy SEAPATH (`PREEMPT_RT`/KVM) + formally verified GateMate FPGA safety monitors (SymbiYosys). See [nikidimitrow.com/projects](https://nikidimitrow.com/projects/).

---

### Links &amp; Contact

- **Portfolio &amp; Case Studies:** [nikidimitrow.com](https://nikidimitrow.com) · [Contact](https://nikidimitrow.com/contact/)
- **Scientific Identifiers:** [ORCID (`0009-0007-4624-1087`)](https://orcid.org/0009-0007-4624-1087) · [Hugging Face (`geo-microanalysis`)](https://huggingface.co/geo-microanalysis)
