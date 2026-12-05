# Decision Modelling

This repository is my collection of notebook experiments in decision modelling, reinforcement learning, fuzzy logic, and machine learning. Each experiment is kept in its own Jupyter notebook so the code, inputs, and results can be explored together.

## Experiments

| Notebook | Method / purpose | Data or environment used |
|---|---|---|
| [`MDP_EXP_1.ipynb`](MDP_EXP_1.ipynb) | Compares value iteration, policy iteration, and tabular Q-learning for a Markov Decision Process (MDP). | Generates a small random transition and reward model in the notebook. No external dataset is required. |
| [`MONTE_CARLO_EXP_2.ipynb`](MONTE_CARLO_EXP_2.ipynb) | Demonstrates Monte Carlo decision-making/value estimation from sampled episodes. | No separate dataset is included. The experiment works with the episode/task inputs in the notebook; change those inputs to try a different problem. |
| [`Q-Learning_algorithm_EXP_3.ipynb`](Q-Learning_algorithm_EXP_3.ipynb) | Demonstrates tabular Q-learning, a model-free, off-policy reinforcement-learning method for learning action values. | No separate dataset is included. This is an interaction-based learning experiment, not a supervised dataset task; use or adapt the state, action, reward, and transition setup for another problem. |
| [`AVI_API_EXP_4.ipynb`](AVI_API_EXP_4.ipynb) | Experiment 4, identified by the notebook filename as “AVI API.” | No external dataset is included. The experiment inputs are part of the notebook; replace or adapt them when applying the experiment to another problem. |
| [`Actor-Critic-Algorithm_EXP_5.ipynb`](Actor-Critic-Algorithm_EXP_5.ipynb) | Demonstrates the actor–critic approach: an actor selects actions while a critic estimates value to guide learning. | No standalone dataset is included. Actor–critic learns through interaction with its task/environment; adapt that environment and its reward definition for a different problem. |
| [`RTDP_EXP_6.ipynb`](RTDP_EXP_6.ipynb) | Demonstrates Real-Time Dynamic Programming (RTDP), a model-based planning method that updates value estimates while exploring trajectories. | No standalone dataset is included. The method uses a planning problem/model rather than a conventional training dataset; provide or adapt the states, actions, transitions, and rewards for your use case. |
| [`SARSA_Algorithm_7.ipynb`](SARSA_Algorithm_7.ipynb) | Demonstrates SARSA, an on-policy temporal-difference method that updates action values using the next action selected by the current policy. | No separate dataset is included. This is an environment-interaction experiment; adapt its state/action/reward setup to try another task. |
| [`Rollout _Algorithm_EXP_8.ipynb`](Rollout%20_Algorithm_EXP_8.ipynb) | Demonstrates rollout planning by comparing candidate actions using simulated outcomes and a base policy. | No external dataset is included. Rollout uses a decision problem and simulation model; change those inputs and the base policy to explore another problem. |
| [`SuperMarioBros_EXP_9A.ipynb`](SuperMarioBros_EXP_9A.ipynb) | Applies reinforcement-learning ideas to the Super Mario Bros game task. | Uses a game environment, not a static dataset. The environment and its setup are specified by the notebook; install its required packages and adapt the task if using a different environment. |
| [`BipedalWalker-v3_EXP_9B.ipynb`](BipedalWalker-v3_EXP_9B.ipynb) | Applies reinforcement learning to the BipedalWalker-v3 continuous-control task. | Uses the BipedalWalker-v3 simulator, not a static dataset. The agent learns from environment interaction. |
| [`CartPole-v1 _EXP_9C.ipynb`](CartPole-v1%20_EXP_9C.ipynb) | Applies reinforcement learning to CartPole-v1, where actions are chosen to keep a pole balanced. | Uses the CartPole-v1 simulator, not a static dataset. The agent learns from environment interaction. |
| [`FussyLogic_for_washingMachine_EXP_10A.ipynb`](FussyLogic_for_washingMachine_EXP_10A.ipynb) | Demonstrates fuzzy-logic rules for a washing-machine control scenario. | No external dataset is included. Inputs, fuzzy sets, and rules are defined for the example; adjust them to model different inputs or control behavior. |
| [`FussyLogic_for_AC_EXP_10B.ipynb`](FussyLogic_for_AC_EXP_10B.ipynb) | Builds a fuzzy air-conditioner controller using temperature and humidity membership functions, fuzzy rules, and a cooling-power output. | Uses hand-defined example inputs and rules; no external dataset. The notebook imports NumPy and `scikit-fuzzy` (`skfuzzy`). Change the inputs and rules to test another scenario. |
| [`FussyLogic_for_Railway_EXP_10C.ipynb`](FussyLogic_for_Railway_EXP_10C.ipynb) | Demonstrates fuzzy-logic decision/control for a railway scenario. | No external dataset is included. The example is rule-based; adapt its input variables, fuzzy sets, and rules for a different scenario. |
| [`Decision tree from scratch_EXP_10D.ipynb`](Decision%20tree%20from%20scratch_EXP_10D.ipynb) | Implements a decision-tree classifier from scratch with NumPy. It selects feature thresholds using Gini impurity, builds the tree recursively, and predicts class labels. | Uses a small illustrative `X_train`, `y_train`, and `X_test` defined in the notebook; no external dataset. To apply it to a real classification task, replace those arrays with your own feature matrix and labels. |

**Dataset note:** There are no separate dataset files in this repository. Where an experiment is driven by an environment or a mathematical model, it learns/plans from interaction or generated inputs rather than from a labeled dataset. For a dataset-based task, use your own data and update the notebook's input/preprocessing steps as needed.

## Getting started

These are Jupyter notebooks rather than standalone Python scripts. Open a notebook in Jupyter Notebook, JupyterLab, or Google Colab and run its cells in order. Start with the imports and setup cells, since dependencies differ by experiment.

For a basic local Jupyter setup:

```bash
python -m venv .venv
# Activate the environment:
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter numpy
jupyter lab
```

Install any extra packages requested by the notebook you plan to run. For example, the fuzzy air-conditioner experiment uses `scikit-fuzzy`; the game and control experiments may require environment-specific packages. This repository does not include a `requirements.txt`, so the commands above are only a starting point, not a complete dependency list for every notebook.

## Repository contents

The repository contains this README and the experiment notebooks listed above. Notebook filenames, experiment numbering, spacing, and capitalization are preserved as they appear in the repository.
