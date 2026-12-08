# Sampling rates and representing them in the GP

The assignment has four bounded physical rates and asks for approximately
50 space-filling initial queries. Current code defaults to 50 scrambled Halton
points. The general runner shares its linear/log coordinate mapping across
initialization, GP inputs and controls. The paired runner holds physical
samples fixed while comparing GP feature maps.
The [BO method note](bayesian-optimization.md) owns the loop, configuration,
acquisition search and failure handling.
Use its [conceptual workflow](bayesian-optimization.md#conceptual-workflow)
and the [writing guide](report-writing.md) when describing the stages.

## Initial sampling space

The common search coordinates are `z` in `[0,1]^4`. Generate the initial Halton
points, fresh acquisition trials, and sampling controls in this unit cube.
In the current raw-SSE runner, map a selected point to physical rates
`theta=T(z)`, integrate the ODE, and calculate `J(T(z))`. Associate the returned SSE with `z`
for GP training. The GP may subsequently transform the target to log SSE and
apply the selected centering/scaling; that does not change the input `z`.

Let `u=z` be a Halton point in `[0,1]^4`, and let `L,U` be the assignment bounds.

| Mapping | Physical rates returned | Coverage interpretation |
| --- | --- | --- |
| Physical | `L + u*(U-L)` | Equal absolute changes |
| Log | `exp(log(L) + u*(log(U)-log(L)))` | Equal proportional changes |

Physical mapping puts relatively few queries near the small ends of wide rate
ranges. Log mapping allocates more queries there and leaves larger absolute
gaps near the upper bounds. Neither guarantees a better fit. Compare coverage
in a named coordinate system and judge BO performance with measured SSE.

`sampling.initial_points(seed, count)` returns the normalized Halton prefix;
larger counts retain that prefix. The active runner uses these points directly.
`run_bo.py` requires `--coordinates linear` or `--coordinates log` to select
`T`; neither is a default. The current initial-design seed is 612.
`sampling.initial_rates` remains a physical-rate convenience for solver
benchmarks and saved-design inspection, outside the GP/acquisition path.

## GP input representation

Both sampling controls follow the final selected coordinate convention.
Independent uniform draws in normalized linear coordinates give physical-
uniform random search; in normalized log coordinates they give log-uniform
random search. Label the latter explicitly. Continued Halton uses the same
mapping as initialization. The `uniform` arm maps independent unit-cube draws
through the same bounds and records its actual distribution and label.

The active GP API accepts normalized points. `GPConfig.inputs` records the
chosen feature representation; it does not request a second transformation
inside GP fitting or prediction. The general runner uses `scaled_physical`
or `scaled_log`. The paired runner additionally supports normalized linear
or log A/B/R/W and normalized log A/B/R with cyclic phase. `gp_features.py`
owns their arithmetic and projected feature bounds. Physical rates are sampled
first, so no independent ratio-box feasibility approximation is introduced.
Unscaled physical/log representations are outside this normalized-input API.

A constant rescaling can be absorbed into corresponding kernel length scales.
With fixed numerical length-scale initializations and bounds, however, the
implemented GP fits can differ. Log coordinates change distances nonlinearly,
so they are a separate modeling choice. Current length-scale settings are
expressed in the selected GP input units and saved with each policy.

Acquisition trials are stored in a normalized sampling cube. In the general
runner that convention matches its rate-based GP inputs. In the paired runner,
each physical trial is mapped separately into the selected GP features.
Physical candidates are also needed for exact duplicate checks. Only the
selected candidate is passed to the ODE evaluator; acquisition search is not
restricted to a persistent fixed pool.

## Current code conversion path

The normalized-input refactor replaced the earlier physical-rate wrappers:

- `sampling.initial_points` and the random control generate normalized points.
- `run_bo.run` keeps normalized grids and training arrays; format-9 checkpoints
  save `unit_point` alongside the physical `rates` for each attempted objective.
- `fit_loss_gp`, `LossGP.predict`, and acquisition scoring accept normalized
  points directly; they do not map through physical rates.
- Acquisition preparation maps trial points to physical rates for eligibility
  and GP feature construction. The runner maps the selected point for its
  saved objective record and calls `ObjectiveEvaluator.evaluate`, whose public
  input remains physical rates. No population integration is done for other
  acquisition candidates; phase-only period work is recorded separately.
- Importing compatible initial records checks both the normalized Halton prefix
  and its physical mapping; this is saved-record verification, not acquisition scoring.

Both runners use the same per-step scrambled Halton generator. Fresh batches
are nested across counts at a fixed seed/step and unchanged by budget extension.
The shared default is 10,000 fresh plus up to 10% retained, with a 25,000-fresh
ceiling. Each arm restores and rescores its own shortlist, excludes attempted
physical rates and duplicates, and makes one objective attempt per step.
No local acquisition refinement remains. Scores are not reused across GP updates.
The initial target mean and SD are computed on the first fit and reused across
subsequent conditioning in that run; resume reconstructs them from the same
initial prefix. Covariance parameters are tuned once on that prefix and saved
in `gp_tuning` (general format 9) or `priors` (paired format 4).
Resume restores them without optimization. Execution budgets may increase
without changing the immutable policy, fixed prior or earlier candidate sets.
Older histories remain unchanged and are rejected for append under the new
source/schema binding. No experiments were run to perform this refactor.

## GP target and objective

The report keeps raw, species-scaled, and log-population least squares as
alternative population losses `L`; the active evaluator currently computes raw
SSE `J`. For either a direct or log GP target, calculate the population loss
first, then form `q=L` or `q=log(L)` and apply the declared GP target scaling.
Logs of population residual ratios define a different loss from `log(L)`.
Species SDs come from the 27 observed populations; GP target SD comes from the
initial computed targets. These are distinct scales with different purposes.

The declared acquisition reward may measure improvement in `L` or `log(L)`;
it is not selected automatically by the GP target. Stable log-EI arithmetic is
an implementation detail. See the method note's choice/status map for the
closed fixed-prior policy for the constant mean and covariance, and
working defaults reserved for later discussion.

See [GP settings](bayesian-optimization.md#what-each-choice-belongs-to) and
[acquisition rules](bayesian-optimization.md#acquisition-search-policy) for the
implemented options, units, and defaults.

## Fair comparisons

Follow the [consistency rules](bayesian-optimization.md#consistency-within-runs-and-across-comparisons)
for shared inputs and procedures. When comparing GP input representations,
share the initial points and fresh acquisition candidates across variants
within each seed. Use the same linear map for those points and for the
sampling controls. Evaluate a logarithmic sampling map in a dedicated
comparison of sampling policies.

With `--initial-results`, import outcomes for the same initial design from a
compatible checkpoint and label reused timings. Use the
[selected acquisition policy](bayesian-optimization.md#acquisition-search-policy);
the earlier staged effort sweep is superseded. Initial objective queries and
cheap acquisition trial locations remain separate counts.

The [decision ledger](decision-ledger.md) records the remaining choices.
The [synthetic recovery study](../benchmarks/archive/archived-synthetic-recovery/README.md)
and fixed-pool rankings remain archived.
