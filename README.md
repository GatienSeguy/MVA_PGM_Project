# Markov Chain Sampling Methods for Dirichlet Process Mixture Models

**Gatien Séguy, Sofiane Boucherba** · MVA, *Probabilistic Graphical Models and Deep Generative Models* (2026)

Project on R. M. Neal, *Markov Chain Sampling Methods for Dirichlet Process Mixture Models*, JCGS 2000.

## Overview

We implement Neal's samplers from scratch (NumPy only): Algorithms 2, 4, 5, 6, 7 and 8, plus the naive Monte Carlo approximation discussed in Section 4 of the paper. We study three questions: are the samplers exact, which one mixes best, and how should the number *m* of auxiliary parameters in Algorithm 8 be chosen?

## Experiments

1. **Benchmark of the paper.** Reproduction of Table 1 on Neal's 9-point dataset, with 5 seeds. Values are close to the paper and lead to the same main conclusions.
2. **Comparison with the exact posterior.** With n = 9, all 21,147 partitions can be enumerated to get the exact P(k | y). All samplers match it, while the naive approximation is biased (E[k | y] = 3.16 instead of 4.47 for m = 1).
3. **Non-conjugate model.** 120 simulated points, unknown mean and variance in each cluster. Algorithm 8 with m = 1 gives the most effective samples of k; a larger m costs more without improving mixing.

## Repository

```
├── PGM_Neal2000_DPMM_samplers.ipynb   # code, figures and comments
├── poster.pdf                         # project poster
└── figures/                           # created when running the notebook
```

## Usage

```bash
pip install numpy matplotlib jupyter
jupyter notebook PGM_Neal2000_DPMM_samplers.ipynb
```

The whole notebook runs in about 3 minutes on a laptop.

## Reference

Radford M. Neal. Markov chain sampling methods for Dirichlet process mixture models. *Journal of Computational and Graphical Statistics*, 9(2):249–265, 2000.
