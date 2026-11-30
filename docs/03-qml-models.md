# 3. QML Model Families and Algorithms

This guide groups the models in the resource collection by their main learning purpose. The categories overlap: for example, a QNN can be discriminative or generative, and many architectures are hybrid rather than entirely quantum.

## 3.1 Discriminative models

Discriminative models learn to predict labels or outputs from inputs.

### Quantum Support Vector Machine (QSVM)

A QSVM uses a quantum circuit as a feature map or kernel-estimation procedure, then commonly relies on a classical SVM for training and prediction.

A common fidelity-style kernel is:

\[
K(x_i,x_j)=|\langle\phi(x_i)|\phi(x_j)\rangle|^2,
\]

where `|phi(x)>` is the quantum state prepared from input `x`.

**Typical workflow**

1. Choose a feature map and encode each sample.
2. Estimate pairwise kernel values.
3. Construct a kernel matrix.
4. Train a classical SVM using that matrix.
5. Evaluate against classical kernels and other baselines.

**Research focus:** Quantum feature maps, kernel estimation, computational complexity, and fair comparisons with classical kernels.

**Selected papers:** Rebentrost et al. (2014); Gentinetta et al. (2024).

### Quantum Neural Network (QNN)

A QNN uses trainable quantum circuits as a model or as a layer within a hybrid architecture. Its trainable operations are quantum gates, and its outputs are commonly expectation values or measurement probabilities.

**Typical components:** data encoding, trainable rotations, entangling gates, measurement, classical post-processing, and a classical optimizer.

**Tasks:** classification, regression, feature learning, and other supervised learning problems.

**Research focus:** expressivity, trainability, circuit architecture, data encoding, gradient behavior, and resource requirements.

**Selected papers:** Schuld et al. (2014); Abbas et al. (2021).

### Quantum Convolutional Neural Network (QCNN)

A QCNN adapts hierarchical convolution and pooling ideas to quantum circuits. Many QCNN proposals target structured quantum data, such as quantum states, rather than simply replacing every classical image-CNN operation with a quantum gate.

**Typical ideas:** local quantum operations, parameter sharing, hierarchical reduction, and final measurement.

**Tasks:** quantum-state classification, phase recognition, and learning from structured quantum information.

**Selected papers:** Cong et al. (2019); Umeano et al. (2025).

### Quanvolutional Neural Network

A quanvolutional model applies quantum circuits to local patches of classical data, often images. The measured quantum outputs are assembled into feature maps and passed to later classical layers.

**Typical workflow:** extract a patch, encode it, execute a quantum filter circuit, measure, construct transformed features, and continue with a classical network.

**Difference from a QCNN:** Quanvolution commonly uses quantum circuits as local feature transforms on classical data, whereas QCNNs often refer to hierarchical quantum-circuit architectures for quantum information.

**Tasks:** hybrid image feature extraction and image classification.

**Selected papers:** Henderson et al. (2020); Ceschini et al. (2025).

### Hybrid Quantum ResNet

A quantum ResNet incorporates quantum circuit layers into a residual-network design. A practical implementation may retain classical convolutional or dense blocks and use a PQC in selected locations.

**Tasks in the supplied literature:** image classification and time-series classification.

**Research questions:** Where should the quantum layer be placed? What is the impact of circuit depth? Does it improve accuracy, robustness, parameter efficiency, or another clearly measured objective?

**Selected papers:** Sagingalieva et al. (2023); Noh et al. (2025).

## 3.2 Graph and sequential models

### Quantum Graph Neural Network (QGNN)

QGNNs investigate quantum-circuit approaches to learning from graph-structured information. A graph contains nodes, edges, and often node or edge features. Quantum approaches may encode graph information into quantum states or use quantum operations in graph-learning computations.

There is no single universally adopted QGNN architecture. Implementations differ in how they represent nodes, edges, adjacency, and graph-level outputs.

**Tasks:** graph classification, graph-property prediction, and learning over structured quantum or classical systems.

**Research focus:** graph encoding cost, permutation symmetry, scalability, measurement strategy, and comparison with classical GNNs.

**Selected paper:** Verdon et al. (2019).

### Quantum Recurrent Neural Network (QRNN)

A QRNN adapts recurrent learning to quantum or hybrid quantum-classical computation. It processes an input sequence over time and maintains a state that carries information between steps.

A conceptual recurrence is:

\[
h_t=f_\theta(x_t,h_{t-1}),
\]

where `x_t` is the current input and `h_t` is the recurrent state. In a quantum implementation, the state and update mechanism require careful interpretation: a quantum state cannot simply be copied like a classical hidden-state vector.

**Tasks:** sequential classification, temporal modeling, and sequence processing.

**Selected papers:** Bausch (2020); Siemaszko et al. (2023).

