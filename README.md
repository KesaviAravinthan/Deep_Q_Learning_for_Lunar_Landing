# Deep Q-Network (DQN) Agent for Lunar Lander

This project implements a Deep Q-Network (DQN) reinforcement learning agent to solve the LunarLander-v3 environment provided by the Gymnasium library. The agent learns to land a lunar module smoothly between two flags by maximizing cumulative rewards using trial-and-error interaction.

## Features

- Uses Gymnasium's LunarLander-v3 environment for simulation
- Implements a neural network with PyTorch for Q-value function approximation
- Experience Replay buffer to stabilize training
- Epsilon-greedy policy to balance exploration and exploitation
- Soft target network updates for stable learning
- Training loop with epsilon decay and episode monitoring
- Visualization of the trained agent successfully landing the lunar module


## Key Components

- **Neural Network:** Fully connected 3-layer network with ReLU activations approximates Q-values for state-action pairs.
- **Experience Replay:** Stores previous experiences to sample mini-batches, improving sample efficiency and breaking correlations in training data.
- **Epsilon-Greedy Policy:** Selects random actions with a probability epsilon to encourage exploration, decaying epsilon over time to exploit learned knowledge.
- **Soft Target Updates:** Smoothly updates the target network for stable Q-learning.
- **Training Monitoring:** Prints episode scores and stops training once the environment is solved (average score ≥ 200).

## Results

The agent successfully learned to land the lunar module by episode 654, achieving an average score of approximately 203 over 100 episodes.

## Acknowledgments

- Gymnasium library for providing the [LunarLander](https://gymnasium.farama.org/environments/box2d/lunar_lander/) environment.
- Udemy Course -[Artificial Intelligence A-Z 2025: Agentic AI, Gen AI, and RL](https://lseg.udemy.com/course/artificial-intelligence-az/learn/lecture/12606408#overview)
- PyTorch for neural network implementation.
