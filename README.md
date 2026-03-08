# Quantum Technologies Lab Pilot

Superconducting qubit spectroscopy experiments performed on a real quantum computer, as part of the **Introduction to Quantum Technologies** course at Tel Aviv University (2025).

Experiments were run on the **Arbel** and **Gilboa** quantum processors, accessed remotely via the [IQCC Cloud](https://iqcc.tau.ac.il/) (Israeli Quantum Computing Center at TAU). The hardware is based on **Quantum Machines OPX+** for quantum control, and programs are written in **QUA** — Quantum Machines' pulse-level quantum programming language.

---

## Experiments

### 0→1 Transition Spectroscopy (`G_to_E.ipynb`, `G_to_E v2.ipynb`)
Sweeps the drive frequency around the qubit's expected intermediate frequency (IF) to locate the **|0⟩ → |1⟩ resonance**. The qubit is driven with a saturation pulse while the resonator response (I and Q quadratures) is measured via dispersive readout.

Key aspects:
- Z-bias DC offsets applied per qubit for frequency tuning
- Averaged over 1000 shots for noise reduction
- Peak detection algorithm that finds extrema relative to the signal baseline while excluding neighborhoods around found peaks
- v2 improves on v1 with structured data loading from `wiring.json` / `state.json` and cleaner plotting

### 1→2 Transition Spectroscopy (`E_to_F.ipynb`)
Measures the **|1⟩ → |2⟩ (e→f) transition frequency**, which determines the qubit's anharmonicity (α). A π-pulse (DRAG cosine) prepares the qubit in |1⟩ before sweeping the probe frequency. Also includes a **Rabi oscillation** experiment to calibrate the X gate amplitude.

### 0→2 Two-Photon Spectroscopy (`G_to_F.ipynb`)
Drives the **|0⟩ → |2⟩ two-photon transition** at half the 0→2 frequency. Simultaneously detects both f₀₁ and f₀₂/2 resonances in one sweep, enabling direct extraction of the **anharmonicity**:

$$\alpha = 2(f_{01} - f_{02}/2)$$

Includes IQ phase-rotation techniques to improve signal clarity.

---

## Results

The `Results/` folder contains final experimental results:

| Folder | Experiment | Description |
|--------|-----------|-------------|
| `final_0_to_1/` | 0→1 Spectroscopy | IQ magnitude and raw I/Q plots for qD1, qD2 |
| `final_0_to_2/` | 0→2 Spectroscopy | IQ magnitude plots and raw JSON data for qD1, qD2 |

The final lab report is included as a PDF.

---

## Stack

| Tool | Purpose |
|------|---------|
| [QUA](https://docs.quantum-machines.co/latest/) | Pulse-level quantum programming language |
| [Quantum Machines OPX+](https://www.quantum-machines.co/) | Quantum control hardware |
| [IQCC Cloud](https://iqcc.tau.ac.il/) | Remote access to TAU's quantum processors |
| `qualang_tools` | QUA helper utilities |
| NumPy / Matplotlib | Data processing and visualization |

---

## Course

**Introduction to Quantum Technologies** — Department of Electrical Engineering, Tel Aviv University, 2025.
