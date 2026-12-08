# Bayesian optimization for the assignment CSV

Rate estimation uses one declared population loss over the 27 paired times in
[LV_data.csv](../LV_data.csv), within all four assignment bounds. Raw SSE `J`,
species-scaled least squares, and log-population least squares remain report
alternatives. The active runner currently scores raw SSE only. Numerical error
against a checked trajectory is a separate quantity. The
[synthetic recovery study](../benchmarks/archive/archived-synthetic-recovery/README.md)
and [fixed-pool studies](../benchmarks/archive/archived-fixed-pool-4096/README.md)
are archived and excluded from active implementation and main comparisons.
The [historical fit searches](../benchmarks/archive/archived-fit-searches/README.md)
are also archived in place. Their checked 495.688 candidate remains a historical
fit baseline; their optimizer results are not fresh comparisons using the
current evaluator. Independent numerical verification remains available.

Use the [sources](#sources) for algorithm definitions, terminology, and library
behavior; use code and run records for the settings and outcomes of our work.

## Implemented BO repair scope — November 30

The approved refactor adds five paired BO configurations: linear rates,
log rates, linear A/B/R/W, log A/B/R/W, and log A/B/R plus cyclic phase.
All five are implemented; this refactor has produced no optimization results.
Physical initialization and fresh trials remain linearly mapped Halton points
in the paired runner. Derived coordinates are forward features of feasible
physical rates, not an independently sampled ratio box.

Both runners use `GPConfig` and `AcquisitionConfig`, the per-step
`sampling.acquisition_trials` generator, fixed initial prior parameters,
and per-method shortlists. The newer recorded default is 10,000 fresh trials
plus at most 1,000 retained (10%), with a 25,000-fresh ceiling. Prefix nesting
does not depend on the planned follow-up budget. Retained candidates are
rescored; only one selected query per method enters the objective each step.
No local acquisition refinement remains in active code.

Supported GP policies include raw/log targets, zero/fixed-initial means and
RBF/Matérn 5/2 kernels. Supported acquisitions are raw-SSE EI, log-SSE EI
(log-target GP required), and target-scale LCB (explicit beta required).
Fixed initial SD remains the public scaling policy. Low-level unscaled GP
tests remain supported; current-SD, IQR and Matérn 3/2 branches are removed.

The general runner uses checkpoint format 9. The paired runner uses format 5.
Both permit a monotonic follow-up-budget increase while preserving prior
parameters, previous trials and shortlists. Old execution states are not
migrated. Numerical-only cache bindings permit predictions to be rescored
against changed observations without depending on GP or reporting settings;
missing numerical provenance is rejected. A phase-feature failure stops its
arm; independent arms continue. Unexpected programming errors remain visible.

**Orbit/phase candidate screening.** At each iteration, compute the phase of
each fresh candidate from the first quadrature estimate and reuse saved
screening phases for retained candidates. Score the whole batch under the
current GP, fully refine the periods of the top ten finite candidates, and
select the best of those ten using their recalculated acquisition scores.
Carry over the highest screening scores after excluding the selected query.
All GP training observations use refined phases. The selected rate vector
receives the same full objective evaluation used by the other methods.

In the original scalar benchmark on the first seed-612 batch, screening 10,000 candidates and refining ten
took 155.11 seconds versus 854.70 seconds of recorded feature and proposal
time for full refinement, about 5.5× faster. Both procedures selected candidate
6621 (zero-based). This single-batch timing excludes production checkpoint
and worker communication overhead on the screening side. Later posteriors
can rank candidates differently, and the 100-step orbit/phase run is deferred.

The maintained runner now evaluates the screening quadrature in double
precision across batches of physical rates and checkpoints the calculated
features in chunks. A read-only replay of the [seed-612 checkpoint](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/RUN.md)
reproduced all eight original queries, all ten finalists and all 1,000
retained candidates at each step. Across 80,000 distinct fresh rates,
the maximum circular phase difference was 1.82e-10 cycles against the
scalar first estimate and 1.45e-8 cycles against the fully refined phase.

On the M5 MacBook, the first 10,000-candidate proposal took 4.92 seconds
with an initially empty screening cache, a cold refinement worker and a
disk-backed SQLite checkpoint. That measurement includes feature I/O,
acquisition scoring and fresh period refinement of the ten finalists.
Candidate generation, initial GP tuning, saving the final proposal and
the selected query's population solve are outside the timer. Steps 2–8
used saved finalist periods to verify decisions. Their replay times do
not estimate production latency.

The [code README](../code/README.md#paired-bo-parameterizations-and-sampling-controls)
owns current commands and reporting behavior. The following dated pilot and
candidate-count records describe their original frozen implementations; their
50/5,000-candidate sequences and results have not been relabeled or rerun.

## Planned orbit/phase BO comparison — November 30

**Historical initial-pilot protocol.** This section records the original
two-method setup and its later additions. Its 50-candidate continued sequence
and whole-pilot phase-failure policy were superseded by the accepted repair
plan. For the newly authorized five-configuration 10k/10% run, use its
[execution record](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/RUN.md)
and [decision provenance](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/decision-reconciliation.md).
The scoped GP preset does not close broader target/mean/kernel/acquisition
comparisons.

**Scope: authorized seed-612 pilot.** Following the method-plan discussion,
the user authorized implementation and the pilot with both BO methods and
both sampling controls. Use the dedicated
[`run_orbit_bo.py`](../code/python/run_orbit_bo.py) entry point and the
[retained execution record](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/RUN.md).
Present results before adding seeds or extending the budget. The separate
differential-evolution baseline is not part of this pilot.

The question is whether an orbit/phase GP improves BO's fit quality or total
runtime relative to a rate-input GP when both rank the same fresh physical-rate
candidates. The user selected equilibrium-based shape coordinates A, B, R.
The phase-aware kernel changes the GP prior as well as the coordinate geometry;
this compares two GP specifications, not coordinate scaling alone or direct
optimization in orbit/phase space.
The population loss for this comparison is raw SSE. Other report choices and
the broader kernel/acquisition comparisons remain open or separately planned.

| Component | Rate-input BO | Orbit/phase BO |
| --- | --- | --- |
| Working GP inputs | Four scaled log rates | Scaled log A, B, R; phase |
| Kernel | Matérn 5/2 on four inputs | Matérn 5/2 on shape times periodic phase kernel |
| GP target | Log SSE | Log SSE |
| Mean | Fixed initial target mean | Fixed initial target mean |
| Acquisition | Expected improvement in raw SSE | Expected improvement in raw SSE |
| Original pilot trials | 50 feasible candidates per step | 50 feasible candidates per step |

That row describes the completed pilot. The current runner defaults to 10,000
fresh trials plus 10% retained per method; see the current candidate policy
below. No experiment with retention has run.

After reviewing the rationale, the user retained logarithmic GP inputs
provisionally for the original two-method comparison. This does not establish
an optimal input transform. The subsequent linear-rate addition is recorded
below. Both the initial physical
rates and fresh acquisition candidates are mapped linearly, independently of
the GP input transform.

Input normalization and logarithms serve different purposes. For a positive
parameter p with bounds L and U, linear normalization is `(p-L)/(U-L)` and
log normalization is `log(p/L)/log(U/L)`. Both map the endpoints to `[0,1]`.
Affine normalization supplies a convenient length-scale convention; an ARD
RBF or Matérn kernel can absorb it into rescaled length scales when their
initialization and fitting bounds are transformed consistently. Taking logs
instead changes the distance assumption: equal multiplicative changes are
equally far apart, rather than equal absolute changes. Log normalization
allocates more distance near small values; it does not reduce the final range.

The projected A, B, R ranges span factors of 10,000, 100,000, and 25,000,
making a relative-change metric plausible but not proving comparable SSE
changes under equal percentage parameter changes. Separating phase does not
make logarithms necessary. The 50-rate solver qualification does not compare
GP inputs, and the earlier log-target diagnostic concerns log SSE outputs,
not log rates. No matched result establishes better BO convergence from input
logs. Neither input transformation changes the selected physical initial or
trial candidates, although different acquisition scores can change which
candidate is evaluated next. The log-SSE GP target is a separate selection.

**Shared observations and numerical evaluation.** Use the professor's 27 CSV
times and populations, initial populations `(2.11, 1.35)`, full assignment
bounds, and the existing quadrature-period Numba RK4 evaluator with its
[nine-halving profile](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/numerical-settings-extended.json).
Start prediction refinement at `1/256`; preserve the profile's targets rather
than claiming a fixed accepted step. An existing score is reusable only under
the established exact numerical-input and data match. Keep the historical
495.6877 candidate out of initialization and GP training.

**Coordinates and bounds.** The user selected `A = theta3/theta4` (prey
equilibrium), `B = theta1/theta2` (predator equilibrium), and `R = theta1/theta3`
(relative growth/decay) as the orbit GP's shape variables. All CSV times are
integer multiples of `g = 5000`; define `phi = frac(g/T(theta))` using the
actual nonlinear period. The derived speed `W = sqrt(theta1*theta3)` is not
an additional GP input and must not replace the nonlinear period calculation.
The projected ranges are `A in [0.05,500]`, `B in [0.05,5000]`, and
`R in [0.02,500]`; these supply scaling bounds, not three independent
physical sampling intervals.

Keep each proposed physical rate vector unchanged when constructing its GP
features and evaluating it. The image of the physical box in shape/phase
coordinates has coupled bounds, but this protocol does not sample that image
independently or reconstruct a canonical integer branch. Its physical-rate
proposals are already in bounds. Phase is not an adjustable initial state.
Treat phase cyclically in the covariance, including across the `0/1`
boundary. A matching phase alone does not make distinct physical rates
duplicate queries. Exact equilibria require their own constant-trajectory case; a
small moving orbit must not be replaced with equilibrium.

**Initial evaluations.** Both methods receive the same 50 physical scrambled
Halton rates, linearly mapped as `theta = lower + u*(upper-lower)`, and their
valid scores within each seed. Do not independently sample the ratios.
Express each observation in its own GP coordinates, deriving phase from the accepted decimal period
without first rounding that period to binary64. Keep failed physical attempts
recorded; do not invent coordinates for an unresolved period. This deliberately
holds the initial information fixed instead of drawing a new initial physical
sample under each coordinate mapping. Consistency requires using each arm's
declared transformation correctly, not uniformity in both coordinate systems.
The general `run_bo.py` entry point couples initialization and GP coordinates.
The dedicated paired runner separates them and starts its own checkpoint;
an existing general-runner checkpoint cannot be relabeled as this comparison.

**GP prior and updates.** The implemented phase covariance is
`exp(-2*sin(pi*(phi-phi'))**2 / ell_phi**2)`, multiplied by the shape covariance
and one amplitude. The known phase period is fixed at one. Its length scale
is tuned with the three shape length scales and amplitude from the initial
observations, separately for each method. The phase factor acts on phase only;
applying a periodic kernel indiscriminately to all four inputs is incorrect.
The periodic construction and kernel products are described in
[GPML Chapter 4, equation 4.31 and Section 4.2.4](https://gaussianprocess.org/gpml/chapters/RW4.pdf)
and the [versioned periodic-kernel documentation](https://scikit-learn.org/1.8/modules/generated/sklearn.gaussian_process.kernels.ExpSineSquared.html).

Use the same initial-SD target-scaling rule and fixed diagonal regularization
policy in both methods. The constant target mean, length scales, and amplitude
stay fixed after initialization. Condition each method on its own accumulated
valid results before its next proposal. Raw-SSE EI uses the implied lognormal
loss distribution; a log-SSE GP does not change the improvement scale to log SSE.
These working settings are for this comparison, not universal GP defaults.

**Initial GP tuning settings.** The user selected the existing numerical preset
for the pilot: initial length scales 0.25, bounds [0.01,10], initial covariance
multiplier 1, and multiplier bounds [0.01,100]. Use L-BFGS-B to maximize log
marginal likelihood, with the stated starting values and three additional
starts drawn using tuning RNG seed 611. The phase kernel uses its own length
parameter with the same starting value and bounds; its known period stays one.
Set the fixed diagonal to `alpha = 1e-10` in squared standardized-target units.
Record fitted values that reach their bounds; do not widen them during the
pilot. The common numerical preset is not evidence that either model is
optimally tuned. Estimate each model's hyperparameters separately from the
shared initial observations, then hold them fixed throughout its BO loop.

**Acquisition search.** The user selected matched linear physical-rate trials.
Continue the same scrambled Halton sequence after the first 50 initialization
points, taking successive 50-point batches; do not rescramble each iteration.
Map each batch with `theta = lower + u*(upper-lower)` for both methods.
Build one common batch of 50 distinct physical candidates, then transform it separately for
the two GPs. Each GP ranks candidates using its own posterior and raw-SSE EI.
There is no local refinement or persistent fixed pool. Sampling from these
physical candidates tests the GP representations, not the benefit of directly
generating or optimizing independent shape/phase proposals.

Both BO methods must receive the same candidate batch. Exclude previously
attempted physical rates, including failed attempts; the successive Halton
batches avoid reusing earlier sequence positions. Do not filter distinct
physical rates solely because their phase features coincide. Physical bounds
are enforced by construction. If a required phase calculation is unresolved
or times out, **stop the pilot, save the candidate and numerical evidence,
and investigate**. Do not skip and refill or silently reduce the batch size.
An unresolved period is not proof that the rates are mathematically infeasible.
Programming errors also stop the run.

No scores at unselected trials enter either GP. Feature calculations do not
spend the objective-call budget, but their costs belong in runtime. An attempted
objective evaluation, including a failure or timeout, spends the follow-up
attempt budget. A failed selected objective call supplies no GP score; eligible
methods continue under the existing objective-failure policy.

**Mapping consistency.** Initial data and acquisition candidates use the same
physical-rate-to-GP-feature calculation. Derive phase with a refined decimal
period and check the effect of period refinement at the last CSV time.
Retain each actual physical rate vector and its derived GP inputs. This
matched-physical-trial protocol needs no inverse orbit/phase mapper, no
integer-branch replacement of a selected query, and no BO-specific extension
of the DE mapper. Those requirements apply only to a future method that
generates queries directly in orbit/phase coordinates. No solver substitution
is allowed.

**Comparison and reporting.** Share the initial physical data, objective-attempt
budget, seeds, evaluator, target policy, prior-estimation procedure, and feasible
candidate count. The user explicitly included both sampling controls in the
pilot, after clarifying that they are additional methods rather than part of
either BO algorithm:

- **Continued scrambled Halton:** evaluate one successive physical-rate point
  after the shared 50-point prefix at each follow-up, without GP ranking.
- **Uniform random search:** evaluate an independent uniform draw over the
  physical bounds at each follow-up, without a GP or acquisition function.

Each BO method has its own posterior and subsequent queries. A cached result
from a control or the other BO method becomes a training observation only if
that BO method selects the point for its own objective attempt. Cache reuse
does not grant additional observations or remove a logical attempt.
At matched follow-up counts, report incumbent raw SSE, both species' RMSEs at
that same candidate, paired seed differences, and attempted/successful calls.
Plot progress from the best initial score at query zero. Include total runtime
covering GP work, trial generation, period/feature calculations, and objective
evaluation. Record shared preprocessing separately, count it once in campaign
cost, and do not present it as free when reporting deployable method costs.
Report cache reuse separately from new computation.

**Pilot scope and review.** Use seed **612**, 50 shared initial objective
attempts, and **100 follow-up attempts per method**. With both BO methods and
both controls, this is **450 planned objective attempts**: `50 + 4*100`.
The two BO methods each rank 50 candidates per follow-up; those acquisition
calculations are not 50 extra objective calls. Review the completed curves,
outcomes, and measured runtime before choosing additional seeds or a longer
budget. One seed cannot establish across-seed variability.

The authorized pilot completed all 450 logical attempts and 5,050 feature
records without a numerical failure or timeout. See the
[results](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/README.md) and
[checkpoint audit](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/checkpoint-audit.json).
Uniform random search had the lowest endpoint SSE in this seed; rate-input BO
reached its best candidate earlier than continued Halton, which later matched
it. No search beat the constant-mean total SSE, although rate-input BO improved
prey RMSE relative to that reference. This is a one-seed result with the stated
fixed priors, not a general ranking of BO representations.

**Linear-rate addition.** The user subsequently requested non-log GP inputs
alongside these methods. The `linear_bo` arm uses the physical Halton unit
coordinates directly: `(theta-lower)/(upper-lower)`. It retains the log-SSE
target, raw-SSE EI, Matérn 5/2 and fixed-initial-prior policy. Its covariance
parameters are tuned separately on the same 50 initial observations using
the same numerical preset. Initial physical rates and each fresh candidate
batch remain identical to those used by the log-rate GP.

The addition completed 100 follow-ups for seed 612: best SSE 1047.519508,
prey RMSE 3.269990 and predator RMSE 5.301338. Log-rate BO has slightly lower
total SSE in this seed; linear-rate BO has better predator but worse prey
RMSE. The [combined report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/comparison-with-linear-rates/README.md)
shows the three BO variants and both original sampling controls. The added
arm reuses verified initialization and exact-input prediction cache entries,
without importing other methods' training histories. Original runs were not
repeated or modified. Further seeds and longer budgets remain unselected.

**Implementation and recovery.** The paired runner separates physical sampling
from GP features and uses the shape-times-phase kernel. Its SQLite checkpoint
retains Halton positions and features, refined decimal periods and diagnostics,
actual rates, fixed prior fits, objective predictions and scores, failures,
acquisition values and training-record identities. Resume checks code, data,
runtime and configuration bindings; it restores fixed prior values and skips
saved objective attempts. Period-only candidate calculations return no SSE,
and selected objective calls reuse matched refined periods in the same worker.
The public first-step checkpoint passed score and selection checks before
resuming the approved pilot. Existing historical records retain their original
rates and meanings. A broader grid or additional seed requires another decision.

**Acquisition-candidate count comparison.** The subsequent seed-612 addition
uses 5,000 candidates per iteration for the linear-rate and log-rate GPs,
holding their initial observations, fitted priors, numerical evaluator and
100-follow-up budgets fixed. The shared continued-Halton stream is consumed
in larger batches, so candidate sets are not nested across counts after the
first iteration. Each method evaluates one selected objective query per step,
not 5,000 objective calls.

The [count-comparison report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/comparison-candidate-counts/README.md)
shows 50 versus 5,000 candidates. Endpoint SSE changed from 1047.519508 to
1076.022632 for linear inputs and from 1038.778858 to 1026.416010 for log
inputs. Both new runs completed all 100 attempts, and all 1,000,000 acquisition
scores and selected maxima were retained. The single-seed outcomes do not
establish a generally preferable count; the default remains 50. Orbit/phase
BO was not included in this addition. Previous reports and controls are reused
unchanged, with source hashes retained.

**Controlled count comparison.** The user subsequently required each
5,000-trial set to contain the exact original 50 trials at every matching
iteration. The [nested-run protocol](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/candidates-5000-nested/RUN.md)
preserves those original batches and adds 4,950 disjoint trials from the same
Halton stream per step. Only the two 5,000-candidate arms are rerun; the
initial data, fitted priors, solver and 100-follow-up budget are unchanged.
Use this corrected comparison for assessing candidate count; keep the
nonnested run above as historical evidence. Nesting controls trial generation,
but each sequential BO run still uses its own observed data and posterior.
The [corrected report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/comparison-candidate-counts-nested/README.md)
records completed 100-follow-up endpoints: linear-input SSE 1047.519508 →
949.072858 and log-input SSE 1038.778858 → 1056.371169 for 50 → 5,000 trials.
These mixed single-seed outcomes leave the general candidate-count choice open.

**Current candidate policy; implemented, not experimentally evaluated.**
The user chose `--candidates 10000` and `--retention-fraction 0.10`, now the
pilot defaults. The retention fraction is relative to the fresh count, giving
`K=floor(10000*0.10)=1000` extra contenders. Fractions must be finite in `[0,1]`;
zero disables retention, and noninteger capacities round down.
Retain the previous iteration's highest-scoring unevaluated contenders and
rescore them under the new posterior alongside fresh physical Halton points.
The first iteration scores 10,000 candidates; later iterations score at most
11,000 after removing duplicate and attempted physical rates. Select one
objective query and condition on its valid result before the next iteration.
Previously acquisition-scored points may become valuable again; completed
deterministic objective calls should be reused rather than repeated.

The user set a ceiling of 25,000 fresh candidates, enforced by the shared
acquisition configuration. This is not a target or a scheduled next test: evidence that 25,000 is
useful or necessary is absent. The 10 percent retention choice is provisional
too; the cost benchmark below used exactly 50 retained contenders, not 1,000.
It does not establish the cost or fitting benefit of the new default.
Existing checkpoints and the historical 50,000-candidate timing evidence
remain unchanged. These defaults do not authorize new experiments.
Three configuration tests cover these defaults and the ceiling. The API mismatch
recorded during the runner refactor was historical. The [implementation review](2026-11-30-bo-implementation-review.md)
records subsequent runner regression checks and their scope.

The 50-candidate arm is no longer planned for future comparisons, but its
completed records remain valid historical evidence. Each method saves its
next shortlist and actual fresh/retained indices and counts with its proposal.
Checkpoint/resume restores that shortlist and fixed initial GP parameters;
changing the fraction requires a new checkpoint. Retention has not been
shown to improve optimization. Its
additional acquisition cost and candidate counts must be stated explicitly.
See the [decision ledger](decision-ledger.md#current-default-10000-fresh-with-10-percent-retention--november-30)
for the selection, checkpoint behavior and measured fresh-only pilot scoring
cost. Only implementation and fake-objective tests were authorized; no new
ODE experiments or result regeneration ran, and all earlier results remain.

## Acquisition-candidate cost benchmark — November 30

The [MacBook benchmark report](../benchmarks/archive/2026-11-30/acquisition-candidate-cost/README.md)
records computational cost for linear and log GP inputs at saved initial
(50-observation) and late (150-observation) states. It used Matérn 5/2,
log-SSE targets, raw-SSE EI, fixed initial mean/SD and covariance parameters,
and one BLAS thread on the 24-GiB, 10-logical-CPU MacBook.

Each case scored 5,000, 10,000, 25,000 or 50,000 fresh candidates **plus
exactly 50 retained candidates**. Retention stayed fixed for this benchmark,
rather than scaling with the implementation's retention fraction. Five
timed repetitions followed one memory-profiled warm-up: 80 timed selections
in total. No ODE solve, period calculation, hyperparameter tuning or BO
continuation ran. Initial-state carryover is a controlled timing workload;
the first iteration of an actual BO run has no previous shortlist.
The cost results apply only to linear-rate and log-rate GP inputs. They do
not measure orbit/phase preprocessing, which requires period-derived features,
or establish that its acquisition search has the same cost.

**Selection and checkpoint storage: mean ± sample SD, milliseconds.**

| Fresh candidates | Initial linear | Initial log | Late linear | Late log |
| ---: | ---: | ---: | ---: | ---: |
| 5,000 | 17.7 ± 7.9 | 22.6 ± 13.5 | 21.0 ± 7.1 | 27.7 ± 9.4 |
| 10,000 | 31.1 ± 8.3 | 30.6 ± 9.2 | 37.4 ± 7.6 | 42.1 ± 7.4 |
| 25,000 | 59.4 ± 4.3 | 79.1 ± 10.8 | 92.3 ± 4.9 | 113.0 ± 6.7 |
| 50,000 | 122.9 ± 8.7 | 481.3 ± 366.6 | 201.6 ± 19.9 | 252.0 ± 59.9 |

The clock includes state reading, candidate preparation/filtering, GP
conditioning, input transforms, prediction, EI arithmetic, selection and
retention, serialization and two SQLite WAL commits. Temporary storage
fixtures do not add observations to the GP. Source copying, process imports
and full-run candidate generation are outside that clock.

**Sampled resident-memory increase above each process's baseline, MiB.**

| Fresh candidates | Initial linear | Initial log | Late linear | Late log |
| ---: | ---: | ---: | ---: | ---: |
| 5,000 | 7.9 | 15.0 | 21.5 | 20.9 |
| 10,000 | 21.0 | 22.2 | 61.9 | 54.9 |
| 25,000 | 58.2 | 70.5 | 167.5 | 172.8 |
| 50,000 | 126.5 | 192.6 | 347.5 | 307.5 |

RSS was sampled every 1 ms during warm-up only; the timed repetitions used
no memory sampler. These are resident-memory changes, not exact allocation
counts. Short peaks can be missed, and stage peaks overlap rather than add.

**Findings and limits.**

- At 50,000 fresh candidates in the late states, GP prediction took
  108–148 ms, ranking plus serialization about 53–54 ms, and EI arithmetic
  only 3.4–3.5 ms. No profiled case needed the high-precision EI fallback.
- Generating the current upfront grid for 100 follow-ups was measured
  separately: 63–611 ms across the tested counts. Raw grid storage grew
  from 15.3 to 152.6 MiB; sampled RSS increases during generation were
  30.6–302.1 MiB. These startup peaks are separate from selection memory.
- The initial-log 50,000-candidate case includes a 1.12-second wall-time
  outlier with only 0.21 seconds of CPU time. Its cause is unverified;
  do not interpret its mean as an intrinsic linear-versus-log speed gap.
- Historical fresh ODE calls had medians near 88 ms. Larger acquisition
  searches can therefore become comparable to or more expensive than a
  solve. Those historical timings are context, not a controlled end-to-end
  comparison; the selected rates also affect solver cost.
- This measures cost at four saved GP states, not whether larger candidate
  sets improve BO results. No candidate-count default changed in this study.

**Affordability relative to the solver; historical recommendation.**
The earlier recommendation of 25,000 fresh candidates plus 50 retained
contenders is superseded. The current default is 10,000 fresh plus up to
10 percent retained, and 25,000 fresh is only the upper ceiling. The
comparison below remains useful cost evidence with retention held at 50;
it neither selects 25,000 for a future run nor measures the new default.

For reproducing the earlier fixed-50-retained configuration, the setting is:

```text
--candidates 25000 --retention-fraction 0.002
```

The retained capacity is `floor(25000 * 0.002) = 50`. The new default fraction
`0.10` would instead retain up to 2,500 at that fresh count. In the earlier
fixed-50 configuration, the first iteration
would score 25,000 fresh candidates; later iterations would score at most
25,050 after duplicate and attempted-rate filtering. This example does not
change the current pilot defaults or require this comparison to run.

At the 150-observation states, the measured mean selection costs and projected
additional acquisition costs relative to 5,000 fresh candidates are:

| Fresh candidates | Linear selection | Log selection | Extra per 100 queries |
| ---: | ---: | ---: | ---: |
| 5,000 | 21 ms | 28 ms | Baseline |
| 10,000 | 37 ms | 42 ms | 1.5–1.7 s |
| 25,000 | 92 ms | 113 ms | 7.4–8.8 s |
| 50,000 | 202 ms | 252 ms | 18.6–23.0 s |

The projections include the difference in upfront grid-generation time and
assume the measured late-state selection cost throughout 100 queries. They
are not complete BO runtime forecasts. Relative to the historical solver
median near 88 ms, 10,000 candidates leave selection cheaper than a typical
solve; 25,000 make the costs comparable; 50,000 make selection more expensive
but remain affordable for the current pilot. Memory also fits the tested
MacBook workload. These conclusions cover only 50–150 training observations;
longer BO histories need a separate cost assessment. Affordability alone does
not establish improved fit quality or an optimal candidate count.

The [run record](../benchmarks/archive/2026-11-30/acquisition-candidate-cost/RUN.md),
[stage measurements](../benchmarks/archive/2026-11-30/acquisition-candidate-cost/stages.csv)
and [verification record](../benchmarks/archive/2026-11-30/acquisition-candidate-cost/audit.json)
retain the protocol, CPU/wall-time breakdown, stage RSS peaks, source hashes,
raw repetitions and replay instructions. Both figures are in the full report.

## Future figures and parameterization comparisons

The approved repair implements four representation families as five BO
configurations. Keep both rate variants and both equilibrium/speed variants
distinct in future progress and endpoint figures:

| BO variant | GP inputs | Implementation status |
| --- | --- | --- |
| Linear-rate GP | Bound-normalized physical rates | Implemented |
| Log-rate GP | Bound-normalized log rates | Implemented |
| Linear equilibrium/speed GP | Bound-normalized A/B/R/W | Implemented; no results |
| Log equilibrium/speed GP | Bound-normalized log A/B/R/W | Implemented; no results |
| Orbit/phase GP | Normalized log A/B/R plus cyclic phase | Implemented |

Here A=theta3/theta4 is prey equilibrium, B=theta1/theta2 predator
equilibrium, R=theta1/theta3 relative growth versus decay, and
W=sqrt(theta1*theta3) the overall speed scale. W is the small-oscillation
angular frequency near equilibrium, not generally the finite-amplitude orbit
frequency. See the [definitions and derivation sources](lotka-volterra-reparameterizations.md#equilibrium-based-shape-and-speed-coordinates).
Both linear and log A/B/R/W transformations use the analytic projected bounds
for normalization. These boxes define feature scales, not independently
feasible proposal domains. The phase kernel's periodic factor applies to
phase, not W.

Include the five BO configurations and agreed controls when presenting a new main
objective-progress or endpoint comparison. Parameter traces also need two
views: physical theta1..theta4 and the derived A/B/R/W, both at the candidate
minimizing the declared total loss. Derive coordinates for each seed's
incumbent before aggregating across seeds. Keep method labels and styles
consistent across both views. Linear-rate/log-rate GP names do not prescribe
the axis scaling of the physical-rate plots. A constant-population baseline
has no fitted rates; do not invent parameter traces for it.

Use matched physical initial points and fresh acquisition trials when comparing
these GP representations. Each method keeps its own retained shortlist under
the same retention policy; those points can differ as the histories diverge.
The phase GP also changes the covariance through
its periodic factor; identify that difference. Preparing phase features can
require a numerical period per fresh candidate, whereas A/B/R/W requires only
arithmetic. Their acquisition-preparation costs must not be conflated.

The equilibrium/speed GPs have no experimental results yet. Mark missing
coverage explicitly; do not add initialization-only stand-ins to old plots.
Preserve historical plot scope and labels. The later
[repair authorization](decision-ledger.md#approved-bo-implementation-repairs--november-30)
implements these modes without authorizing experiments.

## Conceptual workflow

This section defines the method's components and stages. It does not select
pending GP settings or replace the implementation snapshot below. For prose,
captions, and TODOs, apply the [writing guide](report-writing.md).

### One objective evaluation

The fixed inputs are the CSV observation times and populations, the ODE initial
populations, and the allowed rate bounds. BO proposes a normalized point
`z` in `[0,1]^4`. Map it to physical rates `theta=T(z)`, solve the initial
value problem, and compare the predicted populations with the CSV measurements
to calculate the selected loss `L(T(z))`. The selected linear or logarithmic coordinate
convention defines `T`; linear versus log remains open.

```text
Selected z -> physical rates theta=T(z)
theta + ODE initial state + CSV times
    -> configured integrator -> 27 predicted prey/predator pairs
    -> comparison with the 27 observed pairs -> 54 residuals -> selected scalar loss
GP training observation: (z, L(T(z)))
```

The solver returns population predictions; the loss calculation returns the selected loss.
An objective wrapper may perform both operations and save the selected input,
predictions, loss, elapsed time, and status together. That saved record is not
the return value of every individual operation. GP predictions and acquisition
calculations do not call the integrator.
The active runner carries normalized points through GP fitting, prediction,
and acquisition search; the objective receives physical rates. The
[current code trace](sampling-and-acquisition.md#current-code-conversion-path)
documents the single conversion boundary and checkpoint representation.

### Initialization and initial surrogate construction

Initialization is part of the overall BO procedure, distinct from its sequential
main loop. We first generate approximately 50 normalized Halton points. For
each point `z`, evaluate `L(T(z))` using physical rates at the integrator and
retain the normalized point and computed loss as a training pair, with failed
attempts recorded separately. These objective calls contribute to the total
search cost; physical rates are also retained to identify the evaluated model.

We use the normalized points and computed losses to construct the first
surrogate. We specify the shared coordinate mapping, modeled output
(selected loss or its logarithm), any output centering/scaling, prior mean and kernel, and a fixed numerical
diagonal regularization term. Choices informed by initial losses are
made after those losses are available; the outline does not require all settings
to be fixed before collecting data.

We tune the selected GP hyperparameters using a stated criterion, then condition
on the available training pairs to obtain the posterior. Its predicted mean and
uncertainty enter the first acquisition calculation. We also record the smallest
valid initial loss and its physical rate vector as the initial incumbent.

Initialization changes the observed coverage of the rate bounds, the training
data, the fitted GP settings and posterior, and the best observed starting loss.
It does not guarantee accurate predictions or a good final fit. Approximately
50 queries is the assignment's design size, not a universal requirement of BO.

### Sequential BO loop

At each iteration, we use the current GP posterior to calculate an acquisition
function and numerically optimize it over the allowed domain. This is an inner,
comparatively cheap numerical search: candidate acquisition locations and local
optimizer starts are not ODE objective calls. Select one normalized point `z`
and evaluate the objective using its physical rates `T(z)`. The acquisition
search finds an approximate optimum, not a guaranteed global maximizer or minimizer.

We record the outcome and add the new valid pair `(z,L(T(z)))` to the
training data. Before selecting another query, we condition
the GP on all available valid pairs. The next selection must use that updated
posterior. The mean baseline, kernel length scales, and amplitude stay fixed
after initialization. Conditioning changes posterior predictions, not these
prior parameters. Do not count the initial posterior calculation
twice merely because initialization and the loop both mention the GP.

```mermaid
flowchart TD
    A[Generate normalized Halton points] --> B[Map to physical rates; integrate ODE; compute selected loss]
    B --> C[Specify GP inputs, target, prior; tune covariance parameters once]
    C --> D[Condition GP on normalized points and computed losses]
    D --> H{Continue under declared budget and stopping rule?}
    H -->|Yes| E[Numerically optimize the acquisition function]
    E --> F[Map one selected point to physical rates; evaluate objective]
    F --> G[Record outcome; add valid data; update incumbent]
    G --> D
    H -->|No| I[Report best evaluated rates, loss, and completion counts]
```

The covariance tuning policy is closed: tune once on the valid initial design,
then condition on all accumulated observations with fixed covariance values.
The runner implements this policy, including checkpoint resume. If the initial data cannot support the specified
GP, report that policy as unavailable rather than entering a fictitious loop.
Apply declared stopping conditions, including any initial terminal outcome,
before requesting another objective evaluation.

### Counts, validity, and interpretation

- The 27 CSV times are observations within each solve, not 27 BO queries.
- Initial design points and follow-up queries use normalized coordinates `z`
  corresponding to physical rates `T(z)`; objective calls are separate from
  cheap acquisition evaluations and optimizer starts.
- Count attempted and successful objective calls separately. A timeout or
  invalid prediction has no computed loss and adds no GP target.
- A finite zero loss is a valid rate-estimation result. It cannot be logged;
  document the selected policy rather than relabeling it a solver failure or
  silently adding an offset. The current runner's exact-zero handling is
  described with its implementation behavior, not imposed by this diagram.
- GP targets are computed loss values or their declared transformations, not
  the measured prey and predator populations. Priors, targets, and numerical
  regularization must use consistent units; regularization is not evidence of
  measurement noise in the CSV.
- The incumbent is the best successfully evaluated physical rate vector so far,
  ranked by the declared population loss. Report species errors at that same vector; a low loss does
  not establish unique rates or a global optimum.

| Optimization | Variables adjusted | Criterion |
| --- | --- | --- |
| Rate estimation | Four physical population rates | Selected population loss |
| GP hyperparameter tuning | Selected surrogate settings | Separately specified fitting criterion |
| Acquisition optimization | Location of the next query | Chosen acquisition function and sign convention |

Posterior conditioning computes a distribution given the evaluated data; it is
not another search over physical rates. Solver validation, timing, and optional
surrogate diagnostics support the method but are not extra stages of every BO
iteration. Changes to their protocols require their own evidence and decisions.
See the [sources](#sources) for the distinction between initialization and the
main loop, GP conditioning, hyperparameter tuning, and acquisition optimization.

## Terminology

| Term | Meaning |
| --- | --- |
| Initial populations | ODE state at time zero; separate from search initialization |
| Initial design points | Normalized Halton points whose physical rates define the initial objective calls |
| Initialization | Initial design and objective data used to construct the first surrogate |
| GP training pairs | Normalized points paired with computed loss, with the selected target transformation |
| GP hyperparameter tuning | Estimation of surrogate settings using the stated criterion |
| Posterior conditioning | Calculation of the GP distribution given available training data |
| GP prediction | Posterior mean and uncertainty at a candidate rate vector |
| Acquisition trials | Locations scored under the current GP posterior |
| Retained candidates | Previously ranked unevaluated trials, rescored at the next step |
| Next evaluation point | One normalized point mapped to physical rates for the ODE objective |
| Objective evaluation | A solver call and the selected loss calculation |
| Objective attempt | A requested objective call, including failures without a computed loss |
| Incumbent | Rate vector with the smallest valid selected loss observed so far |

Use **Fresh candidates** and **Retained candidates** as acquisition-search
headers. Already attempted physical rates, including the incumbent, remain
ineligible for another objective call. L-BFGS-B applies only to initial GP
hyperparameter tuning; local acquisition runs belong to historical records.

| Current identifier | Meaning |
| --- | --- |
| `sampling.initial_points` | Shared normalized Halton initial design |
| `sampling.initial_rates` | Physical-rate convenience for solver benchmarks |
| `sampling.acquisition_trials` | Iteration-specific acquisition-search samples |
| `AcquisitionConfig.candidates` | Number of fresh acquisition trials |
| `AcquisitionConfig.retention_fraction` | Retained capacity relative to fresh count |
| `GPConfig.optimizer_restarts` | Restarts for fitting GP hyperparameters |

Earlier `search_starts`, `local_restarts`, and `matern` method names belong to
historical records. Current search methods are `bo`, `halton`, and `uniform`.
Use **Follow-up attempts** on progress axes that include failed solver calls.

## Components and responsibilities

| Component | Responsibility | Code |
| --- | --- | --- |
| Initial design | Generate normalized Halton points | `sampling.py` |
| GP surrogate | Tune hyperparameters, condition on computed losses, and calculate predictions | `surrogate.py` |
| Acquisition function | Score possible queries from the fixed GP posterior | `continuous_bo.acquisition_values` |
| Acquisition optimizer | Search the continuous bounds for a high acquisition score | `continuous_bo.optimize_acquisition` |
| Objective wrapper | Call the configured integrator, then calculate raw SSE from its predictions | `ode_objective.py` |
| Runner | Sequence attempts, save outcomes, and resume | `run_bo.py` |

The assignment's [Step 2 handout](../project_step_2.pdf) and
[lecture sources](../../lecture-slides/README.md) motivate the GP surrogate and
sequential acquisition loop. The numerical solver, GP, acquisition rule, and
acquisition optimizer have separate settings.

## One sequential BO iteration

The runner tunes covariance parameters once using only the valid initial design.
The mean baseline, when used, is computed from those same valid initial targets.
It saves the kernel's log parameters in `gp_tuning` (general runner) or
`priors` (paired runner) before
selecting an objective query. Resume restores these values without optimizing
them again; initial target statistics are reconstructed from the same prefix.

1. Collect the valid initial and follow-up observations.
2. Tune and save covariance parameters if no initial tuning is saved yet.
3. Condition on all valid observations with those fixed parameters when the
   dataset changes; reuse the posterior after failed attempts.
4. Score fresh and retained normalized trials and select one eligible point.
5. Map that point to physical rates, save the pending attempt, and evaluate it.
6. Save predictions and raw SSE or the actual failure outcome.
7. Include every new valid score before choosing the next query.

`gp_refit` records a posterior fit/conditioning calculation and `gp_fit_seconds`
its duration. `gp_hyperparameters_tuned` identifies the initial optimization
separately. A conditioning call uses `optimizer=None`, so it changes predictions
without changing the five covariance values. No objective call is made during
these GP calculations.

When a constant mean is used, estimate it from the valid initial targets and
hold it fixed alongside the fitted kernel length scales and amplitude.
Zero and fixed-constant means remain candidates for comparison; its scope is open.
Any future prior-retuning policy requires an explicit decision covering the
constant mean (when used) and all fitted covariance parameters on the same
schedule and accumulated observations. Independent mean-only or covariance-only
retuning is outside this study's policy. This is a study convention, not a
mathematical restriction on GP models.
The initial target SD remains the working default and is frozen during a run;
its alternatives are reserved for a later discussion.

A numerical acquisition search returns an approximate solution. The current
runner records exact-zero raw SSE as terminal; saved runs retain their own
recorded stopping policies.

## What each choice belongs to

Use `L` (or report notation `\mathcal L`) for the selected population loss,
`q` for its direct or logarithmic GP target, and `f=q/s0` for the scaled target.
Specify the prior form, tune its numerical parameters, and condition on the
available observations as distinct operations.

| Choice | Report status | Current implementation |
| --- | --- | --- |
| Population loss | Raw, species-scaled, or log-population; open | Raw SSE only |
| Rate coordinates | Shared linear or log mapping; open | Both supported |
| GP target | Loss and log-loss variants considered; comparison scope open | Raw SSE or log SSE |
| Prior mean | Zero and fixed-constant variants considered; comparison scope open | Zero or fixed initial mean |
| Kernel | RBF and Matérn 5/2 included in the planned comparison | Both supported |
| GP target scaling | Initial SD for now; discuss alternatives later | Fixed initial SD |
| Prior-parameter estimation | Mean baseline and covariance parameters fixed after initialization; closed | Initial mean and saved kernel, fixed during conditioning/resume |
| Acquisition | EI and LCB included in the planned comparison | `ei_raw`, `ei_log`, `lcb_target` in both CLIs |
| EI improvement scale | Compare or select explicitly | SSE or log SSE; log improvement requires log target |
| Acquisition search | No local refinement | Both runners: 10,000 fresh plus up to 10% retained |

The table records capabilities and decisions, not an approved factorial sweep.
The coordinate mapping, target, prior, and acquisition selections remain separate.
The detailed configuration below documents the raw-SSE runner's actual API.

The active runner requires the unsettled GP choices explicitly; numerical
optimizer defaults do not select a scientific model. `GPConfig` also supports
explicit diagnostic variants outside the runner's report shortlist.

| GP setting | Active runner | Default or requirement |
| --- | --- | --- |
| Inputs | Bound-scaled linear or log rates | Required shared `--coordinates` |
| Target | Raw SSE or log SSE | Required `--gp-target` |
| Centering | None or fixed initial mean | Required `--gp-centering` |
| Scaling | Initial target SD | Fixed throughout each run |
| Kernel | RBF or Matérn 5/2 | Required `--gp-kernel` |
| Initial length scales | Four independently fitted scales | 0.25 each |
| Length-scale bounds | In the selected GP input units | 0.01 to 10 |
| Kernel amplitude | Initial value and bounds | 1; 0.01 to 100 |
| Diagonal regularizer | Positive `alpha` in scaled-target variance units | Required `--gp-alpha` |
| Hyperparameter restarts | Separate from acquisition-search runs | 3 |
| GP fitting seed | Separate from the initial-design seed | 611 |

`GPConfig` requires named inputs, target, centering, kernel, and alpha values.
The GP helper accepts normalized points only. Its `inputs` field records the
feature convention rather than applying a conversion. The low-level unscaled
baseline remains available; current-SD/IQR scaling and Matérn 3/2 have been
removed. The helper and runner both restrict the mean
baseline to zero or the fixed initial target mean.

Target means and SDs are calculated from valid objective scores, not from CSV
population means. Frozen initial SD uses the valid initial targets with
`ddof=0`.
The GP predicts back in raw-SSE or log-SSE units before acquisition scoring.
A zero or nonfinite selected target scale makes that BO policy unavailable;
there is no silent switch to another scaling rule. A failed GP factorization
is also recorded as unavailable without assigning an objective score.

## Open sampling and representation choices

The selected policy uses one coordinate convention for the initial design,
GP inputs, and fresh follow-up trial sampling. Linear versus logarithmic
coordinates remains open as a joint choice. For bounds `L,U` and unit points
`u`, physical sampling uses `L + u*(U-L)` and log sampling uses
`exp(log(L) + u*(log(U)-log(L)))`. Both return physical rates to the solver.

The runner requires `--coordinates linear` or `--coordinates log` and derives
the initialization mapping and bound-scaled GP inputs from that one choice.
There is no implicit coordinate choice or independent GP-input override.
GP and acquisition interfaces now accept normalized points directly; see the
[conversion trace](sampling-and-acquisition.md#current-code-conversion-path).
Keep seed 612 and 50 initial points. Changing the initial mapping changes the
physical queries; saved scores are reusable only for identical numerical inputs.

A comparison of complete coordinate policies shares the underlying Halton
unit points and changes their mapping. A comparison that specifically isolates
the GP input transformation must instead hold the physical initial and trial
locations fixed and be identified separately. The retained raw-versus-log
GP-target comparison shares physical initial queries, the coordinate convention,
and per-iteration trial sets; each chain selects its own follow-up rates.
Neither geometric
coverage nor archived fixed-pool rankings settles the preferred representation.
See [sampling spaces](sampling-and-acquisition.md) for the tradeoffs.

## Consistency within runs and across comparisons

Use the same observations, initial populations, rate bounds, residual weights,
and solver configuration for initial, BO, and sampling-control objective calls.
Match the declared numerical accuracy policy rather than requiring identical
internal steps from an adaptive evaluator. Fit error against the CSV and
numerical error against a reference remain separate quantities.

Keep the selected population loss, coordinate mapping, GP target definition,
mean-model form, kernel family, initial target SD, and diagonal coefficient fixed
within a run. Estimate the constant mean, when used, and tune covariance
parameters once on the initial observations. Keep their values fixed together,
then include each new valid score in the posterior before another proposal.
Posterior predictions change as observations accumulate. Express covariance amplitude
and diagonal regularization in compatible scaled-target variance units, undo
mean/uncertainty transformations consistently, and use compatible acquisition
thresholds. Raw-SSE EI with a log-SSE GP uses the implied raw-SSE distribution.

Paired comparisons within one coordinate convention share initial physical
queries and scores, per-iteration trial locations, tuning procedure, and
follow-up budgets except for the factor studied. Each GP is fitted separately
and selects its own follow-up queries. Compute normalization constants from
each seed's initial scores for the selected target: the rule is shared, not
necessarily the numerical mean or SD across different targets or seeds.
Random streams have separate roles for initialization, acquisition trials,
GP fitting, and random controls; consistency does not require using the same
integer seed for every role. Match hardware and timing boundaries when making
runtime comparisons. Select the incumbent by the declared population loss and
report that loss, raw SSE, species RMSEs, and rates at the same candidate.
Raw SSE and species errors at a loss-selected incumbent can increase when the
selected loss improves; label them as diagnostics at that incumbent, not as
independently minimized traces.
For constant predictions, arithmetic means minimize raw and species-scaled loss;
geometric means minimize log-population loss. Use the corresponding objective
value on a loss-progress plot; retain the arithmetic-mean reference for raw-SSE
diagnostics.

The user selected matching coordinates for both sampling controls. Under
linear coordinates, random points are physical-uniform; under log coordinates,
they are log-uniform and must be labeled accordingly. Continued Halton follows
the selected mapping in either case. `run_bo.py` implements both: independent
unit-cube draws are mapped through the selected linear or log bounds. Saved
control metadata records `physical_uniform` or `log_uniform` and its label.

The conflicting CLI defaults are removed. The coordinate choice, GP target,
zero/fixed-initial mean model, kernel, positive diagonal regularizer, and
acquisition rule must be supplied before BO follow-ups. Input logs, GP-target logs,
kernel family, and acquisition rule remain separate design choices. The CSV
population-mean baseline is distinct from a mean of GP targets; initial-query
and acquisition-trial counts need not be equal.

## Report TODOs and supporting comparisons

Evidence for log choices has distinct scopes. The latest
[50-rate qualification](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/README.md)
checks the numerical evaluator and records a wide positive SSE range; it does
not compare BO policies. The earlier
[held-out GP diagnostic](../benchmarks/archive/2026-11-19/gp-target-and-acquisition-check/README.md)
improved typical prediction error and ranking with log targets, with mixed
raw-SSE RMSE. Those scores used the older folded RK8 evaluator, not the current
qualified RK4 candidate. Neither result proves superior BO outcomes or selects
log-rate coordinates. Stable acquisition arithmetic has a numerical rationale
separate from those empirical target comparisons.
All 54 observed populations are positive, making log-population residuals
mathematically valid for positive predictions; this does not establish a
multiplicative observation-noise model. The observed species SDs describe
population variation, not measurement-error variance. Neither supplies a
statistical optimality claim for the corresponding loss choice. This evidence
does not require an additional experiment unless it answers an approved open
question.


The November 24 report cleanup separates **decisions** (settings still to
select), **write-up** (method details to state), and **results** (measurements,
findings, or figures to supply). It changes presentation, not the approved
work. The [decision ledger](decision-ledger.md) remains authoritative for
selections and experiment approval. No experiments are launched by this cleanup.

### Agreed comparisons to preserve

- **Raw versus log GP predictions:** preserve the authorized comparison on
  matched held-out initial-design data; keep the physical queries and other
  GP settings matched, and record the evaluation procedure and findings.
- **Raw versus log GP targets during BO:** preserve the planned two sequential
  chains from the same 50 seed-612 initial observations, with 50 follow-up
  attempts each, Matérn 5/2, and expected improvement in raw SSE. Apply the
  current 10,000-fresh/10%-retained acquisition policy to both chains; no local
  optimization or candidate-count comparison is planned.
- **Acquisition-search effort:** the November 24 decision replaces the
  [earlier staged comparison](#staged-acquisition-search-comparison) with the
  selected samples-only policy; preserve that plan as history.

Include these findings in the report when they support the choices or results
being presented. Moving comparison reminders here does not cancel the work or
declare it complete. Solver qualification and remaining run settings still
govern readiness.

### Optional comparisons awaiting a scope decision

- **Acquisition trial count — closed for current work:** use 10,000 fresh
  candidates with 10% retention. The older 50-versus-5,000 comparison and
  proposed count ablation are retired; retain their dated evidence as history.
- **Deferred discussions:** revisit GP target scaling (none, frozen or updated
  SD, or a robust scale) and EI improvement in loss versus log-loss units.
  Keep initial SD frozen and raw-SSE EI as working defaults until those decisions.

- **Coordinate policy:** compare the complete linear and logarithmic policies
  using matched Halton unit points if evidence is needed to choose coverage.
- **GP input coordinates alone:** if this separate diagnostic is needed,
  compare linearly scaled rates and scaled log rates while keeping physical
  initial queries, trial locations, and applicable computed losses matched.
- **Predictive uncertainty:** undertake a separate empirical assessment only
  for a named uncertainty question; calculating posterior variance for an
  acquisition function does not require a calibration study.

Selecting a mapping, input representation, or kernel does not by itself
authorize an experiment comparing every alternative. Preserve existing
comparison records and approvals; do not infer a full factorial campaign.

### Details kept in supporting notes

The report describes the final method and its results. Keep routine input
validation, debugging, checkpoint recovery, and hypothetical failures in code
and run notes. Mention an issue in the report when it affects the implemented
method, measured budget, interpretation, or conclusions. Keep substantive
numerical-accuracy evidence and its limitations with the reported comparisons.

- For the agreed GP prediction comparison, retain the evaluation data,
  settings held fixed, procedure, and prediction-accuracy findings here or in
  its run record; include findings in the report when they support a selection
  or conclusion. Removing the standalone report reminder does not cancel it.
- Retain the complete initial rate--loss table with the initial-design
  records; summarize the losses and identify that table in the report.
- Record detailed hyperparameter initialization, bounds, optimizer, and
  restart settings with the fitted model; summarize the method and tuned
  covariance parameters in the report.
- If a log target is selected, specify the handling of valid zero SSE before
  using it; zero has no finite logarithm, and its treatment remains open.
- Record failed attempts, their budget accounting, and any stopping conditions
  with the run; explain consequential failures alongside reported outcomes.
- Train on computed losses from successful evaluations and retain the smallest
  valid score as the incumbent; failures add no GP target. Routine report
  descriptions need not repeat these eligibility qualifications at every step.
- Record the numerical regularizer's value, scaled-target units, and purpose;
  this is a method specification, not a request for another experiment.

## Where the loop lives

[run_bo.py](../code/python/run_bo.py) is the active assignment runner.
[surrogate.py](../code/python/lvfit/bo/surrogate.py) fits the GP;
[acquisition.py](../code/python/lvfit/bo/acquisition.py) constructs and optimizes
its acquisition. [sampling.py](../code/python/lvfit/bo/sampling.py) owns both Halton
samplers and the coordinate maps.

The earlier [700-query study](../benchmarks/archive/2026-11-17/bo-full-bounds/README.md)
is a saved comparison of one policy against controls. Its historical names,
settings, scores, and query budgets remain unchanged.

## Acquisition-search policy

For a selected loss `L`, distinguish EI in loss units,
`E[max(L_best-L,0)]`, from EI in log-loss units,
`E[max(log(L_best)-log(L),0)]`. The second requires a predictive model of
positive loss; the current helper supports it through a log-SSE GP.
Keep the improvement criterion fixed when isolating the effect of the GP target.
LCB is calculated in the declared GP target units, with its beta stated there.
Computing the logarithm of positive EI for numerical stability preserves its
maximizer; it does not select log-loss improvement.

The following identifiers describe the current raw-SSE implementation:

`AcquisitionConfig` holds the acquisition rule and its numerical search settings:

| Rule | Quantity maximized |
| --- | --- |
| `ei_raw` | Expected improvement in raw SSE, using the selected GP target distribution |
| `ei_log` | Expected improvement in log SSE; requires a log-SSE GP |
| `lcb_target` | Negative lower confidence bound in the GP target units |

With a log-SSE GP, raw-SSE EI integrates improvement under a lognormal
predictive distribution. With a raw-SSE GP, it uses a Gaussian predictive
distribution. EI is calculated in log arithmetic to avoid underflow; that
does not change the objective or turn raw-SSE EI into log-SSE EI.
LCB uses `mean - beta*SD`; `--lcb-beta` must be supplied explicitly for LCB.

**Earlier policy November 24 (`run_bo.py`):** draw a fresh scrambled Halton batch per
BO iteration (50 trials by default; count remains provisional) in bound-normalized physical or log coordinates corresponding to
the GP inputs. Score them with the current posterior and select the best
eligible location, with zero local optimizations. Only the selected location receives an objective evaluation;
the 50 trial scores are GP calculations. This is an approximate acquisition
search, not an established sufficient sample count for this objective.

The current samples-only implementation filters attempted physical rates,
scores eligible fresh and retained trials, and uses those scores for selection.
It omits the incumbent, which is already attempted. Local acquisition runs and
their flags are removed; historical snapshots preserve their earlier behavior.
No acquisition scores are cached across posterior updates.

### Sequence state, repeated locations, and reuse

In both runners, each acquisition scramble uses
`(run seed, BO iteration, stream 1)`. Larger
sample budgets share prefixes at a fixed seed and iteration. Samples may recur
across different iterations; their acquisition scores are recomputed using the
current posterior. The search is never restricted to one persistent finite pool.

Prior successful, failed, timed-out, and interrupted objective attempts are
excluded before query selection. Both runners also deduplicate candidates
by exact physical rates: distinct normalized points that round to the same
physical rates represent one candidate. Nearby distinct physical rates stay
eligible. The former `--duplicate-distance` option and
`AcquisitionConfig.duplicate_distance` field have been removed; there is no
proximity threshold awaiting selection.

A reusable acquisition score requires the same candidate, GP posterior,
target transformations, acquisition rule and parameters, including EI's
incumbent loss or LCB's exploration coefficient. A change to any of these
invalidates the score. An old low score does not exclude an unevaluated
point. Retained contenders are rescored under the updated posterior.
During a run both runners reuse shortlist scores while the fitted posterior,
criterion, improvement threshold and exact features match. The orbit method
keeps screening and refined scores separate. Restart rebuilds the posterior
and rescores the restored shortlist.
Candidate eligibility must still be checked independently of any cached score.

Each BO proposal saves candidate provenance, fresh/retained counts, acquisition
scores and their criterion, selected index, next shortlist, fitted kernel,
target mean/scale, GP warnings and proposal time. The attempted normalized
point and physical rates are saved with its objective outcome. Null scores
denote nonfinite acquisition values; only finite values can win. Raw-SSE EI,
log-SSE EI and target LCB are labeled explicitly. Acquisition scores are GP
calculations, not ODE calls.

Both runners save predictions in physical population units as little-endian
float64 pairs and reuse completed predictions only when their numerical
input and dependency bindings match. Observation changes require rescoring;
GP and report settings do not affect prediction identity. Failed or incomplete calls are not
successful prediction-cache entries. A reused worker or period alone does
not mean that complete population predictions were reused.

The general runner reuses completed predictions and matching scores from
other methods or seeds in the same compatible database. Through
`--initial-results`, a compatible source also supplies initialization and a
separate cache of completed predictions. Only the initial prefix is imported
into the new run's observations. Other cached results become observations
only after that run selects the corresponding queries; they do not enter
its GP merely because they are available. New imported initial records identify
their source in `reused_from`, record zero evaluation time, and leave solve
time empty. The original measured duration belongs to the source checkpoint.

The general runner uses checkpoint format 9 for this prediction cache and
an indexed completed-rate lookup. It rejects older or incompatible
checkpoints; historical runs keep their frozen replay code. The paired runner
uses format 5 with its own numerical binding and reference cache.
Different BO policies use new output directories. No automatic project-wide
cache or historical schema adapter was added. See the
[code README](../code/README.md#saved-results-and-failures) for the saved fields
and compatibility rules.

## Evaluator, failures, and resume

The [selected numerical design](lotka-volterra-objective.md#current-numerical-strategy)
uses a high-precision quadrature period and folded Numba RK4 population
predictions. The [November 24 qualification](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/README.md)
tested the physical-state version on 50 initial rates. The November 30
qualification below tests the log-state evaluator on saved initial and follow-up rates.

The runner requires an explicit solver. Direct `rk4` and `rk8` require `max_step`.
`quadrature_rk4` requires a starting `max_step` and an explicit quadrature/
refinement configuration. These options describe code availability. There is
no automatic switch to another solver, coordinate system, or period provider.
For new runs all solvers integrate log prey and log predator. Both BO and its
sampling controls use the same evaluator. A score imported from a physical-state
run cannot stand in for a new log-state evaluation. This is independent of the
GP's input coordinates and target transformation. See the
[fixed-rate qualification](../benchmarks/2026-11-30/folded-rk4-log-states/README.md).

The selected combination binds the period provider,
quadrature precision and resolution, population coordinates, and prediction
refinement policy to its records and reuse identity. Its solver diagnostics
are saved separately from GP and acquisition diagnostics. Reuse the saved initial
rate vectors, but do not relabel old evaluator scores or import incompatible
checkpoints as results from the new combination. GP and acquisition choices
are unchanged by this numerical design decision.

A reusable child process evaluates one query at a time. The 300-second default
wall-time limit includes worker startup, compilation, and communication. The
recorded `solve_seconds` measures the worker's objective call and can include
first-call compilation. These are not warmed Step 1 benchmark timings.
A timeout terminates the worker; the next query gets a new worker.

The SQLite record is saved as `pending` before the solver call, and committed
as `completed`, `failed`, or `timeout` afterward. An interrupted attempt stays
visible and spends one attempt; resume marks an unfinished pending record
`interrupted` instead of evaluating that rate again. Unexpected programming
errors are recorded and propagated. Both species' RMSEs come from the candidate
whose total raw SSE is being reported.

The database binds observations, source versions, bounds, shared coordinates,
solver settings, numerical library versions, Python version, and platform. BO policy settings are bound
separately when follow-ups begin. A short file lock gives one runner ownership
of an output directory; database write transactions cover only saved-state
updates, so readers remain usable during solves. Exact zero SSE stops that
method and identifies its query. Otherwise the requested attempt budget governs
completion; no convergence-based stopping threshold has been selected.

## Staged acquisition-search comparison

**Historical plan, superseded November 24.** The user selected 50 fresh
Halton locations per iteration with zero local refinement instead of this
effort sweep. Retain the following plan and review guidance as historical
context; they do not authorize further runs.

The earlier pilot specified 50 Halton samples with 0, 5, 10, or 15 L-BFGS-B
runs. Each arm shared the same 50 seed-612 initial scores and allowed 50
sequential follow-up attempts, holding the evaluator, GP policy, and
acquisition rule fixed.

| Stage | Halton samples | Candidate L-BFGS-B runs | Gate |
| --- | ---: | --- | --- |
| 1 | 50 | 0, 5, 10, 15 | Review before expanding |
| 2 | 100 | Retain counts after stage 1 | Review before expanding |
| 3 | 150 | Retain counts after stage 2 | Review retained comparisons |

The later sample counts were conditional, with no automatic elimination
threshold selected. The common acquisition effort for the retained raw-versus-log
GP-target comparison is now 50 fresh trial locations and zero local runs.

## Implementation status

Both runners expose fresh candidate count and retention fraction with the
shared 10,000/10% defaults. The general runner requires `--method` and
`--coordinates`; BO follow-ups additionally require the GP choices,
diagonal regularizer and acquisition rule listed above. The paired runner
requires `--methods` and exposes all five parameterizations. Its preflight-only
mode performs no solves. `--followups 0` evaluates only initialization.
Use the [code README](../code/README.md#search-the-full-rate-bounds) for the
interface and current checkpoint compatibility changes, including timing-host
metadata and rejection of older checkpoints for continuation. These code repairs
launch no experiments and do not qualify the selected numerical evaluator.

### Historical pruning guidance for stage reviews

The guidance below belongs to the superseded effort sweep, not the selected
samples-only policy.

Use loss progress, final loss, and runtime together when deciding which settings
to carry forward. Clear dominance is a proposed basis for pruning; no automatic
elimination rule or universal percentage cutoff has been adopted.

Let $b(q)$ be the best observed raw SSE after $q$ follow-up attempts, including
the shared 50 initial design points. Thus $b(0)$ is the common best initial SSE.

| Metric | Meaning | Role |
| --- | --- | --- |
| $b(50)$ | Best fit found at the agreed budget | Primary outcome |
| Average $b(q)$ over attempts 1–50 | How quickly good fits were found | Early progress |
| Total follow-up time | Actual cost of the BO run | Cost comparison |
| Acquisition-search time and evaluation count | Cost of additional L-BFGS-B runs | Explains overhead |
| Failed objective calls | Budget spent without obtaining scores | Reliability |
| Prey and predator RMSE | Which population benefits or suffers | Diagnostic breakdown |

The progress summary is

$$
A=\frac{1}{50}\sum_{q=1}^{50}b(q).
$$

Lower is better. This averages over attempt positions, not seeds, and equals the
discrete area under the best-SSE curve divided by the attempt budget. A failed
call consumes an attempt and leaves the incumbent unchanged. Both species'
RMSEs must come from the same candidate that minimizes total SSE.

Tracking final performance and best-observed loss over time is established
benchmarking practice. HPOBench reports both and includes optimizer overhead in
elapsed time. Its repeated-seed evaluation is distinct from our one-seed pilot.
[HPOBench study](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/93db85ed909c13838ff95ccfa94cebd9-Paper-round2.pdf)

After every arm finishes its 50 follow-ups:

1. Check that initial scores, solver, GP policy, acquisition, and query budget
   are matched.
2. Identify settings dominated by another: no better final SSE, no better
   average best-SSE progress, and no lower runtime, with at least one clear
   disadvantage.
3. Retain tradeoffs, such as better final loss at greater cost or faster
   early progress followed by worse final loss, until priorities are discussed.
4. Retain unresolved cases, including tiny differences, differences near the
   solver's numerical resolution, or crossing curves without a clear winner.

For example, these hypothetical results would make ten L-BFGS-B runs a
candidate for removal:

| L-BFGS-B runs | Final best SSE | Average best SSE | Time (s) |
| ---: | ---: | ---: | ---: |
| 5 | 900 | 1,020 | 120 |
| 10 | 930 | 1,080 | 180 |

The five-run setting performs better on both loss measures and costs less. If ten
runs instead reached SSE 850, it would offer a tradeoff worth retaining.

With seed 612 alone, pruning is a pilot decision, not evidence that a setting
is generally inferior. The 50 successive BO attempts are not 50 independent
repetitions and must not be treated as such in a significance calculation.
Absolute and percentage differences can be reported, but neither defines
"substantial" automatically. Small or ambiguous differences favor retention.

Poor performance with zero L-BFGS-B runs at 50 samples does not establish poor
performance at 100 or 150: more Halton samples could compensate for missing
L-BFGS-B runs. Retaining zero runs at the next sample count, when
affordable, tests this interaction. If it is omitted to save computation,
record that as a budget decision based on the preceding stage, not a result
demonstrated at the new sample count. Any such choice remains for user review.

## Sources

Relevant sections checked November 24, 2026. Read the source that addresses the
current question; this is a topic guide, not a requirement to read every link.
These sources explain algorithms and APIs. They do not establish our measured
results, select pending GP settings, or authorize new experiments.

### Assignment and course terminology

- [Project handout, Steps 1–4](../project_step_3.pdf), pages 1–2: required
  objective, initial queries, surrogate, BO loop, and report deliverables.
- [Lecture 20, slides 4–6](<../../lecture-slides/CSDS 611 - Lecture 20 - Bayesian Optimization - Surrogates.pdf>):
  initial query–target data, space-filling designs, and acquisition-based query
  selection.
- [Lecture 21, slides 2–3](<../../lecture-slides/CSDS 611 - Lecture 21 - Bayesian Optimization - Acquisition Functions.pdf>):
  initialization stage versus main loop, followed by acquisition optimization.
  Initialization belongs to the overall BO procedure; it precedes the
  sequential loop, not the entire procedure.

### GP and BO methods

- Peter I. Frazier, [A Tutorial on Bayesian Optimization](https://arxiv.org/pdf/1807.02811)
  (2018), Section 2 and Algorithm 1: initial experimental design, posterior
  updates, acquisition optimization, and objective evaluation; Section 3.2:
  hyperparameter estimation; Section 4: acquisition functions.
- C. E. Rasmussen and C. K. I. Williams,
  [Gaussian Processes for Machine Learning, Chapter 2](https://gaussianprocess.org/gpml/chapters/RW2.pdf)
  (2006), Section 2.2 and Algorithm 2.1: GP regression, conditioning, predictive
  mean and variance, and numerical calculation of predictions.
- The same authors,
  [Chapter 5](https://gaussianprocess.org/gpml/chapters/RW5.pdf), Sections 5.2
  and 5.4: model selection and hyperparameter tuning, including marginal
  likelihood and cross-validation criteria; distinguish these from posterior
  calculations with fixed hyperparameters.
- [BoTorch closed-loop example](https://archive.botorch.org/tutorials/closed_loop_botorch_only),
  sections Model initialization and Perform Bayesian Optimization loop: a
  worked separation of initial data, GP fitting, acquisition optimization,
  objective evaluation, and data updates. This batch, constrained example is
  supplementary; our implementation uses scikit-learn and SciPy.

### Implementation APIs

The versioned links below match the current
[dependency pins](../code/requirements.txt), scikit-learn 1.8.0 and SciPy 1.17.0.
Check the actual runtime as well before applying API advice; revisit these
links when dependency versions change.

- [scikit-learn GaussianProcessRegressor](https://scikit-learn.org/1.8/modules/generated/sklearn.gaussian_process.GaussianProcessRegressor.html):
  `fit`, `predict`, predictive standard deviation, kernel optimization,
  `n_restarts_optimizer`, `normalize_y`, and the diagonal term `alpha`.
  A GP hyperparameter-optimizer restart is separate from an acquisition-search
  restart; an API noise interpretation does not establish noise in our CSV.
- [SciPy Halton](https://docs.scipy.org/doc/scipy-1.17.0/reference/generated/scipy.stats.qmc.Halton.html):
  sequence generation, scrambling, random-state handling, and continuation.
  The generator's role in the initial design is separate from its use for
  cheap acquisition-search samples.
- [SciPy minimize with L-BFGS-B](https://docs.scipy.org/doc/scipy-1.17.0/reference/optimize.minimize-lbfgsb.html):
  bounded minimization, starting location, stopping tolerances, iteration and
  function-evaluation limits. Here its objective is an acquisition-derived
  function; calls to it are not automatically ODE objective evaluations.

For numerical integration and timing APIs, use the existing
[objective implementation references](lotka-volterra-objective.md#online-implementation-references).
Keep solver evidence and run-specific settings in the
[benchmark notes](solver-benchmark-notes.md) and originating run records.
