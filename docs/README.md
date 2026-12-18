# Name That LLM · start here

**Final objective ≥ 0.950 private balanced accuracy. Minimum ≥ 0.752.** Matching the minimum leaves 19.8 percentage points to gain on the same sample. Predict the exact author of each passage among 18 models. Kaggle scores the average of the 18 recalls.

**The first [Kaggle submission](evidence/kaggle.md) is running.** The six-reader model with one GLM likelihood check reached 0.7478 on simulated mixed groups. The [three-label comparison](evidence/kaggle.md#likelihood-transfer) raised this to 0.7760. Those comparisons reuse published training predictions. **No verified team score yet.** Read [agent instructions](AGENTS.md), [state](state.json) and the [next experiment](plan.md#next-experiment).

| Operating fact | Where to check |
|---|---|
| Five submissions per team per day, including scoring failures. Up to two count for judging. | [Quota and selection](evaluation.md#submissions-and-selection) |
| Entry and mergers by January 6, 2027. Plan for final submission January 13. Both deadlines are 23:59 UTC. | [Timeline and discrepancy](reference/competition.md#dates-to-plan-around) |
| Offline notebook, nine hours, dynamic test IDs, `submission.parquet` | [Submission checklist](reference/competition.md#notebook-submission-checklist) |
| 0.752 shared notebook, 0.818 public tenth, 0.842 public first | [December 18 snapshot](evidence/leaderboard.md). These are external observations. |

## Find the right document

Open one row for the task at hand. [State](state.json) owns current status. [Evaluation](evaluation.md) owns score decisions. Historical research keeps its original numbers.

| Task | Read first | Follow up when needed |
|---|---|---|
| Resume work or hand it off | [Next steps and milestones](plan.md) | [Record a result](evaluation.md#record-a-result) |
| Decide whether a result qualifies | [Score decisions](evaluation.md#score-decisions) | [Validation protocol](evaluation.md#validation-protocol) |
| Check official labels, rules or timing | [Competition guide](reference/competition.md) | [Official archive audit](reference/data-audit.md) |
| Reconstruct the shared pipeline | [41 inputs, rights and workarounds](evidence/inputs.md) | [Exact .752 versions](reference/public-evidence.md#the-exact-0752-versions) |
| Review GPU experiments | [Training and reader validation](evidence/gpu-validation.md) | [Assignment risks](winning/joint-inference.md) |
| Resume Open Pool training | [Screening and transfer](evidence/open-pool.md) | [Source history](reference/public-evidence.md#how-uneven-is-the-pool) |
| Resume local training | [Encoder results and limitations](evidence/encoder.md) | [CPU control and transfer pilots](evidence/cpu-01.md) · [Compute](plan.md#api-keys-and-compute) |
| Understand the public ranking | [Standings](evidence/leaderboard.md) | [What leaders disclosed](evidence/leader-evidence.md) |
| Check feasibility of 0.950 | [Required gains and ceilings](evidence/gap-math.md) | [Strategy and priorities](winning/README.md) |
| Inspect published training predictions | [Final stack of the .758 team](evidence/final-stack.md) | [Seven earlier readers](evidence/reader-audit.md) |
| Revisit our initial diagnostics | [Local grouped baseline](evidence/benchmark.md) | [Group stress test](evidence/group-stress.md) |
| Choose external training data | [Gemini pair audit](evidence/gemini.md) | [Claude and OpenAI panels](evidence/panels.md) |
| Design a stronger classifier | [Matched training](winning/data-strategy.md) | [Model comparisons](winning/model-design.md) |
| Use relationships between answers | [Joint inference](winning/joint-inference.md) | [Sparse-group sensitivity](evidence/group-stress.md) |

[Official overview](https://www.kaggle.com/competitions/name-that-llm/overview) · [Rules](https://www.kaggle.com/competitions/name-that-llm/rules) · [Research scope and attribution](reference/public-evidence.md#evidence-and-scope)
