---
layout: default
title: Research | I-Shan (Minnie) Tsai
---

[Back to home](index.md)
{: .links}

# Research and Experience

Quantum computing, computational chemistry, and the tooling that connects them.
{: .lede}

## Current

### AI and Computational Chemistry

Undergraduate Researcher, Wan-Lu Li's Lab, UC San Diego · Jun 2026 to present
{: .meta}

Computational chemistry studies often need weeks of hands-on setup, job management, and analysis spread across several software packages. I work on making that pipeline autonomous.

- Co-authored [ChemMate](https://doi.org/10.26434/chemrxiv.15006055/v1), an agentic workflow of about 200 expert-protocol skills. It plans and runs a full research pipeline across multiple HPC clusters, from structure preparation through quantum chemistry calculations to analysis.
- Case studies include enantioselectivity in Ni-catalyzed asymmetric alkylation and virtual screening against the SARS-CoV-2 main protease (Mpro).
- Ran a 50,000-candidate virtual screen with a ranking model reaching AUC 0.795 and 16.5x enrichment in the top 1%.
- Now extending the workflow to battery materials, automating machine-learned interatomic potential (MLIP) studies of lithium diffusion in solid electrolytes.

### Quantum Computational Chemistry

Research Assistant, National Center for High-Performance Computing (NCHC), Taiwan · Feb 2026 to present
{: .meta}

I work on hybrid quantum–classical methods for estimating molecular ground-state energies, where a classical generative model proposes quantum circuits.

- Co-authored [GQKAE](https://arxiv.org/abs/2605.04604) (IEEE Quantum Week 2026), a leaner version of the Generative Quantum Eigensolver (GQE). It replaces the large feed-forward layers of the GPT-based generator with quantum-inspired Kolmogorov–Arnold network modules.
- Across six benchmark systems (H4, N2, LiH, C2H6, H2O, and the water dimer), GQKAE matches the accuracy of the GPT-based baseline with about 66% fewer trainable parameters, lower memory use, and faster run times. It also converges better on the strongly correlated N2 and LiH.

### Quantum and AI Engineering

Intern, Vernus AI · Jun 2026 to present
{: .meta}

Choosing conditions for a reaction (catalyst, ligand, base, solvent) is a large combinatorial search. Writing it as a QUBO lets quantum annealers and classical heuristics solve it, but building the QUBO usually takes an expert. I built an agent pipeline that does this step automatically. **Submitted to NVIDIA GTC 2027.**

- The pipeline writes both the structure and the coefficients of a QUBO for a given reaction. Built with NVIDIA NeMo Agent Toolkit.
- Formulated cross-coupling condition selection (including Buchwald–Hartwig amination) with one-hot encoding, solved by simulated annealing.
- On 15 Suzuki substrates, its top-5 shortlist averaged 78.4% best yield, against 61.0% for a substrate-blind baseline.

## Earlier

### Quantum Compilation

Undergraduate Researcher, Yu-Fei Ding's Lab, UC San Diego
{: .meta}

- Built a multi-agent LLM compiler aimed at reducing T-count for fault-tolerant circuits such as Shor's algorithm.
- Found that a classical integer-programming step choosing synthesis protocols and error budgets per block did most of the optimization. The LLM agents mainly added reliability, since Clifford+T baselines were already close to optimal.

### Quantum Portfolio Optimization

Project Lead, Triton Quantitative Trading and Quantum Computing at UCSD · Jan to Jun 2026
{: .meta}

- Led a student team on cardinality-constrained stock selection, writing it as a QUBO and benchmarking QAOA and CVaR-VQE against classical solvers on 57 instances.
- In a walk-forward backtest (25 stocks, 2022 to 2025), QUBO selection reached net Sharpe 0.87, against 0.69 for mean-variance.

### Reaction Mechanisms

Researcher, Mu-Jeng Cheng's Lab, National Cheng Kung University · Apr 2024 to Sep 2025
{: .meta}

- Studied enantioselectivity in Ni-catalyzed radical alkylation with DFT and IRI analysis, and found a new transition state through CREST conformer sampling.
- Mapped charge-dependent [2+2] cycloaddition mechanisms in C60 dimerization.
