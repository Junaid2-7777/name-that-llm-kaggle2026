# How much does knowing the prompt group help?

**The gain from enforcing distinct authors fell from 8.91 percentage points with 18 answers per prompt to 0.43 points with two.** Both scenarios gave the solver the true prompt groups. When we shuffled passages into unrelated groups of 18, assignment cost 6.66 points. Group size and grouping errors can change the conclusion even with identical classifiers.

The [competition data description](https://www.kaggle.com/competitions/name-that-llm/data) gives test passages an ID and text. It omits the prompt ID. The [evaluation page](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) reports unequal model counts in the test set. Neither page establishes a hidden group-size distribution or guarantees distinct authors within a prompt. The following scenarios use only `train.csv`. The later [V22 and V25 tests](kaggle.md#v25-handoff) use external passages and inferred groups.

## Results

Each cell is mean balanced accuracy across 100 draws. Within a draw, all four methods score the same passages. The last column shows the difference between assignment with true groups and independent prediction, in percentage points. Gains use unrounded values.

| Answers per prompt | Passages per draw | Independent | True groups | ~20% misplaced | Shuffled groups | True group gain |
|---|---:|---:|---:|---:|---:|---:|
| 99 singletons and 50 pairs | 199 | 34.298% | 34.632% | 34.371% | 34.207% | +0.334 |
| 2 | 298 | 34.511% | 34.941% | 34.695% | 34.254% | +0.429 |
| 4 | 596 | 34.453% | 35.646% | 34.783% | 33.625% | +1.194 |
| 6 | 894 | 34.589% | 36.466% | 35.197% | 33.326% | +1.877 |
| 9 | 1,341 | 34.628% | 37.914% | 35.892% | 32.289% | +3.286 |
| 18 | 2,682 | 34.564% | 43.475% | 36.699% | 27.907% | +8.911 |

**Practical implication.** Retain independent predictions as a control. Before using assignment, infer groups from held-out text alone and measure the change on several group-size and contamination scenarios. Track how many predictions change, especially where two answers look like the same model. Even a perfect grouping algorithm cannot repair a false assumption about author uniqueness.

## Design and limitations

1. Refit the [benchmark blend](benchmark.md) on the same five prompt-held-out folds. Each passage receives 18 out-of-fold scores from its text. The pooled score on all 2,699 rows was 34.597%, matching the benchmark. For this simulation, keep the 149 prompts with all 18 authors and set aside the single 17-answer group at evaluation time.
2. Sample answers uniformly without replacement within each prompt. For the mixed case, select ten prompts per fold to retain two answers and one answer for each remaining prompt. The 18-answer case always uses all 2,682 rows.
3. Independent prediction takes the highest score per row. Assignment uses a linear assignment solver to maximize total score while using each label at most once per group. With fewer than 18 answers, some labels remain unused. A single row keeps its independent prediction. This objective uses the blend's uncalibrated decision scores and does not directly optimize mean class recall.
4. True groups simulate perfect prompt information. The misplaced case takes about one fifth of the sampled rows at random in each fold and rotates them into other groups. The shuffled case randomly permutes every sampled row within its fold. Both preserve group sizes. Simulated wrong groups can contain repeated authors.
5. Pool all held-out predictions per draw and average the 18 class recalls. The draws share fitted models and training passages. They describe sensitivity to sampling and grouping errors, with no independent test or estimate of leaderboard performance. Real grouping errors may depend on topic, author or confidence. We did not tune parameters, infer hidden prompts, access hidden passages or submit predictions.

The stress test uses the same dependencies and split as the [benchmark](benchmark.md). Sampling uses a separate NumPy default random generator initialized to 2026 and 100 draws per scenario.
