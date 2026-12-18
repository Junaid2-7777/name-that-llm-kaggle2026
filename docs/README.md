# Name That LLM · competition planning

**Research snapshot · 18 December 2026** | [Competition](https://www.kaggle.com/competitions/name-that-llm/overview) · [Timeline](https://www.kaggle.com/competitions/name-that-llm/overview/timeline) · [Rules](https://www.kaggle.com/competitions/name-that-llm/rules) · [Next experiments](plan.md)

Identify which of 18 language models wrote each short passage. The principal challenge is telling closely related models apart on new prompts. In a local diagnostic, the predicted provider was right on **69.40%** of passages, while exact-model balanced accuracy was **34.60%**. Only the exact label scores.

**Plan for January 13, 2027 at 23:59 UTC** (January 14 at 05:29 IST). The written final deadline is a day earlier than the overview's close tooltip. Entry and team changes close January 6 at 23:59 UTC (January 7 at 05:29 IST). Allow time for queues, reruns and two successful final selections.

| Decision | Finding |
|---|---|
| How is it ranked? | Average recall across all 18 models. About 40% of test data contributes to the public board. The remaining 60% decides final standings. |
| What earns a prize? | Top ten eligible private-board teams receive $5,000 each. At review, public rank 10 showed 0.818 and the best visible public notebook showed 0.752. |
| What is available? | 2,699 labeled passages across 150 prompts. Three example test rows. About 4,000 hidden passages on new prompts with unequal model counts. |
| What runs on Kaggle? | A committed offline notebook with a nine-hour CPU or GPU limit writes `submission.parquet` containing exactly one `id` and `model` pair per test row. |
| What are the limits? | Five team members, five submissions per team per day including failed scoring attempts, up to two final selections. |
| What should be tested first? | Establish a strong reference and honest prompt-held-out comparison. Test whether the remaining errors concentrate within model families and on short passages. |

## Reading guide

**[Start with the strategy for closing the gap](winning/README.md).** It ranks the experiments, explains what teams above .80 have publicly disclosed and sets criteria for continuing or dropping each proposal.

**[What still fails at 0.758](winning/final-stack.md)** compares a team’s published final training scores with [seven earlier readers](winning/reader-audit.md). The team posted its predictions separately from the public notebook listing. Its training score is optimistic. The two audits show where to look for improvements and how to tell when a proposed fix has too little room to matter.

For the gap above 0.752, see [the leaders' public work](winning/leader-evidence.md), [the leaderboard distribution](winning/leaderboard.md) and [the size of the required gain](winning/gap-math.md). Two detailed proposals cover [learning from matched training answers](winning/data-strategy.md) and [using uncertain prompt groups at inference](winning/joint-inference.md).

| Document | What it answers |
|---|---|
| [Competition guide](competition.md) | Exact labels, metric, deadlines, submission procedure, sharing restrictions, external tools, staff clarifications and winner obligations |
| [Official data audit](data-audit.md) | Archive contents and checksums, identifiers, duplicates, lengths, prompt overlap and formatting signals for every model |
| [Public evidence](public-evidence.md) | Verified notebook scores, published methods, reusable assets, public data inventories, conflicting results and licensing risks |
| [Gemini](winning/gemini.md) and [Claude and OpenAI](winning/panels.md) audits | Which training sources preserve version differences, which alter prompt structure and what to exclude |
| [Benchmark](benchmark.md) | Five-fold validation, uncertainty, misclassifications by model and the effect of splitting by row |
| [Grouping stress test](group-stress.md) | Why enforcing one author per group can improve or damage scores |
| [Experiment plan](plan.md) | Order of work, tests for accepting an improvement, compute planning, final selection and open questions |

## Evidence and scope

I reviewed all nine competition tabs through the browser, including the full competition-specific and foundational rules, and the linked notebook submission and debugging guidance. I screened 205 distinct [discussion topics](https://www.kaggle.com/competitions/name-that-llm/discussion) across 11 pages and the active feed, then opened more than 40 relevant threads across the two reviews. I checked the pinned starter, the public-score listing, a leading notebook's method, model listings, two pipeline releases and five external data cards. This is a prioritized review of community contributions. It does not cover every individual comment, notebook version or linked file.

The initial quantitative reports use the official release. Additional audits analyze two prediction releases aligned to it and three external generation archives. Other teams' results are labeled separately. The hidden test, private leaderboard and top teams' unpublished methods remain unknown. This repository is in **planning**. No live submission was made by this review. The public documents contain aggregate findings and links. Competition records, research scripts and model artifacts are excluded.

Competition attribution follows the [official citation](https://www.kaggle.com/competitions/name-that-llm/overview/citation) for Yao Yan, Martyna Plomecka and Ashley Oldacre, *Name That LLM*, Kaggle, 2026. The [competition data](https://www.kaggle.com/competitions/name-that-llm/data) has its own CC BY-SA 4.0 terms and access restrictions.
