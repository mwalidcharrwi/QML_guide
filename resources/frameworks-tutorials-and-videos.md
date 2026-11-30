# Frameworks, Tutorials, Books, and Videos

This page collects the software and learning resources from the supplied QML resource list. Framework capabilities and APIs evolve; consult official documentation for current installation instructions and supported features.

## 1. Recommended implementation starting points

### PennyLane + PyTorch

PennyLane provides differentiable quantum programming and interfaces for hybrid models. The PyTorch QNN tutorial is a practical starting point for adding a quantum layer to a classical model.

- [QNN module with PyTorch](https://pennylane.ai/qml/demos/tutorial_qnn_module_torch)
- [PennyLane QML demonstrations](https://pennylane.ai/qml/demonstrations)
- [PennyLane quantum embedding glossary](https://pennylane.ai/qml/glossary/quantum_embedding)
- [PennyLane Codebook](https://pennylane.ai/codebook)
- [PennyLane QML portal](https://pennylane.ai/qml)
- [PennyLane / Xanadu YouTube channel](https://www.youtube.com/@XanaduQuantum)

### PennyLane + TensorFlow / Keras

- [PennyLane QNN module with TensorFlow](https://pennylane.ai/qml/demos/qnn_module_tf)

### Qiskit Machine Learning + PyTorch

Qiskit Machine Learning includes quantum kernels and neural-network components. TorchConnector is useful for integrating a compatible Qiskit neural-network object into a PyTorch workflow.

- [Qiskit Machine Learning tutorials](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html)
- [TorchConnector tutorial](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/05_torch_connector.html)
- [IBM Qiskit](https://www.ibm.com/quantum/qiskit)
- [IBM Quantum learning: data encoding](https://quantum.cloud.ibm.com/learning/en/courses/quantum-machine-learning/data-encoding)
- [Qiskit YouTube channel](https://www.youtube.com/c/qiskit)

### TensorFlow Quantum and Cirq

TensorFlow Quantum connects quantum circuit workflows with TensorFlow. Cirq is a framework for constructing and simulating quantum circuits and is part of the TensorFlow Quantum ecosystem.

- [TensorFlow Quantum](https://www.tensorflow.org/quantum)
- [TensorFlow Quantum: Hello, many worlds](https://www.tensorflow.org/quantum/tutorials/hello_many_worlds)
- [Google Cirq](https://quantumai.google/cirq)

## 2. Simulation and acceleration tools

| Tool | Primary role | When it is useful |
|---|---|---|
| PennyLane | Differentiable quantum programming and QML workflows | Building and training hybrid quantum-classical models. |
| Qiskit | Quantum circuit development, transpilation, simulation, and hardware workflows | Working with the IBM quantum ecosystem and Qiskit ML. |
| Cirq | Quantum circuit construction and simulation | Developing circuit-level workflows and using TensorFlow Quantum. |
| Qiskit Aer | Quantum circuit simulation within the Qiskit ecosystem | Testing circuits and noise models before hardware execution. |
| NVIDIA cuQuantum | GPU-accelerated quantum simulation libraries | Scaling supported simulation workloads on NVIDIA GPUs. |

Official documentation:

- [NVIDIA cuQuantum documentation](https://docs.nvidia.com/cuda/cuquantum)

## 3. Tutorials and demonstrations

| Resource | Focus |
|---|---|
| [PennyLane demonstrations](https://pennylane.ai/qml/demonstrations) | Practical QML examples, embeddings, circuits, and hybrid models. |
| [Qiskit Machine Learning tutorials](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html) | Quantum kernels, neural networks, classifiers, and integrations. |
| [TensorFlow Quantum tutorials](https://www.tensorflow.org/quantum/tutorials/hello_many_worlds) | Quantum circuits with TensorFlow-based learning. |

## 4. Videos, summer schools, and workshops

- [PennyLane / Xanadu YouTube](https://www.youtube.com/@XanaduQuantum)
- [Qiskit YouTube](https://www.youtube.com/c/qiskit)
- [Qiskit Summer School 2023](https://youtube.com/playlist?list=PLOFEBzvs-VvqoeIypXYLLf0PY-WOQMLR3)
- [Qiskit Summer School 2024](https://www.youtube.com/playlist?list=PLOFEBzvs-Vvr-GzDWlZpAcDpki5jUqYJu)
- [Qiskit Summer School 2025](https://youtube.com/playlist?list=PLOFEBzvs-VvoIfbpOb_geVnwFmbW6ij0m)
- [QHack 2024 talks and workshops](https://youtube.com/playlist?list=PLzgi0kRtN5sNuBe2-ktJgRNHghzqAAlqA)

Use the lecture descriptions and syllabi to select sessions relevant to your background; playlists may cover broader quantum-computing topics beyond QML.

## 5. Suggested order of use

1. Learn basic circuits with Qiskit or Cirq.
2. Work through the PennyLane Codebook or IBM Quantum learning material.
3. Build a PQC and train it using the PennyLane PyTorch tutorial.
4. Reproduce a Qiskit Machine Learning tutorial, including TorchConnector.
5. Use the more specialized demonstrations to explore kernels, graph models, generative models, or sequence learning.
6. Move to noisy simulation and hardware only after the small simulator experiment is reproducible.
