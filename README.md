# 📈 Trading Bot - PoC x Ramify Hackathon

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Projet-Extra--Scolaire-purple)

## 📄 Context

This project is a quantitative trading algorithm developed in **Python**.

It was designed during the **PoC x Ramify Hackathon**.
It demonstrates my ability to translate financial logic into efficient code and manage portfolio allocation constraints.

## 🧠 Algorithmic Logic

The core of the bot relies on comparative technical analysis and strict cash management. The code implements a custom **"Channel Breakout"** strategy.

### 1. Signal Analysis (Normalization)
For each asset, the algorithm calculates its relative position within its recent extremes (High/Low) over specific rolling windows:
* The price is normalized between 0 and 1 using the formula:
    $$Position = \frac{Price - Lowest}{Highest - Lowest}$$
* **Asset A:** Analysis over a long window (30 periods) and a short window (10 periods).
* **Asset B:** More aggressive analysis over short windows (13 and 4 periods).

### 2. Weighting and Allocation
The algorithm transforms these raw signals into an allocation decision with asset prioritization:
* **Sensitivity:** Asset B's signal is amplified (power 0.7), while Asset A's is smoothed (squared) to filter noise.
* **Allocation priority:** Asset B is allocated first in the portfolio.
* **Cash management:** Asset A fills the remaining allocation ("Remaining Cash"). If no signal is strong enough, the bot stays in cash to minimize risk.

## 🛠️ Code Structure

The main file contains the decision-making logic:
* `make_decision`: Core function called at each "epoch" (time period).
* `get_channel_pos`: Utility function that computes the strength of the technical signal.
* Historical data management: Use of dynamic lists to store past prices and compute metrics in real time.

## 👤 Author & Contact

**Mathis Haba**
*Second-year student at Epitech.*

Passionate about algorithms and finance, I built this project to improve my data structure management and complex conditional logic.

I am currently looking for a **second-year internship (4 to 6 months)**. Feel free to browse the code to evaluate the structure and logic of my work.

* **Email:** [mathis1.haba@epitech.eu](mailto:mathis1.haba@epitech.eu)
