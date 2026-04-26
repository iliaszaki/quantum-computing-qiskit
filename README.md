# Quantum Computing with Qiskit

Quantum algorithm implementations using IBM's Qiskit framework — simulated locally and run on real quantum hardware.

## Contents

| Notebook | Description |
|----------|-------------|
| `grover_search.ipynb` | Grover's search algorithm — N=4, N=8, multiple marked states |

## Topics Covered

- Quantum circuit construction (H, X, CZ, CCX, T, Tdg gates)
- Bell states and state vector simulation
- **Grover's algorithm** — oracle design, amplitude amplification, optimal iteration count
- Running circuits on IBM Quantum hardware via Qiskit Runtime
- Unitary matrix analysis

## Run locally

```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime matplotlib
jupyter notebook grover_search.ipynb
```

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat&logo=qiskit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
