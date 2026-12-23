# PINN-SWE Hyperparameter Optimization

This repository contains Physics-Informed Neural Network (PINN) experiments for the Shallow Water Equations (SWE). The project focuses on comparing baseline PINN training with hyperparameter optimization methods such as Bayesian Optimization (BO) and BOHB across several shallow-water flow scenarios.

## Overview

The notebooks in `sourcecode/` model two primary variables:

- `h`: water depth.
- `u`: flow velocity.

The experiments consider three benchmark problems for Boussinesq-type shallow water flow:

- Wet-wet dam break.
- Wet-dry dam break.
- Undular bore.

These benchmark scenarios are adapted from the Boussinesq-type equation test cases discussed in Magdalena et al. (2024).

> Magdalena, I., Haloho, D. N., & Adityawan, M. B. (2024). *Numerical approaches for Boussinesq type equations with its application in Kampar River, Indonesia*. **Mathematics and Computers in Simulation**, 225, 820–834.

## Citation

If you use this repository, please cite:

```bibtex
@article{Viadinguroho2026,
  author  = {Raden Aurelius Andhika Viadinguroho and Triwanto and Vincent Sie and Bandung Arry Sanjoyo and Chairul Imron and Didik Khusnul Arif},
  title   = {Physics-Informed Neural Network for Boussinesq-type Shallow Water Equation: A Bayesian Hyperparameter Optimization Approach},
  year    = {2026}
}
```
