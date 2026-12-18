# Strategy for 0.950 final balanced accuracy

**0.752 is the minimum. Aim for at least 0.950 on the final private leaderboard.** The [verified team results](../state.json) are separate from all external scores. This is a research plan. The current evidence does not establish that 0.950 is attainable.

## What the goal changes

1. **Compare against our own pipeline.** The [inventory](../evidence/inputs.md) and [early CPU control](../evidence/cpu-01.md) are complete. Use [team submissions](../evidence/kaggle.md#team-submissions) for official progress and the [V25 handoff](../evidence/kaggle.md#v25-handoff) for the pause point.
2. **Improve initial predictions across all 18 labels.** In the [separate .758 team's training predictions](../evidence/final-stack.md), 398 of 548 errors occur within Google, OpenAI and Anthropic. Perfectly resolving *every* within-provider error would still reach only 94.513%. Keep a way to change providers.
3. **Broaden the shortlist.** With those fixed scores, a top-two decision caps accuracy at 92.441%. The top three allow 96.702% but would require repairing at least 414 of 459 reachable mistakes without introducing new ones. Compare three, four and adaptive candidate counts at the same inference cost. Recompute [these ceilings](../evidence/gap-math.md#what-0950-requires) on clean predictions.
4. **Recheck every gain.** Only the final combiner in that release was evaluated out of fold. Treat the patterns as hypotheses. Require [prompt and source separation](../evaluation.md#validation-protocol), class-level reporting and an offline timing rehearsal.

## Why the historical leaders matter

| Evidence | Interpretation |
|---|---|
| [Leaderboard export](../evidence/leaderboard.md) · 10,190 teams, 114 above .752, 22 at .800 or higher, tenth .818, first .842 | A substantial group has gone beyond the visible notebooks. No public cutoff guarantees a private prize. The top ten eligible finishers receive equal prize amounts. |
| [Both .752 notebooks](../reference/public-evidence.md#the-exact-0752-versions) use the same 41 inputs. One author confirms changing the placement of a public 27B reader and the ATLAS weight without training new weights. | The two scores are related evidence. The best entries shared publicly need not include a team's strongest submission. |
| [Public work by the leaders](../evidence/leader-evidence.md) includes GLM-5.3 FP8 and Q4, a very large Qwen proxy and T4-compatible Kimi. A third-place member investigated inferred prompts and another discussed early model layers. | Some leading participants invested in candidate-model inference and data understanding. Uploads establish neither use in the scored run nor the contribution of any feature. |
| [Static reader audit](../evidence/reader-audit.md) · on seven published score matrices a GLM likelihood contrast fixes 80 errors and introduces five | Model-specific likelihood evidence can resolve errors that classifiers share. The public .752 path already contains related technology. Its benefit cannot be credited twice. |
| [Training prediction audit](../evidence/final-stack.md) · a different team at .758 released final training predictions scoring .797 | Stronger systems can have a very different error distribution from weaker readers. The remaining problem includes version recognition, new evidence on short answers and recovery of misrouted cases. |
| [Selection and uncertainty calculations](../evidence/gap-math.md) | Under several illustrative independent-sampling models, a search among .752-quality systems alone is a poor explanation for .842. Higher underlying accuracy, correlated prompts, adaptation to feedback, unequal samples and ordinary selection can all affect the observed gap. |

**No verified .842 recipe surfaced.** My best working explanation is that a stronger all-passage classifier and a better use of candidate-specific evidence are working together. Training provenance can improve both. The advantage could also include time saved by engineering, an unusual inference method or a favorable public split. We cannot allocate the nine percentage points between 0.752 and 0.842 to these causes from rankings, read private scores or establish that costly private generations are necessary.

## Size of the improvement

On a fixed sample, moving from 0.752 to 0.950 means removing **79.84% of weighted errors** with zero losses. Merely matching the December 18 public tenth and first scores would have required 26.6% and 36.3% respectively. Neither rank defines the final goal.

In the released V2 training matrix, the starting score is 79.693%. The 20.307 points of error split into 14.747 points within Google, OpenAI and Anthropic and 5.561 elsewhere, allowing for rounding. The following scenarios use unrounded values. They illustrate how much improvement the goal requires on this file.

| Sibling errors fixed by weight | Other errors fixed by weight | Correct weight lost | Net gain | Result on that file |
|---|---:|---:|---:|---:|
| 40% | 20% | 1.0 point | +6.01 points | 85.70% |
| 55% | 25% | 1.0 point | +8.50 points | 88.19% |
| 80% | 65% | 1.0 point | +14.41 points | 94.10% |
| 85% | 70% | 1.0 point | +15.43 points | 95.12% |

The buckets are disjoint. Length, confidence and group membership overlap those same errors. Never add gains for overlapping slices. The training exercise provides no estimate of the hidden score.

### Three shortcuts with too little room

- **Review only near ties.** On the stronger file, even perfect top-two selection on the most uncertain tenth can recover only 3.89 points. The true label is among the top three on 96.70% of all rows. Improve the initial model and compare wider lists.
- **Fix every open-model confusion.** Perfectly correcting every mistake involving GLM, Flash, Kimi or Qwen at either end is worth 5.264 points on that file. Pursue open-model features that also help discriminate *other* authors, or use the savings for wider version checks.
- **Force one author per question.** In the [collision calculation](joint-inference.md), with correctly known pairs, uniform thinning and frozen scores, perfect collision-triggered top-three repairs offer about 1.04 raw points. The case for fuller groups is stronger, but the test layout and repeated-author rate remain unknown. Soft context can help outside collisions.

## Experiment priorities

These are research options after the [pending checks](../plan.md#next-experiment). Each row distinguishes measured work from the question that remains.

| Area | Evidence through V25 | What would justify more work |
|---|---|---|
| Reference | [All 41 inputs](../evidence/inputs.md) identified. Exact reproduction remains unverified. Our [scored pipeline](../evidence/kaggle.md#team-submissions) is separate. | An offline substitute with clear provenance, measured cost and comparable prompt-held-out results. |
| External validation | [V22](../evidence/kaggle.md#external-reader-results) measured complete groups. [V25](../evidence/kaggle.md#sparse-reader-results) measured new prompts with 1–17 answers each. No weight change reliably improved both. | Compare changes on identical passages within each study. Check singleton and sparse losses before changing [assignment](joint-inference.md). |
| Single-passage training | The [GPT](../evidence/kaggle.md#training-a-five-way-gpt-classifier), [Claude](../evidence/kaggle.md#claude-transfer) and [Gemini](../evidence/kaggle.md#matched-gemini-training) adapters failed to establish a dependable incremental gain. | A new source or [18-way objective](data-strategy.md) that improves full-task recall across sources and on short passages. |
| Reader weights and placement | V22 found no reliable gain from increasing the e162 vote. [Passing late evidence to neighbors](../evidence/kaggle.md#checking-late-corrections) hurt pairs and groups of four. | Test [early versus late placement](model-design.md) with identical samples, weights and deadlines. Hold review queues fixed first, then rebuild them. |
| Close versions | [V20](../evidence/kaggle.md#combined-rehearsal) supports retaining the published Kimi rule. [V23](../evidence/kaggle.md#large-batch-rehearsal) gave no reliable improvement from layer 69. | Compare wider token scoring with the existing ATLAS pair at equal cost. Require net sibling gains after all stages. |
| Runtime | V20 completed concurrent Kimi reads. [V24](../evidence/kaggle.md#large-batch-rehearsal) passed its small rehearsal with an empty Kimi queue. | Verify completion, recovery and score stability with realistic queues, cold loads and optional failures. |

### Where the data work should go

1. **Gemini.** In the [published final matrix](../evidence/final-stack.md), 92 of 93 reciprocal 3.7/3.8 mistakes had the right answer in the top three. Seek [different length variation](../evidence/gemini.md) and documented serving dates. Verify the returned model ID.
2. **Claude.** The [bulk panel](../evidence/panels.md) provides 4,650 roots after replay and pilot exclusions. Check whether Opus 4.8 versus Sonnet and Fable versus GLM distinctions persist on another source before repeating a fit.
3. **GPT.** Include 5.5 and check Astra independently. The audited OpenAI panel omits 5.5 and has unresolved response rights. V16 used separate Open Pool groups. Use official examples for unsupported contrasts.
4. **Independence.** The [Open Pool audit](../evidence/open-pool.md) screened all 87 sources. Earlier ancestry and source selection remain uncertain. Check the [register](../data-sources.md) before any download. Reserve unrelated prompts for evaluation before fitting.

## Selection

Use [the work plan](../plan.md), [submission limits](../evaluation.md#submissions-and-selection) and [official requirements](../reference/competition.md). A public result at the minimum protects a fallback. Favor candidates with stronger evidence on unseen prompts and different errors under plausible shifts. Report success only against the [official final score](../evaluation.md#score-decisions).
