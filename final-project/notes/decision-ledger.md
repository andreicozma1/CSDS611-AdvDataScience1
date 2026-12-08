# Final project decision ledger

Updated November 30, 2026. This records the current choices that affect the project work. Run records remain the source for exact experimental settings and results.

## Linear-rate BO acquisition, kernel, and target comparisons — November 30

The user approved four comparisons in this order: EI in log SSE, LCB, RBF,
and a GP trained on raw SSE. Each changes one setting from the five-seed
linear-rate reference that tunes its GP once. The runs retain raw population
SSE, shared initialization, and the 500-follow-up budget. The LCB arm uses a
fixed coefficient of 2 in log-SSE units. The
[study record](../benchmarks/2026-11-30/linear-tune-once-bo-ablations/README.md)
documents the settings and results.

The user then approved retuning the same linear-rate GP after every 10 scored
follow-ups on seeds 612–616. The retunes update the mean, amplitude, and length
scales together. The initial target SD stays fixed. The same study record
contains this additional comparison.

## Linear sampling for GP input comparisons — November 30

Hold the linear map from the unit cube to the assignment's physical rate bounds
fixed when comparing GP input representations. Use it for the initial points,
fresh acquisition candidates, and sampling controls. Consider logarithmic
sampling only in a dedicated comparison of sampling policies. The report
briefly explains that a logarithmic map places more points near the lower
bounds and that the linear map gives equal-width physical intervals equal
shares of the sampling domain.

## Where to describe planned BO comparisons — November 30

Keep the planned comparison of RBF and Matérn 5/2 kernels with EI and LCB, and
the possible GP target and mean comparisons, in the study notes until results
are available for the report. The November 25 entries below retain the planned
comparisons and the settings to hold fixed.

## Default solver state — November 30

Use natural-log prey and predator as the internal state for all new project
integrations, across solvers, configurations and search methods. Keep physical
rates, initial populations, observation times and raw population SSE. This
supersedes the November 24 choice of physical state variables. Historical
physical-state results retain their original coordinates and source. A new
coordinate comparison must identify each implementation and qualify each
solver's accuracy at its own step or tolerance settings. Compensated log-state
RK4 recovered all 76 previously unresolved seed-612 trajectories. All 52
previously scored cases reproduced within 5.82 × 10⁻⁶ absolute raw SSE.
[Numerical evidence and qualification](../benchmarks/2026-11-30/folded-rk4-log-states/README.md)

## Orbit/phase acquisition screening — November 30

Use batched double-precision screening for the 64-node first quadrature
estimate on the assignment grid under the (55, 64) profile. Retain the
scalar screen for other profiles, near-equilibrium rates and unresolved rows.
Fully refine and rescore the ten leading candidates before selecting the
objective query. Keep refined phases for all GP training observations and
use screening ranks to retain unevaluated contenders. The full orbit/phase
run stays deferred. The [BO method note](bayesian-optimization.md) records the
eight-step replay and the timing scope of the first-batch benchmark.

## Authorized five-configuration seed-612 run — November 30

After the measured remaining cost reached 21–23 hours, the user selected
**Four BO + controls**: defer orbit/phase, preserve its partial results, and
finish linear/log physical-rate and linear/log A/B/R/W BO plus both controls.
Keep seed 612, 50 shared initial evaluations, 100 follow-ups, 10,000 fresh
candidates and 10% retention. The original checkpoint was interrupted safely;
the [six-method continuation](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/four-bo-and-controls/RUN.md)
reuses verified initial predictions and replays deterministic proposals in a
separate checkpoint. This changes the completion scope, not the GP preset,
numerical accuracy or acquisition settings. Orbit/phase is deferred, not failed.
The continuation completed 100 attempts per method on November 30. The
[results](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/four-bo-and-controls/REPORT.md)
record log equilibrium/speed BO at 848.32 SSE and linear-rate BO at 899.21.
Linear equilibrium/speed had 34 numerically unresolved attempts without scores;
all comparisons remain single-seed descriptions. No expansion was launched.

Before any scientific evaluation began, the user requested reconciliation
against the entire chat. The [decision audit](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/decision-reconciliation.md)
verified the actual scoped pilot selections and the later accepted repair
plan. Log-SSE target, fixed initial mean and Matérn 5/2 were selected in the
November 30 blocking questions, not newly invented for this run. Per-step
Halton and arm-local phase failure were adopted in the later repair plan.
The prepared command matches those selections; broader comparisons remain
separate and the preset is not a newly settled global winner. Launch may
proceed within the explicitly authorized 612/50/100/10k/10% scope.

After the implementation repairs, the user explicitly authorized five BO
configurations and both controls: seed 612, 50 shared initial queries and
100 follow-ups per method, 10,000 fresh candidates plus 10% retention.
Use the existing Matérn 5/2/log-SSE/fixed-initial-mean-and-SD/raw-SSE-EI
preset and qualified quadrature-period Numba RK4 profile. Save checkpoints
and present results before any additional seeds or longer budget.
The [execution record](../benchmarks/archive/2026-11-30/bo-five-parameterizations-10k-seed612/RUN.md)
owns the frozen sources, launch command, cost estimate, recovery and outputs.
The first complete follow-up is a launch checkpoint within the 100-query
budget, followed by continuation with unchanged settings. The older
implementation-only hold does not apply to this newly authorized run.

## Approved BO implementation repairs — November 30

Latest clarification: retire the 50-versus-5,000 comparison from active code,
tests and workflow instructions. Keep 10,000 fresh candidates and 10% retention
for current work. Preserve historical results and frozen launch snapshots;
the old renderer is retained only as archived source text. Older count-ablation
proposals below are history, not pending work.

The user authorized implementation of the complete repair plan, without
optimization experiments, historical-result regeneration or Overleaf edits.
This section supersedes older active-runner descriptions where noted;
historical execution records retain their original meaning.

Accepted scope and interfaces:

- Keep the general and paired runners separate, sharing configuration,
  feature mapping, sampling and reporting helpers. No new configuration framework.
- Implement five configurations: linear rates, log rates, linear A/B/R/W,
  log A/B/R/W, and log A/B/R plus cyclic phase. Generate paired physical
  trials first; do not sample the coupled ratio bounds as an independent box.
- Expose RBF and Matérn 5/2 for all representations; apply the periodic
  factor only to phase. Expose raw-SSE EI, log-SSE-improvement EI and
  target-scale LCB. Log-SSE EI requires a log-target GP; LCB requires beta.
- Raw SSE remains the only population objective. Keep fixed initial SD as
  public policy, with an unscaled low-level baseline. Remove active current-SD,
  initial-IQR and Matérn 3/2 branches, local acquisition refinement and its
  flags, and unused gp_coordinates. GP tuning still uses L-BFGS-B.
- Require explicit methods. Expose seed, initial/follow-up counts, solver
  starting cap/timeout and shared GP/acquisition settings. Preserve defaults
  of seed 612, 50 starts and 100 follow-ups, with the existing selected
  numerical evaluator/profile. Preserve the newer concurrent recorded
  default of 10,000 fresh trials, 10% retention and the 25,000-fresh ceiling;
  it supersedes the earlier 5,000/1% values in the approved plan text.
- Use deterministic per-step Halton batches in both runners, nesting prefixes
  across trial counts and preserving earlier batches on extension. Preserve
  initial sampling. Retire budget-dependent nesting from active execution.
- Each method owns its previous-ranked unevaluated shortlist and current
  posterior. Rescore retained points, exclude attempted physical rates and
  duplicates, and evaluate one selected query per step.
- New checkpoints separate immutable method settings from the execution budget;
  permit monotonic increases (100 to 500 means 400 more), preserve fixed priors
  and shortlists, and record extensions. Do not migrate old execution states.
- A numerical phase-feature failure stops that arm, not independent methods;
  never silently filter the failed phase candidate and continue. Failed,
  timed-out and interrupted objective attempts retain their accounting.
- Reuse predictions under exact numerical-input/dependency matching independent
  of GP/report changes; rescore against current observations. Missing numerical
  provenance fails closed. Keep cache eviction deferred; record entry/reuse counts.
- Derive report methods, actual counts and status from checkpoints. Support
  partial progress, common resolved-attempt endpoints, and explicit unavailable
  or unstarted methods without fabricated curves. Include physical and
  A/B/R/W incumbent views, deriving coordinates before cross-seed summaries.

Implementation ownership: the parent owns paired execution and documentation;
workers own shared GP/acquisition code, reporting, and general execution plus
numerical prediction reuse. All edits use native patches and preserve unrelated
working-tree/index state. Verification uses fake workers, pure mathematical
checks and temporary figures only. Implementation is complete. The final
Python 3.12 run passed 97 focused tests covering configuration, acquisition
arithmetic, five feature modes, both kernel families, fixed-prior conditioning,
resume/extension, retention, numerical prediction identity/rescoring,
mocked worker diagnostics and general reporting. Ruff and Pyright passed.
The pure phase/kernel tests ran; actual-solver integration tests did not.

