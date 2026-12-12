<h1 align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/areenberg/phph/main/images/phph_logo_dark.png">
  <img src="https://raw.githubusercontent.com/areenberg/phph/main/images/phph_logo.png" alt="PhPh logo" width="280">
</picture>
</h1>

<p align="center">
<a href="https://pypi.org/project/phph/"><img src="https://img.shields.io/pypi/v/phph?logo=pypi&logoColor=white" alt="PyPI"></a>
<a href="https://pypi.org/project/phph/"><img src="https://img.shields.io/pypi/pyversions/phph?logo=python&logoColor=white" alt="Python"></a>
<a href="https://github.com/areenberg/phph/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License"></a>
</p>

PhPh (`phph`) is a Python package for evaluating PH/PH/c queueing systems, i.e. multi-server queues where both the inter-arrival times and the service times follow phase-type (PH) distributions. This wiki includes the documentation of PhPh, including installation instructions and requirements.

# Overview

* Evaluate multi-server queues with any phase-type inter-arrival and service time distribution, by solving the queue as a quasi-birth-death (QBD) process (Neuts, 1981; Latouche & Ramaswami, 1999).
* Derive Neuts' matrix R by logarithmic reduction (Latouche & Ramaswami, 1993) or successive substitution (Stewart, 2009), and the boundary probabilities through the level-dependent matrices R<sub>k</sub> (Baumann & Sandmann, 2010), Gaussian elimination or the power method.
* Compute the waiting time distribution with Asmussen's method, which gives the waiting time as a phase-type distribution (Asmussen & O'Cinneide, 1998; Asmussen & Møller, 2001), or with the uniformization series of Ramaswami and Lucantoni (1985).
* Compute the mean, variance, higher moments and moment generating function of the waiting time.
* Compute the mean queue length, occupancy and response time, and the probability of waiting, of an empty system and of *k* customers in the system.
* View every metric as observed by *actual* arriving customers or by *virtual* Poisson arrivals, i.e. as a time average.
* Get the waiting time distribution as a phase-type distribution, ready for further use in [PhaseDist](https://github.com/areenberg/phasedist).
* Get the distribution of the states within each level of the QBD process.

The `model` class and all its methods are documented on the page [Model](https://github.com/areenberg/phph/wiki/2-Model).

# How to install

Install from PyPI with:

```
pip install phph
```

## Dependencies

PhPh depends on the following packages which will be automatically installed upon installation of PhPh using `pip`.

* NumPy
* SciPy
* PhaseDist

# Requirements

* Python: 3.10 or later.
* Operating system: OS independent. Every release is tested on Linux, macOS, and Windows.
* Compiler: Not needed. PhPh is written in pure Python.

# References

Asmussen, S., & Møller, J. R. (2001). Calculation of the steady state waiting time distribution in GI/PH/c and MAP/PH/c queues. *Queueing Systems*, 37, 9-29. https://doi.org/10.1023/A:1011083915877

Asmussen, S., & O'Cinneide, C. A. (1998). Representations for matrix-geometric and matrix-exponential steady-state distributions with applications to many-server queues. *Stochastic Models*, 14(1-2), 369-387. https://doi.org/10.1080/15326349808807477

Baumann, H., & Sandmann, W. (2010). Numerical solution of level dependent quasi-birth-and-death processes. *Procedia Computer Science*, 1(1), 1561-1569.

Latouche, G., & Ramaswami, V. (1993). A logarithmic reduction algorithm for quasi-birth-death processes. *Journal of Applied Probability*, 30(3), 650-674. https://doi.org/10.1017/S0021900200044387

Latouche, G., & Ramaswami, V. (1999). *Introduction to Matrix Analytic Methods in Stochastic Modeling*. SIAM.

Neuts, M. F. (1981). *Matrix-Geometric Solutions in Stochastic Models: An Algorithmic Approach*. Johns Hopkins University Press.

Ramaswami, V., & Lucantoni, D. M. (1985). Algorithms for the multi-server queue with phase type service. *Stochastic Models*, 1(3), 393-417. https://doi.org/10.1080/15326348508807020

Stewart, W. J. (2009). *Probability, Markov Chains, Queues, and Simulation*. Princeton University Press.
