# CSDS 611 Final Project

## Required deliverables

The handouts are cumulative: [project_step_1.pdf](project_step_1.pdf) states
Step 1, [project_step_2.pdf](project_step_2.pdf) adds Step 2, and
[project_step_3.pdf](project_step_3.pdf), pages 1–2, contains all four steps.
The printed deadline is Tuesday, December 1, at 8:00 PM; check Canvas for
any later changes and group submission requirements.

Use the checklist below to audit completion against the handouts. An unchecked
box means completion has not been verified here, not necessarily that the work
is absent. Before checking an item, record its supporting code, saved result,
or report location beside it; distinguish partial work from completed work.
Reuse applicable saved evidence rather than rerunning experiments to check boxes.

### Step 1 — Least squares, Runge–Kutta, and execution time

- [ ] **1.1 — Formulation:** State the least-squares objective for the four
  rates, subject to the assignment bounds and given initial conditions.
- [ ] **1.2 — Integrator:** Implement a Runge–Kutta numerical integrator for
  the coupled initial value problem and return predictions at the data times.
- [ ] **1.3 — Objective evaluation:** Use those predictions and the supplied
  observations to evaluate the least-squares objective.
- [ ] **1.4 — Benchmark:** Measure and report the execution time of one
  complete objective evaluation, including integration and loss calculation.

The handout requires Runge–Kutta without specifying its order. RK4, Numba,
step sizes, and the diagnostic comparisons are our implementation choices;
document the settings used for the reported benchmark.

### Step 2 — Initial queries and Gaussian-process surrogate

- [ ] **2.1 — Initial design:** Implement a space-filling design with
  approximately 50 in-bounds initial rate vectors.
- [ ] **2.2 — Initial evaluations:** Compute the objective at those queries
  and retain the selected rates and computed losses.
- [ ] **2.3 — Target representation:** Assess whether to model the objective
  or its logarithm and explain the choice using the initial-query results.
- [ ] **2.4 — Prior:** Specify a Gaussian-process (GP) prior, including its
  mean and covariance kernel.
- [ ] **2.5 — Hyperparameters:** Fit the GP hyperparameters using the initial
  queries and report the resulting surrogate configuration.

