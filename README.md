# Safe Interactive Reinforcement Learning Agent

An implementation of a Safe Reinforcement Learning (RL) system that navigates a grid-based environment while minimizing safety violations. This project addresses the challenge of reward maximization at all costs by integrating Constrained Markov Decision Processes (CMDPs) and a Neural Safety Shield.

### 🚀 About the Project
In traditional RL, agents learn through trial and error, which can be catastrophic in safety-critical applications. This project implements a Human-in-the-Loop framework where a "Safety Shield" intervenes when an agent is about to commit an unsafe action like entering a hazard cell. The agent must learn two objectives simultaneously:
+ **Task Performance**: Reach the goal state to maximize reward.
+ **Safety Constraint**: Predict and avoid hazard states using a trained neural classifier.

### 🌟 Key Features
+ **Custom Environment**: A $10 \times 10$ SafeGridWorld with fixed hazard cells, penalty-based steps, and sparse rewards.
+ **Neural Safety Shield**: A multi-class Neural Network that predicts the "danger level" of specific state-action pairs.
+ **Safe Q-Learning**: An enhanced Q-learning algorithm that respects safety constraints by masking unsafe actions during exploration and exploitation.
+ **Risk Prediction**: Utilizes a stratified dataset of environment transitions to train the shield on identifying risky boundary conditions.
 
### 🛠 Tech Stack
+ **Language**: Python 3
+ **Deep Learning**: TensorFlow, Keras
+ **Data Science**: NumPy, Pandas, Scikit-Learn
+ **Visualization**: Matplotlib, Seaborn
