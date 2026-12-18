# GPU training and four-reader validation

**December 18, 2026.** A private offline training job finished on two Kaggle T4 cards. The adapted encoder reached **0.447482** on released examples held out by prompt. We retained it as a fallback. A separate replay suggested that a four-reader ensemble could do better, especially when many answers share one prompt. The replay relies on published predictions and a favorable group layout. See the [first three scoring runs](kaggle.md#first-three-scoring-runs) for the subsequent deployments. The encoder score applies only to the held-out prompts.

## Encoder training

Training version 1 used the [43,561-row selection](open-pool.md), [StyleDistance](encoder.md) and the [competition release](../reference/data-audit.md). It checked the archive selection and split fingerprints. The last four RoBERTa blocks and two classifier heads trained for two passes, with 87,122 row visits, 12,783,606 tokens, 1,816 steps and no skipped steps. This stage took 410.9 seconds. Each of five official training folds started from the same external snapshot. Two more passes on the full release produced a checkpoint that passed a reload comparison. Total notebook time including the reader compatibility check was 12 min 43 s.

| Stage | Balanced accuracy | Top two | Top three | Top four |
|---|---:|---:|---:|---:|
| External training only, evaluated on released examples | 0.399356 | 0.596843 | 0.749170 | 0.835869 |
| After adaptation, pooled prompt folds with seed 2026 | 0.447482 | 0.646458 | 0.774683 | 0.858819 |

Fold scores were 0.4370, 0.4370, 0.4282, 0.4741 and 0.4611. The final full-data weights are reserved for inference. The earlier CPU blend with specialists scored 0.4708 on this split. Do not infer a gain from fine-tuning over that blend.

## Published score replay

We used four aligned training score files from [Siddhant Rajhans et al.](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-code/versions/1). The accompanying [reader parameters](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-weights/versions/1) and model bases are listed under Apache 2.0. See [source checks](reader-audit.md#source-and-verification). The two Qwen3 14B readers and Qwen2.5 14B reader have publisher-reported external training. For Qwen3 8B we use the published held-out predictions to fit the calibration. Its full weights saw the official data and are used only for test inference.

Fit a regularized multinomial correction to the average log scores within each training split. It accounts for length, each reader's confidence and recurring label confusions. On the held-out split, infer groups from shared word stems without access to prompt IDs, response order, known group sizes or label totals. The adaptive decoder computes exact author probabilities over assignments with distinct authors inside each inferred group of 2–18. It mixes those probabilities with independent scores, reducing the group contribution when multiple passages strongly favor the same author. Singletons and oversized groups retain independent scores.

| Prompt split seed | Two 14B readers alone | Four independent | Four with adaptive grouping | Four assuming distinct authors |
|---|---:|---:|---:|---:|
| 2026 | 0.679438 | 0.685742 | 0.805414 | 0.810969 |
| 2027 | 0.679441 | 0.687957 | 0.801703 | 0.807626 |
| 2028 | 0.673880 | 0.685364 | 0.803932 | 0.810599 |

All folds reuse the same published base predictions. The set reader may have had neighbors missing from a simulated sparse batch. The publisher's source selection, original folds and context construction were not independently reconstructed. This is an exploratory comparison of decoders. The hidden layout and full reader performance remain unknown.

## Sparse and corrupted groups

Recompute text grouping after thinning each held-out batch. Keep published scores fixed. For each thinning use three draws on seed 2026 and one each on 2027 and 2028. The weaker exclusion method passes bounded probability adjustments between neighbors with a trust factor of 0.88.

| Answers per prompt | Weaker exclusion | Adaptive |
|---|---:|---:|
| 1 | 0.67650 | 0.67650 |
| 2 | 0.67699 | 0.67648 |
| 4 | 0.70353 | 0.70429 |
| 6 | 0.70773 | 0.70772 |
| 9 | 0.71424 | 0.71880 |
| Mixed | 0.71288 | 0.71670 |
| Skewed | 0.71001 | 0.70841 |
| Full release panels | 0.75491 | 0.80368 |

With mixed sizes, the paired 95% prompt bootstrap range for the difference was +0.00123 to +0.00671. Shuffling a quarter of group memberships reversed the ranking to 0.70142 versus 0.69374 on mixed sizes. This sensitivity limits the evidence for a leaderboard improvement. A further [group stress test](group-stress.md) describes the risks of relying on a particular layout.