### Quantum Long Short-Term Memory (Quantum LSTM)

Quantum LSTM models adapt some or all components of classical LSTM architectures using parameterized quantum circuits. Classical LSTMs use input, forget, and output gates to regulate a cell state. Quantum versions explore quantum or hybrid transformations for analogous sequence-learning roles.

**Tasks:** time-series classification, speech-related tasks, and other sequence problems.

**Important distinction:** A quantum LSTM is a particular LSTM-inspired recurrent architecture; QRNN is a broader category of quantum recurrent models.

**Selected paper:** Chen et al. (2022).

## 3.3 Compression and representation learning

### Quantum Autoencoder (QAE)

A quantum autoencoder aims to compress quantum information into a smaller subsystem while preserving information relevant to reconstruction or a target task.

A conceptual structure contains:

1. An encoder circuit.
2. A latent subsystem and a subsystem intended to be reset or discarded.
3. A decoder or reconstruction procedure.

**Tasks:** quantum-state compression, quantum data representation, and quantum information processing.

**Important distinction:** Foundational quantum autoencoders target quantum-state compression. They are not automatically equivalent to classical autoencoders that happen to contain a quantum layer.

**Selected papers:** Romero et al. (2017); Bravo-Prieto (2021).

## 3.4 Generative models

Generative models aim to learn or sample from a data distribution.

### Quantum Boltzmann Machine (QBM)

A QBM is an energy-based probabilistic model that uses a quantum Hamiltonian. In a thermal-state formulation, one may write:

\[
\rho_\theta=\frac{e^{-\beta H_\theta}}{Z_\theta},
\]

where `H_theta` is a parameterized Hamiltonian, `beta` is an inverse-temperature parameter, and `Z_theta` is a partition function. Specific model definitions and training methods vary.

**Tasks:** probabilistic modeling, distribution learning, and generative modeling.

**Selected papers:** Amin et al. (2018); Zoufal et al. (2021).

### Quantum Generative Adversarial Network (QGAN)

A QGAN adapts adversarial generative learning by using quantum circuits in the generator, discriminator, or both. The generator attempts to produce samples that resemble a target distribution, while the discriminator attempts to distinguish generated samples from real data.

**Tasks:** distribution generation, quantum-state generation, and hybrid generative modeling.

**Selected paper:** Lloyd and Weedbrook (2018).

### Quantum Circuit Born Machine (QCBM)

A quantum circuit Born Machine represents a probability distribution through computational-basis measurement probabilities. For circuit `U(theta)`:

\[
p_\theta(x)=|\langle x|U(\theta)|0\rangle|^2.
\]

The circuit parameters are trained so that its output distribution approximates a target distribution.

**Tasks:** generative modeling, sampling, and distribution learning.

**Research focus:** training stability, sampling cost, distribution quality, and generalization beyond training samples.

**Selected papers:** Coyle et al. (2020); Gili et al. (2023).

## 3.5 At-a-glance comparison

| Model | Primary purpose | Typical input | Typical output |
|---|---|---|---|
| QSVM | Classification | Classical features encoded into quantum states | Class label / score |
| QNN | Classification or regression | Classical or quantum data | Prediction / expectation value |
| QCNN | Hierarchical quantum learning | Often quantum states | Class or state property |
| Quanvolution | Local feature extraction | Classical image patches | Measured feature maps |
| Quantum ResNet | Deep hybrid learning | Images or sequences | Class prediction |
| QGNN | Graph learning | Graph structure and features | Node, edge, or graph prediction |
| QRNN | Sequential learning | Input sequence | Sequence prediction |
| Quantum LSTM | LSTM-inspired sequence learning | Input sequence | Sequence prediction |
| QAE | Compression | Quantum states | Compressed representation / reconstruction |
| QBM | Probabilistic generative modeling | Model configuration / samples | Probability distribution |
| QGAN | Adversarial generation | Latent input / noise | Generated samples |
| QCBM | Distribution learning | Circuit parameters | Samples from learned distribution |

## 3.6 How to choose a model

- For a first supervised QML experiment, begin with a small QNN or quantum-kernel classifier.
- For graph-structured data, investigate QGNNs, but first define exactly how the graph is encoded and what the quantum circuit contributes.
- For images, distinguish a quantum filter applied to classical image patches (quanvolution) from a QCNN operating on quantum information.
- For time series, compare QRNN and quantum-LSTM proposals with classical recurrent baselines.
- For generative tasks, select among QBM, QGAN, and Born Machine approaches based on whether the target is an energy-based model, adversarial training, or direct circuit-based sampling.
- For quantum-state compression, study quantum autoencoders.

No architecture should be selected solely because its name resembles a successful classical model. The quantum implementation, data-loading process, and resource costs must be evaluated directly.
