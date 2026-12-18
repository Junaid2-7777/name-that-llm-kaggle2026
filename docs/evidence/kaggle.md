# Kaggle scoring and rehearsal record

## Team submissions

Check [team submissions](https://www.kaggle.com/competitions/name-that-llm/submissions) before starting another attempt. Track official results separately from the simulations below. All times are UTC on December 18, 2026.

| Attempt | Private notebook and version | Status | Public balanced accuracy | Quota before | Manual selection |
|---|---|---|---:|---:|---|
| 1 | NTL Calibrated Qwen ensemble v1 | Running at 12:06 | Pending | 5 | None |

The first offline preview on two T4 cards completed the [four readers](gpu-validation.md) and validated a three-row Parquet file against the preview IDs. The inference script took 190.5 seconds. Correlations between the three stage-one readers and published training log scores on 54 diagnostic passages were 0.96892, 0.97281 and 0.99995. The fourth reader uses full training weights for prediction, so we excluded it from that check. The preview verifies compatibility only. A scoring rerun receives a different test file.

## Additional readers

A separate private rehearsal loaded [Qwen3.8 27B](https://www.kaggle.com/models/ugvfpdcuwfnh/qwen3-8-27b) in 138 seconds, converting the text backbone to NF4 with [bitsandbytes](https://pypi.org/project/bitsandbytes/0.51.0/). Two adapters from the [published weights](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-weights/versions/1) share that backbone. The first agreed with 70 of 72 reference decisions, with a log-score correlation of 0.99993. It processed those probes and the three preview rows in 53.9 seconds. Peak allocations were 8,132 and 8,026 MiB. The adapted reader also completed the preview. These tests do not cover hidden batch sizes.

## Paired simulations

The table uses three five-fold prompt splits and eight draws per split for each thinned layout. It holds the [published reader predictions](reader-audit.md#source-and-verification) fixed across layouts. Each comparison uses the same rows and adaptive grouping. Changes in the draws explain differences from the [earlier stress test](gpu-validation.md#sparse-and-corrupted-groups).

| Answers per prompt | Four readers | Six readers | Six plus GLM | With style adjustment |
|---|---:|---:|---:|---:|
| 2 | 0.68270 | 0.69542 | 0.70522 | 0.71188 |
| 4 | 0.69707 | 0.71603 | 0.72493 | 0.73014 |
| 9 | 0.72653 | 0.74055 | 0.75009 | 0.75645 |
| Mixed sizes | 0.71429 | 0.73560 | 0.74258 | 0.74782 |
| All available | 0.80368 | 0.81480 | 0.82826 | 0.83455 |

The likelihood correction redistributes probability between GLM-5.3 and GLM-5.3 Flash when their combined probability reaches 0.20. It uses the published GLM-5.3 likelihood features. The final adjustment compares typography and sentence structure against other inferred answers. We trained that adjustment on inner prompt folds using several group sizes.

On mixed sizes the improvement from four readers to six plus GLM was 2.83 percentage points. A paired bootstrap resampling 150 prompts 5,000 times gave a 95% interval of 1.73 to 3.92 points. The incremental style gain was 0.52 points with an interval of 0.17 to 0.90 points. Upstream training, source selection and any neighboring examples already used by a reader are outside these intervals. The original reader folds may differ from the calibration splits. These are exploratory local measurements. They cannot establish a Kaggle score.
