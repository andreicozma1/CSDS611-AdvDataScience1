# Review checklist for Bayesian optimization with a numerical solver

Use this checklist to review a Bayesian optimization (BO) implementation, its sampling controls, or a comparison between methods. It applies to continuous and discrete searches, alternative Gaussian process (GP) models, and different numerical evaluators. A reviewer can complete most items from source, configuration, and saved observations.

## Start with one decision and one evaluation

Write down the question the study is meant to answer, the method it promises, the version under review, and the result someone will use. Identify the search domain, objective and units, evaluation budget, and comparison endpoint. For each applicable item below, record **verified**, **finding**, or **unverified**. Mark an item **inapplicable** when the method omits that component.

Trace one proposal end to end. Starting from the observations available at that moment, identify the GP inputs and targets, posterior predictions, acquisition scores, selected physical parameters, solver predictions, computed loss, and next training set. Follow the same record into the checkpoint and reported result. This trace can reveal a disagreement even when every component passes its own tests.

## What to review

### 1. Configuration and executable behavior

- [ ] **Defaults and overrides.** Trace a setting from the documented command through parsing, configuration construction, and the call that consumes it. Compare omitted and explicit values across supported runners.
- [ ] **Conditional settings.** Check which arguments apply to each method, how conflicting combinations are handled, and whether an irrelevant argument changes a result, run identifier, or eligibility to resume.
- [ ] **Entry points and provenance.** Check callers against current signatures and return values. Compare the effective configuration and code identity saved with the run against what actually executed. Identify fallback paths that change the method.

### 2. Coordinates and feasible bounds

- [ ] **Maps and units.** Write the forward and inverse maps between sampling coordinates, physical parameters, and GP features. Trace an interior point and a boundary point through the actual code. Check log domains, normalization bounds, repeated conversions, rounding, and clipping.
- [ ] **Sampling distribution.** Determine what uniform or space-filling sampling in the chosen coordinates means in physical units. Check initialization, acquisition trials, and controls against the comparison design. Shared physical trials are appropriate when isolating a change in GP representation.
- [ ] **Feasibility and identity.** Enforce coupled physical constraints when using ratios or other derived coordinates. Check whether distinct physical parameters have identical features or sampled predictions, including at periodic boundaries. Establish separately any claim about dimension, identifiability, or ease of optimization.

### 3. Objective, surrogate target, and acquisition units

- [ ] **Objective.** Reconstruct one score from stored predictions and observations. Check observation times and ordering, residual definition, weights, aggregation, and denominators. Identify the quantity used to select the best evaluated point, also called the incumbent.
- [ ] **GP target.** Trace the objective through any target transformation, centering, and scaling. Check where each statistic comes from. When converting predictions back to target units, account for the different scaling of a standard deviation and a variance.
- [ ] **Decision and reporting.** Specify the units of expected improvement (EI) or a lower confidence bound (LCB). For a nonlinear transformation, check how predictive uncertainty enters the acquisition calculation. Computing a score in log arithmetic can preserve its ranking while changing the *definition of improvement* can change that ranking. Report component errors and parameter estimates at the same incumbent.

### 4. GP construction, tuning, and conditioning

- [ ] **Prior.** Identify the mean function, covariance kernel, amplitude, and length-scale structure. Distinguish numerical regularization of the covariance matrix from modeled observation noise.
- [ ] **Tuning.** Identify the fitting objective, observations used, bounds, initialization, optimizer, and tuning schedule. Check that quantities declared fixed stay fixed and that quantities declared jointly updated use the same schedule.
- [ ] **Sequential conditioning.** Before each proposal, verify which observations belong to that method and which are available at that time. Invalidate cached predictions and factorizations when their inputs change. Check insufficient valid observations, constant targets, and nearly singular covariance matrices.

### 5. Acquisition search and candidate retention

- [ ] **Domain and budget.** Determine whether acquisition optimization uses a fixed set, fresh trials, local refinement, or a combination. Count fresh trials, retained trials, eligible distinct candidates, and expensive objective calls separately.
- [ ] **Eligibility.** For deterministic solves, identify exact duplicates in physical inputs before selection and keep nearby distinct inputs eligible. Include prior attempts according to the retry policy. For a noisy objective, state when deliberate replicate evaluations are informative.
- [ ] **Score reuse.** A point previously scored only by the acquisition can compete again. Reuse its score only while the posterior, incumbent, criterion, and relevant settings agree. Check how the next shortlist is ranked, whether the winner is excluded, and how ties are resolved.
- [ ] **Selection claim.** Reconstruct the winner from the eligible scores and the tie rule. Describe the best candidate among sampled trials as such. A claim of a global optimum requires additional evidence.

