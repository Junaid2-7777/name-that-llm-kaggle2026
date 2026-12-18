# The errors left by a team at 0.758

**Start with Google, OpenAI and Anthropic versions.** Of 548 mistakes in a released final prediction matrix, 398 were *within* one of those three families. Just two were GLM versus Flash. In the [seven-reader diagnostic](reader-audit.md) there were 84 GLM versus Flash mistakes. These are different systems. The contrast changes where we should look for improvement once the standard likelihood stages are in place.

## What the file can tell us

[Sim seunghyeon’s release, version 2](https://www.kaggle.com/datasets/tbn12321/ntl-stack-oof/versions/2), dated December 14, reports **0.758 public**. The [leaderboard export](leaderboard.md) independently places the author’s team 90th at 0.758. That confirms the team score. The author connects this training matrix to the submission that scored .758 publicly. No private score is established here. This is a release of **training predictions**, separate from the best complete notebook seen at 0.752. It contains no test results by row.

The [earlier description](https://www.kaggle.com/competitions/name-that-llm/discussion/766982) mentions 27B and 8B readers, four candidate likelihood models, small GPT imitators and a family combiner. The version 2 README corrects the public result for the previous file from .737 to .735. It does not document every change to the newer system. **Only the combiner is out of fold.** Earlier training and external prompt replays may inflate the result. Do not use these scores to certify a gain, estimate hidden errors by multiplication or select final weights.

I checked the two-file ZIP (SHA-256 `842203157d168719c329b7ef42da31bfa7e3205ba67f2d2edb0cf4e8c8c05139`, card marked CC0). All 2,699 IDs, class indices and 18 alphabetically ordered label strings match the official file exactly. Each of the five recorded folds contains 30 disjoint prompts. The 2,699 × 18 float16 log scores are finite. Exponentiated row sums in double precision range from 0.99971 to 1.00035. Rank descending with alphabetical tie breaks. One top tie broke in favor of the true label. Reversing that choice costs about 0.037 points. Report percentage points with row weights `100 / (18 × count of true class)`. Analysis reads fixed arrays without fitting or running downloaded code.

| Diagnostic | Earlier seven-reader mean | Final stack V2 |
|---|---:|---:|
| Exact hits | 1,822 | 2,151 |
| Balanced accuracy | 67.496% | **79.693%** |
| Correct provider, with the same 18-label weights | 87.094% | 94.513% |
| True label in top 2 | 84.538% | 92.441% |
| True label in top 3 | 92.102% | 96.702% |
| True label in top 4 | 96.330% | 98.629% |
| True label in top 5 | 97.961% | 99.333% |

The author gives .7966 before the reduced-precision cast, .797 rounded after it. The file scores about **3.9 points above** the public score. No constant discount makes this an honest validation set. Use it to select research questions. Re-answer them with [independent prompt and source splits](../winning/data-strategy.md).

## The mistake budget

| True family | Rows | Correct | Wrong sibling | Other provider | Sibling errors with truth in top 2 | In top 3 among sibling errors |
|---|---:|---:|---:|---:|---:|---:|
| Google | 600 | 431 | 166 | 3 | 121 | 154 |
| OpenAI | 750 | 595 | 126 | 29 | 74 | 111 |
| Anthropic | 749 | 600 | 106 | 43 | 68 | 86 |
| ZAI | 300 | 261 | 2 | 37 | 1 | 2 |
| Moonshot | 150 | 128 | 0 | 22 | 0 | 0 |
| Qwen | 150 | 136 | 0 | 14 | 0 | 0 |
| All | 2,699 | 2,151 | 400 | 148 | 264 | 353 |

The last two columns count mistakes that perfect selection from the indicated shortlist could repair. An automated method never sees the true family.

There are only **142 errors worth 5.264 points** with GLM, Flash, Kimi or Qwen at either end. This is an upper bound for fixing those confusions on this file. The other 406 errors split into 398 sibling mistakes worth 14.747 points and eight cross-provider mistakes worth 0.296. New features computed using open models may still improve comparisons between closed authors. Restricting changes to the four open targets would throw that possibility away.

| True versus predicted pair | First → second | Second → first | Pair margin AUC | Correctly ordered same-prompt pairs |
|---|---:|---:|---:|---:|
| Gemini 3.7 / 3.8 | 60 | 33 | .7131 | 117/150 |
| Luna / Sol | 10 | 18 | .9480 | 144/150 |
| Sol / Terra | 15 | 11 | .9349 | 141/150 |
| Opus 4.8 / Sonnet 5 | 13 | 8 | .9617 | 148/150 |
| Fable / GLM 5.3 | 9 | 8 | .9774 | 143/149 |
| GLM 5.3 / Flash | 1 | 1 | .9981 | 150/150 |

For each pair use log score A minus log score B. AUC compares all true A answers against all true B answers with half credit for ties. The last column compares only strict order on a shared prompt. These use the true pair for diagnosis. High AUC on all rows can coexist with many mistakes in the difficult, automatically routed subset. Never equate matched ordering with deployable accuracy.

- **Gemini needs new evidence.** For 3.7, only 67/150 are correct despite 136/150 having the answer in the first two. For 3.8 the counts are 106 and 138. Another 26 errors swap 3.6 and 3.7. Compare a three-Flash model and a four-way Google model against the binary correction. A perfect 3.7/3.8 swap repair alone has only 3.444 points available.
- **OpenAI needs a multiway check.** The three 5.6 siblings have 75 reciprocal errors between them. GPT-5.5 and Terra add 20. Sol alone has 103 hits, with 132 in the first two and 148 in the first three. Compare relative scores across all five models against a narrow Luna/Sol specialist.
- **Claude needs an escape route.** Fable has 104/149 hits, 24 sister-model errors and 21 errors leaving Anthropic. In both directions Fable and the two GLMs account for 31 mistakes. Score the Claude group and GLM alternatives together before forcing any family decision.

## How selective can the next stage afford to be?

Sort by the difference between the two largest log scores, smallest first. For a fixed number of reviews, the middle columns give the **maximum** balanced points recoverable by a perfect selector restricted to the top two or three, with no harm. The last column is baseline correct weight exposed to a wrong change. Neither eligibility nor ranking uses a true label.

| Rows reviewed | Wrong | Recoverable from top 2 | From top 3 | Correct points exposed |
|---|---:|---:|---:|---:|
| 270 | 162 | 3.890 | 5.187 | 4.002 |
| 540 | 275 | 6.558 | 8.597 | 9.820 |
| 900 | 399 | 9.301 | 12.451 | 18.566 |
| 1,350 | 497 | 11.562 | 15.489 | 31.609 |
| 2,699 | 548 | 12.749 | 17.010 | 79.693 |

For scale, the public difference from .758 to .842 is 8.4 points. If we imposed **the same size improvement** in this diagnostic, a top-three method on the closest 20% would have to recover 97.7% of available errors with zero losses. A top-two tie-breaker on 10% cannot even supply four points. A broader, cheap improvement to the initial scores has far more room.

An alternative gate accepts any row with the first two predictions in the same Google, OpenAI or Anthropic family. It admits 1,750 rows, 1,335 of them already correct. Choosing between these two can recover at most 9.745 points. Retaining a third candidate if it belongs to that family increases the bound to 12.634. Even then, for a hypothetical 8.4-point gain while losing 2% of the exposed correct weight, the method must recover about **74%** of eligible error weight. This is demanding enough to justify more than one line of work.

## Length and disagreement

| Words | Rows | V2 errors | Lost points | Lost below rank 2 |
|---|---:|---:|---:|---:|
| 36–64 | 683 | 230 | 8.523 | 4.187 |
| 65–101 | 667 | 141 | 5.225 | 1.667 |
| 102–157 | 676 | 102 | 3.779 | 1.297 |
| 158–274 | 673 | 75 | 2.780 | 0.407 |

The shortest quarter carries **42% of errors** and **55% of the loss below rank two**. It overlaps the closed-family work. Exactly 143 of its 230 errors are wrong siblings within Google, OpenAI or Anthropic. Treat length as a second breakdown of the same mistakes. Use wider retrieval for short answers, preserve boundary punctuation and match short generations during training. Check requested length where recorded externally. On official folds, stratify by observed length only.

Among 548 V2 misses, the weaker mean-log ensemble is correct on 108, worth at most 4.002 points. The stronger file is correct on 437 that the mean missed. Both miss 440, including 313 identical wrong answers. Even selecting perfectly between these two final choices caps this diagnostic at **83.694%**. Allowing all seven separate top choices would offer more alternatives, but all seven also miss on 265 V2 errors. The gate would have to recognize useful dissenting votes without labels. This comparison cannot justify averaging two scores at test time.

**Implication for 0.950.** Top-two selection and a fixed provider both have ceilings below the [final goal](gap-math.md#what-0950-requires) on this sample. Test a broader primary model, cross-provider corrections and a budget-matched comparison of three, four and adaptive candidate counts. The 0.758 score is the publisher’s public result. This matrix cannot establish our minimum or our final score.

**Decision.** First measure the same tables on a traceable strong reference. Then run a matched multiway Google/OpenAI/Claude experiment across a broad set of rows. Compare with a budget-matched top-three review and a cheaper all-row model. Preserve GLM, Kimi and Qwen strength throughout. A method improving only the 67.5% reference ranks behind one that persists after the standard stages.
