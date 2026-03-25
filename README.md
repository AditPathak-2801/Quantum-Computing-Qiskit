# Grover's Search Algorithm — Qiskit Implementation

An implementation of **Grover's Search Algorithm** using IBM's Qiskit framework, demonstrating the quantum speedup over classical linear search — across both a 2-qubit and a 3-qubit system.

---

## What This Project Does

This notebook walks through three progressively complex sections:

1. **Classical Search** — A linear scan through a list to find a target element, demonstrating O(n) worst-case complexity.
2. **Section 1: 2-Qubit Grover's** — A 2-qubit quantum circuit (4 possible states) using a CZ oracle and 1 Grover iteration to find the marked state `|11⟩`.
3. **Section 2: 3-Qubit Grover's** — A 3-qubit quantum circuit (8 possible states) using a CCX (Toffoli) oracle and 2 Grover iterations to find the marked state `|111⟩`, demonstrating the scaling behaviour of the algorithm.

---

## How Grover's Algorithm Works

Grover's algorithm finds a marked element in an unsorted database of N items in approximately **√N steps**, compared to O(N) classically.

The circuit has three main stages:

| Stage | What it does |
|---|---|
| **Superposition** | Hadamard gates put all qubits into equal superposition — every state is equally likely |
| **Oracle** | Marks the target state by flipping its phase (CZ for 2 qubits, CCX for 3 qubits) |
| **Amplitude Amplification** | The reflection (diffusion) circuit boosts the probability of the marked state |

The number of iterations needed is approximately `round(π/4 × √N)`:

| N (states) | Qubits | Grover Iterations | Classical Worst Case |
|---|---|---|---|
| 4 | 2 | 1 | 4 steps |
| 8 | 3 | 2 | 8 steps |
| 16 | 4 | 3 | 16 steps |

---

## Requirements

```bash
pip install qiskit qiskit-aer matplotlib numpy
```

- Python 3.8+
- Qiskit 1.x
- Qiskit Aer 0.17+

---

## Results

**2-Qubit:** The histogram shows `11` in all 1024 shots — correct and expected. One iteration is enough to amplify `|11⟩` to near 100% probability in a 4-state system.

**3-Qubit:** After 2 iterations, the histogram shows `111` dominating strongly out of 1024 shots, with the remaining 7 states appearing rarely. This clearly demonstrates the amplitude amplification effect at a larger scale.

---

## Files

- `Grovers.ipynb` — Main notebook containing classical search, 2-qubit demo, and 3-qubit scaling demo

---

## Key Concepts Demonstrated

- Quantum superposition via Hadamard gates
- Phase oracle using CZ gate (2-qubit) and CCX/Toffoli gate (3-qubit)
- Amplitude amplification / Grover diffusion operator
- Multi-iteration Grover's for larger search spaces
- Simulation using Qiskit Aer's statevector simulator
- Measurement and histogram visualization

---

## Author

Second-year undergraduate project exploring quantum computing fundamentals using Qiskit.
