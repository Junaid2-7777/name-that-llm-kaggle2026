# Kaggle scoring and rehearsal record

## Team submissions

Check [team submissions](https://www.kaggle.com/competitions/name-that-llm/submissions) before starting another attempt. Track official results separately from the simulations below. All times are UTC on December 18, 2026.

| Attempt | Private notebook and version | Status | Public balanced accuracy | Quota before | Manual selection |
|---|---|---|---:|---:|---|
| 1 | NTL Calibrated Qwen ensemble v1 | Running at 12:34 | Pending | 5 | None |
| 2 | NTL Extended model validation v4 | Running at 12:34 | Pending | 4 | None |

The first offline preview on two T4 cards completed the [four readers](gpu-validation.md) and validated a three-row Parquet file against the preview IDs. The inference script took 190.5 seconds. Correlations between the three stage-one readers and published training log scores on 54 diagnostic passages were 0.96892, 0.97281 and 0.99995. The fourth reader uses full training weights for prediction, so we excluded it from that check. The preview verifies compatibility only. A scoring rerun receives a different test file.

The second preview completed in 16 min 31 s. It verified all six readers and the style adjustment. The recomputed 300 GLM training responses yielded a held-out pair AUC of 0.78738 and log loss of 0.55734. The published columns yielded 0.79498 and 0.55282 on the same prompt folds. The refit passed the discrimination check. None of the three preview rows reached the GLM threshold. Scoring coverage and use of optional stages during the hidden rerun remain unknown.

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
| All available | 0.80368 | 0.81480 | 0.82826 | 0.83405 |

The likelihood correction redistributes probability between GLM-5.3 and GLM-5.3 Flash when their combined probability reaches 0.20. It uses the published GLM-5.3 likelihood features. The final adjustment compares typography and sentence structure against other inferred answers. We trained that adjustment on inner prompt folds using several group sizes. Splitting inferred groups larger than 18 into singletons changed six full-panel decisions over the three seeds, lowering the full-panel simulation from 0.83455 to 0.83405. No thinned group exceeded 18.

On mixed sizes the improvement from four readers to six plus GLM was 2.83 percentage points. A paired bootstrap resampling 150 prompts 5,000 times gave a 95% interval of 1.73 to 3.92 points. The incremental style gain was 0.52 points with an interval of 0.17 to 0.90 points. Upstream training, source selection and any neighboring examples already used by a reader are outside these intervals. The original reader folds may differ from the calibration splits. These are exploratory local measurements. They cannot establish a Kaggle score.

## Likelihood transfer

The [GLM-5.3 INT4 store](https://www.kaggle.com/models/rameshln/ntl-glm53-int4-store) by Ramesh Arvind streamed all 78 layers on Kaggle. With 512 reference passages and 89,428 tokens the run took 609 seconds and peaked at 3,687 MiB per GPU. The average token log probability had correlation 0.99926 to its published counterpart. Its maximum absolute difference of 0.11558 exceeded the 0.05 substitution limit. We rejected direct substitution and switched to fitting the likelihood classifier on training examples recomputed with the inference code. Check discrimination on held-out prompts and retain a complete earlier candidate on failure.

The published Flash features came from a different quantization than the [Flash INT4 store](https://www.kaggle.com/models/rameshln/ntl-glm53-flash-int4-store). Before any scoring run with both models, refit using new features for all 449 training responses from the three target authors. Check the contrast between both GLM versions as well as held-out three-way balanced accuracy and log loss. The figures below use published features and precede this transfer check.

| Answers per prompt | GLM alone | Both models, two labels | Both models, three labels |
|---|---:|---:|---:|
| 2 | 0.71188 | 0.73066 | 0.74040 |
| 4 | 0.73014 | 0.74661 | 0.75858 |
| 9 | 0.75645 | 0.77258 | 0.78395 |
| Mixed sizes | 0.74782 | 0.76532 | 0.77604 |
| All available | 0.83405 | 0.85381 | 0.86594 |

The three-label method updates relative odds among Claude Fable, GLM-5.3 and GLM-5.3 Flash if their combined probability reaches 0.35. It preserves their total probability. Both models score the same whole passages. The style adjustment follows assignment as above. Mixed-size balanced accuracy improved by 2.82 percentage points over the single model with a paired 95% interval from 2.16 to 3.51 points. The improvement held over 96 thinned trials that reused the same 150 prompts. Extending the correction to all 18 authors worsened log loss. A separate adjustment within model families reversed direction across group sizes. We excluded both alternatives.

Even perfect decisions within the Claude, Gemini and GPT families would raise this mixed-size result only to 0.9108 with the other errors unchanged. To reach 0.950 on that simulation we would also need to correct mistakes across families or elsewhere.