### 6. Numerical arithmetic and exceptional values

- [ ] **Valid limits.** Check finite, zero, negative, and nonfinite inputs where they have different meanings. Examples include a valid zero loss, zero predictive uncertainty, an undefined logarithm, a zero scaling denominator, and an invalid negative standard deviation.
- [ ] **Stable calculation.** Examine extreme tails, exponential overflow, underflow, and cancellation between nearly equal terms. Identify the purpose, units, and effective range of every numerical safeguard.
- [ ] **Propagation.** Trace exceptional inputs through transformation, scoring, ranking, serialization, and reporting. Check whether an invalid number can become an ordinary finite score or an apparent tie.

### 7. Numerical solver and objective evaluation

- [ ] **Initial value problem.** Verify equations, signs, parameter ordering, initial state, time origin, observation times, and returned state variables. Check final partial steps or interpolation against the requested output times.
- [ ] **Evaluation mode.** Identify solver family, precision, step size or tolerances, and integration mode. For period folding, establish periodicity, period accuracy, and how times map into a cycle. In matched synthetic recovery, verify that generation and fitting use the declared settings and that the optimizer cannot see the generating parameters.
- [ ] **Accuracy evidence.** Distinguish a fit to observations from a test of numerical accuracy. Use an exact solution, refinement, or an independently checked trajectory as appropriate. State which parameters and time horizons the evidence covers and which numerical components the reference shares.

### 8. Caching and information sharing

- [ ] **Cache identity.** For deterministic predictions, check the full physical parameters, solver settings, initial conditions, time grid, integration mode, and relevant code or data version. Check for rounded keys and collisions.
- [ ] **Reuse by output.** Solver predictions can remain reusable when the observations or loss change. Recompute affected scores and apply the same validity rules as for a fresh result. Distinguish original compute time, lookup time, and new work.
- [ ] **Information boundary.** A shared evaluator may supply an existing result once a method requests that point. Verify that unrequested observations never enter its training set. Inspect cache growth, invalidation, worker lifetime, and the conditions for retrying a cached failure.

### 9. Failures, checkpointing, and restart

- [ ] **Outcome and budget.** Define how successes, invalid outputs, timeouts, interruptions, and software exceptions affect attempts, training data, and method availability. Check whether a worker response arriving after a timeout can be attributed to a later request.
- [ ] **Durable progress.** Identify when a completed prediction, score, candidate selection, and terminal condition become recoverable. Consider a stop between consecutive writes and midway through a reference import. Check whether retry can skip, duplicate, or overwrite work.
- [ ] **Restart equivalence.** Compare the next proposal after restart with the uninterrupted procedure. Include random streams, sampler positions, retained candidates, prior parameters, accumulated observations, and stop conditions.
- [ ] **Snapshot identity.** Verify that imports, hashes, and reports describe one consistent committed state. For a live database, include committed data held in a transaction log when establishing what the snapshot contains.

### 10. Comparison design and inference

- [ ] **Question and controls.** Name the factor varied and what each baseline measures. Distinguish a constant-prediction reference from a search policy. Specify which physical draws, seeds, objectives, budgets, and evaluator settings are shared, then check the saved records.
- [ ] **Confounding.** Identify quantities that change together. For a fresh-candidate-count comparison, holding a retention *fraction* fixed also changes the number carried forward. Holding the retained *count* fixed answers a narrower question. A common random seed produces matched draws only if the streams remain aligned.
- [ ] **Endpoint and population.** Compare methods at a common budget. State how initialization, failures, early termination, missing seeds, and ties enter the comparison. Preserve a later valid result even when a method has no valid initial incumbent.
- [ ] **Strength of claim.** Distinguish an individual seed from paired effects across seeds, runtime from fit quality, and sampled settings from the whole domain. Check method labels and differing defaults before combining runs or interpreting a result as a single-factor effect.

### 11. Runtime, memory, and implementation complexity

