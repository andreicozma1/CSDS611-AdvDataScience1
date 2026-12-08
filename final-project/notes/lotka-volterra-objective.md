# Lotka–Volterra objective

The Lotka–Volterra model describes how two populations affect each other.
Without predators, the prey population grows. Without prey, the predator
population declines. When both are present, predation reduces the prey
population and supports predator growth. Four rates govern these changes.
[Project prompt](../project_step_1.pdf)

We know the starting populations and have later measurements of both species.
The question is which rates could have produced those observations. For any
candidate set of rates, we can simulate the populations from the starting
state and compare the predictions with the measurements at the same times.
Adding up the squared differences gives us one score for comparing candidates.

## Current numerical strategy

The solver computes population predictions independently of the loss definition.
The current objective wrapper and the reported BO runs score raw SSE.
[Alternative population losses](#alternative-population-losses) record the
other formulations considered for rate estimation. The
[choice/status map](bayesian-optimization.md#what-each-choice-belongs-to)
describes the separate GP target transformation.


**State variables.** For all new integrations use `u = ln(x)` and `v = ln(y)`
for prey and predator. From the assignment equations,
`du/dt = θ₁ − θ₂ exp(v)` and `dv/dt = θ₄ exp(u) − θ₃`.
Start at `(ln 2.11, ln 1.35)` and retain the four physical rates.
These coordinates apply equally to direct solves, folded solves, sampling controls,
rate estimation and synthetic data generation. Evaluate the raw-SSE loss in
population units at the original observation times. With adaptive solvers,
tolerances apply to the log states and accuracy must be checked in the reported units.

The [saved seed-612 diagnostics](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/saved-run-diagnostics/README.md)
explain the choice. All 76 unresolved follow-ups had prey troughs below the float64
range. A finite log population retains the state through such a trough. A zero
from exponentiating that finite log for output represents rounding. It is
never fed back as the initial state for the next integration step.

The search evaluator combines high-precision period quadrature with folded Numba
RK4. The [November 24 qualification](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/README.md)
used physical-state RK4. The [log-state qualification](../benchmarks/2026-11-30/folded-rk4-log-states/README.md)
recovered all 76 formerly unresolved rates with compensated summation in RK4.
The 52 previously successful cases reproduced to within 2.10 × 10⁻¹⁰
in scaled population difference. Keep each set of scores attached
to its original evaluator and state coordinates.

For a proposed rate vector, the implemented calculation is:

1. Calculate its period from the conserved quantity using numerical quadrature.
2. Retain the high-precision period while calculating each observation time
   modulo that period; only then convert the within-cycle times for RK4.
3. Integrate both log populations together to those within-cycle times and a full
   period. Refine the step using population differences and the return to the initial state.
4. Restore the original observation order and calculate the 54 squared residuals.

At exact equilibrium, return constant populations rather than inventing a period.
The November 24 physical-state qualification started at `h=1/256` and required population-refinement
changes at most `1e-6`, return errors at most `1e-8`, and period changes at most
`1e-8` accumulated cycles. Population and return errors use componentwise
scaling by `1+abs(population)`, with the initial population used for return
errors. Two successive passing comparisons are required. The initial six-halving
budget passed 27 rates; allowing nine halvings passed all 50 without relaxing
targets. Accepted step caps ranged from `1/1024` to `1/131072`.

The six explicit quadrature levels are recorded as `[digits, nodes]` pairs in
the study profile. Quadrature and time reduction preserve decimal period
precision. No universal fixed RK4 step
or unconditional BO accuracy target follows from this qualification.

Keep direct RK4 as a benchmark. Set aside RK4 return-time period estimation as
the main candidate: its [50-rate diagnostic](../benchmarks/2026-11-24/folded-rk4-fifty-halton/README.md)
had 18 full passes and 32 unresolved cases. Keep that evidence and independent
verification available. Further direct-step sweeps, RK4 period-step searches,
new seeds, corner sweeps, and additional solver variants are deferred.

Current code availability is documented in the
[code README](../code/README.md#current-numerical-design-and-implemented-methods).
This design selection does not settle GP settings, acquisition policies, or budgets,
and it does not authorize a new BO campaign or report edits.

## 1. Set up the problem and the loss

Let $x(t)$ be the prey population, $y(t)$ the predator population, and
$\boldsymbol{\theta}=(\theta_1,\theta_2,\theta_3,\theta_4)$ the unknown rates.
The prompt gives the system and the initial populations.

$$
\begin{aligned}
\dot{x} &= x(\theta_1-\theta_2 y), & x(0)&=2.11,\\
\dot{y} &= y(-\theta_3+\theta_4 x), & y(0)&=1.35,
\qquad 0\le t\le 3\times 10^6 .
\end{aligned}
$$

The search space is the four-dimensional box

$$
\Theta=[0.10,50.0]\times[0.01,2.00]\times[0.10,5.00]\times[0.01,2.00].
$$

The CSV contains $N=27$ rows $(t_n,x_n^{\mathrm{obs}},y_n^{\mathrm{obs}})$.
The first time is $700{,}000$ and the last is $2{,}960{,}000$.
The gaps are irregular and range from $15{,}000$ to $1{,}100{,}000$.
[Measurement data](../LV_data.csv)

For a given $\boldsymbol{\theta}$, write $x_{\boldsymbol{\theta}}(t)$ and
$y_{\boldsymbol{\theta}}(t)$ for the solution of the system. Use the unweighted
raw sum of squares, as agreed. Each of the 54 residuals gets the same
weight.

$$
\begin{aligned}
J(\boldsymbol{\theta})
&=\sum_{n=1}^{N}
\left[
\bigl(x_{\boldsymbol{\theta}}(t_n)-x_n^{\mathrm{obs}}\bigr)^2
+\bigl(y_{\boldsymbol{\theta}}(t_n)-y_n^{\mathrm{obs}}\bigr)^2
\right],\\
\widehat{\boldsymbol{\theta}}
&\in \underset{\boldsymbol{\theta}\in\Theta}{\arg\min}\,
J(\boldsymbol{\theta}).
\end{aligned}
$$

The useful least-squares identity is
$J=\lVert\mathbf r\rVert_2^2=\mathbf r^{\mathsf T}\mathbf r$, where $\mathbf r$
stacks the prey and predator residuals. The normal equations on the linear
regression slide require a fixed design matrix. Here the predicted populations
depend nonlinearly on the rates through the ODE solution, so we evaluate the
loss by solving the system for each candidate.

- [Lecture 13, slides 4–5](<../../lecture-slides/CSDS 611 - Lecture 13 - Linear Regression.pdf#page=4>) gives the residual norm and the fixed-design least-squares problem.
- [Lecture 20, slides 2 and 4](<../../lecture-slides/CSDS 611 - Lecture 20 - Bayesian Optimization - Surrogates.pdf#page=2>) connects a bounded search space to a scalar objective evaluated at each query.

### Alternative population losses

**Species-scaled least squares** measures each population error relative to
that species' observed variation. Using the sample standard deviations
$s_x\approx2.92$ and $s_y\approx5.13$ from the 27 observations, the loss is

$$
J_{\mathrm{sc}}(\theta)=\sum_{n=1}^{N}\left[
\left(\frac{x_\theta(t_n)-x_n^{\mathrm{obs}}}{s_x}\right)^2+
\left(\frac{y_\theta(t_n)-y_n^{\mathrm{obs}}}{s_y}\right)^2
\right].
$$

This assigns more weight to a one-unit prey error because prey has the smaller
observed standard deviation. The weights reflect population variation.
The best constant predictions remain the arithmetic means for both species.

**Log-population least squares** measures multiplicative disagreement. All 54
observations are positive, and the loss also requires positive predictions.

$$
J_{\mathrm{logpop}}(\theta)=\sum_{n=1}^{N}\left[
\left(\log\frac{x_\theta(t_n)}{x_n^{\mathrm{obs}}}\right)^2+
\left(\log\frac{y_\theta(t_n)}{y_n^{\mathrm{obs}}}\right)^2
\right].
$$

Predicting twice or half the observed population gives the same squared log
residual. A given absolute error matters more at small observed populations.
The best constant predictions are the geometric means
$\exp(N^{-1}\sum_n \log x_n^{\mathrm{obs}})$ and
$\exp(N^{-1}\sum_n \log y_n^{\mathrm{obs}})$.

These alternatives change the population loss used for rate estimation.
The log-SSE GP instead takes the logarithm after summing the squared
population residuals. See the
[population-loss applicability review](decision-ledger.md#population-loss-applicability-review--november-24).

## 2. Integrate once per objective call

The direct RK4 benchmark below integrates over the full observation interval.
The selected folded candidate instead uses RK4 within a cycle, as described
under [current numerical strategy](#current-numerical-strategy); the benchmark's
full-interval stepping procedure is not the selected BO evaluation design.

Put the two populations in one state vector,
$\mathbf z=(x,y)^{\mathsf T}$, and call the right-hand side
$\mathbf F(\mathbf z;\boldsymbol{\theta})$. Both populations must be updated
together at each stage. The system is autonomous, which means $\mathbf F$ has
no explicit time argument. For a step of length $h$, classical RK4 gives

$$
\begin{aligned}
\mathbf k_1 &= \mathbf F(\mathbf z;\boldsymbol{\theta}),\\
\mathbf k_2 &= \mathbf F(\mathbf z+\tfrac{h}{2}\mathbf k_1;\boldsymbol{\theta}),\\
\mathbf k_3 &= \mathbf F(\mathbf z+\tfrac{h}{2}\mathbf k_2;\boldsymbol{\theta}),\\
\mathbf k_4 &= \mathbf F(\mathbf z+h\mathbf k_3;\boldsymbol{\theta}),\\
\mathbf z_{\mathrm{next}}
&=\mathbf z+\frac{h}{6}
   \left(\mathbf k_1+2\mathbf k_2+2\mathbf k_3+\mathbf k_4\right).
\end{aligned}
$$

1. Start at $t=0$ with $\mathbf z=(2.11,1.35)^{\mathsf T}$.
2. Step forward to the first measurement, then carry the current state forward
   from one measurement time to the next.
3. Treat $t_n$ as an output time. With fixed-step RK4, shorten the last internal
   step in each interval to land on $t_n$.
4. Store the two predicted values at each $t_n$ and compute $J$ from those 27
   pairs. The objective can stop at the last measurement. Extend the same
   solver to $3\times10^6$ for a trajectory over the full interval.

A single forward solve gives all the predictions. Keeping only the current
state and the requested outputs also avoids storing millions of internal
steps.

## 3. Check the solver before timing it

The positive equilibrium follows by setting both derivatives to zero.

$$
(x^*,y^*)=\left(\frac{\theta_3}{\theta_4},\frac{\theta_1}{\theta_2}\right).
$$

For example, $\boldsymbol{\theta}=(1.35,1,2.11,1)$ lies inside the box and
makes the given initial state an equilibrium. The solver should return the
same state at every time for this test.

The equations also give a conserved quantity for positive $x$ and $y$.

$$
\begin{aligned}
H(x,y)
&=\theta_4x-\theta_3\log x+\theta_2y-\theta_1\log y,\\
\frac{dH}{dt}
&=(\theta_4x-\theta_3)(\theta_1-\theta_2y)
  +(\theta_2y-\theta_1)(\theta_4x-\theta_3)=0 .
\end{aligned}
$$

For a nonconstant trajectory, compare a short RK4 run against MATLAB's
`ode45` or SciPy's `solve_ivp`. Check that the populations stay positive
and see how much $H$ drifts when you halve $h$. Then compare the predictions
and $J$ at the actual measurement times with tighter integration settings.
A small error in the oscillation period can produce a large phase error by
the last measurement, even when the orbit itself looks right.

### Why the long horizon matters

Even $h=0.01$ would take about 296 million steps to reach the last measurement.
That number illustrates the cost. Choose the step size or tolerance by checking
the accuracy of the predictions and loss. If fixed-step RK4 is too slow at
adequate accuracy, an adaptive Runge–Kutta method is a natural next choice.
Reusing a periodic orbit is another possible shortcut if the instructor
accepts it. A period error accumulates over the number of elapsed cycles, so
check the phase at the actual measurement times before relying on that shortcut.

One exact identity explains why phase also matters for estimating the rates.
With the same initial state and $c>0$, scaling all four rates changes the
speed along the trajectory.

$$
\mathbf z(t;c\boldsymbol{\theta})
=\mathbf z(ct;\boldsymbol{\theta}).
$$

For a non-equilibrium periodic trajectory with period $P$, the CSV times
are all integer multiples of $\Delta=5{,}000$. If
$c=1+mP/\Delta$ for an integer $m$, then $(c-1)t_n$ is an integer number of
periods for every row. Whenever $c>0$ and both parameter vectors lie in the
box, the model gives the same predictions at those times and the same
least-squares loss. This is a consequence of the model and sampling times
and matters when interpreting later fits. A low loss can have several rate
vectors behind it.

## 4. Time one objective evaluation

Choose and record an in-bounds, non-equilibrium rate vector. Define when the
timer starts and stops for a complete integration and calculation of $J$.
State how loading, compilation, reference calculations, plotting, and any
warm-up or repetition are handled. These timing details remain choices for
the unfinished benchmark; retain existing runs' recorded timing contracts.

Keep the parameter vector, solver settings, objective value, and wall time
together. Include the number of internal steps or right-hand-side evaluations
if available. This gives the report enough detail to say what was timed and
to compare later timings under the same conditions.

## Online implementation references

- [Classical RK4 stages and Python example, College of Charleston](https://lemesurierb.people.charleston.edu/introduction-to-numerical-methods-and-analysis-with-python/main/ODE-IVP-2-Runge-Kutta.html)
- [MATLAB `ode45`](https://www.mathworks.com/help/matlab/ref/ode45.html) for a Runge–Kutta reference solve and [`odeset`](https://www.mathworks.com/help/matlab/ref/odeset.html) for tolerances and events.
- [MATLAB `tic` and `toc`](https://www.mathworks.com/help/matlab/ref/tic.html) for timing a single call.
- [SciPy `solve_ivp`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) for RK45, requested output times, and tolerances.
- [Python `time.perf_counter`](https://docs.python.org/3/library/time.html#time.perf_counter) for elapsed time.
