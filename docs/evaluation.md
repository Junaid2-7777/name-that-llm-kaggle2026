# Score decisions and run records

Use [state.json](state.json) for the current thresholds and verified team results. This page defines how to apply them. The [official metric](reference/competition.md#how-the-score-works) is the mean of the 18 per-model recalls. Scores use the 0–1 scale. A change from 0.752 to 0.950 is **+0.198**, or **19.8 percentage points**.

## Score decisions

**0.752 is the inclusive minimum. The objective is at least 0.950 on the final private leaderboard.** There are two separate decisions. Before close, use our own successfully scored public submissions as a provisional check. After close, evaluate the official team result on the private leaderboard. Only the latter determines final success.

| Evidence available | Decision | Agent action |
|---|---|---|
| No verified team result, pending run or failed submission | Unverified | Preserve null for unknowns. Record a failed attempt separately. |
| Local score, simulation, someone else's notebook or published prediction file | Research evidence only | Compare like with like. Never populate a team score from this source. |
| Own public submission below 0.752 | Below minimum | Diagnose the gap. Do not describe the version as meeting the minimum. |
| Own public submission at least 0.752, including 0.950 or higher | Provisional minimum met | Preserve the successful version and continue improving private generalization. The final result remains unknown. |
| Own final private score below 0.752 | Below minimum | Record the result and shortfall. |
| Own final private score from 0.752 inclusive to below 0.950 | Minimum met, goal missed | Report both facts and the gap to 0.950. |
| Own final private score at least 0.950 | Goal met | Record the result. Report rank and prize eligibility independently. |

Use the most precise official value available. Never round a lower value up to claim a pass. A displayed score has the precision Kaggle gives it. Keep the best successful public run separate from the latest run and from the versions chosen for judging. A weaker experiment does not erase an earlier success. A reproducible, compliant notebook remains necessary regardless of score.

## Submissions and selection

The [competition rules](https://www.kaggle.com/competitions/name-that-llm/rules) specify **five submissions per team per day**. The rules state no separate lifetime total for a team. Once authorized, a team may submit again on subsequent days within that daily allowance until the [deadline](reference/competition.md#dates-to-plan-around). Check the actual quota before submitting. [Failed scoring submissions consume attempts](https://www.kaggle.com/code-competition-debugging). A merger has its own [combined history check](reference/competition.md#entry-collaboration-and-eligibility).

Up to **two** successful submissions count for final judging. If fewer are selected, Kaggle fills remaining slots from the best-scoring submissions. Verify the chosen versions on [Submissions](https://www.kaggle.com/competitions/name-that-llm/submissions). Prefer a reproducible candidate that clears the provisional minimum and a strong alternative that wins under different plausible shifts. Flag any shortfall explicitly. Use the quota to compare justified complete systems. Keep development comparisons offline.

## Validation protocol

1. **Split before learning.** Use five prompt-based folds with 30 prompts held out each. Freeze a reference split, then check robustness under alternate seeds for promising changes. Fit vocabularies, scaling, learned filters, calibrators and model parameters within their training partition.
2. **Protect validation prompts across sources.** Identify direct matches, reconstructed prompts, near-duplicate responses and related generations with a shared parent instruction. Keep related examples together or quarantine them. Record filters chosen using all official labels. A public artifact can already contain knowledge of every official row.
3. **Require honest predictions for stacking.** Each base model must score rows that were absent from its fitting and any supervised source selection. Record the label mapping, fold and training provenance for each score array. Train the combiner without the outer validation fold. When a reader was trained on official rows, its inner predictions must also respect that outer split. Use full-data checkpoints only for final inference.
4. **Use paired comparisons.** Evaluate two variants on the same passages. Save the change in balanced accuracy, recalls, corrected and newly wrong counts, and a paired bootstrap range by resampling whole prompts. Treat a narrow improvement as provisional if alternative splits change its sign or if one source, prompt or class accounts for the result. Freeze the comparison before looking at leaderboard feedback.
5. **Simulate uncertainty.** Resample model mixes while retaining coverage of all 18 labels, and thin prompt groups to one, two, four, six, nine or all available answers. Include both prompt-level and passage-level public/private partition scenarios. Record the score distribution and how often two candidate rankings reverse. The true split design is undisclosed. Predict independently within each outer fold. Pool the held-out predictions across folds before making a simulated scoring split. Log missing-class draws and report unsupported scenarios as described in [joint inference](winning/joint-inference.md).
6. **Track cost alongside gain.** Record training and inference hardware, wall time, peak RAM and GPU use, input storage, offline load time, versions, licenses and source links. Keep any row-level predictions or diagnostics in authorized private storage.

**Before scaling.** Recalculate best-case accuracy for the exact candidates the proposed method can select and the rows it can change. If that bound is below 0.950, the component may still contribute to a broader solution. Identify which other component could fix the excluded errors, and measure the combination on the same rows. See [target arithmetic](evidence/gap-math.md#what-0950-requires). Local ceilings describe their evaluation set only.

## Record a result

Keep detailed experiment artifacts private. For each comparison use these fields, with unknowns left null. Separate each population and run. The following is a template, with no recorded score.

```json
{
  "run_id": null,
  "source": null,
  "observed_at_utc": null,
  "version": null,
  "reference": null,
  "change": null,
  "balanced_accuracy": null,
  "delta_vs_reference": null,
  "weighted_fixes": null,
  "weighted_losses": null,
  "runtime_seconds": null,
  "evidence": null,
  "decision": null,
  "next_check": null
}
```

Use `local_grouped`, `external_report`, `own_public` or `own_final_private` for `source`. Update a non-null team result only from the matching official source. Record score, version or official final standing, time and an evidence link. For example, the resulting object under `best_public` needs `balanced_accuracy`, `version`, `observed_at_utc` and `evidence`. Keep any restricted details in private storage.

For local comparisons record the fold and source exclusions, per-label recall, top-k coverage, paired uncertainty, costs, fallback behavior and rights. Only fill deltas for identical evaluation populations. For a submission record whether scoring completed, the remaining daily allowance if shown, and selection status. Never publish hidden data or credentials.
