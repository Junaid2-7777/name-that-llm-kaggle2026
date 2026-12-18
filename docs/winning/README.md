# How we could close the gap

**Recommendation for December 18.** Build the strongest reproducible version of the shared approach early. Give the first new training budget to distinguishing versions **inside Google, OpenAI and Anthropic**, with special attention to short passages. Test whether a better first prediction directs the costly second pass to more useful cases. Keep the GLM and Kimi machinery where it earns its runtime. Do not bet the project on reconstructing perfect prompt groups.

**Why this is the priority.** In a separate .758 team’s published training predictions, **398 of 548 mistakes** are within those three families. Just **two** are GLM versus Flash. Competing on the last few GLM swaps while leaving hundreds of sibling mistakes untouched would be a poor allocation if that pattern survives honest validation. The .758 team held out only its final combiner, so the first implementation task is to check whether that pattern persists.

## What can explain 0.842?

| Evidence | Interpretation |
|---|---|
| [Leaderboard export](leaderboard.md) · 10,190 teams, 114 above .752, 22 at .800 or higher, tenth .818, first .842 | A substantial group has gone beyond the visible notebooks. No public cutoff guarantees a private prize. The top ten eligible finishers receive equal prize amounts. |
| [Both .752 notebooks](../public-evidence.md#the-exact-0752-versions) use the same 41 inputs. One author confirms changing the placement of a public 27B reader and the ATLAS weight without training new weights. | The two scores are related evidence. The best entries shared publicly need not include a team's strongest submission. |
| [Public work by the leaders](leader-evidence.md) includes GLM-5.3 FP8 and Q4, a very large Qwen proxy and T4-compatible Kimi. A third-place member investigated inferred prompts and another discussed early model layers. | Some leading participants invested in candidate-model inference and data understanding. Uploads establish neither use in the scored run nor the contribution of any feature. |
| [Static reader audit](reader-audit.md) · on seven published score matrices a GLM likelihood contrast fixes 80 errors and introduces five | Model-specific likelihood evidence can resolve errors that classifiers share. The public .752 path already contains related technology. Its benefit cannot be credited twice. |
| [Final-score audit](final-stack.md) · a different team at .758 released final training predictions scoring .797 | Stronger systems can have a very different error distribution from weaker readers. The remaining problem includes version recognition, new evidence on short answers and recovery of misrouted cases. |
| [Selection and uncertainty calculations](gap-math.md) | Under several illustrative independent-sampling models, a search among .752-quality systems alone is a poor explanation for .842. Higher underlying accuracy, correlated prompts, adaptation to feedback, unequal samples and ordinary selection can all affect the observed gap. |

**No verified .842 recipe surfaced.** My best working explanation is that a stronger all-passage classifier and a better use of candidate-specific evidence are working together. Training provenance can improve both. The advantage could also include time saved by engineering, an unusual inference method or a favorable public split. We cannot allocate the nine points to these causes from rankings, read private scores or establish that costly private generations are necessary.

## How big is the required improvement?

From .752, the visible prize line needs **6.6 points**, or **26.6%** of weighted mistakes repaired with zero losses. First place needs **9.0 points**, or **36.3%**. If changes lose two points of correct predictions, the latter requires recovering **44.4%** of the original errors. These are gains on a fixed distribution, not a target accuracy for a different validation set.

The released .758 team's matrix gives a concrete way to think about that scale. Its 20.307 lost points partition into **14.747** inside Google, OpenAI and Anthropic and **5.561** everywhere else, using unrounded values for calculations. For illustration only, ask what it would take to deliver *another* 6.0 or 8.4 points, the corresponding public gaps from .758, in a population with these error weights.

| Hypothetical result | Sibling error weight fixed | Other error weight fixed | Correct weight lost | Net change |
|---|---:|---:|---:|---:|
| Around the size of the gap to tenth | 40% | 20% | 1.0 point | +6.01 points |
| Around the size of the gap to first | 55% | 25% | 1.0 point | +8.50 points |

These are demanding **requirements**, not predicted gains. The two error buckets are disjoint. Short answers, disagreement, prompt collisions and low confidence overlap those buckets and cannot be added as separate sources of points. The .797 training result cannot be converted into a public prediction.

### Three shortcuts with too little room

- **Review only near ties.** On the stronger file, even perfect top-two selection on the most uncertain tenth can recover only 3.89 points. The true label is among the top three on 96.70% of all rows. Make the initial model better and consider a third candidate when a review is affordable.
- **Fix every open-model confusion.** Perfectly correcting every mistake involving GLM, Flash, Kimi or Qwen at either end is worth 5.264 points on that file. Pursue open-model features that also help discriminate *other* authors, or use the savings for wider version checks.
- **Force one author per question.** In the [collision calculation](joint-inference.md), with correctly known pairs, uniform thinning and frozen scores, perfect collision-triggered top-three repairs offer about 1.04 raw points. The case for fuller groups is stronger, but the test layout and repeated-author rate remain unknown. Soft context can help outside collisions.

## The experiments I would fund, in order

| Priority | First experiment | Promote only if | Stop or redirect if |
|---|---|---|---|
| 0 · Establish the reference | Inventory the exact .752 path. Independently produce prompt-held-out scores from the strongest reproducible components. Compare the stage before and after every intervention. | Each stage has clear provenance, a measured cost and comparable outcomes on unseen prompts. | A component trained on held-out prompts stays exploratory. Use a verified substitute and name the missing stage. |
| 1 · Improve every prediction | [Matched single-passage training](data-strategy.md). Compare ordinary training, true matched pairs and shuffled pairs on identical samples. Add mean plus position-sensitive hidden states as a separate comparison. | Full-task recall improves after the standard pipeline, across sources and short examples. | Pair order improves but individual labels do not. Check calibration, then switch to different source evidence. |
| 2 · Improve the use of existing scores | [Early versus late evidence](model-design.md). Hold downstream queues fixed, then regenerate them. Keep identical weights, samples and deadlines. | More genuinely correct decisions per second with no dependence on a lucky optional stage. | Gains come from longer runs or variation in what finished. Simplify and recover time. |
| 3 · Resolve close versions | Compare learned token likelihoods for three or more candidates against the standard ATLAS pair. Compare broad cheap scoring with selective expensive review. | The combined system repairs net sibling errors across a new collection and leaves already strong cases intact. | Corrections require an oracle shortlist, or only move the .675 reader average. Change the initial model first. |
| 4 · Buy more coverage with efficiency | Compare quantization, packing and score stability for GLM/Kimi. Distill into a cheaper student if permitted. | Time saved buys a useful additional comparison or materially improves reliability. | More precision only improves a binary diagnostic or consumes the fallback margin. |
| 5 · Use other passages cautiously | Compare independent decisions, neighbor context and [bounded exclusion](joint-inference.md) on singleton, sparse, repeated and noisy groups. | Advantage remains over the existing grouped pipeline without access to prompt IDs. | Gains vanish after thinning. Keep the benefits of matching during training and infer independently. |

### Where the data work should go

1. **Study Gemini first.** There are 93 reciprocal 3.7/3.8 mistakes. The answer is in the first three on 92 of them. [The external pairs](gemini.md) share a length target, while official pair lengths are nearly uncorrelated. Clean filtering introduces another shift. Keep served versions and dates separate. Recent AI Studio 3.7 requests route to 3.8.
2. **Use Claude as the first low-cost matched training test.** The [bulk panel](panels.md) has 4,650 new roots after replay and pilot exclusions with good length variation. It still has pilot-informed settings. Compare Fable against its siblings and GLM. Test the persistence of Opus 4.8/Sonnet differences outside the collection.
3. **Cover the whole GPT family.** Luna/Sol/Terra swap 75 times. Include 5.5 and check Astra independently. The audited OpenAI panel omits 5.5 and has unresolved response rights. Find verified equivalents or use official-only examples for unsupported contrasts. Separate collector effects from version effects.
4. **Prioritize new validation before more training volume.** Audit ancestry of the Open Pool before relying on it. Use an untouched independent source when possible. No experiment here assumes spending money or using a Benchmarks proxy.

## When to commit a candidate to Kaggle

Follow the [dated plan](../plan.md) and [official requirements](../competition.md). Once implementation and submissions are authorized, aim for one complete, scored baseline well before the January 6 entry and merger cutoff. Budget eight of the nine runtime hours including startup and output. Cap optional work based on slow rehearsals. A valid file does not rescue a run that fails to exit successfully.

For each candidate keep **one decision record** with the reference, changed variable, source lineage, split, per-label recalls, top-three coverage, weighted fixes and losses, paired prompt uncertainty, runtime by stage, fallback behavior and offline artifact rights. Compare changes jointly and remove them one at a time. A public result is one additional observation. Do not optimize against tiny score changes.

Choose a robust primary entry and a similarly strong alternative that recovers different mistakes under plausible shifts. Aim to select both by January 11. Use **January 13, 2027 at 23:59 UTC** as the final deadline unless staff update the written timeline. All recommendations remain in planning. No scoring run, new model training, paid generation or team change was carried out for this study.