The GP target choice applies to the selected population loss or its logarithm.
Raw, species-scaled, and log-population residual losses remain alternatives;
current code and historical scores use raw SSE. Follow the [choice/status map](notes/bayesian-optimization.md#what-each-choice-belongs-to)
before treating a report choice as implemented. The handout does not prescribe
a space-filling method, GP input transform, centering, scaling, or kernel.

### Step 3 — Bayesian optimization and trace plots

- [ ] **3.1 — Surrogate:** Use the GP with the hyperparameters fitted in
  Step 2 as the surrogate for Bayesian optimization (BO).
- [ ] **3.2 — Acquisition:** Choose and implement the acquisition function
  or functions used to select follow-up queries.
- [ ] **3.3 — Loop:** Implement and run the BO loop over the assignment's
  rate bounds, using the surrogate and chosen acquisition policy.
- [ ] **3.4 — Objective trace:** Report a trace plot of the running incumbent
  objective value, meaning the best measured loss found so far.
- [ ] **3.5 — Rate traces:** Report trace plots of the corresponding incumbent
  rate estimates for all four parameters.

The handout's “optimizers” are the rate vectors attaining the running best
objective, not the iterations of the numerical acquisition optimizer. The
sequential loop is specified below under Optimization studies and figures.

### Step 4 — Written report

- [ ] **4.1 — Work:** Document the work carried out for Steps 1–3.
- [ ] **4.2 — Methods:** Describe the implemented objective, integrator,
  initial design, GP fitting, and BO procedure.
- [ ] **4.3 — Choices:** Explain the numerical, surrogate, and acquisition
  choices made in Steps 1–3.
- [ ] **4.4 — Results:** Present and interpret the results, including the
  objective timing and both kinds of trace plot required above.

### Required work versus optional comparisons

The handouts do not require a particular follow-up count, number of seeds,
accuracy cutoff, solver comparison, optimizer comparison, or ablation grid.
Random and continued-Halton controls, MATLAB/SciPy comparisons, and broader
searches can support our choices, but are not additional handout requirements.
Keep approved comparisons and their settings in the study records and
[decision ledger](notes/decision-ledger.md); do not turn them into universal
completion conditions or expand them merely to fill this checklist.

Record Step 1 timing from the complete solve-plus-loss call. Finish the
write-up by putting the result and settings in the assigned report section.
When diagnostics, search comparisons, or bounds work take priority, carry
forward the pending write-up, its next action, and any hold on report edits.

Coordinate contributions with the group and prioritize unfinished required
work when the order is open. This checklist records requirements; it does not
establish that the current implementation or report has passed a completion audit.

## Assignment model and data

The model uses prey population `x`, predator population `y`, and rate vector
`theta = (theta1, theta2, theta3, theta4)`:

\[
  \frac{dx}{dt}=\theta_1x-\theta_2xy,
  \qquad
  \frac{dy}{dt}=-\theta_3y+\theta_4xy.
\]

The given initial state is `x(0) = 2.11`, `y(0) = 1.35`, and the model's
time interval is `[0, 3,000,000]`. The supplied [LV_data.csv](LV_data.csv)
contains 27 paired observations through `t = 2,960,000`. Use its recorded
times rather than inventing another observation grid.

For observations `(x_n, y_n)` at `t_n` and model predictions
`(x_theta(t_n), y_theta(t_n))`, our raw sum of squared errors (SSE) is

\[
  J(\theta)=\sum_{n=1}^{27}
  \left[(x_\theta(t_n)-x_n)^2+(y_\theta(t_n)-y_n)^2\right],
\]

minimized over the four rate intervals below. It contains 54 squared residuals;
it is not a numerical solver error against a reference trajectory.

## Required parameter bounds

In order, the inclusive bounds for `theta1` through `theta4` are
`[0.10, 50.0]`, `[0.01, 2.00]`, `[0.10, 5.00]`, and `[0.01, 2.00]`.
Apply them to every example, diagnostic, benchmark, and optimizer evaluation,
including rates mapped back from a transformed search space.

## Step 1 evaluation contract

- **State coordinates for new work:** Integrate natural-log prey and natural-log predator
  throughout every new Lotka–Volterra trajectory. Apply this default to direct and folded
  solvers, data generation, fitting, benchmarks, and controls. For a historical replay or
  a deliberate comparison of coordinates, specify the coordinates explicitly.
  Return populations in observation units for raw SSE. Record the coordinates with
  solver settings and predictions. See the [numerical strategy](notes/lotka-volterra-objective.md#current-numerical-strategy).

- **Workload:** Start at `t = 0` with populations `(2.11, 1.35)` and carry
  the computed state forward. The model ends at `3,000,000`; the objective
  only needs the 27 paired observation times through `2,960,000`. Use the
  [CSV](LV_data.csv) time column for requested outputs.
- **Numerical accuracy:** Match rates, initial state, and scoring times.
  Compare with an exact or checked numerical reference; report the maximum
  absolute error separately for prey and predator. With no checked reference,
  report changes under refinement. Check references by refinement and an
  independent method at the scoring times; leave differences near the
  demonstrated resolution unresolved.
- **Data fit:** Use the measured population columns and sum the 54 squared
  residuals for raw least squares. Report prey and predator RMSE separately
  when comparing fits. Agreement on the sampled grid does not identify a
  unique rate vector; see [the objective note](notes/lotka-volterra-objective.md).
- **Interpretation:** A short solve checks the implementation; it does not
  establish accuracy on the CSV workload. An equilibrium check needs a moving
  case alongside it. Period reuse can provide a separate numerical reference,
  with its own checks and provenance, and is separate from the direct solver
  benchmarks we agreed to run. The handout does not prescribe RK4 or period
  reuse; keep our chosen evaluation mode explicit. Limit conclusions to the
  tested rates and interval.

### Timing and retained evidence

Name whether timing covers a solver call or a complete solve-plus-loss call.
Retain existing timing contracts; explain treatment of loading, compilation,
and other setup costs for the unfinished objective benchmark.
A cache lookup is not a newly timed solver evaluation.

- **Separate predictions, scores, and timings.** Reuse predictions only under
  the [code's numerical input match](code/AGENTS.md#reuse-workers-and-checkpoints);
  recompute scores when observations change and label reused timings historical.
- **Keep comparisons interpretable.** Match workload, precision, and timing
  scope; report completed, failed, and timed-out cases with the actual timing
  statistics, distinguishing variation across rates from repeated timing at
  one rate and using commonly completed cases for paired speed comparisons.
- **Retain evidence independently of presentation.** Keep requested predictions,
  inputs, settings, timings, failures, versions, and reference provenance with
  the run; save expensive completed work at recoverable boundaries and derive
  tables and plots from those records, labeling partial checkpoints.

## Decide what to run next

Before extending an optional study, name the decision and use the smallest
useful check. Stop repeating a study when failures recur unchanged, differences
fall below numerical resolution, or the limiting lower-bound region stays
unchanged; continue for a specific new approach or explicit user request.

For evaluator, caching, worker, or storage changes, check inputs, score and
timing comparability, failures, and recovery. Reuse settled choices and evidence.
Ask before unapproved changes to scientific interpretation, comparison fairness,
timing scope, or material cost. Keep settings in study notes and decisions in the
[ledger](notes/decision-ledger.md).

## Conceptual workflow

BO includes initialization and a sequential main loop.

```text
Fixed inputs: CSV times/populations, ODE initial populations, rate bounds
Objective: rates -> ODE predictions -> CSV comparison -> SSE
Initial design (~50 rates) -> objective calls -> saved rate-loss data
GP setup: choose inputs/outputs/prior -> tune hyperparameters -> posterior
BO loop: posterior -> optimize acquisition -> one rate vector -> objective
         -> record outcome -> update data/posterior -> repeat
```

Keep the posterior fixed during acquisition search and condition on new valid
losses before selecting another query. The constant mean (when used), kernel
length scales, and amplitude are estimated once from initialization and held
fixed together. Any future prior-retuning schedule must cover all these
parameters together; see the method note for the policy.
See [roles and counts](notes/bayesian-optimization.md#conceptual-workflow);
the ledger governs settings.

## Optimization studies and figures

- When reviewing a BO study design or interpreting a comparison, use the
  [BO implementation review checklist](notes/bo-implementation-review-checklist.md)
  to check which factors varied and which conclusions the saved results support.
- Follow the [BO method note](notes/bayesian-optimization.md) for the sequential
  algorithm, component responsibilities, units, current configuration, and open
  choices; use the [code README](code/README.md#search-the-full-rate-bounds) for commands.
- Use valid computed losses for GP fitting; exclude all attempted rates from
  repeat proposals, including failed calls.
- Keep initial design points, cheap Halton acquisition samples, and objective
  attempts distinct. Use the [canonical terminology](notes/bayesian-optimization.md#terminology)
  and [selected acquisition policy](notes/bayesian-optimization.md#acquisition-search-policy).
  Implemented options do not settle pending choices or authorize a new experiment.
- Name the GP, acquisition rule, acquisition search, and ODE evaluator separately.
  For runs and write-ups, follow the [consistency rules](notes/bayesian-optimization.md#consistency-within-runs-and-across-comparisons).
- The [synthetic recovery study](benchmarks/archive/archived-synthetic-recovery/README.md)
  and [4,096-candidate studies](benchmarks/archive/archived-fixed-pool-4096/README.md)
  are archived, outside active maintenance and main comparisons. Use the
  professor's CSV for current work; resuming an archived study requires a new decision.
- The [historical fit searches](benchmarks/archive/archived-fit-searches/README.md) retain
  their study records. Keep their search rankings and progress plots out of new
  method comparisons; retain the checked 495.688 candidate as a historical
  baseline and keep independent period/trajectory checks available. Archival
  does not invalidate that candidate or select a replacement evaluator.
- Save attempts incrementally, including the declared loss and its definition,
  rates, predictions, raw SSE, species RMSEs, acquisition diagnostics, timing,
  and failure status. Record
  timeouts and interruptions separately. Use the active study's configuration
  and README for settings and progress, and the [ledger](notes/decision-ledger.md)
  for provisional choices and remaining gates.
- Name controls from their actual selection rules, distinguishing continued
  scrambled Halton from independent uniform sampling and archived pool maximin.
  Keep labels and styles consistent across plots, tables, and captions.
- Compare methods at a shared completed attempt budget and identify partial
  checkpoints. Select the candidate by the declared population loss; report
  that loss, raw SSE, and both species' RMSEs at that same candidate.
  Reused timings remain historical, separate from fresh solve and cache-access times.
- Save measurements independently of figure publication. Use tables for routine
  progress and render figures for a decision, request, or final comparison.
  Follow the [figure layout notes](benchmarks/bo-progress/figure-layout-notes.md),
  use automatic limits with padding, and inspect text, legends, and whitespace.
  Show related updated figures together in chat.
- For an addition to a plot, inventory its displayed series, baselines, seed
  coverage, encodings and panel layout from the figure the user referenced.
  Include those series together in the updated view. For example, when two BO
  methods gain four more seeds, add their five-seed summaries alongside the
  original seed traces and controls. Label both populations. A focused or
  faceted figure may accompany the original view. Before delivery, check the
  rendered view against the original legend and layout, as well as the data.
- Delegate separable work only when authorized, with one owner for checkpoints
  and failures; verify the integrated result before presenting it.

## Report writing and final review

Before closeout, review the full report, captions, and TODOs with the
[clarity review](../AGENTS.md#final-clarity-and-agency-review) and
[writing guide](notes/report-writing.md). Fix unclear agency, inputs/outputs,
mixed paragraphs, and missing transitions; preserve results and open choices.
Keep routine checks and debugging in notes. Report issues only when they affect
the final method, results, or conclusions; preserve scientific qualifications.
Underline major methods and design choices at their first explanation only.
Organize comparisons by question: state shared setup once and distinguish
compared variants from undecided settings. Follow the
[comparison guide](notes/report-writing.md#organize-comparisons-around-the-question).

When refreshing the report's Python best fit, select the lowest raw SSE among
completed BO runs in the report's scope using the same data and evaluator.
Update the table row, fitted rates, and run description from that checkpoint
together. Verify both species' RMSEs, the seed, the total scored follow-ups,
the follow-up that found the fit, and the GP settings against the same run.

## Method sources

Before describing GP/BO methods, use the [source guide](notes/bayesian-optimization.md#sources).
For solver APIs and timing, use the [implementation sources](notes/lotka-volterra-objective.md#online-implementation-references).
Read the relevant source sections; examples do not settle our settings.

## Where to work

- Keep the [README index of project notes](README.md#project-notes) in sync when
  adding, renaming, moving, removing, or substantially revising a note under
  `notes/`. Give each note a relative link and a one-sentence description under
  its topic. Link alternate formats alongside the source entry.
- [Code](code/AGENTS.md): GitHub submodule, with implementation and replay.
- [Report](report/main.tex): Overleaf submodule; remote updates track `main`.
  Check report claims against the originating runs. Use “we” for group choices.
  Run Overleaf Git operations inside `final-project/report` and use
  `git-workflows` for integration on `main`. Review the outgoing commits for
  local report backups and generated PDFs before publishing to Overleaf.
- [Benchmark notes](notes/solver-benchmark-notes.md) and the [benchmark index](benchmarks/README.md)
  locate settings, evidence, run-specific decisions, and archived source.
  Former paths remain available for existing references.
- [Project README](README.md) and [lecture sources](../lecture-slides/README.md):
  schedule and course context. Use the handout and Canvas for requirements.
