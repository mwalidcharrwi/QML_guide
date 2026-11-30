# 1. Foundations and the QML Workflow

## 1.1 What is quantum machine learning?

**Quantum Machine Learning (QML)** studies the use of quantum-computing techniques in machine-learning tasks. Quantum circuits may serve as trainable models, feature maps, sampling models, or components of a larger classical workflow.

It is useful to distinguish three related directions:

| Direction | Main question | Example |
|---|---|---|
| Machine learning for quantum computing | How can classical ML improve quantum systems or workflows? | A classical GNN predicts useful quantum-circuit partitions. |
| Quantum machine learning | How can quantum computation participate in learning? | A parameterized quantum circuit acts as a classifier. |
| Quantum-enhanced classical ML | Can a quantum subroutine improve a classical ML pipeline? | A quantum kernel is used with a classical SVM. |

A project that uses a classical RL agent or GNN to optimize a quantum circuit is generally **ML for quantum computing**, not QML in the narrower sense.

## 1.2 Quantum-computing concepts to know

| Concept | Summary | Relevance to QML |
|---|---|---|
| Qubit | A two-level quantum system, represented by a state such as `alpha\|0> + beta\|1>`. | The basic information unit used by qubit-based circuits. |
| Superposition | A coherent combination of basis states. | Enables a circuit state to contain amplitudes over multiple basis states. |
| Entanglement | Nonclassical correlations between subsystems. | Entangling gates create correlations that can be important to a model's representation. |
| Quantum gate | A transformation applied to quantum states. | Parameterized gates provide trainable operations. |
| Quantum circuit | An ordered sequence of gates and measurements. | The executable representation of many QML models. |
| Measurement | Converts quantum information into classical outcomes. | Supplies the values used for prediction and training. |
| Noise and decoherence | Imperfections in state preparation, gates, and measurement. | Can affect both model outputs and optimization. |

Common gates include Pauli-X, Hadamard, rotations such as RX/RY/RZ, and entangling gates such as CNOT and CZ.

## 1.3 Parameterized quantum circuits

A **Parameterized Quantum Circuit (PQC)**, often called a variational quantum circuit, contains trainable gate parameters. It is a core building block for variational QNNs and many hybrid QML approaches.

A common circuit structure is:

1. **State preparation / encoding:** Map an input sample `x` into a quantum state.
2. **Trainable operations:** Apply gates controlled by parameters `theta`.
3. **Entanglement:** Couple qubits using gates such as CNOT or CZ.
4. **Measurement:** Estimate one or more observables.

One mathematical description is:

\[
|\psi(x,\theta)\rangle = U(\theta)U_{\mathrm{enc}}(x)|0\rangle^{\otimes n},
\]

where `U_enc(x)` encodes the input, `U(theta)` is the trainable circuit, and `n` is the number of qubits. A scalar output can be an expectation value:

\[
f_\theta(x)=\langle\psi(x,\theta)|O|\psi(x,\theta)\rangle,
\]

where `O` is a measurable observable.

The circuit architecture, encoding map, observables, and classical post-processing jointly define the model. A PQC is not automatically equivalent to a classical neural-network layer; it has different computational operations and output semantics.

## 1.4 The hybrid quantum-classical loop

Many current QML experiments use a classical optimizer to train a quantum circuit:

```mermaid
flowchart TD
    A[Input batch x] --> B[Quantum data encoding]
    B --> C[Parameterized quantum circuit U(theta)]
    C --> D[Measurements / expectation values]
    D --> E[Classical prediction and loss]
    E --> F[Gradient or update estimate]
    F --> G[Classical optimizer updates theta]
    G --> C
```

Typical training steps:

1. Prepare a batch of input samples.
2. Execute the circuit for the current parameters.
3. Estimate measurement outcomes, often using repeated shots on hardware.
4. Compute predictions and a classical loss.
5. Estimate gradients or update directions.
6. Update the circuit parameters and repeat.

Common classical optimizers include SGD, Adam, and RMSprop. Derivative-free or noise-tolerant methods such as COBYLA and SPSA are also used in some settings. The best choice depends on the circuit, simulator or hardware, noise level, and gradient method.

Gradient computation may use parameter-shift rules, automatic differentiation through a simulator, finite differences, or other estimators. These methods have different execution and numerical costs.

## 1.5 A practical first experiment

Start with a small classification problem such as Iris rather than a large image dataset.

A sensible initial setup:

- Select a binary classification task.
- Standardize the features using training data only.
- Use a simple angle-embedding circuit.
- Use a shallow variational circuit with a small number of qubits.
- Measure one or more Pauli observables.
- Train with a classical optimizer.
- Compare against logistic regression and a small classical MLP.
- Repeat experiments across multiple random seeds.

MNIST can be useful later, but begin with a subset or a reduced representation. Image data often needs feature reduction, patching, or another explicit preprocessing strategy before it can be encoded economically.

## 1.6 Simulation before hardware

Develop and debug with simulators before using real quantum hardware. Simulators make it easier to inspect states, test circuits, and run controlled experiments. Hardware experiments add device noise, finite-shot sampling, queueing, calibration drift, and execution overhead.

Useful tools include:

- PennyLane simulators and device abstractions.
- Qiskit Aer for circuit simulation.
- Cirq simulators.
- NVIDIA cuQuantum for GPU-accelerated simulation workloads.

Always report whether a result came from an ideal simulator, a noisy simulator, or a physical quantum device.
