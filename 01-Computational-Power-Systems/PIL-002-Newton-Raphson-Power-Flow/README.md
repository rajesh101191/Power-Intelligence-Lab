# PIL-002 | Newton-Raphson Power Flow Analysis

> Power Intelligence Lab (PIL)  
> Module M01 — Computational Power Systems  
> MODEL • LEARN • EXPLAIN • OPTIMIZE

![Status](https://img.shields.io/badge/Status-Validation-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Algorithm](https://img.shields.io/badge/Algorithm-Newton%20Raphson-red)
![Framework](https://img.shields.io/badge/Framework-Pandapower-green)

## I. Introduction

Power flow analysis is fundamental to the planning, operation and control of electrical power systems.

This experiment investigates the steady-state operating conditions of the IEEE 14-bus system using Pandapower's Newton-Raphson power flow solver.

The results establish a conventional numerical baseline for future AI-based power flow estimation.

## II. Objectives

- Execute Newton-Raphson power flow analysis.
- Determine bus voltage magnitudes and phase angles.
- Calculate transmission line and transformer losses.
- Investigate active and reactive power requirements.
- Verify active power balance.
- Extract the bus admittance matrix.
- Establish a numerical baseline for future AI models.

## III. Benchmark Dataset

The IEEE 14-bus network is obtained using:

```python
import pandapower.networks as pn

net = pn.case14()
```

Reference:

[MATPOWER IEEE 14-Bus Benchmark](https://github.com/MATPOWER/matpower/blob/master/data/case14.m)

The experiment uses benchmark electrical parameters and computationally derived results.

## IV. Mathematical Formulation

### Bus Admittance Equation

$$
I_{\text{bus}}=Y_{\text{bus}}V_{\text{bus}}
$$

### Active Power Equation

$$
P_i=\sum_{j=1}^{N}|V_i||V_j|
[G_{ij}\cos\theta_{ij}+B_{ij}\sin\theta_{ij}]
$$

### Reactive Power Equation

$$
Q_i=\sum_{j=1}^{N}|V_i||V_j|
[G_{ij}\sin\theta_{ij}-B_{ij}\cos\theta_{ij}]
$$

### Power Mismatch

$$
\Delta P_i=P_i^{specified}-P_i^{calculated}
$$

$$
\Delta Q_i=Q_i^{specified}-Q_i^{calculated}
$$

### Newton-Raphson Formulation

$$
\begin{bmatrix}
\Delta P\\
\Delta Q
\end{bmatrix}
=
\begin{bmatrix}
J_1 & J_2\\
J_3 & J_4
\end{bmatrix}
\begin{bmatrix}
\Delta\theta\\
\Delta |V|
\end{bmatrix}
$$

The state variables are updated iteratively until the power mismatch satisfies the specified convergence tolerance.

### Active Power Balance

$$
P_{generation}=P_{load}+P_{shunt}+P_{loss}
$$

## V. Solver Configuration

| Parameter | Setting |
|---|---|
| Algorithm | Newton-Raphson |
| Initialization | Flat start |
| Maximum iterations | 30 |
| Convergence tolerance | 10^-8 MVA |
| Voltage angle calculation | Enabled |
| Generator reactive power limits | Not enforced |

## VI. Computational Methodology

```mermaid
flowchart TD
    A[IEEE 14-Bus Network] --> B[Initialize Voltage and Angle]
    B --> C[Calculate Power Mismatch]
    C --> D{Convergence Achieved?}
    D -->|No| E[Calculate Jacobian]
    E --> F[Update Voltage and Angle]
    F --> C
    D -->|Yes| G[Extract Bus Results]
    G --> H[Calculate Power Losses]
    G --> I[Extract Ybus Matrix]
    H --> J[Export Numerical Results]
    I --> J
    J --> K[Baseline for AI Models]
```

## VII. Results and Visualization

### A. Bus Voltage Magnitude

![Voltage Profile](results/PIL-002/Voltage_Profile.png)

The voltage profile illustrates the steady-state voltage magnitude at each electrical bus.

### B. Bus Voltage Phase Angle

![Voltage Angle](results/PIL-002/Voltage_Angle.png)

Voltage phase angles provide information about the steady-state operating conditions and active power transfer.

### C. Bus Admittance Matrix

![Ybus Heatmap](results/PIL-002/Ybus_Heatmap.png)

The admittance matrix represents the electrical coupling between network buses.

### D. Performance Summary

The following parameters are calculated during notebook execution.

| Performance Metric | Result |
|---|---|
| Solver convergence | See generated summary |
| Total active power demand | See generated summary |
| Total active power generation | See generated summary |
| Transmission line losses | See generated summary |
| Transformer losses | See generated summary |
| Minimum bus voltage | See generated summary |
| Maximum bus voltage | See generated summary |
| Active power balance error | See generated summary |

[View Numerical Performance Summary](results/PIL-002/Power_Flow_Summary.csv)

## VIII. Generated Files

| File | Description |
|---|---|
| Power_Flow_Results.csv | Bus-level electrical results |
| Line_Results.csv | Transmission line results |
| Transformer_Results.csv | Transformer results |
| Generator_Results.csv | Generator outputs |
| External_Grid_Results.csv | Slack source outputs |
| Load_Results.csv | Electrical demand results |
| Shunt_Results.csv | Shunt results |
| Ybus_Real.csv | Conductance matrix |
| Ybus_Imaginary.csv | Susceptance matrix |
| Ybus_Magnitude.csv | Admittance magnitude |
| Ybus_Phase_Angle.csv | Admittance phase angles |
| Power_Flow_Summary.csv | Numerical performance summary |
| IEEE14_Solved_Network.json | Solved network model |

[View all generated results](results/PIL-002/)

## IX. Reproduce the Experiment

```bash
pip install pandapower numpy pandas matplotlib seaborn jupyter
```

```bash
jupyter notebook PIL-002.ipynb
```

Execute all notebook cells sequentially.

## X. Engineering Significance

Power flow analysis supports:

- Steady-state voltage assessment
- Transmission loss estimation
- Network operating condition analysis
- Reactive power planning
- Electrical power balance verification

## XI. Future AI Integration

The numerical results will serve as a reference for:

- Machine learning-based voltage estimation
- AI-based power flow prediction
- Graph Neural Network-based power flow
- Physics-Informed Neural Networks
- Intelligent power system optimization

Future AI models will be evaluated against conventional numerical power flow solutions.

## XII. Limitations

- Pandapower's built-in Newton-Raphson solver is used.
- A custom Newton-Raphson solver is not implemented.
- Generator reactive power limits are not enforced.
- Dynamic and transient conditions are not considered.
- Numerical convergence does not establish operational security.
- Voltage thresholds in the plots are illustrative.
- Ybus follows the solver's internal bus ordering.

## XIII. References

1. J. J. Grainger and W. D. Stevenson, Power System Analysis.
2. MATPOWER IEEE 14-Bus Test Case.
3. Pandapower Documentation: https://pandapower.readthedocs.io/

---

**Power Intelligence Lab**

Initiator and Research Lead: Dr. Rajesh Kumar

*Where Power Meets Intelligence.*

