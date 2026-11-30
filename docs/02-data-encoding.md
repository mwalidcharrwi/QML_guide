# 2. Quantum Data Encoding

## 2.1 Why encoding matters

Classical machine-learning data is usually represented as vectors, matrices, images, or sequences. A quantum circuit acts on a quantum state. **Data encoding** defines how a classical sample is mapped into that state.

Encoding is not a neutral preprocessing step. It influences:

- the number of qubits required;
- state-preparation circuit depth and gate count;
- compatibility with a target device;
- the geometry and expressivity of the feature map;
- measurement and training costs.

The number of qubits alone is therefore not enough to compare encodings.

## 2.2 Basis encoding

Basis encoding maps binary strings directly to computational basis states. For example:

\[
101 \longmapsto |101\rangle.
\]

Each bit is represented by a qubit in state `|0>` or `|1>`.

**Strengths**

- Simple and intuitive for binary data.
- Natural for discrete and combinatorial representations.

**Limitations**

- Typically needs one qubit per bit in the direct representation.
- Does not directly provide a compact encoding for arbitrary real-valued feature vectors.
- Preparing and processing large binary strings can still be expensive.

Basis encoding can be useful for discrete problems; it should not be dismissed universally, but it is often not the first choice for continuous tabular data.

## 2.3 Angle (rotation) encoding

Angle encoding maps feature values to rotation angles of one-qubit gates, often RX, RY, or RZ.

For two features, a simple example is:

\[
|\psi(x)\rangle = R_Y(x_1)\otimes R_Y(x_2)|00\rangle.
\]

In the simplest one-feature-per-qubit design, the number of qubits equals the number of simultaneously encoded features.

**Strengths**

- Straightforward to implement.
- Naturally handles continuous-valued features after suitable scaling.
- Works well as a first embedding to study with variational circuits.

**Limitations**

- A large feature dimension may require many qubits or a feature-reduction strategy.
- The choice of scaling and rotation axis affects the model.
- Re-encoding data through multiple layers increases circuit operations.

**Data re-uploading** applies input-dependent gates multiple times throughout a circuit. It can increase the model's ability to represent input-dependent functions without requiring one new qubit for every feature use, but it also increases circuit depth and execution cost.

## 2.4 Amplitude encoding

Amplitude encoding maps a normalized classical vector into the amplitudes of a quantum state:

\[
|x\rangle = \sum_{i=0}^{N-1} x_i |i\rangle,
\qquad \sum_i |x_i|^2=1.
\]

A register of `n` qubits has `2^n` computational basis amplitudes. Therefore, representing a vector of length `N` requires at least:

\[
n=\lceil\log_2 N\rceil
\]

qubits, padding the vector when necessary.

**Important correction:** The qubit requirement is logarithmic in the vector length, not the square root of the number of features.

**Strengths**

- Compact in qubit count.
- Represents a high-dimensional normalized vector in a multi-qubit state.

**Limitations**

- Preparing an arbitrary amplitude-encoded state can require substantial circuit resources.
- Loading classical data can erase an apparent advantage if input preparation is expensive.
- Measuring the state does not provide all amplitudes for free; extracting a full classical vector can be costly.

The compact qubit count should not be confused with a guaranteed end-to-end speedup.

## 2.5 Additional embedding templates

PennyLane includes additional embedding templates. Some are designed for qubit circuits; others target continuous-variable systems.

| Embedding | Core idea | Notes |
|---|---|---|
| Displacement Embedding | Encodes inputs with displacement operations on continuous-variable modes. | Relevant to continuous-variable quantum computing, not a standard qubit rotation embedding. |
| IQP Embedding | Uses input-dependent diagonal operations inspired by instantaneous quantum polynomial circuits. | Often studied as a quantum feature map, including for kernel methods. |
| QAOA Embedding | Uses a QAOA-inspired structure with input-dependent parameters. | A structured embedding template; the exact circuit depends on its implementation and settings. |
| Squeezing Embedding | Encodes data using squeezing operations on continuous-variable modes. | Relevant to continuous-variable quantum systems. |

Consult the framework documentation for the exact gate sequence, input shape, and supported device requirements.

## 2.6 Comparing encoding methods

| Method | Typical data | Qubit scaling (high-level) | Main cost or caveat |
|---|---|---|---|
| Basis | Binary / discrete | One qubit per encoded bit in direct encoding | Qubit count grows with bit-string length. |
| Angle | Continuous features | Often one qubit per feature in the simple layout | Feature dimension and repeated data uploads can increase circuit size. |
| Amplitude | Normalized vectors | `ceil(log2 N)` qubits for `N` amplitudes | State preparation and readout can be expensive. |
| IQP | Feature-map inputs | Depends on chosen register and template | Entangling depth and feature-map design matter. |
| Displacement / Squeezing | Continuous-variable data | Uses modes rather than the ordinary qubit count | Requires a compatible continuous-variable platform or simulator. |
| QAOA-inspired | Structured inputs | Depends on template | Must evaluate the resulting circuit and task suitability. |

## 2.7 Recommended study order

1. Implement angle encoding and visualize the circuit.
2. Test input scaling and data re-uploading.
3. Study amplitude encoding, explicitly measuring state-preparation cost.
4. Explore IQP feature maps for quantum kernel methods.
5. Investigate continuous-variable embeddings only when the target model or hardware supports that paradigm.

## 2.8 Further resources

- [PennyLane: Quantum embedding glossary](https://pennylane.ai/qml/glossary/quantum_embedding)
- [IBM Quantum: Data encoding](https://quantum.cloud.ibm.com/learning/en/courses/quantum-machine-learning/data-encoding)
- Khan et al. (2024), *Beyond bits: A review of quantum embedding techniques for efficient information processing*.
- Pande (2024), *A comprehensive review of data encoding techniques for quantum machine learning problems*.
- Zang et al. (2025), *Benchmarking data encoding methods in Quantum Machine Learning* (arXiv:2505.14295).

See [the full reading list](../references/reading-list.md) for citation details as provided in the source collection.
