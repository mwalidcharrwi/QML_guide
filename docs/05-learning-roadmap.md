# 5. Suggested Learning and Research Roadmap

This roadmap orders the topics so that each stage builds on skills developed in the previous one. It is a suggested sequence, not a fixed timetable.

## Stage 1 — Quantum-computing fundamentals

**Learn:** qubits, state vectors, superposition, entanglement, gates, circuits, measurement, and noise.

**Practice:** Build small circuits, apply single-qubit rotations, add CNOT/CZ gates, and inspect measurement outcomes.

**Resources:** IBM Quantum learning, Qiskit tutorials, PennyLane Codebook.

**Milestone:** Explain and implement a small circuit without relying on a QML abstraction.

## Stage 2 — Parameterized quantum circuits

**Learn:** trainable rotations, entangling layers, observables, expectation values, circuit depth, and parameter initialization.

**Practice:** Create a circuit with trainable parameters and optimize it against a simple objective.

**Resources:** PennyLane QNN with PyTorch; Qiskit Machine Learning TorchConnector.

**Milestone:** Train a small PQC and explain how its parameters affect its measured output.

## Stage 3 — Data encoding

**Learn:** basis, angle, amplitude, and IQP embeddings; data re-uploading; state-preparation overhead.

**Practice:** Compare encodings on the same small dataset while recording qubits, depth, gate count, and training cost.

**Resources:** PennyLane embedding documentation; IBM data-encoding course; encoding review papers.

**Milestone:** Justify an encoding choice beyond simply minimizing qubit count.

## Stage 4 — First discriminative models

**Learn:** QNNs, quantum kernels, and QSVMs.

**Practice:** Implement a small Iris classifier with a QNN and a quantum-kernel SVM. Compare with logistic regression, a classical SVM, and an MLP.

**Resources:** Schuld and Petruccione; Qiskit ML tutorials; PennyLane demonstrations.

**Milestone:** Produce a reproducible comparison with classical baselines.

## Stage 5 — Specialized architectures

Choose architectures based on the problem:

| Research problem | Model families to investigate |
|---|---|
| Images / local features | Quanvolutional networks; QCNNs; hybrid quantum ResNets |
| Graphs | QGNNs and hybrid GNN–quantum circuit models |
| Sequences / time series | QRNNs and quantum LSTMs |
| Quantum-state compression | Quantum autoencoders |
| Generative modeling | QBMs, QGANs, and Born Machines |

**Milestone:** Reproduce a focused architecture from a paper and identify what is quantum, what is classical, and what resources are required.

## Stage 6 — Noise, hardware, and scalability

**Learn:** finite-shot measurements, device noise, transpilation, calibration, circuit connectivity, mitigation, and simulator limits.

**Practice:** Compare ideal simulation, noisy simulation, and (where accessible) hardware execution for a small circuit.

**Milestone:** Explain how the implementation changes when moving from a simulator to a real device.

## Stage 7 — Research-quality benchmarking

**Learn:** baseline selection, statistical uncertainty, ablation studies, resource reporting, and limits on quantum-advantage claims.

**Practice:** Repeat experiments over seeds, vary encoding and circuit depth, and report predictive and resource metrics.

**Resources:** Cerezo et al. (2022); Bowles et al. (2024).

**Milestone:** Produce a benchmark that another researcher can reproduce and interpret.

## Suggested first project

**Title:** A small hybrid quantum-classical classifier for Iris.

1. Select two classes and keep the dataset small.
2. Standardize the features using training data only.
3. Encode features with angle embedding.
4. Use a shallow PQC with an entangling layer.
5. Measure one or more observables.
6. Wrap the quantum circuit as a PyTorch-compatible layer.
7. Train using a classical optimizer.
8. Compare against logistic regression, an SVM, and a small MLP.
9. Repeat over multiple seeds.
10. Report predictive metrics and circuit resources.

## Research directions for readers with ML and quantum-computing experience

### Hybrid GNN–quantum models

A classical GNN can extract graph-structured features, while a PQC can process a reduced feature representation. A study should define the quantum component's role clearly and compare it against a classical model with a matched architecture and budget.

### Quantum reinforcement learning

A PQC may be explored as a policy or value-function component. Compare it with a classical policy under the same environment, training budget, and evaluation conditions. Report circuit execution and measurement costs.

### Quantum circuit optimization versus QML

Using classical RL, GNNs, or other ML models to optimize quantum circuits is an important research direction, but it should be labeled accurately as ML for quantum computing unless the learning computation itself uses quantum processing.