Independent code review and integration checks found and corrected the RBF
phase-kernel construction, arm-scoped numerical unavailability, malformed
infinite acquisition scores, missing feature-source resume bindings, and
imported historical failures being treated as new-run outcomes. Reporting
now distinguishes full-budget completion, exact-zero termination, unavailable
and unstarted methods, including an exact fit during initialization.
Seven historical study inventories verified without changes. The retired
count renderer and its test are absent from active Python imports.
No new scientific result or performance claim follows from this work; ODE
experiments and Overleaf edits remain outside this implementation authorization.

## Orbit/phase BO comparison plan — November 30

The user initially selected **plan the comparison first**. After settling the
pilot decisions, the user authorized implementation and the seed-612 run with
both BO methods and both controls, saving checkpoints and presenting results
before any expansion. This does not authorize additional seeds or a longer run.
The original comparison used log-rate BO and an A/B/R/phase GP under one
shared setup. The user subsequently authorized the linear-rate addition
recorded below. The broader RBF/Matérn by EI/LCB comparisons remain separate.

For this comparison the user selected Matérn 5/2, a log-SSE GP target, a fixed
initial constant mean, raw-SSE EI, and **50 feasible acquisition candidates
per iteration**. The orbit/phase GP needs an additional periodic phase factor
with known period one; this is a comparison of adapted BO specifications,
not an isolated coordinate-scaling claim. No global GP winner is selected.
The user subsequently selected `A = theta3/theta4`, `B = theta1/theta2`, and
`R = theta1/theta3` for the planned orbit GP. This replaces rate-4 ratios in
the BO plan only; the implemented DE baseline still uses its original basis.
After reviewing their rationale, the user retained GP input logs provisionally
for this first two-method comparison. The rationale is a relative-change
similarity assumption over wide positive ranges, not solver precision or a
measured input-log advantage. Keep unit normalization distinct from the
nonlinear logarithm and keep input logs distinct from the selected log-SSE
target. The later linear/log input comparison is recorded below.

Share 50 linearly mapped physical initial Halton evaluations and their valid
scores within each seed, transform those observations into the two GP representations,
and retain the quadrature-period Numba RK4 nine-halving profile. Maintain
the settled fixed-prior/updated-posterior schedule and working initial-SD
target scaling. Keep common physical-uniform and continued physical-Halton
controls. The user selected **matched linear physical-rate acquisition trials**:
generate a fresh common batch of 50 usable physical rates each step, then
transform it separately for each GP. This choice decouples Halton sampling
from logarithmic GP features. It does not generate independent shape/phase
proposals, need an inverse mapper, or replace queries with canonical aliases.
Accurate forward phase features still require refined periods and recorded
actual rates. Do not extend the DE mapper solely for this BO comparison.

The user selected a **seed-612 pilot, then review**, with 50 shared initial
objective attempts and **100 follow-up attempts per included method**.
After the distinction between BO methods and controls was clarified, the user
explicitly included both controls: continued scrambled Halton and independent
uniform random search over the physical bounds. Thus the pilot has four
methods and **450 planned objective attempts**: 50 shared plus four times 100.
Neither control uses a GP or acquisition scores. Adding seeds or extending
the budget is deferred until the pilot's results and measured cost are reviewed.

Continue the initial scrambled Halton sequence after its first 50 points,
using successive 50-point batches as the common BO acquisition candidates.
Do not rescramble each step. The continued-Halton control instead evaluates
one successive point per follow-up. Cache reuse does not transfer the other
method's observations into a GP: a selected point enters that method's data
only when its own objective attempt supplies a valid score.

The user selected the current numerical GP tuning preset: initial length
scales 0.25 with bounds [0.01,10], initial covariance multiplier 1 with bounds
[0.01,100], L-BFGS-B marginal-likelihood tuning with three additional starts,
and tuning RNG seed 611. Use these length-scale values for the phase kernel's
own length parameter too; its period remains one. The fixed diagonal is
**alpha = 1e-10** in squared standardized-target units. Record fitted bound
hits; do not silently widen bounds. These are pilot settings, not proven optima.

The user selected **stop the pilot and investigate** if a required phase
feature is unresolved or times out. Save the physical candidate and numerical
evidence; do not skip it, refill the batch, or silently reduce the candidate
count. Physical bounds hold by construction. Exclude previously attempted
physical rates, including failed attempts; phase periodicity belongs in the
kernel and is not grounds to exclude distinct physical rates on its own.
An objective failure after selection still spends an attempt and supplies no
training score under the existing failure policy. Programming errors stop.

