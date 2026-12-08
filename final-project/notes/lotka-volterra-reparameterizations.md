# Lotka–Volterra reparameterizations

November 30, 2026. This note records the mathematical explanations,
alternative coordinates, optimization implications, and implementation status
discussed in the project conversation. Proposed comparisons are not completed
experiments or authorization to run them.

## Main observation

Multiplying all four Lotka–Volterra rates by the same positive factor makes
the populations cycle faster without changing their orbit. This follows
directly from the equations: the common factor multiplies both derivatives.
We can therefore describe a non-equilibrium trajectory using three quantities
for its orbit and one for its timing. At the assignment's observation times,
some different speeds also give identical sampled populations. Removing those
timing duplicates can simplify the search, but does not reduce four continuous
unknowns to three or guarantee faster convergence.

## Why shape and speed can be separated

The model and initial populations are

```text
dx/dt = rate1*x - rate2*x*y       x(0) = 2.11
dy/dt = -rate3*y + rate4*x*y      y(0) = 1.35
```

For a rate vector theta and any positive common multiplier c, the solutions
from the same initial populations satisfy

```text
population(c*theta, t) = population(theta, c*t).
```

The path in the prey–predator plane is unchanged; only the pace along it
changes. A period T becomes T/c. This is an exact time-rescaling identity,
not a pattern inferred by fitting the CSV or inspecting numerical plots.
Changing a single physical rate generally changes both orbit shape and timing.

At exact equilibrium the populations are constant and there is no unique
period. Phase-based formulas need a separate equilibrium case; a small moving
orbit must not simply be replaced with equilibrium.

## Three ratios and one common scale

The implemented orbit/phase search starts with

```text
r1 = rate1/rate4
r2 = rate2/rate4
r3 = rate3/rate4
s  = rate4

theta = s * (r1, r2, r3, 1).
```

There are three ratios because the fourth would be rate4/rate4 = 1. For the
fixed initial populations, the three ratios determine the orbit, while s
controls its speed. All four original rates can be recovered, so this is a
change of coordinates with four unknowns.

### Why rate 4 was used

Rate 4 provides a convenient positive reference and makes the fourth
normalized coefficient equal to one. It also matches the earlier search's
algebra. It has no special mathematical privilege, and there is no measured
evidence that dividing by rate 4 is the best coordinate choice for an optimizer.
Another positive rate could serve as the common scale.

Logarithms can express the positive ratios over their broad ranges. Taking
log ratios is separate from modeling log SSE or integrating log populations.

## Equilibrium-based shape and speed coordinates

The user selected A/B/R/W as GP inputs for an equilibrium/speed BO variant
and as companion parameter traces in future figures. Keep linear-rate,
log-rate and the existing A/B/R/phase BO variants in the main comparison too.
The approved repair implements separate linear and log A/B/R/W GP inputs,
normalized using their analytic projected bounds. Neither new variant has
optimization results yet. The phase GP is implemented separately. The existing DE
implementation remains in rate-4 ratios. These choices do not establish
an optimization advantage for either representation.

A more interpretable set of four coordinates is

```text
A = rate3/rate4             prey equilibrium population
B = rate1/rate2             predator equilibrium population
R = rate1/rate3             relative prey growth / predator decay
W = sqrt(rate1*rate3)       common speed scale
```

The positive equilibrium is (A, B). It is a reference point for the cycles,
not a reason to set A and B equal to the CSV's sample means. Multiplying all
four rates by c leaves A, B, and R unchanged and multiplies W by c.

This parameterization is invertible:

```text
rate1 = W*sqrt(R)
rate2 = W*sqrt(R)/B
rate3 = W/sqrt(R)
rate4 = W/(A*sqrt(R)).
```

For the fixed initial populations, A, B, and R describe the orbit; W sets
the time scale. W equals the small-oscillation angular frequency near the
positive equilibrium. It is not generally the actual frequency of a
finite-amplitude nonlinear orbit.

This form is clearer for explaining the model. Its numerical advantage over
the rate-4 ratios has not been established.

### Why nondimensional equations do not leave only one fitting unknown

Using u = x/A, v = y/B, and tau = W*t gives

```text
du/dtau = sqrt(R)*u*(1-v)
dv/dtau = v*(u-1)/sqrt(R).
```

Only R appears explicitly in these equations, but the normalized initial
populations are 2.11/A and 1.35/B, and conversion back to observation times
uses W. Consequently, estimating the original rates still requires four
unknowns. Rescaling the populations does not remove A, B, or W from the
estimation problem. These identities do not select new solver state variables.

## Fractional timing and repeated sampled solutions

Every assignment observation time is an integer multiple of g = 5000:

```text
t_i = k_i*g, with integer k_i; the largest k_i is 592.
```

The observations are irregularly spaced; this is a common underlying grid,
not a claim that a measurement exists every 5000 time units.

For fixed rate-4 ratios, let P(r) be the period at common scale one. Define

