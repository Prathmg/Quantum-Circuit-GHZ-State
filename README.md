# First Quantum Circuit & GHZ State

A beginner-level quantum computing internship project that prepares and simulates a three-qubit Greenberger–Horne–Zeilinger (GHZ) state using Python, Qiskit and Qiskit Aer in Google Colab.
## 1. Project overview

This project demonstrates how a small quantum circuit can prepare a three-qubit entangled state. The circuit begins with three qubits in the state \(|000\rangle\), applies a Hadamard gate to the first qubit, and then uses two controlled-NOT (CNOT/CX) gates to correlate the remaining qubits.

The target state is:

\[
|\mathrm{GHZ}\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
\]

The circuit is executed on a simulator. Its statevector and measurement counts are inspected, and the results are visualised using a histogram.

## 2. Objectives

- Build a three-qubit quantum circuit with three classical bits.
- Prepare a GHZ state using one Hadamard gate and two CNOT gates.
- Inspect the statevector and computational-basis probabilities.
- Measure the qubits and simulate repeated shots.
- Compare measurement distributions at different shot totals.
- Modify the circuit with an X gate and observe the changed correlated outcomes.

## 3. Concepts covered

| Concept | Use in this project |
|---|---|
| Qubit | Basic quantum information unit; each qubit starts in \(|0\rangle\). |
| Hadamard (H) | Creates an equal superposition from \(|0\rangle\). |
| CNOT / CX | Flips a target qubit when the control is 1. |
| Superposition | Allows the state to contain both \(|000\rangle\) and \(|111\rangle\) components. |
| Entanglement | The three-qubit joint state cannot be written as a product of independent single-qubit states. |
| Measurement | Converts the quantum state into classical bit outcomes. |
| Shots | Repeated circuit executions used to estimate outcome probabilities. |

## 4. Tools and requirements

- A Google account and internet connection
- Google Colab
- Python 3
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib

No physical quantum computer is required. The project uses a classical quantum-circuit simulator.

## 5. Circuit design

The gate sequence is:

1. Initialise three qubits in \(|000\rangle\).
2. Apply `H(0)` to qubit 0.
3. Apply `CX(0, 1)`.
4. Apply `CX(0, 2)`.
5. Measure each qubit into its corresponding classical bit.
   <img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/3aa0cfab-e5f2-445c-9ef6-83fa16e641ab" />
   <img width="1920" height="1080" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/fde84fde-8260-4714-8715-9cd6114bf771" />

The resulting state is:

\[
|\psi\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
\]

The ideal probabilities are:

\[
P(000)=0.5,\qquad P(111)=0.5
\]

All other computational-basis outcomes have probability zero in an ideal noiseless simulation.

## 6. Run the project in Google Colab

### Step 1 — Install packages

```python
!pip install -q "qiskit>=2.0" "qiskit-aer>=0.17" numpy matplotlib
```

### Step 2 — Import libraries

```python
import numpy as np
import matplotlib.pyplot as plt

from qiskit import QuantumCircuit, transpile
from qiskit.quantum_info import Statevector
from qiskit_aer import AerSimulator
```

### Step 3 — Create the GHZ circuit

```python
qc = QuantumCircuit(3, 3)

qc.h(0)
qc.cx(0, 1)
qc.cx(0, 2)

print(qc.draw(output="text"))
```

### Step 4 — Verify the statevector

```python
state = Statevector.from_instruction(qc)

print("GHZ statevector:")
print(state)

probabilities = state.probabilities()

for i, probability in enumerate(probabilities):
    if probability > 1e-6:
        print(f"Basis index {i}: probability = {probability:.4f}")
```

**Qiskit ordering note:** Statevector basis indices use little-endian qubit ordering. For this symmetric GHZ state, the two non-zero basis labels are still `000` and `111`.

### Step 5 — Add measurements and simulate

```python
measure_circuit = qc.copy()
measure_circuit.measure([0, 1, 2], [0, 1, 2])

simulator = AerSimulator()
compiled_circuit = transpile(measure_circuit, simulator)

job = simulator.run(compiled_circuit, shots=1024)
result = job.result()
counts = result.get_counts()

print(counts)
```

### Step 6 — Plot the histogram

