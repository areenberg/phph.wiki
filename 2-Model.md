PhPh contains one main class, `model`, which is available upon import of PhPh. The class solves a PH/PH/c queue and evaluates its performance metrics.

# `model`

PH/PH/c queue class that creates a model of a multi-server queue from the phase-type (PH) distribution of the inter-arrival times, the PH distribution of the service times, and the number of servers. The queue is solved as a quasi-birth-death (QBD) process when the object is created, where the level is the number of customers in the system, and the phase holds the phase of the arrival process and the number of busy servers in each service phase (Ramaswami & Lucantoni, 1985). The object supports evaluation of the waiting time distribution and other performance metrics.

Note: Input validation is performed automatically. If validation fails, a `TypeError` or a `ValueError` is raised. A `ValueError` is also raised if the queue is unstable, i.e. if the arrival rate is not below the service rate times the number of servers. A `RuntimeError` is raised if an algorithm does not reach the tolerance.

```python
    model(
        arrivalinitdist: np.array,
        arrivalphgen: np.array,
        serviceinitdist: np.array,
        servicephgen: np.array,
        servers: int,
        eps: float = 1e-9,
        neutsmethod: str = "logred",
        boundarymethod: str = "rk",
    )
```

* `arrivalinitdist (np.array)`: The initial distribution of the inter-arrival time distribution. A list or NumPy array that sums to one. Its length must equal the number of phases.

* `arrivalphgen (np.array)`: The PH generator (sub-intensity matrix) of the inter-arrival time distribution. A square list of lists or NumPy array. Its dimension defines the number of phases.

* `serviceinitdist (np.array)`: The initial distribution of the service time distribution. A list or NumPy array that sums to one. Its length must equal the number of phases.

* `servicephgen (np.array)`: The PH generator (sub-intensity matrix) of the service time distribution. A square list of lists or NumPy array. Its dimension defines the number of phases.

* `servers (int)`: The number of servers. A positive integer.

* `eps (float, default=1e-9)`: The tolerance of the numerical algorithms.

* `neutsmethod (str, default="logred")`: The algorithm deriving Neuts' matrix R. Choose between `"logred"`, the logarithmic reduction algorithm (Latouche & Ramaswami, 1993), and `"stewart"`, successive substitution (Stewart, 2009).

* `boundarymethod (str, default="rk")`: The algorithm deriving the probabilities of the levels below the number of servers. Choose between `"rk"`, the level-dependent matrices R<sub>k</sub> (Baumann & Sandmann, 2010), `"gauss"`, Gaussian elimination of the generator of the boundary levels, and `"power"`, the power method on the generator of the boundary levels (Stewart, 2009).

The alternative algorithms of `neutsmethod` and `boundarymethod` give the same results to within the tolerance `eps`, and can be used to cross-check the results.

## Actual and virtual metrics

Most methods take the argument `type`, which sets who observes the queue.

* `"actual"` (default): The metric as observed by the arriving customers, e.g. the waiting time of an arriving customer.
* `"virtual"`: The metric as observed by Poisson arrivals, i.e. the time average, e.g. the waiting time a customer would have if it arrived at a random point in time.

The two types are equal if the arrivals form a Poisson process.

## Waiting time methods

The methods concerning the waiting time take the argument `method`, which sets the algorithm.

* `"asmussen"`: Asmussen's method, which represents the waiting time as a phase-type distribution (Asmussen & O'Cinneide, 1998; Asmussen & Møller, 2001), building on Sengupta (1989). The phase-type distribution is derived the first time it is needed and then reused. Its parameters are returned by `waitdistparameters`.
* `"ramaswami"`: The uniformization series of Ramaswami and Lucantoni (1985). The coefficients of the series are derived the first time they are needed and then reused.
* `"brute"`: Builds the QBD process observed by the waiting customers and evaluates it by uniformization. It is only available in `waitdist` and is kept mainly for research purposes.

The methods give the same results to within the tolerance `eps`, and can be used to cross-check the results.

## Methods

### `meanwaitingtime`

Returns the mean waiting time, E[W].

```python
meanwaitingtime(type: str = "actual", method: str = "little") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

* `method (str, default="little")`: Choose between `"little"`, `"asmussen"` and `"ramaswami"`. The method `"little"` applies Little's law to the mean queue length, E[W] = E[Q]/λ. Little's law only applies to `"actual"`, so for `"virtual"` the method `"little"` gives the same result as `"asmussen"`.

### `varwaitingtime`

Returns the variance of the waiting time.

```python
varwaitingtime(type: str = "actual", method: str = "asmussen") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

* `method (str, default="asmussen")`: Choose between `"asmussen"` and `"ramaswami"`.

### `waitmoment`

Returns the k'th moment of the waiting time, E[W<sup>k</sup>].

```python
waitmoment(k: int, type: str = "actual", method: str = "asmussen") -> float
```

* `k (int)`: The order of the moment. A whole number of at least 1.

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

* `method (str, default="asmussen")`: Choose between `"asmussen"` and `"ramaswami"`.

### `waitmgf`

Returns the moment generating function of the waiting time, E[exp(sW)], including the probability of not waiting. The moment generating function is finite for `s` below the decay rate of the waiting time distribution. Negative `s` gives the Laplace-Stieltjes transform, E[exp(-uW)] with u = -s.