- [ ] **Timing scope.** Measure the operation the comparison names. For end-to-end query time, account for candidate generation, feature construction, GP conditioning or tuning, acquisition scoring and selection, solver evaluation, loss calculation, and persistence. Identify startup, compilation, cache hits, and overlaps when interpreting totals.
- [ ] **Scaling.** Identify which costs grow with candidates, training observations, retained history, or worker lifetime. Look for full-table scans to retrieve a few rows, unused derivatives, large temporary matrices, and repeated conversions or scoring. Distinguish estimated allocation size from measured peak memory.
- [ ] **Value of a change.** Consider batching, partial sorting, caching, or shared code only where a measurable cost or behavioral inconsistency justifies the complexity. Preserve tie rules, numerical precision, and enough diagnostics to reproduce a decision.

### 12. Tests, documentation, and reported results

- [ ] **Coverage.** Distinguish a helper test, a normal entry-point test, and an end-to-end replay. Target a specific claim with an independent expected value or saved record. State which operations a mock bypassed.
- [ ] **Boundary coverage.** Include cases that distinguish plausible implementations, such as an exact duplicate versus a nearby point, a failed initialization followed by a valid control result, and an interruption between related writes. Choose cases relevant to the supported method.
- [ ] **Report traceability.** Trace a plotted point or table cell to the underlying attempts, configuration, and metric. Check labels, denominators, units, counts, and actual evaluation endpoints. Separate implemented behavior, selected policy, optional variants, and historical evidence.

## Classify constants before calling them arbitrary

| Kind of value | Evidence to look for |
| --- | --- |
| Problem or assignment fact | Source, units, and applicable domain |
| Derived quantity | Formula, rounding rule, and dependencies |
| Numerical safeguard | Failure mechanism, scale, and boundary behavior |
| Scientific or algorithmic heuristic | Rationale, alternatives, and sensitivity evidence if consequential |
| Resource or operational limit | Resource protected and consequence of reaching it |
| Obsolete value | Remaining consumers and historical replay requirements |

A heuristic can be a reasonable default with limited evidence. Record its status honestly. A sensitivity study earns its cost when plausible outcomes would change a scientific or operational decision.

## Classify and prioritize a finding

Record the **kind**, **evidence**, **severity**, and **priority** independently. A reproducible issue can have little impact on a particular dataset. A plausible issue can have serious consequences yet still need verification.

| Kind | Subcategories |
| --- | --- |
| Mathematical or logical correctness | Equations, units, feasible domain, selection, update order |
| Numerical reliability | Precision, exceptional values, solver convergence |
| Scientific validity | Information leakage, confounding, aggregation, unsupported inference |
| Operational reliability | Checkpoint integrity, restart, attribution, failure accounting |
| Resource use | Latency, memory, storage, repeated computation |
| Maintainability and communication | Duplication, interfaces, naming, documentation, labels |
| Method choice or preference | Scientific tradeoff, adopted project convention, presentation preference |

For a claimed defect, name the violated equation, declared protocol, supported interface, or reporting promise. For a choice, identify who owns it and what each alternative changes. An unconventional setting alone establishes no defect. A documented convention can become consequential when another component depends on it.

**Evidence and status.** Distinguish a source-level possibility, a reachable condition demonstrated in a small example, and an observed effect in a saved run. Record whether the behavior is present, already corrected, intentional, or unresolved. For a correction, identify the version, the check that distinguishes old and new behavior, and which earlier outputs remain affected.

**Severity.** Assess what a user could lose if the condition occurs. Critical consequences include invalidating a central result or losing irreplaceable evidence. High consequences include a materially wrong comparison or a blocked campaign. Medium consequences include a bounded, recoverable error or substantial repeated cost. Low consequences include minor overhead or confusing wording with a clear interpretation. Keep an unmeasured cost labeled as an estimate.

**Priority.** Name the next decision the issue affects. An error in published units may need correction before the next figure. An import defect may need correction before the next import. A hypothetical speedup may warrant measurement only when its cost becomes material. Consider reachability, observed exposure, cost of delay, and reversibility alongside severity.

### Finding record

Copy one block per independent finding. A verified item can be recorded with just its scope and supporting evidence.

- **Area and kind** — Which component and which requirement, convention, or preference apply?
- **Expected and observed behavior** — Under which input, entry point, and saved state do they differ?
- **Evidence and status** — Which source, calculation, test, or saved record establishes this? What remains unverified?
- **Effect and scope** — Which score, selection, resource, or conclusion changes? Which runs were actually exposed?
- **Severity and priority** — How large is the consequence, and by which decision does it matter?
- **Disposition** — Correct the implementation, qualify a claim, measure a cost, ask the method owner, or close as verified. State what evidence would close an open finding.
