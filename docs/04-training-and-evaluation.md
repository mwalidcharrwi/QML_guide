# 4. Training, Evaluation, and Research Methodology

A QML experiment should answer a well-defined learning question and should be designed so that its results can be reproduced and compared fairly.

## 4.1 Define the research question

Before selecting a quantum circuit, specify:

- the task (classification, regression, graph learning, sequence prediction, or generation);
- the input data and its dimensions;
- the target output;
- the evaluation metric;
- the classical baselines;
- the quantum resource budget;
- whether the experiment uses an ideal simulator, noisy simulator, or real hardware.

Avoid vague objectives such as “show that quantum ML is better.” State a measurable hypothesis instead.

## 4.2 Build a fair classical baseline

At minimum, include a simple classical baseline appropriate to the task. Depending on the problem, compare against logistic regression, an SVM, an MLP, a CNN, a GNN, or a recurrent model.

Fairness considerations:

- Use the same train/validation/test split.
- Apply preprocessing without leaking test-set information.
- Tune both quantum and classical models responsibly.
- Report model sizes and compute budgets where possible.
- Do not compare a heavily tuned quantum model with an untuned classical baseline, or vice versa.
- Include repeated runs or multiple random seeds when training is stochastic.

## 4.3 Important evaluation metrics

### Predictive metrics

Select metrics appropriate to the task, for example:

- Classification: accuracy, precision, recall, F1, ROC-AUC, and confusion matrix.
- Regression: MAE, MSE, RMSE, and R-squared.
- Generative modeling: distributional distances, likelihood-related metrics where available, sample quality, and task-specific evaluation.
- Graph learning: task-specific node, edge, or graph prediction metrics.
- Time-series learning: classification or forecasting metrics appropriate to the target.

### Quantum resource metrics

Report relevant circuit and device metrics:

| Metric | Why it matters |
|---|---|
| Number of qubits | Indicates register size and hardware requirements. |
| Circuit depth | Indicates sequential circuit complexity and exposure to noise. |
| One-qubit gate count | Helps describe circuit size. |
| Two-qubit gate count | Important because two-qubit operations are often particularly error-sensitive. |
| Measurement shots | Determines sampling effort and uncertainty. |
| State-preparation / encoding cost | Captures the cost of loading classical data. |
| Circuit executions | Helps quantify training and inference workload. |
| Training time | Captures practical optimization cost. |
| Inference time | Captures deployment-time cost. |
| Hardware queue / job overhead | Relevant when evaluating real-device workflows. |

The metric list should match the platform and experiment; do not report a value that the experiment did not measure.

## 4.4 Noise and hardware effects

Quantum noise can affect gate operations, state preparation, and measurement. For hardware-oriented studies:

- State the backend or device used and the date or calibration context where available.
- Describe the noise model for noisy simulations.
- Report shots and relevant mitigation methods.
- Distinguish ideal simulation results from noisy simulation and hardware results.
- Avoid assuming that transpiled circuit depth or gate counts are identical across devices.

Noise can affect model quality and training behavior. It should be measured or modeled explicitly rather than treated as a minor implementation detail.

## 4.5 Trainability and optimization challenges

### Barren plateaus

Some parameterized circuit families can exhibit gradients that become very small as system size or circuit depth grows. This can make gradient-based training difficult. The effect depends on circuit structure, initialization, cost function, and other details; it is not an inevitable property of every PQC.

### Finite-shot estimation

On hardware, expectation values and gradients are estimated from samples. Finite shots introduce statistical uncertainty and may make optimization noisy.

### Encoding and readout overhead

A compact state representation does not guarantee efficient data loading or useful readout. Account for both in the end-to-end cost.

### Hyperparameter sensitivity

Circuit depth, entanglement pattern, initialization, optimizer, learning rate, shot count, and encoding strategy can all affect results. Use a documented and fair tuning procedure.

## 4.6 A reproducible experiment template

For each experiment, record:

```text
Task:
Dataset and version:
Preprocessing:
Train / validation / test split:
Classical baselines:
Quantum encoding:
Number of qubits:
Circuit architecture and depth:
Trainable parameter count:
Observable(s) / measurement:
Simulator or hardware backend:
Noise model and shots:
Optimizer and hyperparameters:
Random seeds:
Training and inference time:
Predictive metrics:
Quantum resource metrics:
Software and package versions:
Limitations:
```

## 4.7 Benchmarking and claims of quantum advantage

A meaningful claim requires more than a higher score on one small dataset. Consider:

1. Is the classical baseline competitive and appropriately tuned?
2. Is the data-loading cost included?
3. Are simulation and hardware costs included or clearly separated?
4. Is the improvement statistically and practically meaningful?
5. Does the result persist across seeds, data splits, or related tasks?
6. Is the claimed advantage in accuracy, sample complexity, runtime, memory, or another clearly specified quantity?
7. Are assumptions about data access and hardware made explicit?

The paper by Bowles et al. (2024) is a useful resource for thinking carefully about QML benchmarking.