```python
waitmgf(s: float, type: str = "actual", method: str = "asmussen") -> float
```

* `s (float)`: The argument. Must be below the decay rate of the waiting time distribution.

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

* `method (str, default="asmussen")`: Choose between `"asmussen"` and `"ramaswami"`. The series of `"ramaswami"` converges slowly for `s` close to the decay rate.

### `waitdist`

Returns the probability of waiting longer than `t` time units, P(W>t).

```python
waitdist(t: float, type: str = "actual", method: str = "asmussen") -> float
```

* `t (float)`: The time. A non-negative number.

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

* `method (str, default="asmussen")`: Choose between `"asmussen"`, `"ramaswami"` and `"brute"`.

### `waitdistparameters`

Returns the parameters of the phase-type distribution of the waiting time, derived with Asmussen's method, as the tuple (initial distribution, phase-type generator). The initial distribution is a NumPy array of shape (1, m) and sums to the probability of waiting, P(W>0). The remaining probability is the probability of not waiting.

```python
waitdistparameters(type: str = "actual") -> tuple
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `meanresponse`

Returns the mean response time, i.e. the mean time a customer spends in the system.

```python
meanresponse(type: str = "actual") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `meanqueuelength`

Returns the mean number of customers waiting in the queue, E[Q].

```python
meanqueuelength(type: str = "actual") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `meanoccupancy`

Returns the mean number of customers in the system, i.e. the mean occupancy.

```python
meanoccupancy(type: str = "actual") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `probwait`

Returns the probability of waiting, P(W>0).

```python
probwait(type: str = "actual") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `probempty`

Returns the probability that the system is empty.

```python
probempty(type: str = "actual") -> float
```

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `probk`

Returns the probability of observing `k` customers in the system.

```python
probk(k: int, type: str = "actual") -> float
```

* `k (int)`: The number of customers. A non-negative integer.

* `type (str, default="actual")`: Choose between `"actual"` and `"virtual"`.

### `localstate`

Returns the states of level `k` of the QBD process, i.e. the states with `k` customers in the system. Each state is a list `[s, i]`, where `s` is a NumPy array holding the number of busy servers in each service phase, and `i` is the phase of the arrival process.

```python
localstate(k: int) -> list
```

* `k (int)`: The level. A non-negative integer.

### `localstatedist`

Returns the local state distribution of level `k`, i.e. the time-average probability of each state in the level, in the order given by `localstate`. The elements sum to the probability of `k` customers in the system.

```python
localstatedist(k: int) -> np.array
```

* `k (int)`: The level. A non-negative integer.

## Example

```python
import phph
import phasedist as ph
import numpy as np

#Define the parameters of an E2/H3/5 queue
arrivalinitdist = np.array([1,0])
arrivalphgen = np.array([[-12,12],
                         [0,-12]])
serviceinitdist = np.array([(1/3),(1/2),(1/6)])
servicephgen = np.array([[-2,0,0],
                         [0,-1,0],
                         [0,0,-6]])
servers = 5

#Create the model object
mdl = phph.model(arrivalinitdist,arrivalphgen,
                 serviceinitdist,servicephgen,
                 servers)

#Compute the mean waiting time of the arriving customers
print(mdl.meanwaitingtime())
#0.455024

#Compute the mean waiting time of Poisson arrivals
print(mdl.meanwaitingtime(type="virtual"))
#0.478474

#Compute the probability of waiting longer than 1 time unit
print(mdl.waitdist(1))
#0.162965

#Cross-check the probability with the uniformization series
print(mdl.waitdist(1,method="ramaswami"))
#0.162965

#Store the waiting time distribution in a PhaseDist dist object and compute the 95% quantile
initdist, phgen = mdl.waitdistparameters()
waitdist = ph.dist(initdist=initdist, phgen=phgen)
print(waitdist.getquantile(p=0.95))
#1.989120
```

# References

Asmussen, S., & Møller, J. R. (2001). Calculation of the steady state waiting time distribution in GI/PH/c and MAP/PH/c queues. *Queueing Systems*, 37, 9-29. https://doi.org/10.1023/A:1011083915877

Asmussen, S., & O'Cinneide, C. A. (1998). Representations for matrix-geometric and matrix-exponential steady-state distributions with applications to many-server queues. *Stochastic Models*, 14(1-2), 369-387. https://doi.org/10.1080/15326349808807477

Baumann, H., & Sandmann, W. (2010). Numerical solution of level dependent quasi-birth-and-death processes. *Procedia Computer Science*, 1(1), 1561-1569.

Latouche, G., & Ramaswami, V. (1993). A logarithmic reduction algorithm for quasi-birth-death processes. *Journal of Applied Probability*, 30(3), 650-674. https://doi.org/10.1017/S0021900200044387

Ramaswami, V., & Lucantoni, D. M. (1985). Algorithms for the multi-server queue with phase type service. *Stochastic Models*, 1(3), 393-417. https://doi.org/10.1080/15326348508807020

Sengupta, B. (1989). Markov processes whose steady state distribution is matrix-exponential with an application to the GI/PH/1 queue. *Advances in Applied Probability*, 21(1), 159-180. https://doi.org/10.2307/1427202

Stewart, W. J. (2009). *Probability, Markov Chains, Queues, and Simulation*. Princeton University Press.
