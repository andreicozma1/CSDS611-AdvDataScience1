# Writing the final-project report

Use this guide before drafting or revising the report, captions, visible TODOs,
or explanations of the method in active notes. It supplements the
[repository clarity review](../../AGENTS.md#final-clarity-and-agency-review).
The [conceptual workflow](bayesian-optimization.md#conceptual-workflow) defines
the operations and terminology; the [source guide](bayesian-optimization.md#sources)
supports their technical descriptions. Preserve historical run records and
implemented settings unless their correction is separately authorized.

## Build the explanation before choosing wording

1. Identify the reader's question and the operation being explained.
2. State its purpose before introducing alternatives or technical settings.
3. Identify what we select or supply, what is computed, and how we use the result.
4. Distinguish a one-time setup decision, a reusable component, and an operation
   repeated inside the optimization loop.
5. Explain the consequences of relevant alternatives and whether we compare
   them or select one; state required steps directly and mark unresolved
   settings separately from missing results.
6. Check the complete paragraph and its neighbors for missing connections and
   repetition. A clearer synonym cannot repair a missing operation.

These are checks on the explanation, not a required sentence template. Keep
paragraphs focused, use the group's "we" for author decisions, and retain
accurate component subjects such as "the solver computes predictions."
Do not force every sentence to begin with "we."

## Recurring problems and supported alternatives

### Paragraph purpose and transitions

Review paragraphs together, not just individual sentences. Identify the
question each paragraph answers and why the next paragraph follows. Repair
missing context, split different topics, and move misplaced sentences before
polishing words. A transition should explain a real relationship: purpose,
sequence, cause, contrast, or elaboration.

**Naming a stage instead of explaining its purpose**

- Avoid: "Initialization establishes the training data for the first GP."
- Use: "To construct the first GP surrogate, we need computed losses at known
  rate vectors. We select about 50 initial vectors using a space-filling method."
- Why: the opening explains the need before introducing the operation.

**Jumping to an option without introducing the intervening operation**

- Avoid: "We choose Halton. Sampling rates directly spreads points evenly."
- Use: "Halton points have coordinates in [0, 1], which we map to the allowed
  rate intervals. A linear mapping distributes points according to absolute
  differences in the rates; a logarithmic mapping uses proportional differences."
- Why: mapping the design points to physical rates connects the sampling
  method to the choice of coordinates.

**Mixing procedure, comparisons, and reporting in one paragraph**

- Avoid: a paragraph that describes the BO loop, compares initial sampling
  methods, and then lists progress plots.
- Use: keep query selection, objective evaluation, and the posterior update
  together; discuss sampling alternatives with initialization and plots with
  the reported search progress.
- Why: each paragraph should answer one main reader question; shared subject
  matter alone does not make several topics belong together.

**Adding a transition word instead of explaining the connection**

- Avoid: "Additionally, we consider target centering and scaling."
- Use: "After choosing the loss or log loss as the GP target, we consider
  centering and scaling those values. Centering changes the baseline relative
  to which we specify the prior mean; scaling changes the target units."
- Why: the relationship between target selection and preprocessing is stated
  directly, instead of relying on "additionally."

**Introducing a technical decision only inside a TODO**

- Avoid: an unexplained TODO to specify observation noise and numerical
  regularization immediately after a paragraph about tuning length scales.
- Use: introduce the observation-noise assumption when explaining how computed
  losses relate to the modeled function, distinguish numerical regularization,
  and leave their undecided settings in TODOs.
- Why: the prose explains why a decision matters without prescribing its answer.

These examples illustrate reasoning, not required wording or selected settings.
Keep clear continuation paragraphs and necessary technical terms. Do not force
every paragraph to repeat background, begin with "To...", or have a fixed length;
use a topic sentence or transition only where the reader needs that connection.

### Input–output confusion

- Avoid: "Each evaluation provides a rate vector and its loss."
- Use: "We select a rate vector, compute its loss, and use the stored rate–loss
  pair to fit the GP."
- Why: the rate vector is a selected input, not a newly computed output.

An operation may return a record containing both inputs and outputs. Describe
that actual return value when relevant; do not imply that the operation
generated the selected input. Replacing "provides" with "returns" is not a fix
unless that is the executable contract.

### An undefined stage boundary

- Avoid: "Before selecting queries through BO, we evaluate 50 points."
- Use: "To construct the first GP surrogate, we select about 50 rate vectors
  with a space-filling design and compute their losses. The sequential BO loop
  then uses the GP posterior to select further rate vectors."
- Why: both stages involve point selection; their selection rules differ.

Initialization is part of the overall BO procedure and precedes its main
sequential loop. It is not a separate rate-estimation algorithm, and its
objective calls count toward the total search cost.

### Overloaded counts and "starting points"

- Avoid: "We use 50 initial points and 32 starting points."
- Use: "The initial design contains 50 rate vectors requiring objective
  evaluations. Acquisition-optimizer starting locations initialize a separate
  numerical search of the acquisition function."
- Why: acquisition calculations are not additional ODE objective evaluations.

Use the actual run's acquisition-search counts when reporting them; the
example does not select a count. Keep the 27 CSV observation times, approximately
50 initial rate queries, follow-up attempts, and acquisition-search samples
separate. Use "initial populations" for the ODE state at time zero.

### Solver predictions confused with the objective

- Avoid: "The integrator outputs the least-squares objective."
- Use: "The integrator computes prey and predator predictions at the CSV
  times. We compare those predictions with the observations to calculate SSE."
- Why: integration and scoring are different operations, even when one wrapper
  performs both. Timing a solver alone is not timing the complete objective.

### An option list without a reason

- Avoid: "The GP can use raw, scaled, log, or scaled-log rates."
- Use: "For a distance-based kernel, input distances and kernel length scales
  determine covariances. Because the rate ranges differ, we examine how scaling
  or taking logarithms changes those distances."
- Why: the reader needs the mechanism before the alternatives.

Do not claim that normalization must improve predictions. Consistent affine
input rescaling can be absorbed into corresponding length scales; fixed
numerical bounds and initialization can break that equivalence. Introduce
what mean, kernel, and length scale describe before relying on those terms.

### Three optimizations called "fitting"

- Avoid: "The fitting objective remains unchanged."
- Use: "Rate estimation minimizes the population least-squares loss. GP
  hyperparameter tuning uses its separately specified fitting criterion.
  Acquisition optimization searches for the next rate vector to evaluate."
- Why: these calculations adjust different variables for different purposes.

Use "rate estimation," "GP hyperparameter tuning," and "acquisition
optimization" when more than one is discussed. State the GP tuning criterion
when settled; do not silently equate it with the population SSE.

### A GP update with unspecified meaning

- Avoid: "Each new result updates the GP."
- Use: "After computing a new valid loss, we add its rate–loss pair to the
  data and condition the GP on the enlarged dataset before selecting another
  query, using the mean baseline and covariance parameters fixed after
  initialization."
- Why: posterior conditioning and hyperparameter tuning are different
  calculations. A library's `fit` call can perform both; conceptual separation
  does not require separate software functions.

### Misleading agency

- Avoid: "The data decide the transformation" or "The acquisition function
  chooses a rate vector."
- Use: "We assess transformations using the computed losses" and "We
  numerically optimize the acquisition function to select a rate vector."
- Why: name the author decision or numerical operation instead of assigning
  judgment to data or a formula.

Keep literal statements such as "the kernel specifies covariance" and "the
solver integrates the ODEs." This is a meaning check, not a ban on inanimate
subjects or a list of forbidden verbs.

### Generic framing instead of the actual work

- Avoid: "Plots show progress" or "We explore relevant alternatives."
- Use: "We plot the best computed SSE after each objective evaluation and
  the rate vector that achieved it. We compare sampling methods and GP
  modeling choices and explain the selections."
- Why: name what is compared or plotted, including which rate vector a trace
  represents. Do not claim a comparison has finished while it remains a TODO.

### Planning language leaking into report prose

Keep editorial decisions about what to include in the decision ledger.
In the report, explain the design alternatives, selected method, or evidence
directly. A sentence can have clear grammar and a literal actor yet still
describe our drafting process instead of the scientific work.

- Avoid: "For the covariance, we retain RBF and Matérn 5/2 kernels."
- Use: "One option for the covariance is an RBF kernel, which assumes very
  smooth functions. Another is a Matérn 5/2 kernel, which permits less smooth
  variation."
- Why: "retain" presupposes an earlier shortlist and leaves unclear whether
  the kernels are alternatives, selected methods, or tested models.

Also flag "We retain two mean models" and "retain two choices of coordinates"
when they merely announce which alternatives survived editing. If the next
sentences already introduce the options, delete the announcement rather than
substituting another vague verb.

Do not replace an editorial shortlist with an unsupported claim that methods
were implemented or compared experimentally. Explain unresolved alternatives
as choices and leave their selection in TODOs. Keep literal operations such
as "retain the current GP after a failed call" or "retain the smallest
computed loss"; those describe the algorithm, not its drafting history.

The same issue can appear as a caveat or contrast with an alternative we
discussed and rejected, without mentioning the discussion itself.

- Avoid: "We use fixed diagonal regularization to stabilize the GP covariance
  calculation, separately from an estimated observation-noise model."
- Use: "We add a fixed diagonal term to the GP covariance matrix to stabilize
  the numerical calculation."
- Why: the contrast carries over our noise-model discussion and suggests an
  estimated noise model is part of the method, although it is not.

Ask which question each sentence or qualification answers and why the report's
reader needs that answer here. A factually correct distinction can still be
misplaced when it only resolves a concern from our private discussion. Keep
contrasts that explain actual compared methods, essential assumptions, or a
plausible ambiguity in the surrounding text; do not carry over unused
alternatives merely to deny or distinguish them.

### Prescribed answers in TODOs and unsupported status claims

- Avoid: "We would fit the GP" for a step required by the method.
- Use: "We fit the GP using the selected rate vectors and computed losses."
- Avoid: "We can scale the inputs" when scaling has not been selected.
- Use: "TODO: Choose and justify whether and how to scale the GP inputs."
- Why: distinguish required operations from unresolved decisions instead of
  describing both as hypothetical plans.

Keep explanations of what the alternatives mean in the prose. Put the pending
selection, missing result, or evidence needed to justify it in a TODO. Do not
replace "we would compare" with "we compare" if the comparison is optional
and has not been performed. Preserve factual uncertainty, such as "numerical
errors can affect the loss"; this rule is not a ban on modal verbs.

- Avoid: "Explain why we used log loss" when that choice is open.
- Use: "Compare modeling the loss and its logarithm, then justify the choice."
- Avoid: "Explain how compilation is excluded from timing" before the timing
  scope is selected.
- Use: "Define and justify the timer boundaries and included operations."
- Why: a TODO should request missing reasoning or evidence, not turn an
  unsettled choice into a completed fact.

Distinguish assignment requirements, proposed methods, implementation defaults,
selected experimental settings, and measured results. A documentation example
or available CLI option is not a decision or evidence that an experiment ran.

### Unnamed metrics, references, and populations

- Avoid: "The error is 0.6" or "We compare with the reference."
- Use: "We report maximum population error against the checked numerical
  trajectory separately from SSE against the CSV observations."
- Why: numerical solver accuracy and agreement with the supplied data answer
  different questions. Name the reference, metric, units, times, and cases.

Call the incumbent the best evaluated rate vector so far. A small SSE does not
establish a global minimum or unique rate recovery. Label acquisition
optimization as a numerical search, not a guaranteed global maximization.

### Detail without a reader purpose

- Avoid: repeating "one evaluation gives one loss" after already defining the
  objective, or listing unrequested alternatives that do not affect a choice.
- Use: the calculation or consequence the reader needs to verify the method.
- Why: additional sentences are useful when they supply a missing connection,
  not when they repeat a heading or explain an obvious operation.

Keep qualifications about numerical resolution, log-domain validity, or rate
identifiability when they change interpretation of the method or results.
Do not add a catalog of hypothetical objections to every paragraph.

### Routine checks and development issues

Write the report around the final method and its results. Keep routine input
validation, software tests, temporary debugging problems, checkpoint recovery,
and hypothetical solver failures in code or experiment notes. A problem
encountered during development does not automatically belong in the report.

Include an issue when it affects the final method, measured budget, reported
results, or conclusions. State the actual consequence alongside the relevant
method or result. Preserve numerical-accuracy evidence and limitations needed
to interpret comparisons; this rule does not authorize hiding unfavorable
outcomes or cancelling agreed checks and experiments.

- Avoid: repeatedly qualifying training pairs as "valid" or calls as
  "successful" when the reported analysis needs no failure discussion.
- Use: "We fit the GP to the evaluated rate vectors and their computed losses";
  keep eligibility and failure handling in the implementation notes.
- Avoid: a report TODO to discuss timeouts merely because debugging exposed one.
- Use: record the timeout and repair in the run notes; discuss it in the report
  if it changes the reported evaluation budget or comparison.
- Keep: a documented numerical error that changes candidate rankings, together
  with the affected setting and its consequence for the conclusions.

Before retaining a check, failure detail, or development caveat in report
prose, captions, or TODOs, identify its effect on the final method or findings.
Move it to the notes when it has no such effect; preserve its evidence there.

### Consistency in methods and comparisons

- Avoid: "We use logs for BO."
- Use: name the transformed quantity and its purpose; for a selected log-loss
  GP, explain that target differences represent loss ratios.
- Avoid: "The objective remains raw SSE" when population-loss selection is open.
- Use: describe the loss alternatives and leave their selection in a TODO;
  name the selected objective directly once that decision is made.
- Avoid: repeating "without changing the training data or retuning the GP"
  throughout the method description.
- Use: explain each calculation's inputs, operation, and outputs where it
  belongs, and state shared conditions once at the relevant comparison.

Use the [consistency rules](bayesian-optimization.md#consistency-within-runs-and-across-comparisons)
to state what is shared within a run and across a named comparison. Explain
the relevant conditions where the method or comparison is introduced; keep
routine implementation enforcement in the notes. Distinguish matching rules
from selecting values, and shared procedures from the values they estimate.

- Avoid: "We update the GP parameters after every evaluation" for the selected
  fixed-prior method.
- Use: "We estimate the constant mean, when used, and tune the kernel length
  scales and amplitude using the initial evaluations. Their values stay fixed
  while posterior predictions use all accumulated observations."
- Describe the estimated prior parameters and posterior predictions separately;
  follow the method note's joint policy if prior retuning is later authorized.
- Avoid: "Both methods use the same seed, so the comparison is matched."
- Use: state the shared initial observations, trial locations, evaluator,
  tuning procedure, and budget relevant to that comparison.
- Avoid: calling a physical-uniform control log-uniform because BO uses log inputs.
- Use: name the control from its actual sampling distribution, and distinguish
  a selected mapping from an implementation that is still pending.

Preserve each method's own fitted GP, selected queries, and outcomes. Select the
candidate by the declared population loss; report that loss, raw SSE, species
RMSEs, and rates at the same candidate. Do not force rate-coordinate logs, GP
target logs, and acquisition improvement scales to match by name.

When an objective choice is reopened, trace it through the formulation,
training pairs, acquisition reward, incumbent, constant baseline, and plot
labels. Arithmetic means are optimal constants for raw/species-scaled losses;
geometric means are optimal for log-population loss. Preserve the raw-SSE
meaning of historical measurements. Explain each consequential distinction once
where it belongs; keep further implementation qualifications in the notes.

### Organize comparisons around the question

A report may compare several kernels, acquisition functions, or complete
configurations without selecting one winner. Organize the explanation around
what each comparison tests.

- State the shared setup once: observations, bounds, numerical evaluator,
  initialization, model-fitting policy, and evaluation budget as applicable.
- Name the compared variants consistently. EI and LCB can both be evaluated
  methods; RBF and Matérn can both be evaluated kernels. Their coexistence is
  not an unresolved selection.
- Distinguish shared settings, factors varied, method-specific settings, and
  genuinely undecided values. For example, the LCB coefficient belongs with LCB;
  the EI improvement scale belongs with EI.
- Define algorithms and components in the methods description, state shared
  conditions and varied factors in the experimental setup, and answer the
  comparison questions in the results. Use paragraphs or sections as needed;
  do not create a heading for every small distinction.
- Match relevant initial observations and evaluation budgets for paired
  comparisons. Each method still has its own subsequent queries and posterior;
  a shared procedure does not require identical evolving predictions.
- List meaningful differences in comparison tables rather than repeating
  complete configurations. Show actual evaluated combinations, with additional
  factors grouped into panels or separate figures when one legend becomes hard
  to read.
- Attribute a difference to one factor only when the comparison isolates it.
  Otherwise describe the difference between complete configurations; report
  interactions only for combinations actually evaluated.

Use pending highlights for undecided values or an unsettled comparison scope,
and result TODOs for missing measurements. Label planned comparisons as planned
until the relevant results exist.

- Avoid: “Acquisition function: pending” when EI and LCB are both included.
- Use: “Acquisition functions compared: EI and LCB,” with any unresolved
  method-specific settings identified separately.
- Avoid: describing a different kernel as a different acquisition function.
- Use: name the GP kernel and acquisition function in separate fields.

Two examples inform this organization:

- [De Ath et al., What do you Mean?, Sections 3–4](https://arxiv.org/pdf/2004.08349):
  define mean-function variants, state the common experimental setup, reuse
  initial observations across comparisons, and organize plots by acquisition.
- [Merrill et al., An Empirical Study of Bayesian Optimization, Sections 3–5](https://jmlr.org/papers/volume22/18-220/18-220.pdf):
  separate algorithm descriptions, experimental setup, and results, with a
  table of meaningful algorithm differences.

These are presentation examples; their particular algorithms and numerical
settings do not establish this project's configuration.

### Underlining methods and design choices

Underline the name of a major method or design choice at its first substantive
explanation. An introductory mention alone does not require emphasis. Apply
this consistently to sampling methods, linear/log transformations, GP mean
and kernel alternatives, acquisition functions, baselines, and numerical
methods. Underlining identifies the alternatives; it does not indicate which
one has been selected.

- First explanation: `One option is \underline{expected improvement} (EI): ...`
- Later mention: `We calculate EI at each trial location.`
- Kernel comparison: `One option is an \underline{RBF kernel}; another is a
  \underline{Mat\'ern 5/2 kernel}.`

Underline the term, not the surrounding sentence. Leave section and paragraph
headings, equations, captions, and repeated mentions unchanged unless emphasis
there is explicitly requested. Do not underline every occurrence or every
technical noun. Allow a line break between separately underlined words if a
long unbreakable term causes overflow.

## Review before presenting the edited work

Read the entire in-scope document, including headings, prose, captions, tables,
and visible TODOs, without the drafting conversation. Check:

1. Can the reader trace inputs, computations, outputs, and downstream use?
2. Are components, setup choices, initial data collection, and repeated loop
   operations distinct, with a purpose stated before each option list?
3. Are GP training targets distinct from CSV populations, and are numerical
   predictions distinct from computed losses?
4. Are rate estimation, GP hyperparameter tuning, posterior conditioning,
   acquisition scoring, and acquisition optimization named precisely?
5. Are required steps direct, compared variants distinguished from undecided
   settings, and claims supported at the stated scope, including consequential
   failures and missing results?
6. Does each paragraph add a needed explanation, with direct verbs, clear
   references, and an identifiable actor rather than generic framing?
7. Do headings follow the workflow and do diagrams agree with the prose and
   the relevant implementation snapshot?
8. Does each paragraph have one main purpose, with enough context in its opening
   or the preceding text to understand why the topic appears here?
9. Can the reader follow the relationship between neighboring paragraphs,
   including any intervening operation needed before a new choice or TODO?
10. Does each sentence, including caveats and contrasts, explain the work or
    resolve a plausible ambiguity here, rather than expose editing choices
    or answer a question raised only in our private discussion?
11. Are major methods and design choices underlined at their first explanation,
    with repeated mentions and headings left unchanged?
12. Are shared conditions stated for each comparison, while fitted values,
    selected queries, and pending implementation remain accurately distinguished?
13. When a choice is reopened, do the formulation, training data, acquisition,
    incumbent, constant baseline, and result labels still agree?

Fix in-scope wording defects before closeout. State factual gaps and pending
user decisions; do not invent settings, outcomes, or new experiments to fill
them. Use source, link, and formatting checks for mechanical properties, but
do not treat keyword absence or a successful LaTeX build as proof of clarity.
