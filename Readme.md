
# Neural Augmented Lagrangian Method for Approximating Viscosity Solution of the Eikonal Equation

**Authors:** Eunsuh Kim, Dongjun Lee, Heechang Kim, Jooyoung Han, Minseok Choi

This repository will host the official implementation of the paper:

> **Neural Augmented Lagrangian Method for Approximating Viscosity Solution of the Eikonal Equation**

The code and configuration files will be released **upon publication**.

---

## What will be included

- **Training code** for the proposed ALM-based PINN/INR framework  
  - alternating primal–dual optimization  
  - inequality constraints (gradient-norm and Soner boundary constraints)

- **Experiment configuration files**
  - network architecture and activations  
  - loss weights and ALM parameters  
  - sampling strategy and random seeds  
  - evaluation-grid and metric settings

- **Baselines used in the paper**
  - representative PINN-style / variational baselines (as used in the manuscript)
  - classical numerical baselines (as used in the manuscript)

- **Evaluation and plotting utilities**
  - scripts to compute reported error metrics
  - scripts to reproduce figures and tables from saved checkpoints/logs

- **Reproducibility assets**
  - environment specification (Python + package versions)
  - machine notes for timing measurements (CPU/GPU model)
  - example commands to reproduce the main results

---

## Status

**Release pending publication.**  
A public release link and tagged version will appear here once the paper is published.

---

## Citation

A BibTeX entry will be provided upon release.

---

## Contact

For questions related to the implementation or reproducibility, please open an issue after the repository is released.
```
