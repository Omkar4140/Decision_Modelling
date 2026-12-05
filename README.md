# Decision Modelling

A collection of Jupyter Notebook experiments covering decision-making methods, classical machine learning, fuzzy logic, and reinforcement learning. Each notebook is a standalone learning exercise; the repository does not currently include a shared Python package, a pinned dependency file, or separate dataset files.

> **Notebook-focused repository:** the experiments are `.ipynb` files, not standalone `.py` scripts. Open a notebook to see its complete implementation, inputs, and outputs. The descriptions below distinguish between algorithm demos, toy data, and simulated environments; they do not imply an external dataset where none is documented.

## Experiments

| Notebook | What it covers | Data / environment |
|---|---|---|
| [`MDP_EXP_1.ipynb`](MDP_EXP_1.ipynb) | Markov Decision Processes: generates a small random transition/reward model and compares value iteration, policy iteration, and tabular Q-learning. | Synthetic MDP generated in the notebook; no external dataset. Uses NumPy. |
| [`MONTE_CARLO_EXP_2.ipynb`](MONTE_CARLO_EXP_2.ipynb) | Monte Carlo methods for estimating values or learning from sampled episodes. | See the notebook for the episode/task setup; no repository dataset is listed. |
| [`Q-Learning_algorithm_EXP_3.ipynb`](Q-Learning_algorithm_EXP_3.ipynb) | Model-free, off-policy Q-learning: learns action values from interaction and uses them to select actions. | See the notebook for its environment and state representation; no separate dataset file is listed. |
| [`AVI_API_EXP_4.ipynb`](AVI_API_EXP_4.ipynb) | Experiment 4, named “AVI API.” The filename alone does not identify the algorithm or API; consult the notebook cells for its specific objective, model, and inputs. | Refer to the notebook; no external dataset is identified here. |
| [`Actor-Critic-Algorithm_EXP_5.ipynb`](Actor-Critic-Algorithm_EXP_5.ipynb) | Actor–critic reinforcement learning, combining a policy (actor) with a value estimator (critic). | See the notebook for its environment, network/model details, and dependencies. |
| [`RTDP_EXP_6.ipynb`](RTDP_EXP_6.ipynb) | Real-Time Dynamic Programming (RTDP), a model-based planning method that updates values along simulated or experienced trajectories. | See the notebook for the planning problem and transition model. |
| [`SARSA_Algorithm_7.ipynb`](SARSA_Algorithm_7.ipynb) | SARSA, an on-policy temporal-difference reinforcement-learning algorithm that updates action values using the next action actually selected. | See the notebook for the task and state/action setup. |
| [`Rollout _Algorithm_EXP_8.ipynb`](Rollout%20_Algorithm_EXP_8.ipynb) | Rollout planning: evaluates candidate actions by simulating a base policy after each action. | See the notebook for the decision problem, simulation, and base policy. |
| [`SuperMarioBros_EXP_9A.ipynb`](SuperMarioBros_EXP_9A.ipynb) | Reinforcement-learning experiment using the Super Mario Bros game environment. | Game environment rather than a static dataset. Check the notebook for environment setup and the learning method used. |
| [`BipedalWalker-v3_EXP_9B.ipynb`](BipedalWalker-v3_EXP_9B.ipynb) | Reinforcement-learning experiment in the BipedalWalker-v3 continuous-control task. | Gym/Gymnasium-style simulated environment; check notebook setup cells for the required environment and algorithm. |
| [`CartPole-v1 _EXP_9C.ipynb`](CartPole-v1%20_EXP_9C.ipynb) | Reinforcement-learning experiment in CartPole-v1, where actions are chosen to keep a pole balanced. | Simulated CartPole-v1 environment; not a downloaded dataset. |
| [`FussyLogic_for_washingMachine_EXP_10A.ipynb`](FussyLogic_for_washingMachine_EXP_10A.ipynb) | Fuzzy-logic control for a washing-machine scenario. | Rule-based inputs and membership functions defined in the notebook; no external dataset is identified. |
| [`FussyLogic_for_AC_EXP_10B.ipynb`](FussyLogic_for_AC_EXP_10B.ipynb) | Fuzzy-logic air-conditioner controller. Defines temperature and humidity membership functions, fuzzy rules, and cooling-power output. | Hand-defined example inputs and rules; no external dataset. Uses NumPy and `scikit-fuzzy` (`skfuzzy`). |
| [`FussyLogic_for_Railway_EXP_10C.ipynb`](FussyLogic_for_Railway_EXP_10C.ipynb) | Fuzzy-logic experiment for a railway decision/control scenario. | See the notebook for its variables, rules, and example inputs; no external dataset is listed. |
| [`Decision tree from scratch_EXP_10D.ipynb`](Decision%20tree%20from%20scratch_EXP_10D.ipynb) | Implements a small decision-tree classifier from scratch using NumPy. It searches feature thresholds with Gini impurity, recursively builds the tree, and predicts classes. | Tiny illustrative arrays are defined in the notebook (`X_train`, `y_train`, and `X_test`); no external dataset or scikit-learn training model. |

## Getting started

1. Clone or download this repository.
2. Open the notebook you want to explore in Jupyter Notebook, JupyterLab, or Google Colab.
3. Run its cells from top to bottom. Read its setup/import cells first: environments and dependencies differ across experiments.

For a local Jupyter setup, a starting point is:

```bash
python -m venv .venv
# Activate the environment:
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter numpy
jupyter lab
```

Install any additional packages requested by the notebook you choose. For example, the fuzzy air-conditioner notebook installs `scikit-fuzzy`; game and control-environment notebooks may need extra environment-specific packages. There is no `requirements.txt` in the repository, so these examples are not a complete shared dependency specification.

## Data and reproducibility

No standalone dataset files are present in the repository. Some notebooks generate or define their own small examples; the environment-based reinforcement-learning notebooks use simulated tasks instead of a static dataset. Check each notebook's setup and data-loading cells before running it: some experiments may download packages, require system dependencies, or rely on environment/API access. Results may vary when an experiment uses randomness and does not fix a seed.

## Repository contents

The repository consists of this README and the experiment notebooks listed above. Experiment numbers and filenames are retained as stored in the repository; spelling, spacing, and capitalization in notebook names may be inconsistent.
