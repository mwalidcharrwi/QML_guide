# QML Experiment Checklist

Use this checklist when starting a new QML experiment or preparing a reproducibility appendix.

## Problem definition

- [ ] State the task and research question.
- [ ] Identify the input features and target.
- [ ] Select task-appropriate metrics.
- [ ] Specify the expected contribution and the hypothesis being tested.

## Data and baselines

- [ ] Record dataset source, version, and license where applicable.
- [ ] Document preprocessing and feature scaling.
- [ ] Define train, validation, and test splits.
- [ ] Prevent test-set leakage.
- [ ] Implement appropriate classical baselines.
- [ ] Use comparable tuning effort for quantum and classical models.

## Quantum model

- [ ] State the encoding method and justify the choice.
- [ ] Record the number of qubits.
- [ ] Document the circuit diagram or gate sequence.
- [ ] Record circuit depth and one- and two-qubit gate counts.
- [ ] Specify trainable parameters and initialization.
- [ ] Specify observables and measurement strategy.
- [ ] Record shots per circuit execution.

## Training and execution

- [ ] Record optimizer and all hyperparameters.
- [ ] Record gradient-estimation method.
- [ ] Record random seeds.
- [ ] Identify simulator, noise model, or hardware backend.
- [ ] Separate ideal-simulation, noisy-simulation, and hardware results.
- [ ] Record circuit executions, training time, and inference time.

## Results and reporting

- [ ] Report predictive or generative metrics.
- [ ] Report relevant quantum resource metrics.
- [ ] Include variation across seeds or repeated runs.
- [ ] Perform useful ablations (encoding, depth, entanglement, or other design choices).
- [ ] Discuss limitations and failed experiments.
- [ ] Avoid quantum-advantage claims unsupported by the comparison.
- [ ] Record software and package versions.

## Minimal experiment record

```yaml
experiment_name: ""
task: ""
dataset: ""
preprocessing: ""
classical_baselines: []
encoding: ""
qubits: null
circuit_depth: null
trainable_parameters: null
observables: []
shots: null
execution_environment: "ideal_simulator | noisy_simulator | hardware"
backend_or_noise_model: ""
optimizer: ""
learning_rate: null
random_seeds: []
metrics: {}
resource_metrics: {}
software_versions: {}
limitations: ""
```
