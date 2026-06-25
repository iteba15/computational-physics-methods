# Computational Physics & Numerical Methods

From-scratch numerical methods and computational-physics exercises, implemented in Jupyter notebooks with numpy, scipy, matplotlib, sympy, and pandas.

## Notebooks

| Notebook | What it covers | Open in Colab |
| --- | --- | --- |
| `Euler_Update_rule.ipynb` | Core methods toolkit: forward and backward Euler, RK2 (Heun) and RK4 written out by hand, Romberg integration, 2-point Gauss–Legendre quadrature, a fixed-point relaxation root-finder, and a multivariable Newton solver with hand-coded Jacobian inverse. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/Euler_Update_rule.ipynb) |
| `Verlet_Method.ipynb` | Velocity-Verlet integration applied to an N-body gravitational simulation, comparing rotation curves with and without a dark-matter halo against the theoretical Newtonian curve. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/Verlet_Method.ipynb) |
| `leap_frog.ipynb` | Leapfrog integration of the harmonic oscillator, compared step by step against the Euler method and the exact analytic solution. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/leap_frog.ipynb) |
| `diffraction_limit_telescope.ipynb` | Bessel functions J0, J1, J2 built from Simpson's rule on their integral definition, then the Airy diffraction pattern intensity using the J1 result. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/diffraction_limit_telescope.ipynb) |
| `Gravitational_Acceleration_Measurment.ipynb` | A real pendulum measurement of g with full error propagation: period and T² uncertainties, then weighted least squares, ordinary least squares, numpy polyfit, and manual normal equations, each giving g = 4π²/slope. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/Gravitational_Acceleration_Measurment.ipynb) |
| `Quantum Annealing Simulation for Hyperparameter Tuning.ipynb` | Simulated annealing on the Rosenbrock function as a stand-in for quantum annealing, plus a quantum-inspired vs classical genetic-algorithm comparison for hyperparameter selection. | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iteba15/computational-physics-methods/blob/main/Quantum%20Annealing%20Simulation%20for%20Hyperparameter%20Tuning.ipynb) |

## Overview

This repository collects numerical methods and physics exercises written from scratch rather than pulled from black-box library calls. The integrators, quadrature rules, and root-finders are implemented explicitly so each step is visible, and they are then applied to physical problems: orbital and N-body dynamics, the diffraction limit of a telescope, a pendulum measurement of gravitational acceleration, and metaheuristic optimisation.

## What it covers

- ODE integrators: forward and backward Euler, RK2 (Heun), RK4, velocity-Verlet, and leapfrog, including energy and accuracy comparisons against exact solutions.
- Quadrature: Simpson's rule, Romberg integration, and 2-point Gauss–Legendre.
- Root-finding: a fixed-point relaxation iteration and a multivariable Newton method with a hand-coded 2x2 Jacobian inverse.
- Special functions and optics: Bessel functions J0, J1, J2 from their integral definitions, and the Airy diffraction pattern for a telescope.
- N-body and gravitational dynamics: velocity-Verlet integration of stars with and without a dark-matter halo, plus rotation-curve analysis.
- Experimental measurement: a pendulum measurement of g with error propagation and several regression methods.
- Optimisation: simulated annealing on the Rosenbrock function, and a quantum-inspired vs classical genetic-algorithm comparison.

## Highlights

![N-body rotation, dark matter comparison](assets/Verlet_Method_fig21.png)

Velocity-Verlet N-body simulation comparing stellar orbits without and with a dark-matter halo, coloured by velocity (from `Verlet_Method.ipynb`).

![Airy diffraction pattern](assets/diffraction_limit_telescope_fig02.png)

Airy diffraction pattern intensity at 500 nm, built from the J1 Bessel function (from `diffraction_limit_telescope.ipynb`).

![Pendulum measurement of g](assets/Gravitational_Acceleration_Mea_fig05.png)

Pendulum measurement of g: T² against string length with four regression methods, residuals, recovered g values, and percentage error from the standard value (from `Gravitational_Acceleration_Measurment.ipynb`).

![Simulated annealing convergence](assets/Quantum_Annealing_Simulation_f_fig01.png)

Convergence of simulated annealing on the Rosenbrock objective over iterations (from `Quantum Annealing Simulation for Hyperparameter Tuning.ipynb`).

## How to run

Open any notebook directly in Google Colab using the badges in the table above. No local setup is needed in that case.

To run locally:

```bash
git clone https://github.com/iteba15/computational-physics-methods.git
cd computational-physics-methods
pip install -r requirements.txt
```

Then open any notebook in Jupyter or VS Code and run the cells in order.

## Tech stack

- Python with Jupyter notebooks
- numpy for array math
- scipy for special functions (Bessel J1) and statistics (linregress)
- matplotlib for plotting and animation
- pandas for tabulating the pendulum measurements
- sympy is imported in the pendulum notebook but not central to the analysis

## Data

The pendulum notebook collects a small set of timing and length measurements (a few rows per location) and writes intermediate CSV tables locally when run. Those measurements are small and are entered or recorded within the notebook rather than shipped as separate datasets. No large data files are committed to this repository.

## Status & limitations

These are teaching and portfolio notebooks. The goal is to show the methods from scratch and apply them to concrete physics problems, not to provide a production library. Some implementations are deliberately simple (for example, fixed step sizes, 2-point Gauss–Legendre, and a 2x2 Newton solver), and the "quantum annealing" notebook uses classical simulated annealing and a quantum-inspired genetic algorithm rather than real quantum hardware.

## Author

**Allan Kiplagat Iteba**, final-year BSc Astrophysics & Space Science, University of Nairobi (UoN).

- GitHub: [@iteba15](https://github.com/iteba15)
- LinkedIn: Allan Kiplagat Iteba *(link to be added)*
- ResearchGate: Allan Kiplagat Iteba *(link to be added)*

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Allan Kiplagat Iteba.
