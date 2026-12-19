# Name That LLM · start here

Predict which of 18 models wrote each passage. Kaggle averages the 18 per-model recalls. Our minimum is **0.752** and our goal is **0.950 on the final private leaderboard**.

**Best verified public score is [0.721 on V11](evidence/kaggle.md#team-submissions), 0.031 below the minimum.** V19 was still scoring at the December 19 check. [V26](evidence/kaggle.md#pair-likelihoods) completed its private measurements for Gemini 3.7 versus 3.8 and Kimi versus GLM. It has no competition score. Use [state.json](state.json) for the latest verified status.

**The [private dataset](evidence/corpus.md) is ready.** It contains 79,959 answers across all 18 labels, including 508 new API answers. Training and new submissions wait for the [agent redesign](plan.md#next-experiment). The [agent instructions](AGENTS.md) cover privacy and permissions.

| Operating fact | Where to check |
|---|---|
| Five submissions per team per day, including scoring failures. Up to two count for judging. | [Quota and selection](evaluation.md#submissions-and-selection) |
| Entry and team mergers close January 6, 2027. Final submission closes **January 14, 2027**. Both cutoffs are 23:59 UTC. | [Official timeline and IST conversion](reference/competition.md#dates-to-plan-around) |
| Offline notebook, nine hours, dynamic test IDs, `submission.parquet` | [Submission checklist](reference/competition.md#notebook-submission-checklist) |
| External scores, shared notebooks and dated rankings | [Published methods](reference/public-evidence.md) · [Leaderboard export](evidence/leaderboard.md) |

## Find the right document

Read only the row relevant to the decision. Dates, data sources and evaluation methods stay with each result.

| Task | Read first | Follow up when needed |
|---|---|---|
| Resume work or hand it off | [State](state.json) · [Next steps](plan.md#next-experiment) | [Record a result](evaluation.md#record-a-result) |
| Check a submission, rehearsal or diagnostic | [Team submissions](evidence/kaggle.md#team-submissions) · [Pair likelihoods](evidence/kaggle.md#pair-likelihoods) | [External reader results](evidence/kaggle.md#external-reader-results) · [V25 handoff](evidence/kaggle.md#v25-handoff) |
| Decide whether a result qualifies | [Score decisions](evaluation.md#score-decisions) | [Validation protocol](evaluation.md#validation-protocol) |
| Check official labels, rules or timing | [Competition guide](reference/competition.md) | [Official archive audit](reference/data-audit.md) |
| Reconstruct the shared pipeline | [41 inputs, rights and workarounds](evidence/inputs.md) | [Exact .752 versions](reference/public-evidence.md#the-exact-0752-versions) |
| Revisit the fallback encoder and first four readers | [Training and reader validation](evidence/gpu-validation.md) | [Assignment risks](winning/joint-inference.md) |
| Track data and pending requests | [Dataset register](data-sources.md) | [Transfer tests](evidence/more-sources.md) |
| Locate the private corpus and check matched questions | [Dataset and screening](evidence/corpus.md) | [API coverage and costs](evidence/corpus.md#api-collection) |
| Decide whether to generate more answers | [Synthetic pilot](evidence/synthetic.md) | [Errors on sparse groups](evidence/kaggle.md#sparse-reader-results) |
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
