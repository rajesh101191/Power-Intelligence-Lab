# M01 | Computational Power Systems

> Power Intelligence Lab — Research Module 01

![Module](https://img.shields.io/badge/Module-M01-blue)
![Experiments](https://img.shields.io/badge/Experiments-03-green)
![Framework](https://img.shields.io/badge/Framework-Pandapower-red)

## Overview

Computational Power Systems establishes the physical, mathematical and numerical foundation of Power Intelligence Lab.

This module develops reproducible electrical network models, numerical power flow analysis and synthetic operating scenario datasets for subsequent artificial intelligence research.

## Experimental Index

| ID | Experiment | Status |
|---|---|---|
| PIL-001 | [IEEE 14-Bus Network Modelling](PIL-001.ipynb) | Validation |
| PIL-002 | [Newton-Raphson Power Flow](PIL-002.ipynb) | Validation |
| PIL-003 | [Operating Scenario Generation](PIL-003.ipynb) | Validation |

## Research Workflow

```mermaid
flowchart TD
    A[Physical Power System] --> B[PIL-001: Network Modelling]
    B --> C[PIL-002: Numerical Power Flow]
    C --> D[PIL-003: Dataset Generation]
    D --> E[Machine Learning]
    D --> F[Graph Neural Networks]
    D --> G[Physics-Informed AI]
    E --> H[Intelligent Energy Systems]
    F --> H
    G --> H
```

## Experimental Outputs

| Experiment | Generated Outputs |
|---|---|
| PIL-001 | [Network Models and Graph Analysis](results/PIL-001/) |
| PIL-002 | [Power Flow and Electrical Results](results/PIL-002/) |
| PIL-003 | [AI-Ready Dataset and Statistical Analysis](results/PIL-003/) |

## Technology Stack

- Python
- Pandapower
- NumPy
- Pandas
- NetworkX
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Installation

```bash
pip install pandapower numpy pandas matplotlib networkx scipy seaborn jupyter
```

## Execution Sequence

1. PIL-001.ipynb
2. PIL-002.ipynb
3. PIL-003.ipynb

Each notebook can be executed independently.

## Research Significance

The module connects conventional electrical engineering with modern artificial intelligence by establishing:

- Computational network models
- Graph-based network representations
- Numerical reference solutions
- Reproducible synthetic datasets
- Electrical performance metrics

## Upcoming Research

- AI-Based Bus Voltage Prediction
- Explainable Power System Intelligence
- Graph Neural Network-Based Power Flow
- Physics-Informed Power System Learning

## Research Lead

Dr. Rajesh Kumar  
Ph.D. in Electrical Engineering

---

**POWER INTELLIGENCE LAB**

MODEL • LEARN • EXPLAIN • OPTIMIZE

*Intelligent Energy. Sustainable Future.*

