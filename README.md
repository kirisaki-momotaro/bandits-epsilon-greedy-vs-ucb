# Explore or Exploit? Epsilon-Greedy vs. UCB

**Reinforcement Learning · Assignment 1 · March 2023**<br>
Python · NumPy · Matplotlib · Jupyter

You can pull one of ten levers. Each pays a random reward, and you only see the result of the lever you picked. When should you try another lever, and when should you stick with the one that has paid best so far?

This is the **multi-armed bandit** problem. In these experiments each arm draws rewards from its own interval. The simulation knows the true average for each arm, but the decision rule has to learn it from the rewards it collects.

## Two ways to explore

**Epsilon-greedy** sometimes picks a random arm. Otherwise it tries to use the best average reward it has seen. The chance of exploring changes as the experiment progresses.

**Upper Confidence Bound (UCB)** gives each arm a score that combines its reward estimate with a bonus for uncertainty. An arm that has barely been tried can still be worth another look.

<p align="center">
  <img src="docs/epsilon-greedy.png" width="392" alt="Epsilon-greedy run. The plotted gap rises early, then declines to about 0.103.">
  <img src="docs/ucb.png" width="392" alt="UCB run. The plotted gap falls from an early peak to about 0.098.">
</p>

*Original notebook outputs. The curves track the gap between the expected reward from always choosing the best arm and the reward the algorithm collected, divided by the round index plus one.*

## What the notebooks recorded

| Saved run | Pulls of the best arm | Estimated mean | True mean | Final gap |
| --- | ---: | ---: | ---: | ---: |
| [Epsilon-greedy](RL_project1_epsilon_Greedy.ipynb) | 667 | 0.807 | 0.805 | 0.103 |
| [UCB](RL_project1_UCB.ipynb) | 499 | 0.757 | 0.753 | 0.098 |

In both runs, the arm with the highest true mean received the most pulls. The notebooks generated different sets of arms, so the small difference between the final gaps does not establish a winner.

## Running the experiments

Open either notebook or run the [epsilon-greedy](rl_project1_epsilon_greedy.py) and [UCB](rl_project1_ucb.py) scripts with Python, NumPy, pandas and Matplotlib installed. The defaults are `k = 10` and `T = 1000`. The loop starts at 1 and stops before 1000, giving 999 pulls per run. New runs draw new rewards.
