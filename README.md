<div align="center">
  <h1>Nikolay Dimitrow (<code>nikidimitrow</code>)</h1>
  <p><strong>Edge &amp; Scientific ML Systems Engineer · Rust, ONNX &amp; Deterministic Real-Time Architecture</strong></p>
  <p>
    <a href="https://nikidimitrow.com"><img src="https://img.shields.io/badge/Portfolio-nikidimitrow.com-0369A1?style=flat-square" alt="Portfolio"/></a>
    <a href="https://nikidimitrow.com/assets/cv/Nikolay_Dimitrow_CV.pdf"><img src="https://img.shields.io/badge/CV-1--Page_PDF-0F172A?style=flat-square" alt="CV PDF"/></a>
    <a href="https://huggingface.co/geo-microanalysis"><img src="https://img.shields.io/badge/Hugging_Face-geo--microanalysis-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
    <a href="https://orcid.org/0009-0007-4624-1087"><img src="https://img.shields.io/badge/ORCID-0009--0007--4624--1087-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
    <a href="https://doi.org/10.5281/zenodo.25277275"><img src="https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.25277275-1682D4?style=flat-square" alt="Zenodo DOI"/></a>
  </p>
</div>

Building **verifiable Edge &amp; Scientific ML runtimes** (**Rust**, **ONNX**, **Python**) backed by **15+ years** of deterministic multi-core embedded systems architecture (**Visteon Bulgaria**, **Continental**, **BHTC Bulgaria** — **ISO 26262 ASIL B/D**, **QNX**, **Embedded Linux**, **AUTOSAR**, **C/C++**). Focus: physics-grounded statistical modeling, out-of-distribution (OOD) safety, sub-millisecond zero-dependency inference, cross-runtime numerical parity, and strict `GPL-3.0 ↔ Apache-2.0` license isolation.

---

### Featured Verified Case Study · `geo-microanalysis` Open SEM-EDS Stack (`v0.2`)

> **[Read Full Case Study: Catching a 1,611× Shot-Noise Failure — Count-Invariant Single-Pixel OOD Detection in Fast SEM-EDS Maps](https://nikidimitrow.com/projects/sem-eds-ood-v02/)**
> · **[Try Live 100% Client-Side Browser Demo (0 bytes uploaded)](https://huggingface.co/spaces/geo-microanalysis/sem-eds-phase-demo)**

| Component | License | Highlights &amp; Independent Verification |
| :--- | :--- | :--- |
| **[`semeds-core`](https://github.com/nikidimitrow/semeds-core)** (Rust) | `Apache-2.0` | Zero-C++-dependency ISO 22029 `.msa`/`.csv`/TIFF readers + pure-Rust `ood_nb` (`v0.2`) &amp; `phase_classifier` (`v0.1`); `28/28` tests, `clippy -D warnings`, `<0.05%` `f64↔f32` parity across `7/7` NIST probes vs ONNX Runtime. |
| **[`sem-eds-pipeline`](https://github.com/nikidimitrow/sem-eds-pipeline)** (Python) | `Apache-2.0` | Reproducible curation, `xraydb` calibration drift QA, Binomial Poisson Thinning, pure-ONNX `opset 15` export (`55.4 KiB`), and zero-shot NIST PGM (`doi:10.18434/mds2-2471`) single-pixel validation (**`1.0000`** Chromite AUROC @ `0.00%` FPR, `14/14` certified standards, blind Fluorite `CaF₂` discovery). |
| **[`sem-eds-phase-classifier-v0.2`](https://huggingface.co/geo-microanalysis/sem-eds-phase-classifier-v0.2)** (ONNX) | `Apache-2.0` | Count-invariant Overdispersed-Poisson (Negative Binomial) KL-NMF OOD (`±2.6%` flat across `3,410×` photon counts, `0.182 ms` CPU batch=1) with zero-database unexplained X-ray peak attribution (`peak_energy_keV`). |
| **[`sem-eds-phase-demo`](https://huggingface.co/spaces/geo-microanalysis/sem-eds-phase-demo)** (Static Space) | `Apache-2.0` | `$0` browser-local demo over 5 real public NIST 2018 4-SDD spectra — toggle `v0.2` vs `v0.1` live at `0.1%` counts and inspect automatic unexplained peak markers. |
| **[`jeol-sp3-export`](https://github.com/nikidimitrow/jeol-sp3-export)** (Isolated CLI / Space) | `GPL-3.0-or-later` | Lossless JEOL `.asw`/`.SP3`/`.BMP` exporter ([Zenodo DOI](https://doi.org/10.5281/zenodo.25277275)) + bounded-NNLS residual scanner (`eds_scan`), isolated strictly across a file boundary from all `Apache-2.0` downstream code. |

Full Hugging Face Collection: **[JEOL SEM-EDS Open Microanalysis Stack](https://huggingface.co/collections/geo-microanalysis/jeol-sem-eds-open-microanalysis-stack-6b261089240dc30859478e39)**

---

### Core Engineering Focus

- **Edge &amp; Scientific ML Systems (Rust · ONNX · Python):** Physics-grounded counting statistics (Negative Binomial deviance, Binomial Poisson Thinning, KL-NMF), out-of-fold calibration, strict zero-shot external validation, IEEE-754 `f32`/`f64` cross-runtime parity (ONNX Runtime ↔ pure Rust ↔ client-side JS), and CI-enforced `GPL-3.0 ↔ Apache-2.0` boundaries.
- **Deterministic Real-Time &amp; Edge Deployment (15+ Years):** Multi-core HPC spatial/temporal partitioning, heterogeneous SOTA/SWDL update pipelines with dual-bank Anti-Rollback &amp; Secure Boot, ISO 26262 (ASIL B/D), QNX, Embedded Linux (Yocto), AUTOSAR (`Learning-AUTOSAR-fundamental`, `38 ★`), and low-latency C/C++ IPC.
- **Embedded Security &amp; Formal Verification Reference Stacks:** EU CRA / EN 40000 Yocto DevSecOps (`dm-verity`, signed FIT, RAUC A/B OTA, SBOM/OpenVEX) and LF Energy SEAPATH (`PREEMPT_RT`/KVM) + formally verified GateMate FPGA safety monitors (SymbiYosys). See [nikidimitrow.com/projects](https://nikidimitrow.com/projects/).

---

### Links &amp; Contact

- **Portfolio &amp; CV:** [nikidimitrow.com](https://nikidimitrow.com) · [1-Page CV (PDF)](https://nikidimitrow.com/assets/cv/Nikolay_Dimitrow_CV.pdf) · [Contact](https://nikidimitrow.com/contact/)
- **Open Science &amp; ML:** [Hugging Face (`geo-microanalysis`)](https://huggingface.co/geo-microanalysis) · [ORCID (`0009-0007-4624-1087`)](https://orcid.org/0009-0007-4624-1087)