```text
physical period T = P(r)/s
cycles per grid unit q = s*g/P(r) = g/T
fractional timing phi = fractional_part(q).
```

At an observation time, the fractional cycle is

```text
fractional_part(k_i*q) = fractional_part(k_i*phi).
```

Thus different feasible integers m in q = m + phi give identical sampled
populations in the exact model, although the continuous trajectories differ
between observations. This is sampling aliasing. We can search one fractional
cycle and reconstruct a feasible integer branch rather than repeatedly
searching indistinguishable speeds.

The same construction applies to the equilibrium-based shape coordinates,
using their period at W = 1. It is not specific to rate 4 as a denominator.

The initial populations remain fixed. Phi describes accumulated timing from
time zero; it is not an independently adjustable initial phase.

### What this reduction preserves and loses

For a loss based only on the sampled population predictions, aliases have
the same exact loss. Keeping one feasible representative preserves attainable
loss values and the minimum value, while removing repeated rate solutions.
The integer branch and actual physical rates must still be recorded.

This does not prove unique rate recovery. A rate-dependent penalty or prior,
additional observation times, or constraints between observations could
distinguish those branches. In those cases they cannot automatically be
collapsed. Exact equivalence also does not justify reusing another rate
vector's numerical predictions without the required numerical agreement.

## The original bounds still apply

The assignment bounds, in rate order, are

```text
lower = (0.10, 0.01, 0.10, 0.01)
upper = (50.0, 2.00, 5.00, 2.00).
```

For shape v = (r1, r2, r3, 1), the common scale must satisfy

```text
s_min = max_i(lower_i/v_i)
s_max = min_i(upper_i/v_i).
```

A shape is infeasible if s_min > s_max. A proposed fractional timing is
feasible only if some integer m satisfies

```text
s_min <= P(r)*(m + phi)/g <= s_max.
```

The three ratio ranges alone are therefore not a complete feasible domain.
Some phases are excluded even for a feasible shape. Bounds in A, B, R, W
are likewise coupled: substitute their recovery formulas into the original
four rate bounds rather than treating four separate projected ranges as sufficient.

At the historical 495.6877-SSE candidate, rate2 = 2 reaches its upper bound
and rate3 = 0.1 reaches its lower bound. With that shape fixed, increasing
the common scale violates the former and decreasing it violates the latter.
There are no alternative common speeds within the bounds at that exact shape.

## What may become easier for optimization

The bijective shape/speed transformation separates changes to the orbit from
changes to its timing. Replacing speed with fractional timing additionally
removes repeated sampled solutions. These are different benefits.

- Local least squares may benefit from less shape–timing coupling.
- Differential evolution may avoid searching repeated speed branches.
- BO may obtain a more useful function representation for its GP.
- Random and Halton sampling acquire different physical distributions when
  the coordinates or their mapping change.

None guarantees an improvement. The problem remains nonconvex and
four-dimensional, and the transformed feasible region is coupled. Phase zero
and phase one are the same timing. A change of approximately 1/592 in phi
advances the latest observation through a whole cycle, so the phase direction
can still vary rapidly.

Changing the coordinates also changes ordinary optimizer proposals and GP
distance assumptions. An exact reformulation preserves the attainable minimum;
it does not guarantee fewer evaluations or a better result under a finite budget.
Faster objective calls from period folding are a separate numerical benefit.

## What an orbit/phase BO version would require

The requirements below motivated the implemented paired BO mode. They do not
establish a universal default or an optimization advantage. The original
pilot records retain their launch settings; the later repair extends the
configurable modes without running new experiments.

1. **A consistent coordinate map:** use normalized shape coordinates and a
   cyclic phase for GP training and acquisition trials; retain physical rates
   for the objective, reporting, and prediction-cache identity.
2. **A phase-aware GP:** phases near zero and one must be neighbors. A possible
   covariance multiplies an RBF or Matérn shape kernel by a periodic phase
   kernel with period fixed at one. Apply the periodic factor only to phase;
   do not make all four coordinates periodic. Fit new covariance parameters.
3. **Shared starting information:** for the first paired comparison, use the
   same 50 physical Halton points and scores, then transform those points into
   each GP's coordinates using accepted high-precision periods. A fresh sample
   uniform in orbit/phase coordinates changes the initialization as well.
4. **Declared acquisition sampling:** the selected first comparison uses
   matched linearly mapped physical-rate Halton candidates for both GPs.
   Transform the same fresh physical candidates for each GP and rank them
   without training on unselected scores. Do not independently sample the
   projected shape ranges. Record period/feature costs and the shared policy
   for duplicates or unresolved coordinates. Direct shape/phase generation
   would instead require the coupled feasibility and inverse-map handling.
5. **Correct duplicate handling:** use circular phase distance in the kernel,
   but exclude duplicate and attempted queries by exact physical rates.
   Distinct physical alias branches remain eligible; phase equivalence alone
   is not an objective-duplicate rule.