```python
states = ["000", "001", "010", "011",
          "100", "101", "110", "111"]

values = [counts.get(state, 0) for state in states]

plt.figure(figsize=(9, 5))
plt.bar(states, values)
plt.title("GHZ State Measurement Results")
plt.xlabel("Measurement Outcomes")
plt.ylabel("Number of Counts")
plt.grid(axis="y", alpha=0.3)
plt.show()
```

### Step 7 — Compare different shot totals

```python
shot_values = [1024, 5000, 10000]

for shots in shot_values:
    result = simulator.run(
        compiled_circuit, shots=shots
    ).result()

    run_counts = result.get_counts()
    zero = run_counts.get("000", 0)
    one = run_counts.get("111", 0)

    print(
        f"Shots: {shots:5d} | "
        f"000: {zero:5d} ({zero/shots*100:6.2f}%) | "
        f"111: {one:5d} ({one/shots*100:6.2f}%)"
    )
```

### Step 8 — Modified GHZ experiment

Applying an X gate to qubit 1 after preparing the GHZ state changes the ideal outcomes to `010` and `101` under the circuit's qubit-to-classical-bit mapping.

```python
modified_qc = qc.copy()
modified_qc.x(1)
modified_qc.measure([0, 1, 2], [0, 1, 2])

modified_compiled = transpile(modified_qc, simulator)
modified_counts = simulator.run(
    modified_compiled, shots=1024
).result().get_counts()

print(modified_counts)

plt.figure(figsize=(8, 5))
plt.bar(modified_counts.keys(), modified_counts.values())
plt.title("Modified GHZ State Measurement Results")
plt.xlabel("Measurement Outcomes")
plt.ylabel("Counts")
plt.grid(axis="y", alpha=0.3)
plt.show()
```

## 7. Expected results

For an ideal noiseless simulation, only `000` and `111` should appear in the original GHZ experiment. With 1,024 shots, the expected counts are approximately 512 for each outcome. The exact sampled counts can vary between runs.

For the modified circuit with `X(1)`, the expected outcomes are `010` and `101`, approximately equally likely.

**Important:** These are theoretical expectations. Replace this section with your actual Colab counts, plots and screenshots after running the notebook. Do not report expected values as measured experimental results.

## 8. Result analysis

- The Hadamard gate creates equal amplitudes for the two branches of qubit 0.
- The two CNOT gates correlate the other qubits with qubit 0.
- The ideal joint measurement outcomes are fully correlated: all zeros or all ones.
- Increasing the number of shots generally makes the observed frequencies approach the theoretical probabilities, although finite-sample variation remains.
- The X-gate variation changes the correlated bit pattern while retaining two equally likely ideal outcomes.
  <img width="1920" height="1080" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/af0d1e8d-5286-40bb-8919-7a4cc9d44998" />
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/97f49c06-6c63-495d-81f0-16fa8156e1c8" />


## 9. Limitations

- The experiment runs on a classical simulator, not a physical quantum processor.
- The default ideal simulator does not model hardware noise, decoherence or readout errors.
- Finite-shot sampling produces small statistical fluctuations.
- A two-peak measurement histogram illustrates the expected correlation but, by itself, is not a complete experimental entanglement certification.
- This introductory project does not claim quantum advantage or a computational speedup.

## 10. Conclusion

The project demonstrates the preparation and simulation of a three-qubit GHZ state using a compact Qiskit circuit. Statevector inspection verifies the ideal amplitudes, while repeated measurements and histograms make the correlated outcomes visible. The modified-circuit experiment provides an additional check that changing one qubit changes the joint measurement pattern.

The exercise provides a practical introduction to quantum circuits, superposition, entanglement, measurement and simulator-based analysis.

## 11. Future improvements

- Extend the circuit to a four- or five-qubit GHZ state.
- Add a noise model and compare ideal and noisy simulations.
- Study the effect of readout error and gate error.
- Calculate suitable entanglement witnesses or perform state tomography.
- Compare simulator results with a real quantum device, if access is available.

## 12. References

- [Qiskit documentation](https://docs.quantum.ibm.com/)
- [Qiskit Aer documentation](https://qiskit.github.io/qiskit-aer/)
- [IBM Quantum Learning](https://learning.quantum.ibm.com/)
- [Google Colab](https://colab.research.google.com/)




