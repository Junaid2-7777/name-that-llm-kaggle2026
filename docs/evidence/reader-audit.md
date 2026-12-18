# Where seven published readers actually fail

**Before specialized scoring, the best lead is the difference between an author's own token likelihood and a close rival's.** In a static replay on released training predictions, a two-model GLM comparison corrected **80 errors and broke five correct predictions**. The opposite finding also matters. Even a perfect fix to every error touching GLM, Kimi or Qwen in this replay would yield only **83.14%**. Reaching 84.2% on these examples also requires better discrimination among the closed-model labels. In the [separate final stack](final-stack.md) only two GLM swaps remain.

This is an analysis of **existing predictions**, with no new model fitting. The diagnostic uses seven released reader matrices. It starts at 67.496%, before the author's stacker and multiple specialized stages. It is **not** a reproduction of the 0.752 submission. Its errors, upper bounds and gains cannot be transferred to that submission or the hidden leaderboard. They identify tests worth buying with scarce GPU time.

## Source and verification

- [Siddhant Rajhans, pipeline code, configurations and train predictions, version 1](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-code), Apache 2.0 as listed. Downloaded December 18. The 108-file ZIP has SHA-256 `0747fcb05ce35f87bdbd357336c0378c0ada7a7a172a20bde2f9e166952dc5e5`. See the [author's write-up](https://www.kaggle.com/competitions/name-that-llm/discussion/767293) and [official file fingerprints](../reference/data-audit.md).
- Read the seven `oof__*.npz` score arrays and two `pb_train_*.parquet` feature tables in memory. No downloaded program was run or object array unpickled. The main analysis joins 2,699 unique official IDs, checks the exact label set and aligns each score matrix to the same 18 alphabetical columns. Both feature files cover all IDs. No passage, ID, individual score or weight file appears here.
- The author states that three stage-one readers never trained on the official file. Two mixed readers and the late adapted reader use prompt-held-out predictions. Some readers can process related passages together. The generations, upstream filtering, prompt reuse and author-supplied split construction have **not been independently audited**. The two late-reader matrices are related stages of one model. These results are descriptive.
- Average the seven published log scores equally per row, then rank descending. Resolve individual exact ties in alphabetical order. There were no top ties after averaging. For probability averaging, exponentiate each row after subtracting its maximum and renormalize it first. This matters because one reader's exponentiated log scores summed to as little as 0.860. No label-dependent threshold was optimized. Score every result with equal total weight per true label.

## Candidate coverage before specialized scoring

All figures below are percentages. Top-k coverage is the balanced fraction for which the correct label appears in the first k positions. Provider accuracy uses the provider of the top predicted label and the same class weights.

| Published matrix or fixed summary | Top 1 | Top 2 | Top 3 | Top 5 | Provider |
|---|---:|---:|---:|---:|---:|
| q14_gfl | 62.125 | 81.463 | 90.396 | 96.775 | 84.759 |
| q14_seth | 64.940 | 81.537 | 90.320 | 97.071 | 85.242 |
| q25_v5e2 | 58.717 | 77.759 | 87.359 | 95.886 | 83.204 |
| q38_mix | 62.163 | 79.390 | 88.323 | 95.553 | 83.760 |
| q38r4, after adaptation | 66.906 | **84.727** | **92.475** | 97.554 | 87.247 |
| q38r4, before adaptation | 64.239 | 81.800 | 91.065 | 97.072 | 85.838 |
| q8_mix | 61.383 | 79.908 | 88.915 | 96.553 | 84.427 |
| **Equal mean log scores** | **67.496** | **84.538** | **92.102** | **97.961** | **87.094** |
| Equal mean probabilities | 67.571 | 84.502 | 92.325 | 98.147 | 87.317 |

The adapted 27B reader alone retrieved the correct label in its top three slightly more often than either simple ensemble. The log average got 1,822 rows right and 877 wrong. If constrained to the two leading labels, matching the historical 84.2% public lead here would require correctly resolving **98.0% of recoverable second-place errors without introducing losses**. The top three reduce this to 67.9%. Test top-three or adaptive retrieval against the usual final-pair approach. Recompute the bound after likelihood fusion, when the ranking will have changed. For the [0.950 objective](gap-math.md#what-0950-requires), the first three choices cover only 92.102% on this file. A method confined to them cannot reach that score here.

At least one reader chose the truth on 2,324 rows, or 86.103% by balanced weight. That is a ceiling for selecting one of seven top choices with perfect hindsight. All seven missed on 375 rows. The readers unanimously picked the same label on 1,079 rows and were unanimously wrong on 123. Pure disagreement routing would miss those 123, including 40 true Gemini 3.7 answers unanimously called 3.8. Use targeted checks of apparently confident predictions on the vulnerable labels.

## The missing errors

| Relationship between true and predicted label | Mistakes | Balanced points lost |
|---|---:|---:|
| Both among GLM, GLM Flash, Kimi and Qwen | 135 | 5.000 |
| One of those four was true, another family was predicted | 124 | 4.593 |
| Another family was true, one of the four was predicted | 163 | 6.054 |
| Both among the 14 OpenAI, Google and Anthropic labels | 455 | 16.857 |
| Total | 877 | 32.504 |

The four labels here are those for which relevant large public model weights exist. Qwen's open weights are a related proxy for the API version. A correction restricted to misclassifications with one of those four at either end can at most recover 15.647 balanced points. A model using their likelihoods **as features on every class** could also fix mistakes within the other 14 and is not subject to that restricted bound.

| Pair | Errors in both directions | Mean reader margin AUC | Right order on matched prompts |
|---|---:|---:|---:|
| Gemini 3.7 vs 3.8 | 114 | .7090 | 72.67% |
| GLM 5.3 vs Flash | 84 | .6516 | 68.67% |
| Fable vs GLM 5.3 | 48 | .7684 | 77.18% |
| Fable vs GLM Flash | 38 | .8583 | 88.59% |
| Sol vs Terra | 35 | .9096 | 92.00% |
| Luna vs Sol | 27 | .9319 | 95.33% |
| Kimi vs GPT-5.5 | 28 | .9413 | 98.00% |

For A vs B, take mean log score A minus B. AUC is the fraction of all A/B comparisons where the A example scores higher, allowing half credit for ties. The last column compares one A and one B answer to the same prompt using strict ordering. A matched ordering uses two responses and the identity of the relevant candidates. It does not measure single-passage accuracy. The matched samples reuse the same 150 prompts, or 149 with Fable. No significance is claimed for small differences.

**Gemini needs its own calibration check.** Of 150 true 3.7s, only 14 were correct and 108 went to 3.8. Of 150 true 3.8s, 137 were correct and six went to 3.7. The means ranked 3.7 above 3.8 too rarely. The adapted 27B matrix alone got 65 and 92 correct, compared with 12 and 135 before adaptation. Even the adapted matrix has 99 reciprocal errors. Inspect within-family prior bias and data provenance before buying more Gemini examples. Use nested validation for any bias adjustment. Never impose the official training counts on hidden data.

### Does a hard provider decision help?

Let G be the softmax of the mean log scores and M the mean of seven separately normalized probability vectors. With G, picking the provider with largest summed probability then its highest scoring model raises provider accuracy from 87.094% to 87.574%. Exact balanced accuracy falls to 67.458% with 21 fixes and 22 losses. Choosing the provider using M and the model using G reaches 67.607% with 29 fixes and 26 losses, including a net loss of seven Kimi hits and nine Qwen hits. Even giving the correct provider and keeping the G ranking inside it gives 76.955%.

Adding every sibling of the best label to the top three covers the truth on 95.030% by weight, at 4.84 candidates on average. Taking the same number of highest G scores **on each row** covers 96.326%. Adding every sibling of all three leading labels yields 96.810% with 6.14 candidates, versus 98.143% at matched counts without a family constraint. A family decision is useful only with evidence that improves ranking. Compare the [stronger release](final-stack.md) before choosing where to specialize.

## A token-level contrast that changes the decision

On each row, subtract `flash:lp_mean` from `glm53:lp_mean`. Both are published average token log probabilities for that passage. A positive value favors GLM-5.3, a negative value favors Flash. The two token counts agree on every row in each release. All contrasts are finite and none is zero.

| Comparison on true GLM or Flash rows | AUC for GLM over Flash |
|---|---:|
| Seven-reader log margin | .6516 |
| GLM mean log likelihood alone, int4 table | .6688 |
| Negated Flash mean alone, int4 table | .7400 |
| GLM minus Flash, chatc table | .9881 |
| GLM minus Flash, int4_d9 table | **.9911** |

The sign of the int4 contrast selects the correct one of the two models on 143/150 GLM and 142/150 Flash passages **when given the pair**. The individual scores mix author evidence with how predictable the passage is in general. Subtraction appears to cancel a large shared component here. The exact reason and transfer to other authors need testing.

**Use a gate available from predictions alone.** Change only rows whose original top prediction is one of the two GLMs. This selects 338 rows, including 122 authored by neither model. Never use the true label to decide whether to route. The 122 remain wrong in this restricted exercise. Across the complete 18-way sample the fixed substitution gives the following results.

| Feature table | Decisions changed | Errors fixed | Correct spoiled | Wrong to wrong | Balanced accuracy | Gain |
|---|---:|---:|---:|---:|---:|---:|
| chatc | 149 | 76 | 5 | 68 | 70.126% | +2.630 points |
| int4_d9 | 146 | 80 | 5 | 61 | 70.274% | +2.778 points |

With int4, 69 prompt groups have a positive net change, four a negative one and 77 no net change. Requiring both GLMs to be the top two before routing gives 70.089%. This comparison shows the potential cost of a narrow gate. The full public pipeline already uses richer likelihood features. **Do not add these gains to .752.** The two tables share inputs and are not independent replications.

## Where to allocate the next measurement

| Words by whitespace | Rows | Errors | Balanced score lost | Lost with truth below rank 2 |
|---|---:|---:|---:|---:|
| 36–64 | 683 | 309 | 11.452 points | 6.636 points |
| 65–101 | 667 | 235 | 8.709 points | 4.301 points |
| 102–157 | 676 | 195 | 7.228 points | 2.894 points |
| 158–274 | 673 | 138 | 5.115 points | 1.632 points |

The shortest quarter accounts for about 35% of the error weight and 43% of the weight missed by a top-two shortlist. A weak top-two list is especially costly there. Separately, selecting the 10% of examples with the smallest log-score gap between the two best candidates covers just 6.60 points of total error. A perfect intervention confined to that slice cannot produce a nine-point jump here.

**Follow-up.** The [GLM replay](kaggle.md#glm-against-the-other-authors) and [Kimi comparison](kaggle.md#combined-rehearsal) measured incremental effects on released examples. The [external reader test](kaggle.md#external-reader-results) stopped before the late specialists. A complete stage-by-stage comparison of GLM, Kimi, GPT and ATLAS on unseen prompts remains open. Count only errors that survive the preceding stages.
