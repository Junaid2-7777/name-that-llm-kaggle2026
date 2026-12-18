# A local baseline on unseen prompts

**The three-way blend scored 34.597% balanced accuracy on held-out prompts.** The same recipe scored 16.334% when rows were shuffled across folds. Group by `prompt_id` for model selection. The [official dataset description](https://www.kaggle.com/competitions/name-that-llm/data) says the hidden passages answer new prompts.

These are local cross-validation results on all 2,699 training passages from the 18 December 2026 download. No model here used test passages or external data. No scores came from a Kaggle submission. See [cpu-01](cpu-01.md) for the next local comparison and [team submissions](kaggle.md#team-submissions) for official results.

## Measured results

Each column uses [Kaggle's metric](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation), the unweighted mean of all 18 class recalls. Pooled scores use one out-of-fold prediction per passage. A constant label scores 5.556% when every class is present.

| Model | Grouped, pooled | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Row-stratified, pooled |
|---|---:|---:|---:|---:|---:|---:|---:|
| Style features | 29.152% | 27.778% | 26.481% | 28.902% | 32.037% | 30.556% | 27.596% |
| Word TF-IDF | 26.075% | 27.407% | 23.148% | 25.575% | 27.222% | 27.037% | 10.185% |
| Character TF-IDF | 30.116% | 27.778% | 30.185% | 30.600% | 29.630% | 32.407% | 14.445% |
| Word + character | 30.707% | 30.556% | 29.630% | 30.587% | 30.926% | 31.852% | 12.667% |
| **Word + character + style** | **34.597%** | 33.333% | 32.778% | 35.217% | 34.444% | 37.222% | 16.334% |

Adding style features to the two TF-IDF models improved all five grouped folds and gained **3.890 percentage points** overall. Across 5,000 paired bootstrap samples of the 150 prompts, the middle 95% of the gains ranged from +2.741 to +5.045 points. The blend's corresponding range was 33.037% to 36.222%. Each draw resampled whole prompts with replacement and recomputed class recalls using fixed out-of-fold predictions. This measures sensitivity to the observed prompt mix. Retraining variability, unseen topic shifts and leaderboard composition remain unmeasured.

### Why the random split scored lower

All 2,699 row-stratified validation passages shared their prompt with training rows. None did in the grouped split. Each model contributed at most one passage per prompt in this release. A same-prompt training example therefore always has a different label from the held-out passage. Topic overlap can draw a lexical classifier toward those other labels. The particularly large drops for the two TF-IDF models are consistent with that explanation. The experiment does not isolate the cause.

## Where the blend fails

The grouped blend got 934 of 2,699 exact labels right. Its predicted model belonged to the right provider for 1,873 passages (69.396%). Among the 1,765 mistakes, 939 (53.2%) stayed within a provider. The provider column below includes exact hits. Only the exact model earns credit.

| True label | Exact hits | Recall | Correct provider | Most frequent wrong prediction (count) |
|---|---:|---:|---:|---|
| `claude-fable-5` | 19/149 | 12.8% | 88 | `claude-opus-5` (31) |
| `claude-opus-4-6` | 66/150 | 44.0% | 117 | `claude-opus-5` (18) |
| `claude-opus-4-8` | 42/150 | 28.0% | 105 | `claude-sonnet-5` (22) |
| `claude-opus-5` | 96/150 | 64.0% | 120 | `glm-5.3` (10) |
| `claude-sonnet-5` | 46/150 | 30.7% | 99 | `claude-opus-4-6` (19) |
| `gemini-3.1-pro-preview` | 108/150 | 72.0% | 148 | `gemini-3.6-flash` (17) |
| `gemini-3.6-flash` | 68/150 | 45.3% | 142 | `gemini-3.7-flash` (30) |
| `gemini-3.7-flash` | 57/150 | 38.0% | 143 | `gemini-3.8-flash` (43) |
| `gemini-3.8-flash` | 47/150 | 31.3% | 135 | `gemini-3.7-flash` (48) |
| `glm-5.3` | 23/150 | 15.3% | 44 | `claude-opus-5` (32) |
| `glm-5.3-flash` | 19/150 | 12.7% | 44 | `glm-5.3` (25) |
| `gpt-5.5` | 46/150 | 30.7% | 103 | `gpt-5.6-terra` (24) |
| `gpt-5.6-luna` | 44/150 | 29.3% | 119 | `gpt-6-astra` (27) |
| `gpt-5.6-sol` | 22/150 | 14.7% | 113 | `gpt-5.6-luna` (31) |
| `gpt-5.6-terra` | 42/150 | 28.0% | 121 | `gpt-5.6-luna` (25) |
| `gpt-6-astra` | 82/150 | 54.7% | 125 | `gpt-5.6-luna` (20) |
| `kimi-k3` | 46/150 | 30.7% | 46 | `gpt-5.5` (23) |
| `qwen3.8-max` | 61/150 | 40.7% | 61 | `gpt-5.6-luna` (16) |

Three experiments follow from these errors.

1. **Separate nearby versions.** The two most recent Gemini Flash labels accounted for 91 reciprocal mistakes. Try a pairwise specialist that adjusts their relative scores. Measure the full 18-way result with the specialist trained only on each fold's training prompts.
2. **Keep provider evidence soft.** Google reached 568/600 correct providers. ZAI reached only 88/300. A hard provider gate would discard the true GLM label for 212 passages if it reproduced this provider confusion.
3. **Protect weak classes.** Track recall on both GLM labels, `claude-fable-5` and `gpt-5.6-sol` alongside aggregate scores. Check improvements across several prompt splits. Use nested grouped folds or a fresh prompt holdout for comparisons after tuning.

## Experiment settings

- Python 3.12, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.7.2, seed 2026. The two splits use shuffled five-fold `GroupKFold` and `StratifiedKFold`. Each grouped fold holds out 30 prompts, with sizes 540, 540, 539, 540 and 540.
- Every model consumes only passage text. The code uses `prompt_id` solely for splitting, overlap checks and resampling. Each fold fits its own vocabulary, inverse document frequencies, scaler and classifiers.
- The style model uses standardized lengths, character and punctuation rates, English function words, lexical diversity and sentence-ending frequency with multinomial logistic regression (`C=0.1`).
- The word model uses lowercased unigrams and bigrams. The character model uses case-sensitive 3- and 4-grams. Both use sublinear TF-IDF, a minimum document frequency of three and a linear support vector classifier (`C=1`).
- Blends standardize each classifier's 18 decision scores within each passage, sum them equally and take the highest score. These scores are uncalibrated. Each prediction is independent of other validation passages. The method assumes no test-set quotas or known prompt groups.
