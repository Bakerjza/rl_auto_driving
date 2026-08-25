## Overview

This repository contains the code and experimental results for my MSc Advanced Computer Science dissertation at the University of Leeds. The project uses Proximal Policy Optimisation (PPO) for high-level decision-making in a simulated highway environment and investigates two aspects of the design: state representation and reward formulation.

The experiments consist of two ablation studies:

- **State Ablation:** compares a 50-dimensional Raw observation with a 60-dimensional Hybrid state representation that includes additional relational traffic features.
- **Reward Ablation:** compares the BASIC, SAFETY_AWARE and FULL reward configurations using the Hybrid state representation.

A Safety Shield is used during execution to prevent unsafe lane-change actions. The final policies are evaluated on a fixed set of 500 scenario-seed cases across five highway traffic scenarios, with the same cases used for matched comparisons within each ablation study.

## Repository Structure

```text
rl_auto_driving/
├── notebooks/
├── models/
├── checkpoints/
├── results/
├── figures/
├── requirements.txt
└── README.md
```

The repository includes both the files used for the final dissertation experiments and some files produced during development.

## Main Notebooks

### `notebooks/05_V2.ipynb`

This is the main notebook for the final driving environment and the State Ablation. It contains the traffic scenarios, Raw and Hybrid state representations, high-level action logic, feasibility checks, Safety Shield, PPO training and State Ablation evaluation.

### `notebooks/06_reward_ablation.ipynb`

This notebook contains the Reward Ablation. It defines the BASIC, SAFETY_AWARE and FULL reward configurations and includes PPO training, frozen evaluation, statistical analysis and generation of the corresponding results.

These are the two main notebooks associated with the final dissertation.

## Evaluation Scenarios

The formal evaluation uses five highway traffic scenarios:

- `CLEAR_CRUISE`
- `OVERTAKE_LEFT`
- `LEFT_UNSAFE`
- `LEFTMOST_CLEAR`
- `SLOW_FRONT_BLOCKED`

A frozen set of 500 evaluation cases is used, with 100 scenario-seed cases for each scenario.

## Final Trained Models

The main trained models used for the final experiments are stored in `models/`.

### State Ablation

- `day5_v2_raw_ppo_100k.zip`
- `day5_v2_hybrid_ppo_100k.zip`

### Reward Ablation

- `reward_basic_ppo_100k.zip`
- `reward_safety_ppo_100k.zip`
- `reward_full_ppo_100k.zip`

These five 100k-step models are the policies used for the formal comparisons reported in the dissertation.

## Final Evaluation Results

The `results/` directory contains the evaluation and statistical analysis outputs.

### Evaluation Cases

- `day5_v2_evaluation_seeds.csv`

This file contains the frozen scenario-seed cases used in the formal evaluation.

### State Ablation

The main files used for the final State Ablation results are:

- `day5_v2_state_ablation_frozen_eval.csv`
- `day5_v2_state_ablation_paired_cases.csv`
- `day5_v2_state_ablation_summary.csv`
- `day5_v2_state_ablation_scenario_summary.csv`
- `day5_v2_state_ablation_statistical_validation.csv`

These contain the frozen evaluation results, paired Raw/Hybrid observations, overall and scenario-level summaries, and paired statistical comparisons.

### Reward Ablation

The main files used for the final Reward Ablation results are:

- `reward_ablation_frozen_eval_combined.csv`
- `reward_ablation_overall_summary.csv`
- `reward_ablation_scenario_summary.csv`
- `reward_ablation_statistical_validation_overall_holm.csv`
- `reward_ablation_statistical_validation_scenario_holm.csv`

These contain the formal evaluation results for BASIC, SAFETY_AWARE and FULL, together with the overall, scenario-level and paired statistical analyses.

## Development Files

Some intermediate files are kept in the repository as part of the development process. For example:

- `reward_ablation_10k_sanity_diagnostic.csv`
- `reward_ablation_100k_development_diagnostic.csv`

These files were used for sanity checks and exploratory analysis while developing the final experiments. They are not used as evidence for the final results reported in the dissertation.

The `checkpoints/` directory also contains intermediate PPO checkpoints produced during training and development. These were useful for checking training progress and debugging, but they are not the final models used for the dissertation comparisons.

Other intermediate outputs in the repository may similarly come from earlier stages of development. The final dissertation results are based on the 100k-step models in `models/` and the frozen evaluation outputs listed above.

## Figures

The `figures/` directory contains figures generated during the experimental analysis. Figures used in the dissertation are based on the corresponding numerical results stored in `results/`.

Some additional figures were generated during development and are retained as part of the project record.

## Installation

Install the required Python packages with:

```bash
pip install -r requirements.txt
```

The main libraries used in the project include:

- Gymnasium
- Highway-env
- Stable-Baselines3
- PyTorch
- NumPy
- pandas
- SciPy
- Matplotlib
- Jupyter

## Running the Project

The main experimental workflow is contained in:

1. `notebooks/05_V2.ipynb`
2. `notebooks/06_reward_ablation.ipynb`

After cloning the repository and installing the dependencies, start Jupyter and open the notebooks from the `notebooks/` directory:

```bash
git clone <repository-url>
cd rl_auto_driving
pip install -r requirements.txt
jupyter notebook
```

The final trained models and frozen evaluation results are included in the repository, so the reported results can be inspected without retraining all PPO policies.

## Dissertation

This repository accompanies an MSc Advanced Computer Science dissertation submitted to the School of Computing, University of Leeds.