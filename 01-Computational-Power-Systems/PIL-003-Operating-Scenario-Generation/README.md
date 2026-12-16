# PIL-003 | Power System Operating Scenario Generation for Artificial Intelligence

> Power Intelligence Lab (PIL)  
> Module M01 — Computational Power Systems  
> MODEL • LEARN • EXPLAIN • OPTIMIZE

![Status](https://img.shields.io/badge/Status-Validation-orange)
![Dataset](https://img.shields.io/badge/Dataset-Synthetic-blue)
![Scenarios](https://img.shields.io/badge/Scenarios-1000-green)
![Application](https://img.shields.io/badge/Application-Artificial%20Intelligence-purple)

## I. Introduction

Artificial intelligence applications in electrical power systems require representative datasets covering diverse operating conditions.

Access to real-world utility-level electrical network measurements is often limited.

This experiment develops a reproducible framework for generating synthetic electrical operating scenarios using the IEEE 14-bus benchmark and Newton-Raphson power flow analysis.

The generated dataset establishes a foundation for supervised machine learning, graph learning and physics-informed artificial intelligence.

## II. Objectives

- Generate diverse electrical loading conditions.
- Execute power flow analysis for each scenario.
- Extract bus-level electrical parameters.
- Record numerical convergence status.
- Analyse statistical properties of the generated data.
- Investigate relationships between electrical demand and bus voltage.
- Develop an AI-ready dataset.

## III. Dataset Provenance

| Parameter | Description |
|---|---|
| Base network | IEEE 14-Bus System |
| Benchmark source | Pandapower case14() |
| Dataset type | Synthetic simulation data |
| Planned scenarios | 1,000 |
| Load variation | 70% to 130% |
| Sampling distribution | Uniform |
| Random seed | 42 |
| Power flow solver | Newton-Raphson |
| Network topology | Fixed |
| Generator settings | Fixed |
| Reactive power limits | Not enforced |

Benchmark reference:

[MATPOWER IEEE 14-Bus Test Case](https://github.com/MATPOWER/matpower/blob/master/data/case14.m)

The generated dataset does not represent actual utility measurements.

## IV. Mathematical Formulation

### Active Power Demand Variation

$$
P_{L,i}^{(s)}=\alpha_i^{(s)}P_{L,i}^{base}
$$

### Reactive Power Demand Variation

$$
Q_{L,i}^{(s)}=\alpha_i^{(s)}Q_{L,i}^{base}
$$

where:

- i represents a load.
- s represents an operating scenario.
- alpha represents the load scaling factor.

$$
\alpha_i^{(s)}\sim U(0.70,1.30)
$$

The same scaling factor is applied to active and reactive power demand to preserve the original load power factor.

### Input Feature Vector

$$
X^{(s)}=
[P_{L,1},...,P_{L,14},Q_{L,1},...,Q_{L,14}]
$$

### Output Target Vector

$$
Y^{(s)}=
[|V_1|,...,|V_{14}|,\theta_1,...,\theta_{14},P_{loss}]
$$

### Convergence Rate

$$
CR=\frac{N_{converged}}{N_{total}}\times100
$$

## V. Computational Methodology

```mermaid
flowchart TD
    A[IEEE 14-Bus Benchmark] --> B[Store Base Load Parameters]
    B --> C[Generate Random Load Factors]
    C --> D[Modify Active and Reactive Demand]
    D --> E[Newton-Raphson Power Flow]
    E --> F{Solver Converged?}
    F -->|Yes| G[Extract Voltage Angle and Losses]
    F -->|No| H[Record Non-Convergence]
    G --> I[Store Scenario]
    H --> I
    I --> J{All Scenarios Generated?}
    J -->|No| C
    J -->|Yes| K[Statistical Analysis]
    K --> L[Dataset Quality Assessment]
    L --> M[Export AI-Ready Dataset]
    M --> N[Future Machine Learning Models]
```

## VI. Dataset Structure

### Input Features

| Feature | Description | Unit |
|---|---|---|
| P_Load_Bus_1 to P_Load_Bus_14 | Bus active power demand | MW |
| Q_Load_Bus_1 to Q_Load_Bus_14 | Bus reactive power demand | MVAr |
| Total_Load_MW | Total active power demand | MW |
| Total_Load_MVAr | Total reactive power demand | MVAr |

### Output Targets

| Feature | Description | Unit |
|---|---|---|
| Voltage_Bus_1 to Voltage_Bus_14 | Bus voltage magnitude | p.u. |
| Angle_Bus_1 to Angle_Bus_14 | Bus voltage phase angle | Degree |
| Total_Loss_MW | Total branch active power losses | MW |
| Min_Voltage | Minimum bus voltage | p.u. |
| Max_Voltage | Maximum bus voltage | p.u. |

### Metadata

| Feature | Description |
|---|---|
| Scenario_ID | Unique scenario identifier |
| Converged | Numerical convergence status |

Scenario identifiers and simulation-derived outputs should not be used as input features for voltage prediction.

## VII. Results and Visualization

### A. Electrical Demand Distribution

![Load Distribution](results/PIL-003/Load_Distribution.png)

The distribution illustrates the variation in total active power demand across simulated operating conditions.

### B. Bus Voltage Distribution

![Voltage Distribution](results/PIL-003/Voltage_Distribution.png)

The boxplots illustrate voltage variability across the electrical network.

### C. Load-Voltage Relationship

![Load Voltage Relationship](results/PIL-003/Load_vs_Voltage.png)

This visualization investigates the relationship between total active power demand and Bus 14 voltage magnitude.

### D. Feature Correlation Analysis

![Correlation Heatmap](results/PIL-003/Correlation_Heatmap.png)

Correlation analysis investigates statistical relationships between electrical variables.

Correlation does not establish causation.

### E. Dataset Performance Summary

| Metric | Result |
|---|---|
| Requested operating scenarios | 1,000 |
| Successfully converged scenarios | See generated summary |
| Non-converged scenarios | See generated summary |
| Convergence rate | See generated summary |
| Number of dataset columns | See generated summary |

[View Dataset Summary](results/PIL-003/Dataset_Summary.csv)

## VIII. Download Generated Datasets

| Dataset | Description |
|---|---|
| [Complete Dataset](results/PIL-003/IEEE14_All_Scenarios.csv) | All generated scenarios |
| [AI-Ready Dataset](results/PIL-003/IEEE14_AI_Dataset.csv) | Numerically converged scenarios |
| [Non-Converged Scenarios](results/PIL-003/Non_Converged_Scenarios.csv) | Unsuccessful numerical solutions |
| [Statistical Analysis](results/PIL-003/Statistical_Analysis.csv) | Descriptive statistics |
| [Correlation Matrix](results/PIL-003/Correlation_Matrix.csv) | Feature correlations |
| [Missing Value Analysis](results/PIL-003/Missing_Value_Analysis.csv) | Dataset quality information |
| [Dataset Metadata](results/PIL-003/Dataset_Metadata.json) | Reproducibility configuration |

## IX. Reproduce the Experiment

```bash
pip install pandapower numpy pandas matplotlib seaborn jupyter
```

```bash
jupyter notebook PIL-003.ipynb
```

Execute all cells sequentially.

The number of scenarios and load variation range can be modified using:

```python
N_SCENARIOS = 1000
MIN_LOAD_FACTOR = 0.70
MAX_LOAD_FACTOR = 1.30
```

## X. Future Machine Learning Applications

The generated dataset will support:

| Algorithm | Proposed Application |
|---|---|
| Linear Regression | Baseline voltage estimation |
| Random Forest | Nonlinear voltage prediction |
| XGBoost | Accurate voltage and loss estimation |
| Artificial Neural Networks | Multi-output regression |
| Graph Neural Networks | Topology-aware voltage prediction |
| Physics-Informed Neural Networks | Physics-constrained estimation |
| SHAP | Explainable voltage prediction |

These models are proposed future experiments and are not implemented here.

## XI. Proposed Evaluation Metrics

Future AI models will be evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Coefficient of Determination (R²)
- Power flow consistency
- Computational execution time
- Generalization to unseen operating conditions

## XII. Limitations

- The dataset is synthetic rather than measured.
- Network topology remains fixed.
- Generator operating settings remain fixed.
- Load variation follows a simplified uniform distribution.
- Temporal and spatial demand correlations are not explicitly modelled.
- Generator reactive power limits are not enforced.
- Numerical convergence does not guarantee operational feasibility.
- Performance on this dataset does not establish real-world generalization.

## XIII. Next Experiment

PIL-004: AI-Based Bus Voltage Prediction

The generated dataset will be used to develop and compare conventional machine learning models for estimating electrical bus voltages.

## XIV. References

1. MATPOWER IEEE 14-Bus Test Case.
2. Pandapower Documentation: https://pandapower.readthedocs.io/
3. Scikit-learn Documentation: https://scikit-learn.org/

---

**Power Intelligence Lab**

Initiator and Research Lead: Dr. Rajesh Kumar

*Where Power Meets Intelligence.*

