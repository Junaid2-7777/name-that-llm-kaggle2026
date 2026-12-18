# What it takes to reach 0.950

## What 0.950 requires

**The [final private goal](../evaluation.md#score-decisions) is 0.950. The minimum is 0.752.** On the same evaluation population, that change requires 19.8 percentage points, or removal of **79.84%** of the original weighted errors with no new losses. Even a system starting at the historical 0.842 public lead would have to remove **68.35%** of its error weight. These calculations establish the scale of the task. They do not transfer a public score onto the private split.

A 0.950 average recall leaves a total shortfall from perfect recall of just `18 × 0.05 = 0.90` across **all** classes. Missing a whole model caps the score at `17/18 = 0.9444`. If three difficult versions each reach only 70% recall, every other class must be perfect. Evaluate the weakest labels on every candidate.

### Can a reranker get there?

Use the [released V2 training predictions](final-stack.md) as an illustration. On these same rows the starting score is 79.6925% and the required net gain is 15.3075 points. With candidate coverage `C` and starting score `b`, perfect decisions can recover at most `C − b`. The necessary share of reachable errors corrected is `(0.950 − b + bs) / (C − b)`, where `s` is the share of initially correct weight spoiled.

| Allowed choices | Maximum balanced accuracy | Required share with zero losses | Required share losing 2% of correct weight |
|---|---:|---:|---:|
| Best two labels | 92.441% | Impossible | Impossible |
| Predicted provider, any version | 94.513% | Impossible | Impossible |
| Best three labels | 96.702% | 90.0% | 99.4% |
| Best four labels | 98.629% | 80.8% | 89.3% |
| Best five labels | 99.333% | 77.9% | 86.1% |

Of the 548 V2 errors, 459 are reachable from the first three choices. The remaining 89 include five Fable answers. On this nearly balanced training file the limit is 134 total errors if any are Fable, or 135 if none are Fable. Each Fable error costs slightly more because there are 149 examples versus 150 for every other label. A fixed top-three review therefore must fix **at least 414 of 459** with no new mistakes. Every new loss requires an additional repair.

**Routing matters too.** Sort by the smallest gap between the two best scores, as in the [review budget table](final-stack.md#how-selective-can-the-next-stage-afford-to-be). Even unrestricted perfect changes on just the first 900 rows reach at most 94.477%. Reviewing 1,350 rows with top-three choices raises the ceiling to 95.182%, leaving almost no room for mistakes. On the [seven earlier readers](reader-audit.md), even an all-row top-three review tops out at 92.102%. Prioritize a better initial ranking, wider candidates and a way to reopen the provider decision.

These ceilings depend on a fixed matrix with optimistic training exposure. Recompute them on independent predictions after each change. No hidden-test feasibility claim follows.

## Historical comparisons

The calculations use the fixed project minimum of 0.752. Later [public notebook scores](../reference/public-evidence.md) do not change this reference. The December 18 export and notebook checks recorded 0.752 for a [published notebook](https://www.kaggle.com/code/paysis/ntl-743-pub27lp20?scriptVersionId=383651168), 0.818 at public rank ten and 0.842 at rank one on the [leaderboard](https://www.kaggle.com/competitions/name-that-llm/leaderboard). The [export analysis](leaderboard.md) found 114 teams above 0.752, including 22 at 0.800 or higher. The comparison uses the displayed scores. The [private board](../reference/competition.md) decides the outcome. Neither the leaders' predictions nor a class breakdown of their gains is available here. The calculations below describe necessary conditions and hypothetical scenarios. They do not identify a team's method.

## 1. Count the errors that matter

Use the [official balanced accuracy](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation). For a labeled evaluation set, every row of true class `k` receives weight `1 / (18 × n_k)`, where `n_k` is that class's count. The weights sum to one. All fractions below use those weights unless specified otherwise. For example, fixing one of 30 examples adds 0.185 percentage points. Breaking one of 150 loses 0.037 points. A change can improve the score even when it decreases raw accuracy.

| Comparison from 0.752 | Net gain in points | Net share of existing errors removed | Share to fix if 2% of correct weight is lost | Sum of the 18 recall changes |
|---|---:|---:|---:|---:|
| 0.818 | 6.6 | 26.6% | 32.7% | 1.188 |
| 0.840 | 8.8 | 35.5% | 41.5% | 1.584 |
| 0.842 | 9.0 | 36.3% | 42.4% | 1.620 |
| **0.950** | **19.8** | **79.8%** | **85.9%** | **3.564** |

If `b` is baseline accuracy, `r` is the fraction of baseline errors corrected and `s` is the fraction of correct predictions spoiled, the new score is `b + (1 − b)r − bs`. At `b = 0.752`, losing 1% of correct weight costs three times as much as recovering 1% of errors earns. For intuition only, a nine-point gain at 1,600 equally weighted rows would mean 144 net additional correct answers. The actual row count and class supports are hidden.

### How far can a specialist go?

If gains are confined to `m` labels and the rest stay unchanged, mean recall on those labels must rise by `18 × gain / m`. Any damage elsewhere raises the requirement.

| Labels that can benefit | Mean increase to reach 0.818 | Mean increase to reach 0.842 | Mean increase to reach 0.950 |
|---|---:|---:|---:|
| 1 | Impossible | Impossible | Impossible |
| 2 | 59.4 points | 81.0 points | Impossible |
| 3 | 39.6 points | 54.0 points | Impossible |
| 4 | 29.7 points | 40.5 points | 89.1 points |
| 5 | 23.8 points | 32.4 points | 71.3 points |
| 9 | 13.2 points | 18.0 points | 39.6 points |
| 14 | 8.5 points | 11.6 points | 25.5 points |
| 18 | 6.6 points | 9.0 points | 19.8 points |

For a two-label repair to explain the historical change from 0.752 to 0.842, the pair's baseline mean recall must be at most 19%. The real ceiling for a rule that only switches A to B or B to A is tighter. Count the weighted A→B and B→A errors. That is the maximum recoverable score even with perfect knowledge of when to switch. In the [local diagnostic](benchmark.md), 91 Gemini 3.7/3.8 reciprocal errors amount to 91/2,700 or **3.37 points**. That figure describes the local 0.346 classifier. Recompute it on a stronger reference before prioritizing that pair.

## 2. Test ceilings before expensive training

An oracle here means a best-case bound calculated on held-out **labeled** examples. It uses the correct answer to ask whether any allowed choice could work. No oracle information goes into inference.

| Proposed intervention | Maximum possible final score on the evaluation sample | If the bound falls short |
|---|---|---|
| Rerank only the top two or three | Balanced fraction of rows where the true label is in the original candidate set | Broaden retrieval or improve the base classifier. |
| Resolve versions inside a fixed predicted provider | Balanced fraction where the predicted provider is correct | Reopen cross-provider decisions, especially GLM versus Claude. |
| Change answers only on a selected subset | Baseline plus all weighted errors inside that subset | Increase error coverage or choose a better selector. |
| Choose among the top predictions of several models | One minus the weighted fraction every model gets wrong | Add a genuinely different source of evidence. A probability blend may also promote a lower-ranked label. |
| Fix only a particular confusion pair | Baseline plus that pair's reciprocal error weight | Treat the pair as one component and size its compute budget accordingly. |

**Example.** Suppose a 0.752 reference includes the truth in its top two on 90% of balanced weight. A perfect reranker could gain 14.8 points. Closing nine points requires recovering at least 60.8% of the available top-two errors with zero collateral loss. If a reranker only reaches half those errors, even perfect precision gives 0.826. If top-two coverage itself is 83%, that family of interventions cannot reach 0.842 on that sample.

### How often must a correction win?

Let `W` be the weight of rows where a revision fixes a mistake. Let `L` be the weight where it breaks a correct answer. Changing one wrong label to another contributes zero. The accuracy gain is `W − L`. Define the decisive mass `d = W + L` and the win rate on those rows `w = W / d` when `d > 0`. The gain is `d × (2w − 1)`.

| Decisive mass | Win rate needed for 0.818 | Win rate needed for 0.842 | Win rate needed for 0.950 |
|---|---:|---:|---:|
| 8% | 91.3% | Impossible | Impossible |
| 12% | 77.5% | 87.5% | Impossible |
| 16% | 70.6% | 78.1% | Impossible |
| 20% | 66.5% | 72.5% | 99.5% |
| 24% | 63.8% | 68.8% | 91.3% |

For example, if 10% of answers by weight change and 20% of that changed weight stays wrong, the decisive mass is only 8%. A small adjustment can still be useful. It cannot explain a nine-point gap by itself under those conditions. Measure changes after each stage against the current pipeline. Summing separate gains against the same baseline double-counts shared fixes.

### How much diversity would another model need?

Let `h` be another classifier's score on the **same rows** and `ρ` the weighted correlation of the two binary correctness indicators. A selector choosing one of the two top predictions can recover at most the weight on which the baseline fails and the helper succeeds. By the definition of covariance, that weight is

`U = h(1 − b) − ρ × sqrt[b(1 − b)h(1 − h)]`.

With a 0.752 baseline, even perfect selection imposes the following ceilings on correlation. The final column assumes a selector captures only 70% of available fixes and sacrifices **two percentage points of total score**, so the gain is `0.70U − 0.020`.

| Helper score | Maximum ρ for 0.818, perfect selection | Maximum ρ for 0.842, perfect selection | Maximum ρ for 0.842, illustrative imperfect selection |
|---|---:|---:|---:|
| 0.650 | 0.462 | 0.346 | 0.020 |
| 0.700 | 0.544 | 0.422 | 0.083 |
| 0.752 | 0.646 | 0.517 | 0.157 |

For a helper at 0.700 with `ρ = 0.60`, the best selector reaches about 0.807. An independent architecture name provides no guarantee of independent errors. Measure `U` directly using aligned, out-of-fold predictions. First verify the data provenance of the [published prediction files](../reference/public-evidence.md), including per-fold supervision, label order, prompt replays and any source filtering informed by held-out labels. If they fail that check, restrict their use to exploration.

## 3. Could leaderboard selection explain nine points?

**Ordinary independent sampling noise looks too small in several plausible scenarios.** The uncertainty is large enough that a smaller underlying skill advantage could still look like a nine-point public gap. The 0.752 notebook is itself a selected public result. Its expected performance is unknown. Public notebook availability is also selective. A team can keep its strongest work private throughout the competition.

### A deliberately simple benchmark for chance

Assume a hypothetical public sample of 1,620 passages, close to 40% of the advertised test size. Nine classes each have `a` examples and the other nine each have `b` examples. Here `b` denotes a count. Every row is independently classified correctly with the same probability 0.752. All candidate predictors are fixed before scoring. These assumptions deliberately isolate class imbalance and selection.

Under this model, `X ~ Binomial(9a, 0.752)` and `Y ~ Binomial(9b, 0.752)` are independent. The balanced score is `X/(18a) + Y/(18b)`. For threshold `t`, sum `P(X = x) × P(Y ≥ ceil(18bt − bx/a))` over all `x`. The table uses exact binomial sums, with the results rounded. The thresholds 0.8415 and 0.8175 allow for displayed scores rounded to three decimal places.

| Counts per class in each half | Effective sample size | One score's SD, points | Chance one fixed entry reaches 0.8415 | Upper bound for any entry reaching 0.8415 | Upper bound for ≥10 entries reaching 0.8175 |
|---|---:|---:|---:|---:|---:|
| 90 and 90, equal-count reference | 1,620 | 1.07 | 9.01 × 10⁻¹⁹ | 1.53 × 10⁻¹³ | 2.25 × 10⁻⁶ |
| 45 and 135 | 1,215 | 1.24 | 8.10 × 10⁻¹⁵ | 1.38 × 10⁻⁹ | 0.000300 |
| 30 and 150 | 900 | 1.44 | 9.39 × 10⁻¹² | 0.00000159 | 0.0144 |
| 20 and 160 | 640 | 1.71 | 5.63 × 10⁻⁹ | 0.000956 | 0.426 |
| 10 and 170, extreme stress | 340 | 2.34 | 0.0000135 | 1, uninformative | 1, uninformative |

The last two columns use the [sum of 169,801 entries in the leaderboard export](leaderboard.md) as a deliberately large hypothetical candidate count `M`. If the single-entry tail probability is `q`, then the expected number crossing the threshold is `Mq`. The chance of at least `j` crossings is bounded above by `min(1, Mq/j)`. This only needs the specified marginal tails for each fixed entry. It allows correlation **between entries**. Ten teams above a threshold require at least ten entries above it. The effective sample size is `18² / Σ(1/n_k)`, obtained by summing squared row weights and taking the reciprocal. It controls the variance under the stated common-probability assumption.

### What changes outside that scenario

- **Underlying skill matters.** Keep the 45/135 split but raise the common success probability to 0.800. The exact chance of 0.8415 or higher is then about 0.0000972 for one fixed entry. For 1,000 hypothetically independent such entries, the chance of at least one crossing rises to 9.3% using `1 − (1 − q)^1000`. At 0.810 it rises to 88.3%. Neither the effective number of independent models nor their expected scores is observed.
- **Rows may be dependent.** With equal weights and independent groups of six answers, a within-group correctness correlation of 0.20 would multiply the variance by `1 + 5 × 0.20 = 2`. That is just an illustration. Neither the [hidden grouping](group-stress.md) nor that correlation is known. Joint inference can also couple many predictions. The binomial tails would then need a different model.
- **Model recalls differ.** With independent rows but separate class recalls `p_k`, the variance becomes `Σ[p_k(1 − p_k)/n_k] / 18²`. Small classes with uncertain predictions can dominate. A class-mix change by itself leaves expected balanced accuracy unchanged if the conditional performance of a fixed per-row classifier stays the same. Different prompt difficulty, versions, formatting or batch-dependent inference can change that conditional performance.
- **The search is adaptive.** Participants see public results before designing later entries. Counts include related forks and repeat attempts. The observed 0.752 reference is neither fixed in advance nor established as the underlying mean. The table asks whether *one* particular chance model is adequate. It supplies no evidence of rule violations or proof of a particular unpublished technique.

## 4. Decide what is measurable and worth the runtime

Compare variants on the same held-out rows. For each row assign +1 for a new correct prediction, −1 for newly wrong and zero otherwise. Their weighted mean is the score change. Under a simple independent, equal-weight approximation the standard error is `sqrt[(d − gain²) / N]`. At 8% decisive mass and small gain, this is about **0.54 points** on 2,699 rows or **0.71 points** on 1,600. Even with independent rows, a half-point change is hard to settle.

For one predeclared comparison using a two-sided 5% normal approximation and 80% power, the rough sample requirement is `(1.96 + 0.84)² × d / gain²`. At `d = 0.08` and a 0.005 gain that means about 25,100 independent equally weighted examples. Repeating folds over the same 150 prompts does not create them. For this competition, use paired prompt-level resampling with class recalls recomputed each draw. Repeat the comparison under alternate source exclusions, prompt layouts and seeds. Treat small consistent effects as candidates for a combined confirmation run. Reserve fresh prompts or a nested outer split for selection-sensitive decisions.

### A concrete stop rule for an expensive scorer

The [nine-hour cap](../reference/competition.md) gives 32,400 seconds. As an illustration, reserve 3,600 seconds for variance and finalization. Suppose the complete base path takes 18,000 seconds, the add-on costs 1,800 seconds to load and its marginal time averages 15 seconds per passage after batching. That permits at most 600 additional passages, 15% of 4,000. If those passages also represent 15% of balanced weight, they would need a **60-point net improvement inside the selected set** to supply the historical nine-point gap. Even perfect correction of all 15% could not supply the 19.8 points from 0.752 to 0.950. If the selector reaches only five points of recoverable error weight, a perfect scorer cannot yield more than five.

During future experiments, log both the fraction of rows routed and the balanced weight they represent. Plot error coverage against cumulative seconds on held-out folds. Measure fixes, losses and unique gains after the existing stages, then test under reduced budgets. Favor a cheaper component if it wins on the same errors, and keep a complete prediction path before optional scoring.

### First decision after planning

Build a single table of honest, prompt-held-out scores for the strongest reproducible reference. Record its paired errors, provider ceiling, top-two and top-three coverage, and the union of correct predictions across accessible readers. Recompute these quantities separately for short passages, close model versions and external-source exclusions. Use the table to choose between **better candidate generation**, **more accurate reranking** and **more reliable routing**. Recompute the gap against the actual reference on each evaluation set. The numerical thresholds above illustrate how to reject an insufficient explanation before spending the training budget.