Period/feature computation belongs in BO runtime. Keep unselected trial scores
out of both GPs, and retain shared preprocessing and cache reuse in cost records.
Record checkpoints sufficient to resume the same batches and fixed prior.
The implemented entry point is `code/python/run_orbit_bo.py`; the retained
launch snapshot and recovery commands are in the
[pilot execution record](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/RUN.md).
The first real-data path completed 50 initial and four follow-up attempts;
stored predictions reproduced SSE/RMSE and both selections maximized recorded
EI on the common batch. The checkpoint was resumed without initial retuning.
The orbit GP's phase length scale reached its upper bound of 10; retain it
and report the bound hit rather than changing the preset midrun.
The pilot **completed** all 450 logical objective attempts with no failures
or timeouts; 37 reused identical successful predictions, leaving 413 new
objective solves. All 5,050 required phase-feature records completed. Recorded
compute-session wall time was 466.110 seconds, including 440.711 seconds in
feature calls. These paired, cached timings are not standalone method costs.
Endpoint SSE: uniform random 1022.522774, rate-input BO and continued Halton
1038.778858, orbit/phase BO 1102.161866. Rate-input BO reached its best candidate
at follow-up 2; Halton reached the same candidate at 54. All endpoints exceed
the constant-mean SSE of 907.382781, although rate-input BO and Halton improve
prey RMSE while worsening predator RMSE relative to that reference.
The [saved report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/README.md)
contains plots, rates, species metrics, and the fitted-prior details. The
checkpoint audit confirmed source hashes, physical sampling, fixed priors,
training-data isolation, acquisition selection, stored predictions and scores.
One seed does not establish a general method ranking. The original four-method
pilot ended at 100 follow-ups per method; the subsequent linear-rate addition
is recorded below. Overleaf report edits remain outside this request.
The self-contained draft is in the
[BO method note](bayesian-optimization.md#planned-orbitphase-bo-comparison--november-30).

## Linear versus logarithmic GP rate inputs — November 30

The user requested non-logarithmic, linear rate inputs alongside the existing
methods and integrated figures. Add `linear_bo` with
`z_i = (theta_i-lower_i)/(upper_i-lower_i)`. This changes the GP inputs, not the
physical sampling or log-SSE GP target. Keep Matérn 5/2, fixed initial target
mean/SD, raw-SSE EI, initial-only covariance tuning, and the same numerical GP
preset. Estimate the linear GP's covariance parameters separately from the
shared initial observations rather than copying the log GP's fitted values.

Use the same seed-612 physical Halton initialization and successive 50-point
acquisition batches, full bounds, evaluator, and 100-follow-up budget. Preserve
the original four-method checkpoint. Import its 50 initial observations into
the new checkpoint and keep other-arm predictions in a separate exact-input
cache; they enter this GP only after its own query selection. Validate shared
data, evaluator, acquisition, runtime and unchanged numerical source hashes.
Record the original checkpoint hash and the new runner version.

The new arm completed **100/100 follow-ups**, with no failures/timeouts:
56 fresh solves and 44 reused scores. Its two compute sessions totaled
9.326713 seconds. Best SSE **1047.519508**, at follow-up **53**; prey RMSE
**3.269990**, predator RMSE **5.301338**. Log-rate BO reached lower total SSE
**1038.778858** in this seed, with better prey but worse predator RMSE. Uniform
random search remains the lowest tested endpoint at **1022.522774**. These
single-seed outcomes do not establish a general input-transform preference.

The [linear-arm record](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/linear-rate-bo/RUN.md)
contains its checkpoint and replay commands. The
[combined report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/comparison-with-linear-rates/README.md)
includes all five methods in the total-SSE, species-error, and rate-trace
figures. Original results and snapshots remain unchanged. No extra seed or
budget extension ran. The combined renderer requires a separate destination
and verifies the imported GP policy and numerical sources before merging.

## Acquisition search with 5,000 candidates — November 30

**Historical nonnested run.** Retain the outcomes below, but use the nested
rerun described next for the controlled candidate-count comparison.

The user requested two BO configurations with 5,000 acquisition candidates per
step. Interpreted these as the linear-rate and log-rate variants from the latest
comparison. The optional blocking pair question returned no answers; execution
followed that stated default, not an inferred selection of the orbit/phase arm.

Retain seed 612, the shared 50 physical Halton initial observations, 100 actual
follow-up attempts per method, full bounds and the same evaluator. GP policy
and fitted initial prior values match the corresponding 50-candidate runs
exactly. Evaluate raw-SSE EI at all 5,000 candidates before selecting one
objective query. No local refinement or prior retuning is added.

Continue the selected Halton stream with larger batches. Both new methods
receive identical batches, but the 50- and 5,000-candidate trial sets are not
nested after the first iteration because their batch boundaries differ.
This compares sequential BO under the two acquisition-search budgets; it is
not a fixed-posterior or nested-candidate diagnostic.

Both new methods completed 100/100 follow-ups, with no failures or timeouts.
Their recorded compute sessions totaled 28.064573 seconds: 199 fresh solves
and one exact cached score, plus reused initialization. All 200 proposals
recorded 5,000 acquisition values; each selected index maximized the recorded
EI. Priors remained fixed and training histories stayed separate.

| GP inputs | 50-candidate SSE | 5,000-candidate SSE |
| --- | ---: | ---: |
| Linear rates | 1047.519508 | 1076.022632 |
| Log rates | 1038.778858 | 1026.416010 |

More acquisition candidates helped the log-input run's total SSE but worsened
the linear-input run in this seed. Species tradeoffs remain visible in the
report. Uniform random retained the lowest tested endpoint, 1022.522774.
These results do not select a general candidate-count default; the CLI default
remains 50. No extra seeds or longer objective-query budget were launched.

The [run record](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/candidates-5000/RUN.md)
contains source snapshots, checkpoints and replay commands. The
[count-comparison report](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/comparison-candidate-counts/README.md)
includes both input representations at both candidate counts and the existing
sampling controls. Original runs and reports remain unchanged.

### Correction: nested candidates at every corresponding step

The user requested exact nesting: each 5,000-candidate batch must contain the
original 50 candidates at that same BO iteration. Preserve the original
50-candidate histories and rerun only the linear-rate and log-rate
5,000-candidate arms with seed 612 and 100 follow-up attempts each.

For step t=1,...,100, zero-based indices in the same scrambled Halton stream
are `[50+50(t-1), 50+50t)` for the baseline and
`[5050+4950(t-1), 5050+4950t)` for the extras. Initialization, all baseline
batches, and all extra batches are disjoint. Both new arms receive the same
physical trials. Initial observations, initial fitted priors, acquisition
criterion, numerical evaluator and follow-up budget remain unchanged.

Each arm conditions on its own accumulated valid observations. A larger
nested trial set guarantees no smaller maximum acquisition score for an
identical posterior, not a better measured SSE across diverging BO histories.
No same-posterior diagnostic, new seed, or query-budget extension is added.
The CLI candidate-count default remains 50.

The [nested run](../benchmarks/archive/2026-11-30/bo-rate-vs-orbit-phase-pilot/candidates-5000-nested/RUN.md)
and its separate `comparison-candidate-counts-nested/` report own the
corrected evidence. The earlier nonnested data and reports are preserved.

Completed both nested runs through 100 follow-ups: 200/200 successful attempts,
199 fresh solves and one exact cached score, 27.307408 recorded compute seconds.
Linear-input SSE changed from 1047.519508 (50 trials) to 949.072858 (5,000);
both species' RMSEs improved. Log-input SSE changed from 1038.778858 to
1056.371169; prey RMSE worsened while predator RMSE improved slightly.
The nested linear-input endpoint beat both sampling controls in this seed,
but remained above the 907.382781 constant-population reference. Nesting,
all acquisition maxima, exact fixed priors, score calculations and own-arm
training were verified. This does not select a generally best trial count.

### Next candidate policy: 5,000 fresh plus up to 50 retained

**Historical policy, superseded by the 10,000-fresh/10-percent default below.**

The user selected fresh candidates plus top-K carryover, set K=50, then
requested independent fresh and retained counts rather than a fixed combined
count. For the next policy use 5,000 fresh physical Halton candidates plus up
to 50 unevaluated contenders retained from the preceding iteration. The first
iteration has no carryover; later iterations score at most 5,050 distinct
candidates. Drop the 50-candidate arm from future comparisons; preserve all
completed 50-candidate results and their original interpretation.

Retain the highest-acquisition unevaluated candidates using the preceding
iteration's ranking. At the next step, recalculate their scores under the
current posterior alongside the fresh candidates. Exclude attempted physical
rates and duplicate candidates before selection, evaluate one objective query,
and condition on its valid result before the next proposal. Do not exclude
an unevaluated point merely because it previously had a lower acquisition
score. This policy does not introduce local refinement or prior retuning.

In the completed nested pilot, 200 proposals ranked 5,000 candidates each:
proposal time excluding GP conditioning totaled 1.596566 seconds, about
7.983 ms per proposal. This includes coordinate transformations and acquisition
arithmetic, not just one isolated prediction operation. Cheap acquisition
work is demonstrated for this workload, not for arbitrarily larger histories.

**Implementation status:** implemented at the user's subsequent request;
no carryover experiment has run. The pilot defaults are now `--candidates 5000`
and `--retention-fraction 0.01`. The latter is relative to fresh candidates:
`K=floor(fresh_count * retention_fraction)`, with valid fractions in `[0,1]`.
Zero disables carryover. The first iteration has no shortlist, and subsequent
iterations retain at most K finite-score unevaluated contenders. Selection
uses the preceding iteration's ranking, with stable original-order tie breaks;
all retained points are rescored under the current posterior before selection.

Each method saves its candidate Halton indices, actual fresh and retained
counts, and next shortlist in the proposal before the objective call. Resume
restores that method's saved shortlist, including after an interrupted call;
attempted points remain excluded. Schema 3 binds the fraction and computed
capacity, and rejects resuming under different settings. Historical checkpoints
require their frozen source snapshots. Read-only initialization imports may
differ in candidate-count/retention settings but must match the evaluator,
data, initial design and other scientific inputs. Do not relabel existing runs
as carryover results. Adding 50 retained
points to 5,000 fresh points increases the scoring budget by up to 1%; a future
comparison must disclose the counts rather than claim identical total budgets.

The implementation request explicitly prohibits experiments for now. Focused
tests use a fake objective; existing checkpoints and source snapshots remain
unchanged. No new scientific results are implied by the code or report edits.

### Candidate-budget affordability and next test recommendation — November 30

**Historical recommendation, superseded.** The later decision treats 25,000
fresh candidates only as a ceiling, not a planned next test. The calculations
below retain the earlier fixed-50-retained comparison for reference.

The user asked to remember and save the recommendation of **25,000 fresh
acquisition candidates plus 50 retained contenders** as the next configuration
to test. Keep retention fixed at 50 in that comparison. Active defaults and
completed runs remain unchanged; this record does not authorize another run.
For that earlier fixed-50-retained proposal, the command setting was
`--candidates 25000 --retention-fraction 0.002`. The then-current default
fraction `0.01` would instead retain up to 250 at that fresh count. The first
iteration has no carryover; subsequent iterations score at most 25,050
eligible candidates. No CLI default was changed.

The [cost benchmark and solver comparison](bayesian-optimization.md#acquisition-candidate-cost-benchmark--november-30)
support affordability, not improved optimization quality. At 150 observations,
25,000 candidates cost 92–113 ms per selection versus 21–28 ms at 5,000.
Holding that late-state cost throughout 100 queries, the additional selection
and startup work is approximately 7.4–8.8 seconds. The tested 50,000-candidate
workload is also feasible, but costs more. Longer training histories and the
effect on BO fit quality remain untested.

### Current default: 10,000 fresh with 10 percent retention — November 30

The user selected a provisional default of **10,000 fresh acquisition
candidates plus up to 10 percent retained contenders**, relative to the
fresh count. The active pilot defaults are `--candidates 10000
--retention-fraction 0.10`, giving a capacity of 1,000 retained contenders.
The first iteration has none; subsequent iterations score at most 11,000
distinct unattempted candidates. Only one objective query is evaluated.

The ceiling for future consideration is **25,000 fresh candidates**. The
shared acquisition configuration rejects larger fresh counts. This supersedes the recommended
25,000/50-retained next test: 25,000 is not a target, and there is no evidence
that it is useful or necessary. Historical 50,000-candidate benchmark results
and frozen code are preserved as evidence, not future study options.

The 10 percent retention rule is a chosen default, not a measured optimum.
The completed cost study used only 50 retained candidates at each fresh count;
it does not establish the cost or BO benefit of retaining 1,000. New defaults
require a new checkpoint; existing runs are not rewritten. No scientific
experiments are authorized by this policy change.
Three focused budget-contract tests pass. Broader pilot integration checks
encountered API mismatches during the concurrent runner refactor; they are not
reported as passing. No experiments were started.

### Cache and exact-duplicate consistency repairs — November 30

The user requested that both runners reuse completed ODE results, exclude
exact duplicates before query selection and keep nearby distinct rates
eligible. These repairs are implemented:

- The general runner now reuses completed results within its compatible
  database and from explicitly imported compatible checkpoints. Imported
  follow-ups remain outside GP training until that run selects those queries.
  Failed or incomplete calls are not successful prediction-cache hits.
  The pilot's existing completed-result reuse remains in place.
- Acquisition eligibility uses exact physical-rate identity, including
  distinct normalized points that round to identical rates. The proximity
  exclusion option `--duplicate-distance` and its configuration field were
  removed. A final duplicate guard also prevents a repeated objective call
  if the acquisition selector violates that contract.
- The general runner's new checkpoint format is 8. Older checkpoints and
  results are unchanged and retain their frozen replay code; no schema
  migration or global cross-study cache was added.
- Acquisition-score reuse requires an unchanged candidate, posterior,
  transformations, acquisition rule and parameters, including its incumbent
  or exploration coefficient. Saved score diagnostics are not a lookup cache;
  retained points are rescored after a posterior update. No general
  acquisition-score cache was introduced by these repairs.

Verification comprised 51 focused tests, Ruff and Pyright. No scientific
experiments accompanied the repairs. The later candidate-cost benchmark is
separate timing evidence for linear/log rate inputs, not orbit/phase feature
cost or evidence that more candidates improve BO fits. Current defaults
remain unchanged by this documentation update. See the
[method note](bayesian-optimization.md#sequence-state-repeated-locations-and-reuse)
and [code README](../code/README.md#saved-results-and-failures).

## Future BO figures: four parameterization variants — November 30

The later approved repair resolves the equilibrium/speed transformation as
two configurations, linear and logarithmic, giving five configurations across
these four families. They are now implemented with fake-worker verification;
neither equilibrium/speed configuration has experimental results. The
original figure decision below is retained as its decision history.

The user requires both rate-input variants and the interpretable coordinates
in future BO figures, then explicitly selected keeping orbit/phase as a
fourth main variant. The main comparison therefore includes:

1. Linear-rate GP: normalized physical rates.
2. Log-rate GP: normalized logarithms of the physical rates.
3. Equilibrium/speed GP: A=theta3/theta4, B=theta1/theta2,
   R=theta1/theta3, W=sqrt(theta1*theta3).
4. Orbit/phase GP: the existing log-A/B/R and cyclic-phase representation.

The equilibrium/speed variant uses those quantities as GP inputs, not just
as labels on a plot. Its input normalization/log transformation remains to
be specified before implementation. The first, second and fourth variants
exist in the pilot; the third is selected but not implemented or measured.
Keep phase and W distinct: W is a speed scale, not a fractional-cycle angle.
Do not rename historical orbit/phase results as equilibrium/speed results.

Future objective-progress and endpoint comparison figures must identify all
four main variants and the previously agreed controls. Parameter-trace figures
must include physical theta1..theta4 and a companion A/B/R/W view, using the
same total-loss incumbent in both. Compute derived coordinates per seed and
candidate before computing cross-seed summaries; ratios of mean rates are
not means of the corresponding ratios. Linear/log rate labels identify GP
inputs, not a mandatory logarithmic axis for physical-rate traces.

Hold the physical initialization, fresh trial mapping, observation data,
evaluator and objective budget matched across a parameterization comparison.
Report each GP's actual inputs and kernel: the phase variant's periodic
kernel factor is a covariance change as well as a coordinate change.

The user selected four main variants after being told that 5,000 fresh
orbit/phase candidates over 100 steps can require up to 500,000 numerical
period-feature requests. Equilibrium/speed feature construction needs only
algebra on candidate rates; the selected objective evaluator still computes
its own numerical period and populations. Keep feature-preparation cost
separate from GP acquisition scoring and selected objective-call cost.

This records the future comparison/figure policy, not execution approval.
No code or figures changed in this update. Preserve earlier results and
label incomplete coverage explicitly; do not fabricate an equilibrium/speed
BO curve from another method's trajectory. The experiment hold remains.
The definitions and source interpretation are in
[the reparameterization note](lotka-volterra-reparameterizations.md#equilibrium-based-shape-and-speed-coordinates).

## Unified orbit/phase baseline optimizer — November 30

The user requested a self-contained replacement for the historical sequence
that reached 495.6877 SSE. They selected orbit/phase coordinates and a single
differential-evolution optimizer, without local refinement. Use one fresh
scrambled Halton population and one explicit proposal budget; do not import
the historical fit or earlier candidate lists into initialization.

The user corrected the proposed use of log-state DOP853 for search scoring
and selected the existing quadrature-period Numba RK4 evaluator with the
[recorded nine-halving profile](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/numerical-settings-extended.json).
That run started refinement at `1/256` and used original-population
coordinates. The 50-rate qualification and reproduction of the historical
candidate support that evaluator, not efficacy or full-box qualification of
the new optimizer. A folded RK4/RK8 comparison was not selected.

The implementation is archived in
[`fit_orbit_phase.py`](../benchmarks/2026-11-30/consistent-log-state-500-seed612/code-snapshot/python/fit_orbit_phase.py), documented in the
[archive notes](../code/archive/retired-tools/README.md#orbitphase-search).
Its three log rate ratios and fractional timing reconstruct an in-bounds
physical rate vector before scoring at the actual CSV times. Integer-cycle
aliases do not establish unique rate recovery. Quadrature used to construct
the proposal is distinct from the refined physical-rate objective evaluation.
The search uses actual RK4 scores, not a phase-only proxy loss.

Retain raw SSE and the same initial populations, observation times, and full
assignment bounds. A prey RMSE cap is an explicit run setting and must be
checked during selection and on the verified finalist. Keep independent
quadrature/DOP853/Radau verification for finalists only, separate from search
scores and budget accounting. Preserve all historical records and report results.

No fitting experiment is authorized by this implementation. The seed,
population size, proposal budget, output location, and any prey cap still need
to be specified before launch. Focused analytic/mocked-solver checks do not
show that the new search reaches 495.6877 or improves runtime. The command
records attempts and interruptions but does not implement exact DE-state resume.

## GP target and mean comparisons remain open — November 25

The user clarified that direct/log GP targets and zero/constant mean functions
may both be compared, rather than requiring a single selected target or mean.
Label these as variants considered for comparison, with pending markers for
comparison scope. Inclusion, combinations, and run budgets remain undecided;
this does not expand the four planned kernel/acquisition pairs into a
16-configuration campaign.

Hold target and mean fixed within a kernel/acquisition comparison. A separate
target comparison varies only the GP target while preserving the population
loss and acquisition criterion, with shared mean form, kernel family, and
estimation policy. A separate mean comparison varies the mean form while
preserving the target, kernel family, and acquisition criterion. Prior values
are estimated separately for each GP specification. Identify those
factors in results whenever varied. A constant mean still uses its fixed
initial value, with the kernel length scales and amplitude also fixed after
initialization. This edit changes report wording, not code or experiments.

## Kernel and acquisition comparison in the report — November 25

The user approved organizing the report around shared settings, compared
factors, method-specific settings, and genuinely undecided values. RBF and
Matérn 5/2 kernels and EI and LCB acquisitions are included in a planned crossed
comparison. They are not pending single-winner selections. The configuration
overview lists the four kernel/acquisition pairs without expanding other
unsettled factors into a full configuration grid.

Keep the component method sections, then separate Experimental Setup and
Optimization Results. State the shared objective, evaluator, coordinates,
initial observations, GP target/mean within each comparison, scaling/tuning
procedure, acquisition-search effort, and evaluation budget once.
Compare acquisitions within each kernel and
kernels within each acquisition. Each run has its own posterior after queries
diverge. Keep the fixed prior-parameter policy unchanged.

The acquisition table has one row per method, with EI improvement scale and
LCB target units/coefficient beside the appropriate method. Other unresolved
values remain highlighted. Planned plots use kernel-specific panels with
consistent EI/LCB and control styles; endpoint tables identify kernel and
acquisition separately. These are report and comparison-plan edits only: no
experiment was launched, no code policy changed, and historical results remain
unchanged.

## Fixed GP prior parameters — November 25

The user closed the mean-baseline policy: when a constant mean is used,
calculate it from the valid initial targets and hold it fixed. The kernel
length scales and amplitude are tuned once on the same initial observations
and also remain fixed. The prior-parameter policy is shared across all these
quantities, including checkpoint resume. Posterior predictions still condition
on every new valid observation.

Remove independent current-mean updating from the active helper, report,
configuration choices, and guidance. Zero and constant mean remain variants
considered for comparison.
Any future retuning decision must specify a joint schedule for the constant
mean (when used) and all fitted covariance parameters. This project policy does
not assert that partially fixed GP models are mathematically invalid.

This supersedes earlier open mean-update and retuning proposals below. Dated
experiment records and archived sources retain their actual historical
settings; they are not active policy. The source-bound checkpoint configuration
rejects appending with changed source files, so retain prior checkpoints and
start new output directories under the revised source when necessary.

Verification: 43 focused GP, runner, and acquisition tests passed. The affected
GP module's 10 tests were rechecked after a type-annotation correction.
Regression assertions cover stable initial mean and kernel values with changed
posterior predictions and stable target offset/scale across failures and resume.
Ruff and Pyright passed for the four changed Python files. The report compiled
with its pre-existing undefined appendix reference; numerical results and the
commented numerical appendix were preserved. No solver experiments were run.

## Report choices and shared notation — November 25

The user initially selected local choice tables, then four method tables and a
baseline table. The subsequent trimming kept population-loss alternatives,
initialization, shared GP settings, acquisition methods, and baselines.
The comparison organization above adds a compact planned-configuration overview.
The loss comparison belongs beside its equations; benchmark settings belong in
the benchmark setup. Keep the numerical evaluator's integrator, numerical
settings, and integration mode explicit in the prose, with write-up TODOs for
missing details rather than empty table rows.

The user rejected a shared “definition or options” column. Separate alternatives
with line breaks, or give each alternative its own row when that makes the
comparison clearer. Bold and underline a selected alternative directly; leave
open alternatives unselected with one highlighted pending marker per choice.
Keep provisional values highlighted. Merge scrambling into the selected name
“scrambled Halton”; retain sampling method, rate mapping, and initial count
separately. Keep the GP target, mean function, kernel, target scaling,
length-scale structure, and regularization distinct. Keep acquisition family,
EI scale, conditional LCB coefficient, acquisition-search method, trial count,
and follow-up budget distinct. Include the fixed-budget stopping rule with the
budget and no local refinement with the acquisition-search method.

Remove procedural and redundant rows: species SDs remain beside the weighting
equation; normalized coordinates and rate conversion remain beside the mapping;
GP tuning and the sequential loop retain their existing explanations. Do not
add GP-fitting or BO-loop tables. Simplify baselines to baseline/definition
columns, retaining the constant predictions and both search controls.

Raw and species-scaled least squares share a weighted-residual equation, with
weights specified alongside its definition. Log-population least squares keeps its
own equation because it changes the residuals. The selected population loss
remains `L`; `g` specifies the GP target transformation, `h` specifies the EI
improvement scale, and `a` denotes the acquisition score to maximize. Numerical
regularization retains `alpha` to avoid reusing it for acquisition scores.

The user confirmed keeping the combined EI equation while both improvement
scales remain under consideration. Define `g` and `h` beside that equation:
`g` specifies the GP target, whereas `h` specifies the improvement reward.
If the final report uses only one improvement scale, substitute it directly
into the EI equation and remove `h`. This is a notation choice, not a selection
of the acquisition rule, GP target, or improvement scale.

These are presentation decisions only. Scientific choices remain open, existing
results retain their original meanings, and no experiments or solver/BO code
changes are part of this edit.

## Tune-once implementation and deferred choices — November 24

The user closed covariance tuning at once on the valid initial design and
requested matching runner behavior. Format 7 saves the fitted kernel parameters
in `gp_tuning`; subsequent valid observations change only posterior conditioning.
Resume restores these values without optimizing again. Historical checkpoints
and their old tuning policies remain unchanged and are not appended under the
new source/schema policy.

Keep population loss, linear/log rate coordinates, direct/log GP target,
zero/constant mean, RBF/Matérn 5/2, and EI/LCB open for later narrowing or named
comparisons. This does not authorize a factorial campaign.

The mean-baseline question from this stage is closed by the November 25
fixed-prior decision above.

Discuss GP target scaling and EI improvement scale later. Initial target SD,
frozen during a run, and raw-SSE EI remain working settings, not newly closed
scientific choices. Covariance warm-starting is not an active decision while
covariance parameters are tuned only once.

Keep local acquisition refinement off. Candidate count is provisional at 50;
consider a 50/500/5,000-trial ablation with matched initial data, nested fresh
Halton trial sets, and declared seeds/follow-up budgets before any launch.
This turn repairs code and runs focused mocked-objective/artificial-GP checks;
it does not launch solver experiments or the proposed count ablation.

Verification: 42 focused runner, GP-configuration, and acquisition tests passed
using mocked objectives and artificial GP data. New regressions establish fixed
covariance values after valid feedback, posterior reuse after failure, and
resume without covariance optimization. Ruff and Pyright passed for the three
changed Python files. The report compiled with its existing undefined appendix
reference; no new experiment or solver-accuracy claim follows from these tests.

## Cross-section GP/BO alignment — November 24

The user approved applying the report organization and fixing its substantive
gaps. Use `L` (`\mathcal L` in the report) for the selected population loss;
use `J` only for raw SSE. Carry `L` through optimization, initialization,
training pairs, acquisition interpretation, incumbent selection, and progress
plots. Report raw SSE and both species' RMSEs at the same `L`-selected candidate.

- Population loss remains open among raw, species-scaled, and log-population
  least squares; the observed-SD weights are not measurement-noise estimates.
- Rate coordinates remain a shared linear/log choice across initial sampling,
  GP inputs, acquisition trials, and sampling controls.
- GP target remains `L` versus `log(L)`. EI improvement units are a separate
  decision; log-loss EI needs a compatible positive-loss predictive model.
  LCB uses declared GP target units and beta. Stable log-EI arithmetic is not
  an additional acquisition reward.
- Arithmetic population means minimize constant raw/species-scaled loss;
  geometric means minimize constant log-population loss. Retain the arithmetic
  mean's raw SSE as the reference for raw-SSE diagnostics.
- Keep covariance tuning once on the initial 50 in the report. Keep the
  constant-baseline update policy open under GP prior. Condition on all valid
  observations before each new proposal.

Active instructions, method notes, and API documentation now distinguish this
report policy from current code: the runner scores raw SSE, retunes after every
new valid score, and exposes raw-SSE EI or target-unit LCB. The internal log-SSE
EI helper is not a CLI option. This is documentation alignment, not an
implementation of alternative losses or tuning schedules. Historical results
and their actual settings remain unchanged. The approved raw-SSE paired-target
comparison remains a baseline plan; these report alternatives do not authorize
a larger campaign or silently change its acquisition reward.

## Population-loss applicability review — November 24

The user requested an evidence-based shortlist and report equations for the
remaining population objectives. All three formulations remain mathematically
applicable: all 54 CSV populations are strictly positive, and both species have
nonzero sample SDs. Verified observed ranges are prey 0.0855484474–10.4844950
and predator 1.11120833–17.0102299; sample SDs are 2.92329807 and 5.13358219.

- Raw SSE measures absolute population disagreement.
- Species-scaled least squares balances errors relative to observed variation;
  its weights are not established inverse measurement-noise variances.
- Log-population least squares measures multiplicative disagreement, requires
  positive predictions, and remains conditional on that error preference.

Neither positivity nor user-reported deterministic MATLAB generation proves
one loss preferable. There is no verified observation-noise model supporting
optimal-noise-weight claims. Retain all three as alternatives, not an obligation
to launch a three-objective campaign; leave final objective selection open.
Distinguish log-population residuals from taking the logarithm of the final
scalar loss for GP modeling. Preserve historical raw-SSE results and settings.
This review changes report prose and this ledger only; no experiments or
solver/BO behavior changes are authorized by the edit.

## GP paragraph headings and order — November 24

The user approved “GP target” in place of “GP outputs.” Keep the paragraph
order: GP inputs, GP target (including target scaling), GP prior,
hyperparameter tuning, and posterior predictions. This is a heading change;
all settings, choices, and results remain as recorded.

## Population-objective weighting reopened — November 24

The user requested species-scaled least squares as an explicit alternative to
raw population SSE in the report. Define it by dividing each species' residuals
by its observed sample SD, fixed from the 27 CSV observations, before squaring
and summing. These SDs describe observed population variation, not established
measurement-error variances. Keep the weighting choice open.

Distinguish this objective choice from modeling a chosen objective directly or
through its logarithm as the GP target, and from dividing GP targets by their
initial SD. Preserve raw SSE and both species' RMSEs in original population
units for interpreting fits. Existing reported scores retain their raw-SSE
meaning; no scaled-objective winner or new comparison result is established.

This authorizes report integration, not replacement of the active evaluator,
a change to recorded acquisition rewards, or new experiments. If species-scaled
least squares is selected for a future run, settle the acquisition and incumbent
criterion consistently before launch. Earlier statements treating raw SSE as
the only considered objective do not close this reopened report choice.

## Reported GP tuning schedule — November 24

The user selected tuning the covariance hyperparameters once on the 50 initial
rate–loss pairs for the report's main method description. Posterior predictions
use all available valid evaluations: initially 50, then 50+k after k valid
follow-ups. Separate prior specification, hyperparameter tuning, and posterior
prediction in the report.

The November 25 fixed-prior decision above supersedes the later-update
questions from this stage; they are no longer active report choices.

This edit changes report prose and records the decision; it changes no code or
historical results and launches no experiments. Existing run settings retain
their recorded tuning schedules; do not relabel them as tune-once results.

## BO iteration responsibilities and open update policies — November 24

**Historical decision:** the later [reported tuning decision](#reported-gp-tuning-schedule--november-24)
selects tune-once covariance parameters for the report; the [current choice/status map](bayesian-optimization.md#what-each-choice-belongs-to)
records remaining open policies and implementation differences.

The user selected keeping three update-policy questions open: the constant
mean-baseline update rule, covariance-hyperparameter retuning frequency, and
warm-starting that optimizer. Keep the initial target SD fixed. This does not
settle the existing kernel, target, coordinate, mean-model, acquisition, or
numerical-regularization choices.

- Incorporate every valid computed loss before selecting another query;
  condition on the current dataset even if covariance parameters remain fixed.
- Distinguish the baseline mean from the posterior mean; conditioning updates
  predictions regardless of whether the baseline constant is re-estimated.
- Keep one-query sequential BO, normalized coordinates, 50 fresh Halton
  acquisition trials, and a fixed posterior during each acquisition search.
- Describe GP preparation once at the start of an iteration: apply the chosen
  baseline and retuning policies, then condition on the available observations.
  Construct the initial GP before its first proposal; do not fit it twice.
- After selection, map the one point to physical rates, evaluate raw SSE,
  save the outcome, append a valid observation, and update the incumbent if
  improved; the next preparation uses the enlarged dataset.
- Initialization owns the initial evaluations; GP Outputs owns transformations;
  GP Prior owns the baseline policy; Hyperparameter Tuning owns its schedule
  and optimizer starts/restarts; Acquisition Function owns its rule and
  coefficients; Acquisition Optimization owns trial generation and selection;
  Sequential BO Loop owns the complete order.
- Move the retuning question to Hyperparameter Tuning when revising that
  description; keep the mean-update question under GP Prior.
- Treat current per-new-score retuning, the fixed initial baseline when selected,
  and the absence of warm-starting as provisional code behavior.

This records the discussion's classification; it changes no report or code and
launches no experiments. Future update-policy choices require discussion.

## Code cleanup and archival — November 24

- Preserve historical search and quadrature-period RK8 sources, tests, and
  replay dependencies in the [code archive](../code/archive/historical_evaluators/README.md).
- Keep independent candidate checks active in `code/python/lvfit/numerics/fit_checks.py`,
  extracted without changing their numerical calculations.
- Record unresolved accuracy separately from numerical failure, timeout, and
  interruption; unsuccessful attempts receive no SSE and are not repeated.
- Keep host and hardware metadata in new checkpoints; the
  [code README](../code/README.md#saved-results-and-failures) records the current
  format and compatibility boundary. Preserve older histories.
- At that cleanup stage, the quadrature-period RK4 evaluator remained pending.
  Its later authorized implementation and qualification are recorded under the
  [current numerical decision](#current-numerical-decision--november-24).

## Normalized BO cleanup and reopened GP questions — November 24

The user authorized report and redundant-operation repairs, with no experiments.

- Keep the report questions about updating the mean and retuning GP
  hyperparameters; both schedules are reopened for first-principles discussion.
  Earlier selections below do not establish that those choices are correct.
- Retain the current fixed-initial baseline and per-new-score retuning in code
  provisionally; this cleanup does not select replacement policies.
- Carry normalized points through initialization, controls, GP fitting and
  prediction, and acquisition search; convert a selected point for the physical
  objective call; that refactor introduced format-5 checkpoints, subsequently
  extended to format 6 for solver diagnostics.
- Reuse initial target statistics across fits, and reuse acquisition scores
  within each fixed-posterior search; omit incumbent scoring in samples-only mode.
- Update active callers to the normalized API; reject incompatible old
  checkpoints without modifying historical measurements or source snapshots.
- Explain the coordinate mapping once, use `z` for GP/acquisition inputs and
  `theta=T(z)` for ODE coefficients, and give each BO stage one description.
- Keep direct RK4 scoped to its benchmark; leave final search-evaluator details
  as a report TODO until that method is implemented and selected for a run.
- Keep warm-starting open; the code still initializes hyperparameter tuning
  from the configured starting values and does not warm-start from a prior fit.
- Preserve existing numerical tables, figures and results; run only focused
  mocked-objective/artificial-GP tests and compile the report.

Verification for the cleanup: 39 focused tests passed with mocked objective
calls and artificial GP targets; Ruff and Pyright passed. The saved-score
diagnostic API also passed with mocked histories. The LaTeX build succeeded;
its pre-existing appendix-reference warning remains because the appendix is
inside a comment environment. Numerical table contents were preserved exactly.

## Normalized-coordinate explanation and code inspection — November 24

Historical inspection before the normalized-input code cleanup above.

- Explain initialization, GP inputs, acquisition search, and sampling controls
  using normalized points `z` in `[0,1]^4`; objective evaluation uses physical
  rates `theta=T(z)` and returns SSE for the training pair `(z,J(T(z)))`.
- Leave linear versus logarithmic mapping open; both use the same unit cube.
- Source inspection found that GP kernel inputs and acquisition-search variables
  are normalized, but wrappers and stored histories use physical rates and make
  repeated conversions during acquisition scoring; conversion is not confined
  to the objective boundary.
- Record the [conversion trace](sampling-and-acquisition.md#current-code-conversion-path)
  separately from the mathematical report explanation; a normalized-only code
  refactor remains unimplemented by this report-and-notes task.
- Preserve existing results and physical-rate records; change no code and run
  no experiments in this task.

## Report clarification choices — November 24

The user selected all six proposed revisions after reviewing the passages:

- Explain the initial mapping as converting unit-cube Halton points to physical
  rates; distinguish those rates from their normalized GP inputs.
- Explain that the ODE coefficients are physical rates, so proposed normalized
  points are converted back before integration; keep this in the same paragraph.
- Keep the initial target SD fixed and explain that it preserves the target
  units used for covariance amplitude and diagonal regularization during BO.
- Introduce all three baselines together: two search controls and one
  constant-population-prediction baseline; preserve the detailed order.
- Use the equations `mu_q = s0*mu_f` and `sigma_q = s0*sigma_f` for `f=q/s0`,
  with `q` denoting SSE or log SSE; omit the unused variance formula.
- Replace the full-table TODO with initial SSE summary statistics: count,
  minimum, median, mean, SD, and maximum; preserve individual saved records.

Target standardization is supported by
[scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.gaussian_process.GaussianProcessRegressor.html).
Freezing the initial SD is a project choice, not a universal convention;
[BoTorch's Standardize transform](https://botorch.readthedocs.io/en/stable/_modules/botorch/models/transforms/outcome.html)
updates its statistics when applied in training mode.
These report edits change no code or experimental results and launch no runs.

## Code consistency repairs — November 24

Authorized code cleanup only; no experiments or objective evaluations.

- Require one `--coordinates linear|log` choice for initialization, GP inputs,
  fresh acquisition trials, and both sampling controls; leave the choice open.
- Require explicit GP target, zero/fixed-initial centering, RBF/Matérn 5/2
  kernel, positive fixed diagonal coefficient, and EI/LCB rule for BO follow-ups;
  require beta for LCB rather than silently supplying a value.
- Keep initial target SD fixed and acquisition-search defaults at 50 fresh
  Halton trials with zero local runs, as already selected.
- Map independent random draws in the declared coordinates and save the actual
  physical-uniform or log-uniform distribution and label.
- Fit the posterior before the first proposal and after each new valid score;
  reuse it after failures and reconstruct it once on resume.
- That repair introduced checkpoint format 3; remove the separate initial-mapping/GP-input flags
  and GP-scaling flag, and pass a fitted posterior to `next_query`.
  Old histories remain unchanged; incompatible bindings require new outputs.
- Verification: 33 runner/GP/acquisition tests passed using mocked evaluators
  and artificial GP fixtures; Ruff and Pyright passed, and the saved-score
  diagnostic's API path passed with mocked histories.
- Numerical-evaluator qualification remains separate; no solver experiments
  or objective evaluations were run.

## Report drafting decisions — November 24

- Match the sampling controls to the final coordinate convention: physical-
  uniform random search under linear coordinates, log-uniform random search
  under log coordinates, and continued Halton using that same mapping.
  This was initially a writing decision; the code-consistency repair above
  subsequently implemented the log-coordinate control.
- State consistency rules in the existing report paragraphs: a common objective
  evaluator and numerical policy; compatible target, uncertainty, covariance,
  and acquisition units; fixed model choices and normalization constants within
  a run; paired initial observations, trial sets, tuning procedure, and budgets
  across comparisons, except for the factor studied. Fit each GP separately
  and report total/species errors at the same selected rate vector.
  This authorizes the write-up only, not numerical code changes or experiments.
- Use one coordinate convention for initialization, GP inputs, and fresh
  follow-up trial sampling in the final BO configuration. Leave linear versus
  log coordinates open as a joint decision. The code-consistency repair above
  subsequently replaced the independent CLI defaults with a required shared
  coordinate choice; the drafting decision itself launched no evaluations.
- Explain the fixed diagonal addition as `K_alpha = K + alpha I`, with its
  Cholesky-stabilization purpose and scaled-target variance units. Leave the
  value and justification in a report TODO. The writing edit left the old
  `1e-6` default unchanged; the subsequent code repair removed that default
  without selecting a replacement.
- Underline major method and design-choice names at their first substantive
  explanation in the report; keep paragraph headings and repeated mentions
  unchanged. Apply this to sampling, transformations, GP choices, acquisitions,
  baselines, and the named numerical methods in the appendix.
- Additional emphasis selected: space-filling design, GP prior, initial
  target standard deviation, and acquisition optimization. Shorten the existing
  sentence underline to initial-design mapping; leave the remaining borderline
  candidates unchanged.
- Keep Halton as the chosen initial-design method; explain uniform sampling,
  Latin hypercube, Sobol, and Halton using Lecture 20, slide 5, and motivate
  Halton from the four-dimensional search.
- Leave direct-rate versus log-rate sampling open in the report.
- Leave the unfinished objective benchmark's detailed timing procedure open;
  its TODO should ask for a justified procedure rather than prescribe exclusions.
- Use the GP report shortlist below for retained alternatives; leave the
  winning configuration and other undecided settings in TODOs.
- Retain completed experiments' actual settings and results as historical
  facts; these drafting decisions do not alter code, launch runs, or invalidate
  saved measurements.
- Organize the report into six workflow sections, with initial rate vectors
  and their losses together under Initialization; keep GP modeling choices
  in Gaussian-Process Surrogate and use unnumbered paragraph headings.
- Retain the integrator explanation and a short verification summary in the
  main text; preserve detailed numerical verification, solver comparisons,
  tables, and figures together in an appendix.
- Use four GP paragraph headings: GP inputs and parameter transformations,
  GP outputs, GP prior, and Hyperparameter tuning; introduce the surrogate's
  purpose and motivate each choice before listing alternatives; keep remaining
  selections and missing results in TODOs.
- Separate report TODOs into decisions, write-up details, and missing results;
  move optional comparisons and detailed implementation reminders to the
  [supporting BO notes](bayesian-optimization.md#report-todos-and-supporting-comparisons).
  Preserve the agreed held-out raw/log GP comparison, paired raw/log BO chains,
  and, at that time, the staged acquisition-search study; the samples-only
  decision below later superseded that sweep. The cleanup launched no runs.
- Keep routine validation, recovery, and hypothetical failures in supporting
  notes; mention issues in the report only when they affect the final method,
  measured budget, results, or conclusions. Preserve numerical evidence and
  substantive qualifications attached to existing results.
- BO report coverage: explain EI and LCB fully and compare PI briefly; leave
  the final acquisition selection open. Keep other BO alternatives focused
  on consequential choices, retaining the agreed procedure and studies.
- Add a Baselines paragraph before the BO progress plots: separate-species
  CSV-mean predictions, uniform random search, and continued scrambled Halton
  search. Match initial evaluated rates, objective evaluator, and follow-up
  budget across the three searches; show the constant-prediction SSE as a
  horizontal reference. It is a descriptive same-data baseline, not an
  initial-condition-constrained Lotka–Volterra trajectory.
- Separate acquisition scoring from numerical acquisition optimization in
  the report headings. These writing selections authorize no new experiments
  or implementations; PI and Thompson sampling remain outside the active code.

## Acquisition-search simplification — November 24

The user selected **Fresh Halton only**: 50 newly scrambled Halton trial
locations at each BO iteration, scored with the current GP posterior, and no
local refinement. This replaces the planned acquisition-effort sweep. Preserve
the raw-versus-log prediction assessment and paired BO comparison, using the
same samples-only search policy for both BO chains. Existing code supports
this through `--halton-samples 50 --lbfgsb-runs 0`; solver and GP selections
retain their own decisions and readiness conditions. No experiments are launched.

## GP report shortlist — November 24

**Historical shortlist:** later decisions reopen population-loss choices and
select tune-once covariance parameters for the report. Use the
[current choice/status map](bayesian-optimization.md#what-each-choice-belongs-to)
for present policy; preserve the earlier selections below as decision history.

The mean-update and hyperparameter-retuning schedules were subsequently
reopened in the cleanup decision above; their earlier selections below are
provisional rather than final.

These selections narrow the alternatives discussed in the report. They do
not select a winning GP configuration or authorize an experiment campaign.

| Choice | Retain in the report |
| --- | --- |
| Covariance kernel | RBF and Matérn 5/2 |
| Mean function | Uncentered zero mean versus a constant baseline estimated from the initial GP targets |
| GP inputs | Linearly scaled rates and scaled log rates, both in [0,1] using assignment bounds |
| Target scaling | Divide by the initial target SD, fixed throughout BO and shared between mean models |
| Kernel length scales | One tuned length scale per rate |
| Covariance amplitude | Tune alongside the length scales |
| Hyperparameter tuning | Maximize marginal likelihood; evaluate predictions separately |
| BO hyperparameter retuning | Retune four length scales and amplitude after each new valid score, using all valid training pairs |
| Observation model | Deterministic SSE evaluations with fixed numerical diagonal regularization; omit a learned-noise comparison |

For the constant-mean comparison, subtract the initial mean of the chosen
target (raw SSE or log SSE) and use a zero-mean GP in those centered units.
This is a data-estimated constant baseline, not the CSV population mean.
Keep target scaling separate from this mean comparison. Matérn 3/2, linear
mean functions, physical-unit inputs, and unscaled log inputs remain available
in code or supporting notes where applicable, outside the report shortlist.

The linear-versus-log coordinate choice remains open and now applies jointly
to initial sampling, GP inputs, and follow-up trial sampling. Retain raw SSE
versus log SSE as the required GP-target assessment. Updated target means,
updated scales, IQR-based scaling, shared length scales, cross-validation as
the tuning criterion, and MAP tuning are outside this report shortlist.

The user reports that the professor explicitly confirmed exporting MATLAB
ode45 values at default tolerances without added random noise. This is
user-reported provenance; the generating script has not been inspected.

The fixed-data SSE calculation is deterministic, separately from possible
integration error in either data generation or objective evaluation. The user
selected this deterministic-evaluation assumption after the noise interview.
Keep numerical regularization distinct from learned observation noise and
justify its actual value in a TODO. The interview and report shortlist do not
authorize solver calls, repeatability tests, or GP comparison experiments.
Keep the kernel family, input and target transformations, selected mean model,
initial constant baseline (where used), and initial SD fixed during each BO
run. Retune only the four length scales and covariance amplitude, then
condition on all valid training pairs before selecting the next query.
Failed calls add no GP target and do not trigger retuning. The code-consistency
repair above implemented posterior reuse after failures.

## Current numerical decision — November 24

The November 30 decision above supersedes the state coordinates in this record.

- **Selected candidate:** high-precision quadrature period plus folded Numba RK4
  population predictions; preserve period precision through time reduction.
- **Status:** implemented as `quadrature_rk4`; its explicit nine-halving profile
  passed the [50-rate qualification](../benchmarks/2026-11-24/quadrature-rk4-fifty-halton/README.md).
- **Qualification choices:** reused the prior diagnostic targets (`1e-6`
  population change, `1e-8` return error, `1e-8` accumulated phase cycles),
  starting at `h=1/256`. The initial six-halving budget passed 27 rates; an
  evidence-based extension to nine passed all 50 with the same targets.
- **Interpretation:** accepted step caps varied from `1/1024` to `1/131072`;
  this does not qualify fixed-step `h=1/256` or prove accuracy across all bounds.
- **Retain:** raw SSE, original population variables, the same assignment data,
  bounds and initial populations, direct RK4 as a benchmark, and independent checks.
- **Set aside:** RK4-based period estimation as the main method and further
  direct-step, period-step, seed, corner, or solver-variant campaigns.
- **Recorded evidence:** both qualification budgets, actual worker/checkpoint
  results, and the separate historical-fit check are retained in the study.
  The latter reproduced `495.687667856962` SSE with maximum population
  disagreement below `2.8e-13` against independent DOP853/Radau checks.
- **Execution hold:** the user authorized this implementation and qualification;
  no BO follow-up queries or report edits were authorized or launched.

The [numerical strategy note](lotka-volterra-objective.md#current-numerical-strategy)
describes the calculation. The [code README](../code/README.md#current-numerical-design-and-implemented-methods)
separates available implementations from the selected design. Older settings
below remain historical evidence, not instructions to restore those choices.

## Settled

| Choice | Decision |
| --- | --- |
| Immediate priority | Work on the required Step 1 and Step 2 deliverables using the professor's CSV. The synthetic-data study is archived. |
| Synthetic recovery archive | Keep scripts, generated datasets, results, notes, and figure links together in the [synthetic archive](../benchmarks/archive/archived-synthetic-recovery/README.md), outside active BO maintenance and main comparisons. The local launchd collector was unloaded and its SSH wait stopped; workstation computations were not changed or inspected. |
| Report | Keep the component method sections, followed by Experimental Setup and Optimization Results, with an unnumbered introduction and paragraph headings and an appendix for numerical comparisons. |
| Population objective — reopened | Raw, species-scaled, and log-population losses remain open in the report; current code and historical scores use raw SSE. |
| GP prior parameters — closed | Initial constant mean (when used), length scales, and amplitude remain fixed together; current general/paired formats 9/4 restore the same prior on resume. |
| Folded RK4 qualification — November 24 | [50-rate results](../benchmarks/2026-11-24/folded-rk4-fifty-halton/README.md): 18 passed, 32 unresolved; no BO launch or solver-default change. |
| Search domain | Apply all four assignment rate bounds to every BO proposal and solver evaluation. |
| Initial BO design | Use 50 scrambled Halton initial design points per seed; paired comparisons share the same evaluated rates. |
| Sampling and GP representations | The general runner shares a linear/log mapping across sampling and GP inputs. The paired runner holds physical initial/fresh points fixed and changes GP feature maps; see the approved repair above. |
| New BO seed count | Use seed 612 and the same 50 scrambled Halton starting rates across new BO policy comparisons. The first direct-solver benchmark uses positions 1–5 of those 50. |
| Sequential BO | Fit the GP to valid measured scores, optimize the acquisition over the continuous bounds, evaluate one new rate vector, and include its score before selecting the next. |
| BO components | Retain the required GP surrogate, the acquisition function derived from its predictions, and the numerical acquisition optimizer as separate components. Fit GP hyperparameters from measured scores; hold the GP fixed during acquisition maximization over rates. Only measured objective results update the GP. |
| BO terminology | Use the [canonical terms](bayesian-optimization.md#terminology) and each runner's declared method identifiers; GP kernel and acquisition remain separate settings. Historical records keep their original labels. |
| Acquisition search — current November 30 | No local refinement. Both runners default to 10,000 fresh per-step Halton candidates, plus up to 10% retained; maximum fresh count 25,000. Counts are not established optima. |
| Acquisition-effort sweep — superseded | Replace the staged sample-count/local-refinement sweep with the samples-only policy; preserve its earlier plan below. This decision launches no experiments. |
| Archived work | The 4,096-candidate fixed-pool comparisons remain archived and do not support main rankings of continuous-search BO policies. |
| Historical fit-search archive — November 24 | Archive the four [earlier fit-search campaigns](../benchmarks/archive/archived-fit-searches/README.md) in place, preserving code, numerical results, settings, plots, and provenance. Retain the checked 495.688 candidate as a historical baseline and keep independent verification available. Fresh replacement comparisons remain pending; this cleanup does not launch them or choose solver defaults. |
| Direct-solver timings — historical | [Five-rate results](direct-solver-timing.md); direct integration only, not a current BO solver selection. |
| Earlier forward solver — superseded November 24 | Direct RK4 at `h=1/256` was provisional; the selected candidate above replaces that next-step plan. |
| Earlier direct refinement — completed | [Five-case refinement](rk4-step-refinement.md) checked steps through `1/2048`; retain the results as diagnostic evidence. |
| Refinement figure inclusion | Include a step size only when all five rate vectors complete with finite positive predictions; compare adjacent halvings only when both levels qualify. Retain failed records outside the figures and keep `1/64` excluded. No numerical accuracy cutoff or final step size is selected. |
| Local uncapped SciPy comparison | Stopped at the user's request on 2026-11-20: four completed calls remain saved, and the third RK45 call was interrupted without predictions. The uncapped local campaign is superseded by the fresh workstation comparison below. These are numerical baselines, not checked accuracy references. See the [local record](../benchmarks/archive/2026-11-19/scipy-defaults-five-halton-no-limit/README.md). |
| Fresh workstation SciPy comparison | Run RK45 and LSODA through `solve_ivp` at `rtol=1e-3`, `atol=1e-6`, on all five identical seed-612 vectors and 27 CSV times on com2044. The user selected one worker and 30 minutes per solver call, ten fresh calls total; record numerical failures and timeouts separately without automatic limit increases. See the [study README](../benchmarks/archive/2026-11-20/scipy-defaults-five-halton/README.md). |
| Workstation execution and handoff | The user selected detached tmux with return after verified startup. The fresh SciPy producer runs in `csds611-scipy-defaults-halton5`, independently of SSH; it owns incremental checkpoints, tables, exit status, and completion. No attached agent monitor is retained after handoff. The source and startup receipts are in the study record. |
| Workstation experiment hierarchy | Use `codex-experiments/<project>/YYYY-MM-DD/<study>/`; subproject levels are optional. The user approved stopping the archived synthetic campaign and comparison watcher to migrate all old `runs/` folders. The sole com2044 study moved and was verified; com2048 had no old run tree. See [workstation-experiment-storage.md](workstation-experiment-storage.md). |
| Raw-versus-log GP comparison | From the same 50 seed-612 initial points, compare separate 50-follow-up BO chains with raw/log SSE targets. Hold coordinates, kernel, centering/scaling and raw-SSE EI fixed. Use the current shared 10,000-fresh/10%-retained policy, with no local refinement or candidate-count ablation. This comparison is not launched by the repair. |
| Questions | Ask for decisions with blocking structured input. An unanswered or dismissed question does not authorize dependent work. |
| Original timing host | The completed 300-second five-rate pilot ran on this MacBook with one solver process at a time. The newly authorized 30-minute default-SciPy comparison uses com2044 and fresh records; do not combine their timings as one host population. See the [original record](../benchmarks/archive/2026-11-19/direct-solvers-five-halton/README.md). |
| Reuse solver outputs | Preserve predictions, inputs, settings, source/runtime identity, timings, and failures. Reuse exact matching predictions; recompute SSE when observations change. Label reused wall times historical and keep fresh timing separate from cache access. |
| Direct-solver benchmark storage | Keep its dated JSONL/manifest/source bundle and exact-match prediction lookup. This applies to the five-rate timing campaign; BO uses its own per-run SQLite checkpoint. |
| Progress tables | Finish the retained settings at one rate before moving to the next. Post a cumulative table after each complete rate. Show mean ± sample SD followed by separate completed, failed, and timeout columns. Name maximum step `h` for custom methods and explicit `rtol`/`atol` for SciPy; omit min, max, and total from presentation tables. |
| Solver review repairs | Singleton initial-time requests in both SciPy wrappers and runner recovery/accounting are repaired and tested. The amended runner finished the nine missing retained calls, preserving the original manifest, executed runner, and numerical source. |

## Superseded acquisition-search plan — November 24

The samples-only decision replaces the entries below. Keep them as historical
decisions, not active run instructions; existing records remain unchanged.

| Earlier choice | Superseded decision |
| --- | --- |
| Acquisition initialization sampler | Use scrambled Halton in the GP's normalized input coordinates, reproducibly keyed by run seed and BO iteration. Retain bounded L-BFGS-B from selected starting points and matching prefixes across sample budgets. This does not change the initial 50 design points; earlier uniform-random acquisition initialization keeps its original identity. |
| Local acquisition optimizer | Keep bounded L-BFGS-B for all positive run counts. Drop the proposed Nelder–Mead comparison. |
| Acquisition-search comparison | Use the [staged plan](bayesian-optimization.md#staged-acquisition-search-comparison): 50, 100, and 150 Halton samples, each with 0/5/10/15 L-BFGS-B runs as candidate settings. Begin at 50 samples and review before each expansion; later combinations remain conditional. |
| First full BO acquisition-search comparison | After selecting the scorer and GP policy, begin with 50 Halton samples and 0/5/10/15 L-BFGS-B runs. Share the 50 seed-612 initial scores and use 50 sequential follow-up attempts per arm. Review before expanding. |
| GP policy for acquisition-search comparison | Choose one GP representation after the paired raw-versus-log BO comparison, then hold it fixed across retained acquisition-search arms. |
| Stage-boundary decisions | Before 100 Halton samples, review whether to retain zero L-BFGS-B runs and other run counts; repeat before 150. Later candidate sets are conditional, with no numerical pruning threshold selected. |
| Grid versus implementation | The runner now exposes Halton sample and L-BFGS-B run counts and binds them to each BO policy. Both counts are required for BO follow-ups. The grid does not select a production default or authorize a run. |
| Proposed pruning guidance | Saved [stage-review metrics and dominance guidance](bayesian-optimization.md#pruning-guidance-for-stage-reviews). Retain tradeoffs and unresolved cases; elimination remains a user decision. |

## Active BO code cleanup

The authorized cleanup keeps one assignment-CSV workflow. `sampling.py` owns
initialization; `surrogate.py` fits the GP; `continuous_bo.py` scores and searches
the acquisition; `run_bo.py` checkpoints sequential attempts. Solver settings
are explicit through `ode_objective.SolverConfig`. Existing implementation
options include the implemented quadrature-plus-RK4 candidate. Its recorded
50-rate qualification does not settle the still-open GP/acquisition settings
or authorize a BO campaign.

The duplicate initial-design command, GP helper, unused compensated fallback,
and historical source aliases are removed from active use. Compatible initial
checkpoints can be imported into a new policy arm, with reused timings labeled.
Old results and the synthetic archive remain intact. This cleanup does not
launch experiments or alter the report. Verification: 53 unit/integration tests pass; the fresh-output CLI check uses a one-time-point fixture, 50 initial calls and two BO follow-ups, then resumes without repeating rows. These checks do not establish long-horizon solver accuracy or a preferred BO policy.

## Completed direct-solver comparison

The five-rate comparison is complete: 40 retained calls yielded 26 completed
solves, two failures, and 12 timeouts. The raw record also retains 12 excluded
historical outcomes. See the [timing notes](direct-solver-timing.md) and
[run record](../benchmarks/archive/2026-11-19/direct-solvers-five-halton/README.md)
for settings, interruptions, source bindings, and recovery checks.

Do not add rates or launch BO before the next decision. The cached RK4
`1/256` and `1/512` predictions differ substantially; that comparison is not
an error against a checked reference.

## Open before new experiments

New experiments are on hold. These are dependencies, not execution requests.

1. Review whether to adopt the tested quadrature-period RK4 settings for the next BO run; implementation and the saved 50-rate qualification are complete. Earlier direct and RK4-period choices remain superseded.
2. Decide whether to compare complete linear-versus-log coordinate policies and which GP input, target, centering, scaling, kernel, and acquisition comparisons belong in Step 2 or a later BO study. Keep final representations open; archived fixed-pool rankings do not settle continuous-search choices.
3. Confirm the Step 1 and Step 2 acceptance evidence and the order of any remaining implementation and write-up work. Keep the current report hold until explicitly lifted.

## Deferred

- The archived 45-dataset synthetic rate-recovery study, including MATLAB fits and any extension to 500 follow-up queries, requires a new decision before resuming.
- The proposed three-saved-GP-state acquisition screen as a BO performance comparison. It could assess one acquisition choice but cannot establish the best SSE after a full BO run; no screen was executed.

## Sources

- [Step 1 contract and bounds](../AGENTS.md#step-1-evaluation-contract)
- [BO loop and component definitions](bayesian-optimization.md)
- [Step 2 handout](../project_step_2.pdf)
- [Existing continuous-search study](../benchmarks/bo-progress/full-rate-bounds/README.md)
- [Archived fixed-pool results](../benchmarks/archive/archived-fixed-pool-4096/README.md)