6. **Accurate coordinate features:** the selected comparison retains each
   actual physical candidate and computes its GP inputs with a refined period.
   It needs no inverse mapper or canonical integer-branch replacement. A future
   method proposing directly in orbit/phase coordinates would require a checked
   round trip. Never invent phase coordinates for an unresolved period.
7. **Unchanged objective and explicit GP policies:** coordinate changes do
   not decide raw versus log GP targets, zero versus constant means, or EI
   versus LCB. Preserve the declared objective and evaluator. The recorded
   policy estimates prior parameters from initialization and fixes them while
   conditioning on subsequent valid observations.
8. **Interpretable comparisons and records:** match initial information,
   numerical settings, and evaluation budgets; record mapping/feasibility cost
   in total time. Retain clearly labeled physical-space sampling controls.
   A periodic-GP orbit/phase method changes both coordinates and covariance
   assumptions, so do not attribute its entire effect to coordinates alone.

Uniform sampling in one coordinate system is not uniform in another.
Consistency means applying the declared map correctly, not requiring identical
sampling distributions under different maps. Additional coordinate-specific
controls need explicit labels and a separate reason for inclusion.

## Evidence and current implementation

- **Mathematical:** common time rescaling, the invertible coordinate formulas,
  and the grid-based alias identity follow from the model and timestamps.
- **Archived implementation:** [fit_orbit_phase.py](../benchmarks/2026-11-30/consistent-log-state-500-seed612/code-snapshot/python/fit_orbit_phase.py) uses
  rate-4 log ratios, fractional timing, and one differential-evolution loop.
  It reconstructs bounded physical rates and obtains raw SSE from the existing
  quadrature-period Numba RK4 evaluator at the actual CSV times.
- **Mapping limitation:** that mapper uses the first quadrature level to
  propose rates. Its approximation can affect proposals; the scorer refines
  the physical-rate period independently. This inverse mapper is not required by
  the selected matched-physical-trial BO plan. Its accuracy would matter before
  reusing it for a future BO method proposing directly in orbit/phase space.
- **Numerical evidence:** the [50-rate qualification](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/README.md)
  passed the recorded nine-halving profile at all 50 saved rates and separately
  reproduced the historical 495.6877 candidate. This qualifies tested numerical
  evaluations, not a superior parameterization or a full-box error guarantee.
- **Not established:** faster optimization, better GP predictions, fewer
  required queries, or superiority of the equilibrium-based coordinates.
- **Current BO implementation:** [run_bo.py](../code/python/run_bo.py)
  exposes linear/log rate mappings. The separate
  [pilot](../code/python/run_orbit_bo.py) implements linear-rate, log-rate,
  linear/log A/B/R/W, and A/B/R/phase GPs with matched linear physical-rate
  trial batches. Both A/B/R/W transformations use analytic projected bounds
  for feature normalization, without independently sampling that box. These
  modes have fake-worker verification but no new optimization evidence.
  Future parameter traces must show both
  the physical rates and their A/B/R/W coordinates at the same incumbent.
  Derive those coordinates before aggregating seeds. Preserve the labels
  and meaning of existing phase-based results; they are not W-based results.

See the [BO comparison plan](bayesian-optimization.md#planned-orbitphase-bo-comparison--november-30),
[decision ledger](decision-ledger.md#orbitphase-bo-comparison-plan--november-30)
for the recorded choices and [numerical strategy](lotka-volterra-objective.md#current-numerical-strategy)
for evaluator settings. Historical searches and results remain unchanged.

## References

- Jeffrey R. Chasnov, [The Lotka–Volterra Predator–Prey Model](https://math.libretexts.org/Bookshelves/Applied_Mathematics/Mathematical_Biology_%28Chasnov%29/01%3A_Population_Dynamics/1.04%3A_The_Lotka-Volterra_Predator-Prey_Model):
  positive equilibrium, small-oscillation frequency, and nondimensionalization
  by equilibrium populations and the growth/decay time scale. Our formulas
  translate that construction into the assignment's rate ordering.
- BingKan Xue, [Lotka–Volterra System](https://cmp.phys.ufl.edu/PHZ4710/files/unit5/Lotka-Volterra.html):
  equilibrium populations and rescaling time and populations to expose the
  relative growth/decay parameter.
- Brian McFee, [Aliasing](https://brianmcfee.net/dstbook-site/content/ch02-sampling/Aliasing.html):
  different continuous frequencies can give identical grid samples. The
  periodic-orbit identity above derives its application to this dataset.
- Rasmussen and Williams, [GPML Chapter 4](https://gaussianprocess.org/gpml/chapters/RW4.pdf),
  Sections 4.2.3–4.2.4: periodic covariance construction and kernel products.
- [scikit-learn 1.8 periodic kernel](https://scikit-learn.org/1.8/modules/generated/sklearn.gaussian_process.kernels.ExpSineSquared.html):
  implementation definition of the periodic covariance; this does not select
  the project's kernel or its hyperparameter values.
