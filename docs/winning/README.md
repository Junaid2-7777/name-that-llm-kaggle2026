# Strategy for 0.950 final balanced accuracy

**0.752 is the minimum. Aim for at least 0.950 on the final private leaderboard.** The [verified team results](../state.json) are separate from all external scores. This is a research plan. The current evidence does not establish that 0.950 is attainable.

## What the goal changes

1. **Measure the starting point.** The [41-input inventory](../evidence/inputs.md) is complete. The [independent CPU control](../evidence/cpu-01.md) provides local comparisons. A reliable public result at or above the minimum remains open. Continue the search after that milestone.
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

**No verified .842 recipe surfaced.** My best working explanation is that a stronger all-passage classifier and a better use of candidate-specific evidence are working together. Training provenance can improve both. The advantage could also include time saved by engineering, an unusual inference method or a favorable public split. We cannot allocate the nine points to these causes from rankings, read private scores or establish that costly private generations are necessary.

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

| Priority | First experiment | Promote only if | Stop or redirect if |
|---|---|---|---|
| 0 · Establish the reference | Inventory the exact .752 path. Independently produce prompt-held-out scores from the strongest reproducible components. Compare the stage before and after every intervention. | Each stage has clear provenance, a measured cost and comparable outcomes on unseen prompts. | A component trained on held-out prompts stays exploratory. Use a verified substitute and name the missing stage. |
| 1 · Improve every prediction | [Matched single-passage training](data-strategy.md). Compare ordinary training, true matched pairs and shuffled pairs on identical samples. Add mean plus position-sensitive hidden states as a separate comparison. | Full-task recall improves after the standard pipeline, across sources and short examples. | Pair order improves but individual labels do not. Check calibration, then switch to different source evidence. |
| 2 · Improve the use of existing scores | [Early versus late evidence](model-design.md). Hold downstream queues fixed, then regenerate them. Keep identical weights, samples and deadlines. | More genuinely correct decisions per second with no dependence on a lucky optional stage. | Gains come from longer runs or variation in what finished. Simplify and recover time. |
| 3 · Resolve close versions | Compare learned token likelihoods for three or more candidates against the standard ATLAS pair. Compare broad cheap scoring with selective expensive review. | The combined system repairs net sibling errors across a new collection and leaves already strong cases intact. | Corrections require an oracle shortlist, or only move the .675 reader average. Change the initial model first. |
| 4 · Buy more coverage with efficiency | Compare quantization, packing and score stability for GLM/Kimi. Distill into a cheaper student if permitted. | Time saved buys a useful additional comparison or materially improves reliability. | More precision only improves a binary diagnostic or consumes the fallback margin. |
| 5 · Use other passages cautiously | Compare independent decisions, neighbor context and [bounded exclusion](joint-inference.md) on singleton, sparse, repeated and noisy groups. | Advantage remains over the existing grouped pipeline without access to prompt IDs. | Gains vanish after thinning. Keep the benefits of matching during training and infer independently. |

### Where the data work should go

1. **Study Gemini first.** There are 93 reciprocal 3.7/3.8 mistakes. The answer is in the first three on 92 of them. [The external pairs](../evidence/gemini.md) share a length target, while official pair lengths are nearly uncorrelated. Clean filtering introduces another shift. Keep served versions and dates separate. Recent AI Studio 3.7 requests route to 3.8.
2. **Use Claude as the first low-cost matched training test.** The [bulk panel](../evidence/panels.md) has 4,650 new roots after replay and pilot exclusions with good length variation. It still has pilot-informed settings. Compare Fable against its siblings and GLM. Test the persistence of Opus 4.8/Sonnet differences outside the collection.
3. **Cover the whole GPT family.** Luna/Sol/Terra swap 75 times. Include 5.5 and check Astra independently. The audited OpenAI panel omits 5.5 and has unresolved response rights. Find verified equivalents or use official-only examples for unsupported contrasts. Separate collector effects from version effects.
4. **Prioritize new validation before more training volume.** Audit ancestry of the Open Pool before relying on it. Use an untouched independent source when possible. No experiment here assumes spending money or using a Benchmarks proxy.

## Selection

Use [the work plan](../plan.md), [submission limits](../evaluation.md#submissions-and-selection) and [official requirements](../reference/competition.md). A public result at the minimum protects a fallback. Favor candidates with stronger evidence on unseen prompts and different errors under plausible shifts. Report success only against the [official final score](../evaluation.md#score-decisions).
