# What the public standings actually tell us

**December 19, 2026 at 07:11 UTC.** The [live public leaderboard](https://www.kaggle.com/competitions/name-that-llm/leaderboard) showed the team at rank 3,654 with five entries and a best of 0.721. First was 0.844 and tenth was 0.818. This was a live check of the displayed rows. The detailed distribution below comes from the earlier export.

**In the December 18 export, 67 teams displayed 0.752 at ranks 115–181.** In the [official leaderboard CSV](https://www.kaggle.com/competitions/name-that-llm/leaderboard), 114 teams exceeded that minimum, 48 reached 0.780, 22 reached 0.800 and 10 reached 0.818. The gap from our minimum to tenth was 6.6 percentage points.

The [later notebook and leaderboard check](../reference/public-evidence.md) found shared notebooks at 0.754. First and tenth held at 0.842 and 0.818. Rank 11 moved from 0.814 to 0.815. All tables below use the original export.

## Snapshot and audit trail

I used **Raw Data → Download as CSV** on the public leaderboard on December 18, 2026. The archive timestamp was 09:09:28. It contains 10,190 distinct team IDs in descending score order, 11,374 membership entries and a sum of 169,801 in the submission-count field. The CSV SHA-256 is `3e8487379e4c89abb5ce73ef250aa125a92ff8a99261fda1c2ce8c2d5fa70b9b`.

There is one row per team with rank, ID, name, last submission date, displayed score, entry count and account list. I counted teams using displayed values, split the membership list on commas, and grouped rows by team size or inclusive submission-count range. The export gives neither a submission-by-submission history nor the date of a team's best result. Three-decimal scores can hide small differences.

| Public rank | 1 | 2 | 3 | 5 | 10 | 11 | 20 | 50 | 75 | 100 | 200 | 300 | 1,000 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Score | .842 | .841 | .833 | .830 | .818 | .814 | .801 | .778 | .765 | .756 | .750 | .745 | .744 |

**Score concentrations.** Exactly 910 teams displayed 0.744, 311 displayed 0.730 and 67 displayed 0.752. Shared notebooks and similar decision rules are plausible explanations. Rounding, identical predictions from different pipelines and common examples can also produce ties. We cannot assign a particular notebook to a team from a score.

| Team size | All teams | Above .752 | At least .800 | Top ten |
|---|---:|---:|---:|---:|
| 1 | 9,447 | 81 | 10 | 5 |
| 2 | 445 | 17 | 6 | 3 |
| 3 | 189 | 6 | 3 | 1 |
| 4 | 75 | 3 | 0 | 0 |
| 5 | 34 | 7 | 3 | 1 |

| Displayed entries | Teams | Best | Above .752 | At least .800 | Top ten |
|---|---:|---:|---:|---:|---:|
| 1–10 | 6,452 | .766 | 3 | 0 | 0 |
| 11–30 | 2,309 | .841 | 16 | 3 | 1 |
| 31–60 | 826 | .830 | 17 | 3 | 1 |
| 61–100 | 335 | .828 | 29 | 2 | 2 |
| 101–200 | 222 | .830 | 38 | 10 | 3 |
| 201+ | 46 | .842 | 11 | 4 | 3 |

## Decisions this changes

1. **A solo route exists.** A one-member team scored .841 with 29 entries. The leader had two members and 212 entries. Five top-ten teams were solo. Assess a merger on complementary evidence, compute and a reproducible asset that would otherwise be missing. Team size, experience, selection, time in competition and resources are confounded.
2. **Submission volume alone is a weak explanation.** One top-ten team used only 29 entries and another used 41. The median among the top ten was 153.5, while 35 of the 46 teams with over 200 entries still scored .752 or lower. Entries do not measure private experiments, hardware or preparation. This comparison cannot estimate the causal benefit of submitting.
3. **An earlier route past the shared baseline existed.** Seventeen teams above .752 had a last submission dated before Dec 15 in the export, including two already at or above .800. This places an upper bound on when those scores had been achieved, subject to any team changes. The later publication of the .752 notebook cannot by itself explain those earlier scores.
4. **Keep the thresholds separate.** Matching 0.752 meets the numerical minimum only on the board being measured. The listed ranks describe December 18. The [project objective](../evaluation.md#score-decisions) is at least 0.950 final private balanced accuracy. Neither rank nor prize eligibility follows from meeting a score threshold.
