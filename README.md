#  Flappy Bird AI using Deep Q-Network (DQN)

A Reinforcement Learning project that trains an AI agent to play **Flappy Bird** using the **Deep Q-Network (DQN)** algorithm implemented with **PyTorch**.

## Features

- Deep Q-Network (DQN)
- Experience Replay Memory
- Target Network Synchronization
- Epsilon-Greedy Exploration
- PyTorch Implementation
- Gymnasium-based Flappy Bird Environment

##  Tech Stack

- Python
- PyTorch
- Gymnasium
- Flappy Bird Gymnasium
- NumPy
- PyYAML

##  Project Structure

FlappyBird-DQN-PyTorch/
│── agent.py
│── dqn.py
│── experience_replay.py
│── parameters.yaml
│── runs/
└── README.md


##  Installation

```bash
pip install torch torchvision torchaudio
pip install gymnasium
pip install flappy-bird-gymnasium
pip install pygame
pip install pyyaml
```

##  Train the Agent

```bash
py -3.12 agent.py flappybirdv0 --train
```

##  Test the Trained Agent

```bash
py -3.12 agent.py flappybirdv0
```

##  Algorithm

The agent learns to play Flappy Bird using:

- Deep Q-Network (DQN)
- Experience Replay
- Target Network
- Epsilon-Greedy Policy

##  Future Improvements

- Double DQN
- Dueling DQN
- Prioritized Experience Replay
- TensorBoard Logging

##  License

This project is intended for educational and learning purposes.