[Reinforcement Learning--Gem](https://github.com/igheyas/Reinforcement-Learning/wiki/Reinforcement-Learning%E2%80%90GeM)



Welcome to the Reinforcement-Learning wiki!
Prerequisites
Mathematics: linear algebra, probability & statistics, optimisation

Programming: intermediate Python (NumPy, PyTorch or TensorFlow)

Familiarity: basic ML concepts (supervised, unsupervised)

Part I: Classical Reinforcement Learning (Weeks 1–6)
Weeks 1–2: Foundations of RL
Topics

[Markov Decision Processes (MDPs): states, actions, rewards, transitions](https://github.com/igheyas/Reinforcement-Learning/wiki/MDP)

[Policy vs value functions; return and discounting](https://github.com/igheyas/Reinforcement-Learning/wiki/Policy-Vs-Value-Functions)

[Bellman equations (optimality & evaluation)](https://github.com/igheyas/Reinforcement-Learning/wiki/Bellman-equation)

Core Reading

Sutton & Barto, Reinforcement Learning: An Introduction, Ch 1–2

Practicals

Implement a simple grid-world MDP in Python

Solve via policy evaluation & policy improvement

[Week 3: Dynamic Programming](https://github.com/igheyas/Reinforcement-Learning/wiki/Dynamic-Programming-Topics)
Topics

Policy iteration & value iteration

Convergence properties

Core Reading

Sutton & Barto, Ch 4

Practicals

Code value iteration on a toy maze

Compare convergence speed of policy vs value iteration

[Week 4: Monte Carlo Methods](https://github.com/igheyas/Reinforcement-Learning/wiki/Monte-Carlo-Method)
Topics

First-visit vs every-visit Monte Carlo

On-policy & off-policy learning

Core Reading

Sutton & Barto, Ch 5

Practicals

Implement MC control for the Blackjack environment in [OpenAI Gym](https://github.com/openai/gym)

[Week 5: Temporal-Difference (TD) Learning](https://github.com/igheyas/Reinforcement-Learning/wiki/TD)
Topics

TD(0), TD(λ), SARSA

Off-policy learning: Q-learning

Core Reading

Sutton & Barto, Ch 6–7

Practicals

Compare SARSA vs Q-learning on the Cliff-Walking task

[Week 6: Function Approximation & Eligibility Traces](https://github.com/igheyas/Reinforcement-Learning/wiki/Function-Approximation)
Topics

Linear function approximation (tile coding, Fourier features)

Eligibility traces (λ-returns)

Core Reading

Sutton & Barto, Ch 8–9

Practicals

Implement linear-TD on MountainCar

Part II: Deep Reinforcement Learning (Weeks 7–12)


[Week 7: Deep Q-Networks (DQN)](https://github.com/igheyas/Reinforcement-Learning/wiki/DQN)
Topics

Experience replay, target networks

ε-greedy exploration

Reading & Viewing

Mnih et al., “Playing Atari with Deep Reinforcement Learning” ([arXiv:1312.5602](https://arxiv.org/abs/1312.5602))

David Silver’s lecture on DQN (UCL / DeepMind course)

Practicals

Train a DQN on CartPole and Atari Pong using PyTorch

[Week 8: Policy Gradient Methods](https://github.com/igheyas/Reinforcement-Learning/wiki/Policy-Gradient-Methods)
Topics

REINFORCE algorithm

Variance reduction (baseline functions)

Core Reading

Sutton et al., “Policy Gradient Methods for Reinforcement Learning” (PDF)

Practicals

Implement REINFORCE on ContinuousMountainCar

[Week 9: Actor–Critic Architectures](https://github.com/igheyas/Reinforcement-Learning/wiki/Actor-Critic-Architecture)
Topics

Advantage Actor–Critic (A2C / A3C)

Deterministic Policy Gradient (DDPG)

Core Reading

Lillicrap et al., “Continuous Control with Deep Reinforcement Learning” ([arXiv:1509.02971](https://arxiv.org/abs/1509.02971))

Practicals

Compare DDPG vs A2C on Pendulum-v0

[Week 10: Proximal Policy Optimisation (PPO) & TRPO](https://github.com/igheyas/Reinforcement-Learning/wiki/Proximal-Policy-Optimisation)
Topics

Trust-region methods

PPO’s clipped objective

Core Reading

Schulman et al., “Proximal Policy Optimization Algorithms” ([arXiv:1707.06347](https://arxiv.org/abs/1707.06347))

Practicals

Use [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) to train PPO on a MuJoCo Walker environment

Week 11: Exploration Strategies & Multi-agent RL
Topics

Intrinsic motivation, count-based methods

Basics of multi-agent RL (self-play, decentralised control)

Core Reading

Pathak et al., “Curiosity-driven Exploration by Self-supervised Prediction” ([arXiv:1705.05363](https://arxiv.org/abs/1705.05363))

Practicals

Implement a simple multi-agent grid-world with decentralised policies

Week 12: Advanced Topics & Project Presentations
Topics

Soft Actor–Critic (SAC), Rainbow DQN

Safety, ethics & reproducibility in RL

Core Reading

Haarnoja et al., “Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL” ([arXiv:1801.01290](https://arxiv.org/abs/1801.01290))

Hessel et al., “Rainbow: Combining Improvements in Deep Q-Learning” ([arXiv:1710.02298](https://arxiv.org/abs/1710.02298))

Practicals

Final project: design and report on your own RL / Deep RL experiment; present findings

Recommended Resources & Tools
Textbooks

Sutton & Barto (2018) – Reinforcement Learning: An Introduction

François-Lavet et al., An Introduction to Deep Reinforcement Learning (Springer, 2020)

Online Courses

David Silver’s RL course (DeepMind / UCL)

CS234: Reinforcement Learning (Stanford)

CS285: Deep RL (Berkeley)

Libraries & Environments

[OpenAI Gym](https://github.com/openai/gym)

[DeepMind Control Suite](https://github.com/deepmind/dm_control)

[Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3)

RLlib

Community & Practice

[OpenAI Spinning Up in Deep RL](https://spinningup.openai.com/)

Standard RL benchmarks: Atari, MuJoCo, ProcGen