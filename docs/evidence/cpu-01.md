# CPU experiments on unseen prompts

**18 December 2026 · local development only.** Keep the official-only tree blend as the control. Its balanced accuracy was **0.375613** on the original five-fold split, up from **0.345973**. The Claude and Gemini specialists together reached **0.395986** on those same held-out passages. Treat that second result as exploratory because the external sources have unresolved dependencies on development data.

No hidden examples were available. Neither result qualifies for the [0.752 minimum or 0.950 private objective](../evaluation.md#score-decisions). This control preceded the [frozen encoder](encoder.md) and [screened pool](open-pool.md). The [41-input audit](inputs.md) explains the limits of reproducing the public approach.

## What changed

All runs use the same [2,699 released passages](../reference/data-audit.md). The 18 columns are in alphabetical label order. Each split holds out 30 whole prompts per fold. Each passage gets exactly one prediction per split seed. The seeds repartition the same 150 prompts. Treat the second and third splits as sensitivity checks.

| Local system | Seed 2026 | Seed 2027 | Seed 2028 | Decision |
|---|---:|---:|---:|---|
| [Original word, character and style blend](benchmark.md) | 0.345973 | 0.332985 | 0.350783 | Regression check |
| Extended style and reweighted word channel | 0.369316 | 0.360035 | 0.369306 | Improves all three splits |
| Add 500 extremely randomized trees | **0.375613** | **0.382635** | **0.388213** | Official-only control |
| Also discount terms concentrated in a few prompts | 0.374131 | 0.379309 | 0.374131 | Drop the discount |
| Control plus Claude only | 0.388208 | 0.394870 | 0.397477 | Exploratory |
| Control plus Gemini, all complete pairs | 0.383391 | 0.388190 | 0.393028 | Exploratory |
| Control plus Gemini, publisher clean pairs | 0.381909 | 0.388190 | 0.392657 | No clear advantage from cleaning |
| Control plus Claude and complete-pair Gemini | **0.395986** | **0.400425** | **0.402292** | Exploratory, scored jointly |

The control improved on the original recipe in all 15 folds. It corrected 198 and lost 118 correct answers on seed 2026, taking exact hits from 934 to 1,014. Balanced gains of 7.335 points minus losses of 4.371 give **+2.964 percentage points**. A 5,000-draw paired prompt bootstrap gave a 95% range of **+1.852 to +4.116 points**. The incremental effect of trees over extended style alone had a wider interpretation, +0.630 points with a range of −0.221 to +1.481. The ranges condition on the fitted predictions and exclude model selection uncertainty.

### Method and split checks

- Keep raw typography. Compute 212 row-local style features including punctuation presence and counts, dash spacing, apostrophe context, sentence lengths and starts, word lengths and repetition. Fit logistic regression with C = 0.03 after fitting a scaler on training rows and clipping standardized features to ±5.
- Retain word 1–2 and case-sensitive character 3–4 TF-IDF linear SVMs. Fit all vocabularies and IDF weights within the fold. Fit 500 ExtraTrees on raw style features with minimum leaf size 2 and square-root feature sampling. Standardize each channel's scores across the 18 labels per passage, taking log of tree probabilities plus 0.001 first. Sum channels with weights 0.75 word, 1 character, 1 style and 1 tree. In the rejected variant multiply each TF-IDF column by the square root of distinct training prompts divided by training passages containing the term, then renormalize.
- Use shuffled GroupKFold. Keep the estimator seed fixed at 2026. Mask held-out labels and prompt IDs before calling the reader. On the first fold the old scores matched exactly, and masking made no difference to any of the four outputs. The original split also reproduced the historical pooled result.
- SHA-256 of zero-based fold numbers as one unsigned byte per row in the [pinned training file](../reference/data-audit.md) is given below. Store IDs, full matrices, run hashes, time, recall by label and paired comparisons privately.

| Split seed | Fold assignment SHA-256 | Seconds for all four variants | Peak process MB |
|---|---|---:|---:|
| 2026 | `b2b1578a88c66a930cd9399ef25ce2c771848a78cfaeaebfacd78e0ca288cd78` | 32.05 | 374 |
| 2027 | `c0d864221f04333f7668bd72a570a2774d044a5596d2caf3a8887f34daf11d5e` | 30.92 | 379 |
| 2028 | `0c3131be0f4862a736890ace185f407ea2251ab4a7bff9bd5e831609534ae3e5` | 31.42 | 383 |

## Candidate coverage

On seed 2026 the control's first two candidates cover just **56.16%** by balanced weight. Even an oracle choosing the true model within the predicted provider could reach only **72.21%**. Improving the initial predictions across all 18 labels takes priority over further pair refinements. A correct top-nine shortlist is necessary for 0.950 on this ordering with fixed list size. It would still leave almost no room for selection mistakes.

| Subset | Rows | Control | Both specialists | Top 2 | Top 3 | Top 4 | Top 8 | Top 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| All | 2,699 | 37.56% | 39.60% | 56.16% | 69.39% | 78.35% | 94.51% | 95.74% |
| At most 64 words | 683 | 30.59% | 31.91% | 46.26% | 59.73% | 68.36% | 90.33% | 91.94% |
| More than 64 words | 2,016 | 39.92% | 42.20% | 59.51% | 72.66% | 81.74% | 95.93% | 97.82% |

Use inverse full-class frequencies for all rows, then normalize within each slice. These slices describe how the full score is distributed. A perfect choice among the four official-only variants and the combined pilot's winners reaches only 47.16%. The two specialists can reorder the leading pair but cannot expand its coverage.

## Transfer pilots

These pilots screen the full official development texts for overlap. They cannot prove that prompts are independent. Neither the supplied source fields nor any test example contributes to training features. No OpenAI panel with [unresolved response terms](panels.md#openai) or inherited full-data reader entered these fits.

**Claude.** From [kaanefekeles V1](panels.md#claude), remove 3,857 replay and 200 pilot rows. Exclude 686 more roots covering 2,968 responses after checking normalized matches and instruction bigrams or response trigrams against bulk, replay, pilot and official material. These are precautionary exclusions. Keep 17,128 responses from 3,964 roots. Fit class-balanced word and character SVMs and style logistic regression on this external set alone. If the leading two models are both Claude, compare their scores in an equal blend of separately standardized five-Claude vectors. The standalone specialist achieved 64.61% on the 749 true Claude rows with all other providers excluded. That diagnostic uses privileged knowledge of the provider. The publisher used pilot settings informed by the official data.

**Gemini.** Use the [c0nn1e V3 pairs](gemini.md#independent-audit-of-the-released-pairs) with the publisher's CC BY-SA 4.0 attribution. Exclude the six singletons. No further root met the normalized exact or five-word overlap thresholds of 0.20 Jaccard or 0.40 shorter-text containment. Use word and character SVM average margins only when the first two predictions are 3.7 and 3.8 Flash. Hold back 875 complete pairs, including 703 clean ones. Training on 3,496 remaining complete pairs or 2,715 remaining clean pairs gave 53.98% and 54.13% respectively on the same 703 clean holdout pairs. After refitting on all 4,371 complete or 3,418 clean pairs, the corresponding two-class scores on the 300 official rows were 57.67% and 58.33%. The external prompt ancestry and serving routes remain uncertain.

On seed 2026 Claude changed 101 of 406 eligible decisions and Gemini changed 72 of 148. Some swaps replace one wrong label with another. Eligibility depends only on predicted candidates. The disjoint gates were run together on aligned rows.

| Split | Combined fixes / losses vs control | Balanced gain in points | 95% paired prompt range in points |
|---|---:|---:|---:|
| 2026 | 79 / 24 | +2.037 | +1.296 to +2.741 |
| 2027 | 80 / 32 | +1.779 | +1.003 to +2.557 |
| 2028 | 66 / 28 | +1.408 | +0.740 to +2.075 |

## All-author transfer

**Reject the equal blend with the 13k release.** Replacing half of the standardized control score with an external classifier reduced performance in all 15 folds. Recomputing the Claude and Gemini decisions on the new candidate pairs did not recover the loss.

| Split | External only | Equal blend | Equal blend and both specialists | Earlier two-specialist model | Fixes / losses vs earlier model |
|---|---:|---:|---:|---:|---:|
| 2026 | 0.177852 | 0.300099 | 0.308250 | 0.395986 | 285 / 522 |
| 2027 | 0.177852 | 0.291944 | 0.297502 | 0.400425 | 261 / 539 |
| 2028 | 0.177852 | 0.301588 | 0.307139 | 0.402292 | 284 / 541 |

**Source and changes.** [alisheryusufov V1, 13k API Responses with Provenance](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance/versions/1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The archive retains the Princeton WordNet 3.0 terms for lexical labels used by some prompts. ZIP SHA-256 `3fe944e95bb3fc6ee0d6d4ec7cfa16ad663515ac19f455f03e3688435d67aa19`. We screened and filtered this collection and trained on response text alone. We did not republish any records.

- All 13,141 rows joined to provenance and competition-format tables. There are 1,997 prompts and 1,687 ancestry groups. Requested and returned model aliases mapped to the supplied labels. These are publisher records. They cannot certify the serving endpoint.
- Drop 112 replay ancestry groups with 1,566 rows, 24 training-comparison groups with 286 rows and another 528 unverified gateway rows. Of 628 gateway records, 100 had already gone. No additional roots matched the normalized duplicate or official five-word screen. Retain 10,761 responses across 1,861 prompts and 1,551 ancestry groups. There are 535 extra responses to repeated prompt-author combinations. The publisher's historical development and audit roles were included as training data and provide no independent confirmation.
- Fit class-balanced linear SVMs on word and character TF-IDF capped at 60k and 75k columns, plus a balanced style logistic model. Standardize the three channels separately across labels and then standardize the sum. The external score is identical across seeds because only the official folds change. Screening and fitting took 24.21 s including comparison, peak process working set 451 MB.

On seed 2026 the new initial blend covered **49.13%, 64.32% and 75.40%** within its top two, three and four. Predicted-provider accuracy by balanced weight fell from 72.21% to 62.09%. Short-answer performance after both specialists fell from 31.91% to 23.86% using the slice weighting above. The paired 95% range for the overall loss against the earlier combined model was 7.04 to 10.52 points.

Only 5, 7 and 6 examples remained for the three Opus labels and 18 for Sonnet. The external model never chose any of those four among 2,699 official rows. Just 51 decisions still qualified for the Claude specialist, down from 406. The same variant improved GLM-5.3 recall from 18% to 38%. Preserve this as a hypothesis for a separately evaluated GLM comparison. Keep the 13k model out of both notebooks.

## Sensitivity to scoring subsets

For the original and tree blends, thin the pooled seed 2026 predictions to at most 1, 2, 4, 6, 9 or 18 answers per prompt. Run 1,000 draws per setting with uniform sampling and repeat the partial groups with independent per-label log weights uniform on [−0.7, 0.7]. Simulate a 40/60 split by prompt and separately by passage. Reject any split missing a class on either side. The predictions are independent of other passages, so thinning requires no new inference.

With two uniformly sampled answers per prompt, 980 prompt splits and 979 passage splits had full coverage. Of those, 26.6% and 27.8% reversed which model won between halves. With six answers, all were valid and reversals fell to 5.3% and 5.4%. Full panels produced zero reversals in these draws. For singletons, only 48.5% and 47.6% of uniform splits qualified, falling to 18.6% and 18.9% under skew. Treat split comparisons there as unsupported. Pooled singleton medians were 37.78% uniform and 37.05% skew among 999 and 934 valid draws respectively. The actual hidden group mix is unknown.

## Offline checks

CPU runs used an AMD Ryzen 9 5900HX, Python 3.12.15, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.7.2 and PyArrow 26.0.0. The private CPU notebook fits on the official training file. It reads the runtime test IDs and validates the Parquet file before replacing a previous output.

| Local check | Observed result |
|---|---|
| Three example rows | 12.15 s, peak process working set 453 MB |
| 4,000-row synthetic load using repeated local texts and new IDs | 12.84 s, peak 496 MB. Reversing the three original examples preserved their predictions. |
| Seven output tests | Passed schema, leading zeros, repeated labels, missing and duplicate IDs, invalid values, truncation and failed replacement cases |
| Joint specialist comparison and three-row preview | 54.18 s, peak 762 MB including external fits |
| Two-specialist notebook with 4,000 synthetic rows | 65.51 s, peak 789 MB. The three preview predictions agreed after reversing their order. |
| Two-specialist notebook with saved held-out control scores | All 2,699 score vectors and output labels matched the joint experiment exactly, including 101 Claude and 72 Gemini changes. |

The notebook cells ran locally with relocated input and output paths. No package installation is embedded. The three examples alone would miss both specialist changes, so a separate parity check replaced the base reader with its held-out scores and exercised the packaged specialists. These checks establish local execution and file integrity only. The synthetic batch has no accuracy interpretation. This local notebook has no Kaggle timing or public result. The [scored versions](kaggle.md#team-submissions) use a different pipeline.
