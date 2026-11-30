# Quantum Machine Learning (QML) Learning Hub

A structured, research-oriented guide to **Quantum Machine Learning (QML)**: the foundations, data-encoding methods, major model families, software frameworks, tutorials, and research literature needed to move from first experiments to credible research.

This repository is intended as an informative learning resource rather than a claim that quantum models are already superior to classical machine-learning methods. A quantum circuit in a model does not, by itself, establish quantum advantage.

## Who is this for?

- Students beginning to study QML.
- Machine-learning practitioners who want to understand quantum models.
- Quantum-computing researchers exploring trainable circuits and hybrid models.
- Researchers planning experiments that compare quantum and classical approaches.

## Start here

1. Read [Foundations and the QML workflow](docs/01-foundations-and-workflow.md).
2. Study [quantum data encoding](docs/02-data-encoding.md).
3. Compare the [QML model families](docs/03-qml-models.md).
4. Learn how to design [training and evaluation experiments](docs/04-training-and-evaluation.md).
5. Follow the [learning roadmap](docs/05-learning-roadmap.md).
6. Use the [framework, tutorial, and video index](resources/frameworks-tutorials-and-videos.md) and [reading list](references/reading-list.md).

## Repository map

```text
qml-learning-hub/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── 01-foundations-and-workflow.md
│   ├── 02-data-encoding.md
│   ├── 03-qml-models.md
│   ├── 04-training-and-evaluation.md
│   ├── 05-learning-roadmap.md
│   └── glossary.md
├── resources/
│   └── frameworks-tutorials-and-videos.md
├── references/
│   └── reading-list.md
└── examples/
    └── experiment-checklist.md
```

## QML at a glance

QML investigates how quantum computation can be used within machine-learning workflows. Many practical models are **hybrid quantum-classical** systems: classical data is encoded into a quantum circuit, a parameterized circuit is executed, measurements produce classical values, and a classical optimizer updates the circuit parameters.

```mermaid
flowchart TD
    A[Define task and prepare data] --> B[Encode data into quantum states]
    B --> C[Execute parameterized quantum circuit]
    C --> D[Measure circuit]
    D --> E[Compute classical loss]
    E --> F[Update circuit parameters]
    F --> C
    D --> G[Evaluate predictions]
```

## Important principles

- **Choose the task before the quantum model.** Define the prediction or learning problem and its success metrics first.
- **Treat encoding as part of the model.** Encoding affects qubit count, circuit depth, data loading cost, and what relationships the circuit can represent.
- **Start small.** Use a small dataset or reduced dataset, a simulator, and a simple circuit before increasing model complexity.
- **Establish classical baselines.** Compare against suitable classical models with fair preprocessing, tuning, and evaluation.
- **Report the full cost.** Include circuit executions (shots), qubits, depth, two-qubit gates, training time, inference time, and hardware access overhead where relevant.
- **Separate simulation from hardware results.** Simulators are useful for development, but do not reproduce every limitation of real devices.
- **Avoid unsupported advantage claims.** Better accuracy on one small experiment is not, by itself, evidence of quantum advantage.

## Suggested first implementation

Build a binary classifier on a small subset of Iris:

1. Select two classes and standardize the features.
2. Begin with angle encoding and a small number of qubits.
3. Build a shallow parameterized circuit with an entangling layer.
4. Measure one or more observables and map the result to a prediction.
5. Train with a classical optimizer through PennyLane with PyTorch, or through Qiskit Machine Learning.
6. Compare with logistic regression and a small multilayer perceptron.
7. Repeat with different seeds and report both predictive performance and resource use.

## Recommended starting resources

- [PennyLane QNN with PyTorch](https://pennylane.ai/qml/demos/tutorial_qnn_module_torch)
- [Qiskit Machine Learning TorchConnector](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/05_torch_connector.html)
- [PennyLane demonstrations](https://pennylane.ai/qml/demonstrations)
- [IBM Quantum learning: data encoding](https://quantum.cloud.ibm.com/learning/en/courses/quantum-machine-learning/data-encoding)
- [Cerezo et al. (2022): Challenges and Opportunities in QML](https://doi.org/10.1038/s43588-022-00311-3)

## Scope and maintenance note

This repository organizes a supplied collection of QML topics and resources and adds explanatory context and experimental guidance. Software APIs, documentation URLs, hardware access, and publication metadata can change. Check the linked official documentation and publisher records before relying on a specific API or using a citation in a manuscript.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding resources, examples, and research notes.
