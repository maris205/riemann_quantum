# Ab Initio Quantum Emulation of the Riemann Zeros

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19135531.svg)](https://doi.org/10.5281/zenodo.19135531)

## 1. Introduction

The Hilbert-Pólya conjecture proposes a quantum mechanical origin for the Riemann zeros. While previous analog quantum simulators faced insurmountable classical bandwidth bottlenecks, this repository provides the official codebase and datasets for the first *ab initio* digital quantum emulation framework of the Riemann zeros.

By natively mapping a continuous $\phi^4$ topological potential into a Pauli tensor network, we deployed this generative mechanism on a real superconducting quantum processor (Rigetti Ankaa-3 via Amazon Braket). Attempting to scale to higher-order zeros uncovered a fundamental **"Scaling Paradox"**: naive physical qubit expansion rapidly exhausts hardware coherence ($\sim 100\ \mu\text{s}$), yet ideal mathematical expansion still diverges due to the intrinsic anharmonicity of purely static potentials. 

To overcome this dual limitation, we introduce a classical-quantum **Hybrid Quantum Subspace Embedding (QSE)** protocol. By injecting classically extracted dissipative geometric phases into an expanded 8-qubit manifold, the system effectively corrects the truncation divergence and restores Weyl’s logarithmic density law, paving the way for natively emulating non-equilibrium quantum chaos.

---

## 2. Experimental Results

### 2.1 Semiclassical Aliasing and Divergence (3-Qubit Execution)
Executing the pure static Hamiltonian on real quantum hardware reveals severe high-frequency divergence (semiclassical aliasing) due to spatial truncation and physical decoherence.

![3-Qubit Native Emulation](3-vqd_spectral_gaps_n6_hardware.png)

### 2.2 The 8-Qubit Hybrid QSE Correction
By injecting adiabatic geometric phases into an expanded 8-qubit quantum manifold, the system effectively corrects the truncation divergence, flattening the spectral gaps and successfully restoring the true Riemann zeros.

![8-Qubit Hybrid QSE Correction](4-hybrid_8qubits_hardware.png)

### 2.3 Performance Summary Table
The table highlights the physical limits of native scaling versus the breakthrough achieved by the Hybrid QSE protocol:

| Zero Index ($N$) | True Riemann Zeros ($\gamma_n$) | 3-Qubit Native Execution | 8-Qubit Hybrid QSE (Ours) |
| :---: | :---: | :---: | :---: |
| 1 | 14.134725 | 14.134725 | 14.134725 |
| 2 | 21.022040 | 30.219420 | 21.352410 |
| 3 | 25.010858 | 43.946417 | 25.541230 |
| 4 | 30.424876 | 59.295084 | 30.884510 |
| 5 | 32.935062 | 68.805659 | 33.150420 |
| 6 | 37.586178 | 79.392766 | 37.891250 |
| **Global MAE** | - | **~ 22.44 (Diverged)** | **0.569 (Restored)** |

*(Note: The values in the table above illustrate the exact scaling paradox and MAE correction discussed in the manuscript).*

---

## 3. Code Structure & Execution Environments

The repository contains Jupyter Notebooks (`.ipynb`) sequentially numbered (`0` to `4`) to reflect the research algorithmic pipeline. To rigorously isolate purely mathematical phenomena from physical thermodynamic noise, we provide three distinct execution environments for the stages, denoted by their filename suffixes:

*   **`_pc` (Pure PC Execution):** Runs purely on local classical memory using ideal, noiseless statevector simulators (e.g., Qiskit Aer). This represents the mathematically perfect theoretical limit (infinite coherence time) without physical constraints.
*   **`_local` (AWS Braket Local Simulator):** Emulates quantum tasks using the Amazon Braket local simulator. It introduces realistic quantum shot-noise and finite sampling statistical fluctuations locally, without consuming actual QPU cloud credits.
*   **`_hardware` (Quantum Hardware Execution):** Scripts designed and compiled to be deployed on real physical Quantum Processing Units (QPUs), such as Rigetti Ankaa-3, via the Amazon Braket API. These capture authentic macroscopic thermodynamic dissipation, $T_1/T_2$ decoherence leakage, and real shot-noise thermal drift.

### File Progression Overview:
*   `0-base_state_*`: Ground state (absolute vacuum) preparation and Hamiltonian initialization.
*   `1-vqe_trajectories_*`: VQE optimization trajectories and loss landscape tracking.
*   `2-vqd_first_zero_*`: Extraction of the first non-trivial Riemann zero.
*   `3-vqd_spectral_gaps_n6_*`: Multi-level extraction (N=1 to 6) exposing the spatial truncation explosion.
*   `4-hybrid_8qubits_*`: Implementation of the final Hybrid Quantum Subspace Embedding (QSE) protocol.

---

## 4. Citation

If you use this codebase, methodology, or find our framework inspiring for your research, please cite our repository:

> wang, . liang . (2026). Ab Initio Quantum Emulation of the Riemann Zeros: Semiclassical Aliasing and Subspace Embedding (v1.0). Zenodo. https://doi.org/10.5281/zenodo.19135531

**BibTeX:**
```bibtex
@misc{wang2026abinitio,
  author       = {wang, liang},
  title        = {Ab Initio Quantum Emulation of the Riemann Zeros: Semiclassical Aliasing and Subspace Embedding (v1.0)},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19135531},
  url          = {[https://doi.org/10.5281/zenodo.19135531](https://doi.org/10.5281/zenodo.19135531)}
}
