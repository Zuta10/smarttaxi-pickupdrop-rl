# 🚕 SmartTaxi_PickupDrop with Reinforcement Learning

This project trains a Reinforcement Learning agent to pick up and drop off passengers efficiently using **Q-learning** in the **Taxi-v3** environment from OpenAI Gymnasium.

## 🧠 Objective
Develop an intelligent taxi driver that learns optimal pickup and drop-off strategies through trial and error, minimizing total steps and maximizing rewards.

## ⚙️ Methodology
- 🏗️ **Environment:** OpenAI Gymnasium – Taxi-v3  
- 🧭 **Actions:** move up, down, left, right, pick-up, drop-off  
- 📊 **States:** 500 possible states representing taxi, passenger, and destination locations  
- 🔁 **Algorithm:** Q-learning  
- 🔧 **Parameters:**  
  - Learning rate (α): 0.618  
  - Discount factor (γ): 0.9  
  - Exploration strategy: ε-greedy  

## 🚀 Training
- Initialized Q-table with zeros.
- Updated Q-values after each step using the Bellman equation.
- Evaluated performance improvements over random behavior.

## 🏆 Results
- Agent successfully learns efficient navigation strategies.
- Reduced the number of steps to complete passenger trips.
- Demonstrated convergence of Q-values through multiple episodes.

## 🧰 Tools & Libraries
Python · Gymnasium · NumPy · Reinforcement Learning · Q-learning

---

⭐ **Feel free to fork, star, or contribute!**
