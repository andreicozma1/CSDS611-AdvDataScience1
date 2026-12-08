# CSDS 611 Final Project

The final project is a group implementation of Bayesian optimization on an
instructor-selected benchmark. The work progresses from setting up the objective
to fitting a surrogate and running the optimization loop.

- [Code (GitHub submodule)](code/) contains the Python and MATLAB
  implementations, saved results, and reproduction instructions.
- [Report (Overleaf submodule)](report/) contains the LaTeX source and figures.
  The report starts at [main.tex](report/main.tex).
- [Benchmarks](benchmarks/README.md) indexes the report runs, solver checks,
  and archived studies with their saved results and source.
- [Project notes](#project-notes) indexes the methods, experiments, decisions, and writing guidance by topic.

## Bayesian optimization results

- [Search over the full rate bounds](benchmarks/bo-progress/full-rate-bounds/README.md) — results using the professor's CSV.
- [Archived synthetic recovery study](benchmarks/archive/archived-synthetic-recovery/README.md) — generated datasets, scripts, and results; excluded from active work.

The assignment-CSV comparison tests one Matérn BO configuration against
continued Halton and independent uniform sampling. Earlier rankings of GP
settings and acquisition functions used a fixed list of follow-up rates.
[Full-bounds results](benchmarks/archive/2026-11-17/bo-full-bounds/README.md) · [Which archived conclusions change](benchmarks/archive/archived-fixed-pool-4096/README.md#which-conclusions-change)

## Project notes

### Bayesian optimization and study decisions

- [Decision ledger](notes/decision-ledger.md) records which study settings were agreed, which were superseded, and which decisions remain open.
- [Bayesian optimization method](notes/bayesian-optimization.md) describes the GP, acquisition rules, sequential search, and settings used in individual studies.
- [Sampling and acquisition](notes/sampling-and-acquisition.md) explains how Halton points map to physical rates and how those rates enter the GP and acquisition search.
- [BO implementation review checklist](notes/bo-implementation-review-checklist.md) covers how to trace a proposal through the code, check a comparison, and classify findings by evidence and impact.
- [November 30 BO implementation review](notes/2026-11-30-bo-implementation-review.md) records ten findings about timing, reporting, restart, and numerical validity, with evidence and their implications for the audited results.

### Model and rate coordinates

- [Lotka–Volterra objective](notes/lotka-volterra-objective.md) defines the population equations, parameter bounds, and loss calculation, and explains how trajectories are evaluated. A [PDF of the model and objective](notes/lotka-volterra-objective.pdf) is also available.
- [Alternative rate coordinates](notes/lotka-volterra-reparameterizations.md) derives coordinates for orbit shape and speed and explains how the observation times can make different rates indistinguishable.

### Parameter fitting notes

- [What the fitting results imply](notes/fitting-implications.md) relates the best checked fit to the lower bound and explains what the observations establish about the rates.
- [Interpreting fit error](notes/fit-quality.md) compares the checked fit with constant population predictions and breaks down the remaining error by species and observation.
- [Lower bounds on fit error](notes/sse-lower-bounds.md) derives a minimum possible sum of squared errors over the allowed rates and compares it with an attained fit.
- [Diagnosing orbit shape and timing](notes/trajectory-diagnostics.md) distinguishes a mismatch in the shape of a trajectory from a mismatch in its position at an observation time.

### Solver accuracy and runtime

- [Log-state solver qualification](benchmarks/2026-11-30/folded-rk4-log-states/README.md) compares the folded RK4 evaluator with the earlier physical-state results on saved rates and records the state convention for future integrations.

- [Solver benchmarks](notes/solver-benchmark-notes.md) collects the MATLAB and Python solver comparisons, their numerical settings, and reproduction commands.
- [Direct solver timings](notes/direct-solver-timing.md) compares Numba and SciPy solvers at five rate vectors, with runtimes, completion counts, and timeouts.
- [RK4 step refinement](notes/rk4-step-refinement.md) shows how halving the direct integrator’s step size changed population predictions and runtime.
- [ODE solver accuracy investigation](notes/ode-solver-accuracy-investigation.md) examines phase drift and amplitude changes over long integrations and records the checks used to diagnose them.

### Writing and project operations

- [Report-writing guide](notes/report-writing.md) gives examples for explaining calculations, documenting design choices, organizing comparisons, and reviewing the report.
- [Questions for the professor](notes/professor-email-draft.md) collects questions about fit versus rate recovery, observation timing, solver settings, and possible noise.
- [Email drafting retrospective](notes/email-drafting-retrospective.md) records what caused repeated revisions and how to preserve agreed wording when editing correspondence.
- [Workstation experiment storage](notes/workstation-experiment-storage.md) documents the directory layout for remote studies and where earlier experiment files were moved.

## Schedule

| Date | Work planned in the November 10 briefing |
| --- | --- |
| Thu, Nov 12 | First part on Canvas. Set up the objective, check the code, and visualize the problem. |
| Tue, Nov 17 | Set up the surrogate, choose and fit kernel parameters, and select the initial design. |
| Thu, Nov 19 | Implement the Bayesian optimization rule. |
| Fourth meeting, if needed | Work on the report. |

The report is due after Thanksgiving. The November 5 lecture mentioned both
the Tuesday after Thanksgiving (December 1) and December 3. Check Canvas for
the exact deadline. [November 5 transcript, 00:03:58–00:04:21](../lecture-recordings/2026-11-05_13D4A044.scribe-v3.md)
· [November 10 transcript, 00:00:40–00:02:15](../lecture-recordings/2026-11-10_8F5F2BB7.scribe-v3.md)

## What we know

- The syllabus calls for **one typed PDF per group of 2–3 students**. The project
  is worth **40%** of the course grade. [Syllabus, p. 3](../CSDS_611_syllabus.pdf#page=3)
- The lecture setup uses a real-valued scalar objective over a bounded search
  space. A Gaussian-process surrogate guides the choice of new evaluation
  points. [Lecture 20, slides 2–6](<../lecture-slides/CSDS 611 - Lecture 20 - Bayesian Optimization - Surrogates.pdf>)
- Steps 1 and 2 specify a least-squares objective over four continuous rate
  intervals, about 50 initial space-filling queries, an assessment of raw versus
  log objective values, and GP hyperparameter fitting on the initial data.
  [Step 2 handout](project_step_2.pdf)
- Each group member is expected to contribute. The professor allows AI as an aid
  alongside the group's own work. [November 5, 00:02:43–00:03:33](../lecture-recordings/2026-11-05_13D4A044.scribe-v3.md)
  · [October 13, 00:00:00–00:01:22](../lecture-recordings/2026-10-13_09627C3C.scribe-v3.md)

## Details to confirm on Canvas

- Any required follow-up budget, kernels, acquisition rules, or comparisons.
- Required plots, report format or length, and any separate code or presentation deliverables.

## Lecture references

| Reference | Topic |
| --- | --- |
| [Lecture 19, slides 2–5](<../lecture-slides/CSDS 611 - Lecture 19 - Implementing Gaussian Process Regression.pdf>) | GP predictions and efficient Cholesky updates. |
| [Lecture 20, slides 2–6](<../lecture-slides/CSDS 611 - Lecture 20 - Bayesian Optimization - Surrogates.pdf>) | Objective, surrogate, initial design, and optimization loop. |
| [Lecture 21, slides 3–10](<../lecture-slides/CSDS 611 - Lecture 21 - Bayesian Optimization - Acquisition Functions.pdf>) | Acquisition rules and the setup for the worked example. |
| [November 10, 00:48:08 onward](../lecture-recordings/2026-11-10_8F5F2BB7.scribe-v3.md) | Worked example with a running best-value plot. |

See the [lecture and recording index](../lecture-slides/README.md) for the full collection.
