# Experiment plan

**Recommendation.** Start with a reproducible, independent prediction for every passage. Spend the first substantial training effort on a well-documented external corpus and a compact encoder. Add a larger classifier and targeted likelihood comparisons only when they correct different errors on genuinely unseen prompts. Keep a complete, fast path to a valid file throughout.

This is a proposed plan as of 18 December 2026. The [official data audit](data-audit.md), [local benchmark](benchmark.md) and [grouping sensitivity analysis](group-stress.md) are complete. The training campaigns, Kaggle runs and final selections below are future work. No paid data, hardware purchase, team merger or submission is assumed.

## What success would mean

A prize requires one of ten qualifying private-board positions. At review, the [public top ten](https://www.kaggle.com/competitions/name-that-llm/leaderboard) started at 0.818. The strongest public notebook seen scored 0.752. To close an illustrative 0.066 gap on a fixed distribution, the 18 recalls must improve by a total of 1.188. Improving only two classes would require an average gain of 59.4 percentage points on each, with no losses elsewhere. A single specialist is unlikely to carry the entire solution.

Prioritize the combination of broad improvements and targeted repairs. Track exact-model balanced accuracy first, provider accuracy for diagnosis, and per-class recalls to understand tradeoffs. The official starter, public submissions and our validation runs use different data or evaluation samples. Keep their score columns separate.

## Proposed sequence

The dates below are internal targets in UTC. Only the dates in the [competition guide](competition.md) reflect posted deadlines.

| Target | Work and comparison | Evidence required before moving on |
|---|---|---|
| Dec 18–20 | Freeze archive fingerprints, label order, grouped splits and reporting conventions. Review available CPU/GPU time, disk budget and permitted resources. | All 18 labels represented in each fold, no shared validation prompts, and a repeatable baseline with per-label errors. |
| Dec 21–24 | Audit external sources. Compare official-only training with an independently sourced subset, then a broader pool. Keep classifier and folds unchanged. | Record provenance, rights, prompt overlap, per-model coverage and changes in recall. Reject sources that cannot be traced or that introduce target leakage. |
| Dec 25–29 | Compare sparse features, a compact encoder trained on the outside pool, and the same encoder adapted to official training folds. Test a calibrated blend. | Require held-out predictions for all official rows and a credible improvement after accounting for prompt variability. Measure memory, throughput and truncation. |
| Dec 30–Jan 3 | Try one Qwen-base classifier with low-rank adaptation, then one complementary model if resources permit. Evaluate a simple regularized combiner. | Identify which errors each addition fixes, which it introduces and what it costs. Drop redundant models before testing more combinations. |
| Jan 4–6 | Evaluate targeted likelihood or paired comparisons on the hardest labels. Rehearse the entire offline path. Resolve any team changes well before Jan 6 at 23:59. | A complete output before optional work, no online dependency, documented component rights and a timing margin on a full-size rehearsal. |
| Jan 7–10 | Vary class proportions, prompt sizes and grouping errors. Test runtime limits, input versions and failure recovery. Compare two materially different final candidates. | Retain candidates that remain competitive without privileged prompt information or a particular label mix. Check saved versions and completed scores. |
| Jan 11–13 | Aim to select two successful entries by Jan 11. Preserve reproducibility records and monitor notices. | Confirm two explicit selections and successful scoring. Treat Jan 13 at 23:59 UTC as the deadline unless organizers update it. |

## How to validate each change

1. **Split before learning.** Use five prompt-based folds with 30 prompts held out each. Freeze a reference split, then check robustness under alternate seeds for promising changes. Fit vocabularies, scaling, learned filters, calibrators and model parameters within their training partition.
2. **Protect validation prompts across sources.** Identify direct matches, reconstructed prompts, near-duplicate responses and related generations with a shared parent instruction. Keep related examples together or quarantine them. Record filters chosen using all official labels. A public artifact can already contain knowledge of every official row.
3. **Require honest predictions for stacking.** Each base model must score rows that were absent from its fitting and any supervised source selection. Record the label mapping, fold and training provenance for each score array. Train the combiner without the outer validation fold. When a reader was trained on official rows, its inner predictions must also respect that outer split. Use full-data checkpoints only for final inference.
4. **Use paired comparisons.** Evaluate two variants on the same passages. Save the change in balanced accuracy, recalls, corrected and newly wrong counts, and a paired bootstrap range by resampling whole prompts. Treat a narrow improvement as provisional if alternative splits change its sign or if one source, prompt or class accounts for the result. Freeze the comparison before looking at leaderboard feedback.
5. **Simulate uncertainty.** Resample model mixes while retaining coverage of all 18 labels, and thin prompt groups to one, two, four, six, nine or all available answers. Include both prompt-level and passage-level public/private partition scenarios. Record the score distribution and how often two candidate rankings reverse. The true split design is undisclosed.
6. **Track cost alongside gain.** Record training and inference hardware, wall time, peak RAM and GPU use, input storage, offline load time, versions, licenses and source links. Keep any row-level predictions or diagnostics in authorized private storage.

## Where to look for useful differences

| First hypothesis | Why it is worth testing | Evidence against keeping it |
|---|---|---|
| Punctuation and raw character features complement semantic models | The baseline gained 3.89 points from style on top of lexical features. Dash spacing and quote styles vary widely. | Incremental value disappears on an independently trained encoder or on a separate source. |
| Better generation provenance helps adjacent versions | Local predictions confused Gemini 3.7 and 3.8 in 91 cases across both directions. New API outputs can have different punctuation, lengths and routing. | The specialist wins only on its own corpus, or corrects fewer official errors than it introduces. |
| GLM likelihood contrasts resolve Claude and GLM overlap | Only 88 of 300 GLM rows received the right provider in the local blend. Published ensembles target GLM, GLM Flash and Fable jointly. | A baseline reader already resolves most of those errors, runtime fails or model rights are unclear. |
| Conditional scoring improves nearby GPT labels | Local Sol recall was 22/150, with Luna the most frequent error. A reference model can help separate easy text from genuinely author-specific likelihood. | Pairwise separation improves but overall 18-way balanced accuracy falls. |
| High-confidence prompt relations can help | Assignment with perfect 18-way groups gained 8.91 points locally. With pairs it gained 0.43. Shuffling full groups cost 6.66. | Grouping inferred from text alone fails on sparse or noisy batches. A rule depends on one occurrence of every author or on equal global counts. |

Do not assume those rankings persist in stronger models. Rebuild the error table after each material change. Compare gains per added minute against the best simpler candidate.

## Choosing a compute path

- **CPU or limited GPU time.** Begin with sparse features and a compact encoder. Test a representative workload before committing to more training. The [CPU report](https://www.kaggle.com/competitions/name-that-llm/discussion/761763) is a feasibility reference. It does not establish the maximum attainable score.
- **Moderate GPU access.** Start with one base model, one adapter recipe and one clean evaluation protocol. Test transfer from external passages separately from fine-tuning on the official folds. Quantization, sequence length and batching need accuracy and timing measurements.
- **Large likelihood models.** Check license and artifact availability first. Estimate cold loading and scoring costs on the actual Kaggle environment. Run optional scorers in order of expected benefit on uncertain examples. Preserve complete fallback predictions if a component cannot finish safely. Avoid spending the nine-hour allocation on stages already demonstrated to be redundant.

Nine hours is 32,400 seconds. For 4,000 rows that is 8.1 seconds per passage averaged over the full run, including loading, preprocessing and output. An internal eight-hour target leaves an hour of margin. If startup and finalization take 30 minutes, the eight-hour target permits 6.75 seconds per passage on average. Measure throughput on mixed-length batches and rerun with a larger synthetic workload before relying on the estimate.

## Final checks and rollback

- Run from a fresh, internet-disabled session. Confirm all artifacts load at pinned versions and the notebook handles tiny and large batches through the same prediction path. Validate ID and prediction alignment after batching and any reordering.
- Rehearse file checks with leading-zero IDs, repeated valid model names, nulls, duplicate and missing IDs, extra IDs, invalid labels, an accidental index and a truncated output. The [competition guide](competition.md) describes the required Parquet schema. Keep the last successful candidate available.
- Prefer a robust primary entry supported by multiple grouped splits. Choose a second candidate with similar evidence and meaningfully different failure modes, such as weaker dependence on joint assignment or expensive late stages. Check both explicit selections in [Submissions](https://www.kaggle.com/competitions/name-that-llm/submissions).
- Archive the exact legal inputs, version identifiers, training and inference instructions and environment needed for prize verification. Do not publish restricted inputs. Escalate unresolved license or data-source questions through the [competition forum](https://www.kaggle.com/competitions/name-that-llm/discussion) before relying on them.

## Open questions that change the plan

| Unknown | Conservative working assumption |
|---|---|
| Written deadline and countdown differ by one day | Use the earlier written deadline and leave a queue buffer. |
| Test answers per prompt, repeated models and partitioning | Start with independent predictions. Require grouping benefits under several plausible layouts. |
| Full generation and cleanup protocol | Preserve raw typography, log external generation settings, and test drift by source. |
| Data or pretrained weights with ambiguous license terms | Keep a traceable replacement and exclude the ambiguous input until clarified. |
| Public score variation versus real private improvement | Treat the public score as limited evidence. Favor repeatable held-out results and complementary errors. |
| Available accelerator, queue and disk reliability | Profile on the intended runtime and preserve a smaller viable candidate. |
