# PIL-001 | IEEE 14-Bus Power System Modelling and Network Visualization

> Power Intelligence Lab (PIL)  
> Module M01 — Computational Power Systems  
> MODEL • LEARN • EXPLAIN • OPTIMIZE

![Status](https://img.shields.io/badge/Status-Validation-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Domain](https://img.shields.io/badge/Domain-Power%20Systems-green)
![Framework](https://img.shields.io/badge/Framework-Pandapower-red)

## I. Introduction

Modern electrical power systems consist of interconnected buses, transmission lines, transformers, generators and loads.

Representing these systems computationally enables electrical network analysis, intelligent monitoring, graph-based learning and data-driven decision-making.

This experiment establishes the computational foundation for subsequent Power Intelligence Lab experiments using the standard IEEE 14-bus benchmark system.

## II. Objectives

- Develop a computational model of the IEEE 14-bus system.
- Investigate electrical network parameters.
- Identify Slack, PV and PQ buses.
- Represent the electrical network using graph theory.
- Construct the network adjacency matrix.
- Evaluate graph centrality measures.
- Export structured data for future AI applications.

## III. Dataset and Benchmark

The IEEE 14-bus benchmark is loaded using:

```python
import pandapower.networks as pn

net = pn.case14()
```

No external CSV download is required.

### Benchmark Configuration

| Parameter | Value |
|---|---:|
| Electrical buses | 14 |
| Transmission lines | 15 |
| Transformers | 5 |
| Total branches | 20 |
| Loads | 11 |
| PV buses | 4 |
| Slack buses | 1 |
| PQ buses | 9 |
| Base power | 100 MVA |

### Dataset References

- [MATPOWER IEEE 14-Bus Case](https://github.com/MATPOWER/matpower/blob/master/data/case14.m)
- [Pandapower Test Networks](https://pandapower.readthedocs.io/en/latest/networks/power_system_test_cases.html)
- [University of Washington Test Case Archive](https://labs.ece.uw.edu/pstca/)

The network parameters originate from a standard benchmark rather than actual utility measurements.

## IV. Mathematical Formulation

### Graph Representation

The electrical network is represented as:

$$
\mathcal{G}=(\mathcal{V},\mathcal{E})
$$

where:

- V represents electrical buses.
- E represents transmission lines and transformers.

### Adjacency Matrix

$$
A_{ij}=
\begin{cases}
1, & \text{if buses i and j are connected}\\
0, & \text{otherwise}
\end{cases}
$$

### Degree Centrality

$$
C_D(i)=\frac{d_i}{N-1}
$$

### Betweenness Centrality

$$
C_B(i)=\sum_{s<t;\ s,t\ne i}
\frac{\sigma_{st}(i)}{\sigma_{st}}
$$

### Closeness Centrality

$$
C_C(i)=\frac{N-1}{\sum_{j\ne i}d(i,j)}
$$

These metrics quantify the structural importance of buses within the electrical network.

## V. Computational Methodology

```mermaid
flowchart TD
    A[IEEE 14-Bus Benchmark] --> B[Electrical Network Modelling]
    B --> C[Bus Classification]
    B --> D[Graph Construction]
    D --> E[Network Visualization]
    D --> F[Adjacency Matrix]
    D --> G[Centrality Analysis]
    E --> H[Structured Results]
    F --> H
    G --> H
    H --> I[Future Graph-Based AI]
```

## VI. Results and Visualization

### A. Electrical Network Topology

![IEEE 14-Bus Topology](results/PIL-001/IEEE14_Topology.png)

The topology illustrates the connectivity between Slack, PV and PQ buses.

### B. Network Adjacency Matrix

![Adjacency Matrix](results/PIL-001/Adjacency_Matrix.png)

The adjacency matrix captures the structural connectivity of the electrical network.

### C. Graph Centrality Analysis

![Centrality Analysis](results/PIL-001/Centrality_Analysis.png)

Centrality analysis identifies structurally influential buses. Electrical criticality requires additional power flow and contingency studies.

## VII. Generated Files

| File | Description |
|---|---|
| Bus_Data.csv | Bus parameters and classification |
| Line_Data.csv | Transmission line parameters |
| Transformer_Data.csv | Transformer parameters |
| Load_Data.csv | Electrical demand |
| Generator_Data.csv | Generator parameters |
| External_Grid_Data.csv | Slack source parameters |
| Shunt_Data.csv | Shunt parameters |
| Adjacency_Matrix.csv | Network connectivity |
| Centrality_Analysis.csv | Graph centrality metrics |
| Network_Summary.csv | Network configuration |
| IEEE14_Graph.graphml | Graph representation |
| IEEE14_Network.json | Complete network model |

[View all generated results](results/PIL-001/)

## VIII. Reproduce the Experiment

Install the required libraries:

```bash
pip install pandapower numpy pandas matplotlib networkx scipy seaborn jupyter
```

Open the notebook:

```bash
jupyter notebook PIL-001.ipynb
```

Execute all cells sequentially.

## IX. Engineering Significance

The experiment provides a structured computational representation of an interconnected electrical network.

Potential applications include:

- Network monitoring
- Structural vulnerability assessment
- Electrical network visualization
- Contingency analysis
- Graph-based power system modelling

## X. Future AI Integration

This experiment establishes the foundation for:

- Graph Neural Networks
- Graph Attention Networks
- Graph-based voltage prediction
- Intelligent fault localization
- Physics-informed graph learning

These AI applications are planned extensions and are not implemented in this experiment.

## XI. Limitations

- The benchmark represents a relatively small electrical network.
- Graph centrality does not directly quantify electrical security.
- Dynamic behaviour is not considered.
- Renewable energy variability is not explicitly modelled.

## XII. References

1. MATPOWER IEEE 14-Bus Test Case.
2. L. Thurner et al., "pandapower — An Open-Source Python Tool for Convenient Modeling, Analysis, and Optimization of Electric Power Systems," IEEE Transactions on Power Systems, 2018.
3. NetworkX Documentation: https://networkx.org/documentation/stable/

---

**Power Intelligence Lab**

Initiator and Research Lead: Dr. Rajesh Kumar

*Where Power Meets Intelligence.*

