# Monte Carlo Simulation on the Black-Scholes Model

> **Estimating European Call Option Prices via Probabilistic Simulation**

[![Course](https://img.shields.io/badge/Course-CE605%3A%20Probability%20%26%20Statistics-blue)]()
[![Institute](https://img.shields.io/badge/Institute-IIT%20Kanpur-darkblue)](https://www.iitk.ac.in/)
[![Python](https://img.shields.io/badge/Python-3.x-yellow?logo=python&logoColor=white)]()
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)]()
[![License](https://img.shields.io/badge/License-Academic-lightgrey)]()

---

## 📄 Overview

This project applies **Monte Carlo simulation** to the **Black-Scholes options pricing model** to estimate the distribution of European call option prices under uncertainty. Rather than producing a single deterministic price, the simulation incorporates realistic randomness in input variables to yield a probabilistic range of outcomes — more representative of real-world financial markets.

The project was submitted as part of **CE605: Probability and Statistics for Civil Engineers** at IIT Kanpur.

---

## 👨‍💻 Author

| Name | Roll No | Program | Email |
|---|---|---|---|
| Arka Dipta Sarkar | 241030021 | M.Tech, Geo Informatics | arkadiptas24@iitk.ac.in |

---

## 📊 Key Results

| Metric | Value |
|---|---|
| Number of Simulations | 100 |
| Strike Price (K) | €1000 |
| **Mean Option Price** | **€96.40** |
| **Std. Deviation of Option Price** | **€21.6864** |
| Option Price Range | ~€40 – €160 |

> Higher volatility generally leads to a wider range of option prices, which can help in assessing the risk of potential investments.

---

## 🧮 Black-Scholes Formula

The call option price for each simulation is computed as:

$$C = S\Phi(d_1) - Ke^{-rT}\Phi(d_2)$$

where:

$$d_1 = \frac{\ln\left(\frac{S}{K}\right) + \left(r + \frac{\sigma^2}{2}\right)T}{\sigma\sqrt{T}}, \quad d_2 = d_1 - \sigma\sqrt{T}$$

**Variables:**

| Symbol | Description |
|---|---|
| `S` | Stock price |
| `K` | Strike price |
| `σ` | Volatility |
| `r` | Risk-free interest rate |
| `T` | Time to maturity |
| `Φ` | CDF of standard normal distribution |

---

## ⚙️ Simulation Parameters

| Variable | Distribution | Parameters |
|---|---|---|
| Stock Price `S` | Log-normal | mean_log = 4.6, std_log = 0.2 |
| Volatility `σ` | Log-normal | mean_log = 1.6, std_log = 0.25 |
| Risk-Free Rate `r` | Normal | mean = 0.05, std = 0.01 |
| Time to Maturity `T` | Normal | mean = 1.0 yr, std = 0.1 yr |

Log-normal distributions are used for `S` and `σ` to capture realistic financial variability (always positive, right-skewed). Normal distributions are used for `r` and `T` to reflect small, symmetric fluctuations around their expected values.

---

## 🔁 Methodology

```
1. Initialize Parameters
       ↓
2. Sample Random Variables (100 iterations)
   ├── S  ~ LogNormal(4.6, 0.2)
   ├── σ  ~ LogNormal(1.6, 0.25)
   ├── r  ~ Normal(0.05, 0.01)
   └── T  ~ Normal(1.0, 0.1)
       ↓
3. Apply Black-Scholes Formula → Option Price Cᵢ
       ↓
4. Aggregate Results → Distribution of {C₁, C₂, ..., C₁₀₀}
       ↓
5. Analyze & Visualize
   ├── Histograms + KDE for each input variable
   ├── Distribution of simulated option prices
   └── Mean, variance, and qualitative insights
```

---

## 📈 Simulated Output Distributions

The simulation produces probability distributions for all input variables and the resulting option prices:

- **Stock Price (S)** — Log-normal, mean ≈ €103.82, std ≈ €20.19
- **Volatility (σ)** — Log-normal, mean ≈ 5.15%, std ≈ 1.38%
- **Risk-Free Rate (r)** — Normal, mean ≈ 5%, std ≈ 1.07%
- **Time to Maturity (T)** — Normal, mean ≈ 1.01 yrs, std ≈ 0.10 yrs
- **Option Price (C)** — Approximately normal, mean ≈ €96.40, std ≈ €21.69

---

## 📋 Sample Simulations (10 of 100)

| S (euro) | σ (%) | r (%) | T (yrs) | Option Price (euro) |
|---|---|---|---|---|
| 105.67 | 4.84 | 0.04 | 0.92 | 99.76 |
| 99.73 | 5.44 | 0.05 | 0.98 | 97.70 |
| 101.85 | 4.38 | 0.05 | 1.18 | 96.85 |
| 102.17 | 3.91 | 0.04 | 1.02 | 88.76 |
| 119.60 | 4.01 | 0.06 | 0.84 | 99.94 |
| 101.19 | 4.72 | 0.04 | 0.93 | 94.68 |
| 104.37 | 3.57 | 0.05 | 0.97 | 82.51 |
| 80.29 | 9.73 | 0.06 | 1.04 | 80.29 |
| 140.50 | 4.62 | 0.07 | 0.90 | 130.72 |
| 144.72 | 4.65 | 0.06 | 0.82 | 132.55 |

---

## 🚫 Why Black-Scholes Doesn't Work Well in the Indian Market

The Black-Scholes model is designed for **European-style markets** and makes several assumptions that do not hold in the Indian context:

1. **Non-Constant Volatility** — Indian markets experience volatility clustering around elections, economic policy changes, and global financial events. BS assumes constant σ throughout the option's life.

2. **Dividends & Corporate Actions** — Indian stocks frequently pay dividends, and bonus issues and stock splits are common — all of which affect underlying prices in ways the BS model ignores.

3. **Volatile Interest Rates** — India's risk-free rate fluctuates significantly due to RBI policy and inflation dynamics, making the constant `r` assumption unreliable for long-term options.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| NumPy | Random variable generation and numerical computation |
| SciPy (`norm`, `lognorm`) | Statistical distributions |
| Matplotlib | Plotting histograms and KDE curves |
| Seaborn | Enhanced visualization (`histplot` with KDE) |
| Jupyter Notebook | Interactive development environment |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy scipy matplotlib seaborn jupyter
```

### Run the Notebook

```bash
git clone https://github.com/<your-username>/monte-carlo-black-scholes.git
cd monte-carlo-black-scholes
jupyter notebook Monte_Carlo_simulation_code.ipynb
```

Or open directly in **Google Colab**:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1soSbbjtsTORBfvCTHvIl1F-FXf6MtPTA)

---

## 📁 Repository Structure

```
📦 monte-carlo-black-scholes
├── 📓 Monte_Carlo_simulation_code.ipynb   # Main simulation notebook
├── 📄 Monte_Carlo_simulation_report.pdf   # Project report
└── 📄 README.md
```

---

## 📚 References

- Black, F. & Scholes, M. (1973). *The Pricing of Options and Corporate Liabilities*. Journal of Political Economy, 81(3), 637–654.
- Hull, J. C. (2017). *Options, Futures, and Other Derivatives* (10th ed.). Pearson.
- Course: CE605 — Probability and Statistics for Civil Engineers, IIT Kanpur

---

## 🏛️ Institution

**Department of Geo Informatics**
**Indian Institute of Technology Kanpur (IIT Kanpur)**
Kanpur, Uttar Pradesh, India

---

*This project is submitted for academic purposes as part of CE605 at IIT Kanpur.*
