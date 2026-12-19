# How to enter, score and submit

Checked on **18 December 2026**. Kaggle hosts this Featured Code Competition. Google LLC is the sponsor. The [official overview](https://www.kaggle.com/competitions/name-that-llm/overview) credits Yao Yan, Martyna Plomecka and Ashley Oldacre. The [Rules tab](https://www.kaggle.com/competitions/name-that-llm/rules) contains both competition-specific and foundational rules. Kaggle gives the foundational rules precedence in a conflict. The notes below summarize the operational consequences. Check the live rules before relying on an unusual arrangement.

## Dates to plan around

Rechecked the [written timeline and code requirements](https://www.kaggle.com/competitions/name-that-llm/overview/timeline) on December 19 at 07:11 UTC. The January deadlines below, nine-hour CPU and GPU notebook limits and disabled internet requirement were unchanged.

| Event | UTC | India Standard Time |
|---|---|---|
| Launch | 14 Oct 2026, 13:15 | 14 Oct 2026, 18:45 |
| Accept rules and enter | 6 Jan 2027, 23:59 | 7 Jan 2027, 05:29 |
| Join or merge teams | 6 Jan 2027, 23:59 | 7 Jan 2027, 05:29 |
| **Final submission** | **14 Jan 2027, 23:59** | **15 Jan 2027, 05:29** |

[Section 3 of the rules](https://www.kaggle.com/competitions/name-that-llm/rules) points to the [Overview timeline](https://www.kaggle.com/competitions/name-that-llm/overview/timeline). On December 18 at 21:07 UTC the written timeline listed January 14 for final submission and 23:59 UTC as the default cutoff. This agrees with the close tooltip in India Standard Time. The launch time comes from the start tooltip.

January 11 UTC is our internal target for having two successful candidates selected. Recheck the written timeline and [submitted versions](https://www.kaggle.com/competitions/name-that-llm/submissions) before close. Saving a notebook version and submitting it for scoring are separate actions.

## The prediction problem

Each passage comes from exactly one of 18 models. Predict that model from the passage. The [description](https://www.kaggle.com/competitions/name-that-llm/overview/description) lists philosophy, physics, mathematics, biology, computer science and creative prose. The [data description](https://www.kaggle.com/competitions/name-that-llm/data) describes light cleanup, such as stripping bold styling around a whole answer. Prompts in the scoring set are unseen. Neither the original instructions nor a test prompt ID are supplied. The advertised 40–250 words are approximate. The [file audit](data-audit.md) found 36–274 whitespace-separated words in training.

Use these [exact case-sensitive strings](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation). The order here groups the models by provider. Save and verify the label order of every probability matrix separately.

| Provider | Accepted values for `model` |
|---|---|
| OpenAI | `gpt-5.5`, `gpt-5.6-luna`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-6-astra` |
| Google | `gemini-3.1-pro-preview`, `gemini-3.6-flash`, `gemini-3.7-flash`, `gemini-3.8-flash` |
| Anthropic | `claude-fable-5`, `claude-opus-4-6`, `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-5` |
| Qwen | `qwen3.8-max` |
| ZAI | `glm-5.3`, `glm-5.3-flash` |
| Moonshot AI | `kimi-k3` |

### How the score works

The [evaluation metric](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) is **balanced accuracy**. Compute correct predictions divided by actual examples for each label, then average those 18 recalls with equal weight. Higher is better. A constant prediction scores 1/18, or 5.56%, if all labels are present. A correct provider with the wrong model earns zero credit.

A ten-percentage-point recall improvement on one label adds 0.556 percentage points overall if the other recalls stay fixed. An extra hit in a class with 50 examples counts four times as much as an extra hit in a class with 200. The class counts differ between the public and private sets. Equal evaluation weight does **not** imply equal numbers of predictions per class.

The [leaderboard](https://www.kaggle.com/competitions/name-that-llm/leaderboard) uses about 40% publicly and the remaining 60% privately. Roughly 4,000 passages would imply about 1,600 and 2,400 respectively. These counts are estimates. The private board determines the winners subject to compliance. The earlier of the tied submissions wins. There is no public mapping of records to the two sets.

### Data and output contract

| File | Required columns | Role |
|---|---|---|
| `train.csv` | `id`, `prompt_id`, `text`, `model` | 2,699 labeled passages across 150 prompts |
| `test.csv` | `id`, `text` | Three accessible examples, replaced during scoring |
| `sample_submission.parquet` | `id`, `model` | Example schema and placeholder values |
| `submission.parquet` | `id`, `model` | Your notebook's predictions for the runtime test set |

The evaluation text mentions one interactive row. The [Data tab](https://www.kaggle.com/competitions/name-that-llm/data), the [official starter's actual output](https://www.kaggle.com/code/martynaplomecka/starter-notebook-for-name-that-llm-competition) and the local ZIP all show three. Derive every output ID from the mounted test file on each run. Never treat the sample predictions as labels. Use strings for IDs and preserve leading zeroes.

## Notebook submission checklist

[Competition code requirements](https://www.kaggle.com/competitions/name-that-llm/overview/code-requirements) and [Kaggle's submission guide](https://www.kaggle.com/docs/competitions#notebooks-only-FAQ) specify the following workflow.

1. Confirm rules acceptance and any identity check Kaggle requests. Create or prepare a Kaggle Notebook attached to this competition. Attach every model, tokenizer, configuration, library wheel and other input needed to run offline. Pin versions and test loads with internet disabled.
2. Set **Internet off**. The CPU and GPU limits are each **9 hours** for a run. The notebook must operate within the available environment. A particular accelerator or amount of RAM is not guaranteed by the overview.
3. Read `/kaggle/input/competitions/name-that-llm/test.csv` on each run. Generate one exact label for every ID. Retain an ID-to-prediction mapping through sorting and batching. Verify exact ID coverage, reject duplicate or null IDs and confirm each prediction is a non-null permitted label. Repeated model labels are valid. Exclude index columns.
4. Write `/kaggle/working/submission.parquet` and verify a read-back. The comma-separated illustration on the evaluation page describes the columns. The required physical file is Parquet. No probability columns, confidence field or prompt ID.
5. Choose **Save Version → Save & Run All**. After the committed version succeeds, open the notebook viewer's **Output** and choose **Submit**. Kaggle reruns the notebook privately on the hidden data. A direct upload of local predictions cannot enter this competition.
6. Check [Submissions](https://www.kaggle.com/competitions/name-that-llm/submissions) for a scored result. Record version, score, runtimes and all inputs. Select up to **two** successful finals. Kaggle fills unselected slots from the best-scoring submissions. Pick deliberately and check the selections before close.

**Five submissions per team per day.** [Kaggle's debugging guide](https://www.kaggle.com/code-competition-debugging) says failed scoring submissions also consume quota. It explains why hidden-run diagnostics are limited. The [competition-specific rules](https://www.kaggle.com/competitions/name-that-llm/rules) state no separate cap on total submissions over the competition. The allowance applies each day until close. Up to two entries are selected for final judging. A team merger also depends on cumulative history. See [score decisions](../evaluation.md#score-decisions) for the project's minimum and final goal.

| Failure or risk | Check first |
|---|---|
| Commit succeeds, scoring times out | Exercise the full path with roughly 4,000–5,000 training or synthetic inputs, including long examples. Budget disk reads, tokenization, compilation, cleanup and output time. |
| Exception on hidden data | Check paths, pinned versions, missing weights, variable batch sizes, final short batch, empty predicted groups and text length handling. Remove network-dependent calls. |
| Compute limit exceeded | Measure peak RAM, GPU memory, disk, attached input limits and accidental multiple model copies. |
| Missing output or format error | Validate the working directory, exact filename, row count, unique ID set, column names, types and label set after reading the file back. |
| Long queues or slow reads | Leave time for retries. Staff have discussed [GPU queues](https://www.kaggle.com/competitions/name-that-llm/discussion/767360) and [input caching](https://www.kaggle.com/competitions/name-that-llm/discussion/750924). Profile repeated random file access. Consider local temporary copies only if disk permits. |

## Entry, collaboration and eligibility

Under [competition-specific §§1–4 and foundational §§1–6](https://www.kaggle.com/competitions/name-that-llm/rules), entry is free. Use one registered Kaggle account per person and one team. Solo entry is a team of one.

- A [team](https://www.kaggle.com/competitions/name-that-llm/team) can have **five** members. Each registers individually and confirms membership. Team leaders handle mergers. Complete any merger by the deadline. Combined historical entries must fit one team's cumulative allowance **at the time of the request**. Check the platform before committing to a merger.
- No private code or data sharing across teams. If publishing competition code, share it through the competition's Kaggle notebooks or forum, respect third-party rights and use an OSI-approved license permitting commercial use. Publishing solely on GitHub does not fulfill that Kaggle sharing provision. The [pinned staff post](https://www.kaggle.com/competitions/name-that-llm/discussion/749382) directs significant questions and code to Kaggle. Discord is a public discussion space that staff do not routinely monitor.
- Submissions must be original work that you have the rights to use. No manual labeling or human predictions on validation or test records. Multiple accounts, proxy entries, cheating, tampering, harassment and other unfair conduct can lead to disqualification, with loss of prizes, points or medals.
- Generally the minimum age is the higher of 18 or local majority, with sponsor-approved guardian exceptions. The pinned post describes two guardian forms and a minimum age of 13 for Kaggle. If representing an employer or other organization, have its consent and comply with its policies.
- The rules exclude residents of Crimea, the listed Donetsk and Luhansk regions, Cuba, Iran and North Korea, and people or entities subject to applicable US export restrictions or sanctions. Other local restrictions can apply. Sponsor, Kaggle and affiliate personnel in the listed roles generally cannot win prizes even if permitted to compete. Information must be accurate and eligibility is subject to verification.
- India is absent from the listed geographic exclusions. That does not establish individual eligibility, payment method or tax treatment. I found no staff confirmation of bank transfer arrangements in the [India-specific question](https://www.kaggle.com/competitions/name-that-llm/discussion/762911).

## Data protection and external resources

The [competition data](https://www.kaggle.com/competitions/name-that-llm/data) carries **CC BY-SA 4.0**. Section 2.4 permits broad uses and separately requires safeguarding the data, restricting access to those who have agreed to the rules and reporting possible unauthorized access to Kaggle promptly. Keep the ZIP, raw passages, record-level labels, notebook outputs containing them and derived copies out of public repositories. Use the authorized Kaggle download as the distribution path.

The [external tools rules](https://www.kaggle.com/competitions/name-that-llm/rules#6.-external-data-and-tools) allow freely and equally accessible external data and pretrained models. Other tools and sources face a host assessment of accessibility, cost and licensing. Geographic restrictions and the cost of reproducing a solution matter. AutoML requires appropriate rights. This flexibility during development leaves the offline scoring requirement in force.

**Kaggle staff clarified these points in the [consolidated rules discussion](https://www.kaggle.com/competitions/name-that-llm/discussion/752084).**

| Question | Practical reading of staff replies |
|---|---|
| Can we use public Kaggle datasets and adapters? | Staff allow public community datasets, including public proxy-generated sets, and weights such as LoRA adapters available to all participants on Kaggle. Audit each underlying license and source. |
| Can we generate extra training text? | Yes, within reasonable costs. Self-generated examples need no mandatory public release or publication date. Staff describe token spend above a possible $5,000 prize as unreasonable. Smaller spending has no blanket approval. Log cost and accessibility. |
| Can we spend Kaggle Benchmarks quota on training data? | Reserve it for benchmark evaluation. Staff declined to penalize earlier use and allowed public datasets. Treat follow-up questions on proxy generation after the clarification and private holdout generation as unresolved. |
| Can we use AI coding assistants? | Staff allowed a participant's choice of coding workflow in response to that question. Protect competition data separately. Keep raw records away from unauthorized services. |
| Can predictions use other test passages? | Staff welcomed exploring relationships in the data in response to an automated clustering and pseudo-labeling question. Keep inference automated inside the notebook. No guarantee was given about group composition. |
| Was Gemini 3.7 silently routed to 3.8? | Staff say the official 3.7 examples were generated before 8 October 2026 and were not rerouted. Record served versions when evaluating newer external examples. |

For public resources, keep a ledger with URL, version, checksum, author, original license, parent models, generation method, access conditions, cost and attribution. The repository's MIT license alone cannot confer rights to competition data or outside artifacts.

## What a winner must be ready to deliver

The [prize table](https://www.kaggle.com/competitions/name-that-llm/overview/prizes) awards **$5,000 each to places 1–10** for a total of $50,000. The competition also offers points and medals. A team shares one prize equally among eligible members unless all agree on another split and notify Kaggle before issuance.

- Preserve complete training and inference code, data provenance, configuration, hardware and environment details, seeds, checkpoints, preprocessing, architecture, loss, hyperparameters, attribution and instructions that reproduce the winning entry. The sponsor can request a detailed repository and methodology, and may invite winners to a recorded discussion or panel.
- The [rules](https://www.kaggle.com/competitions/name-that-llm/rules) list **CC BY 4.0** as the winner license. Section 2.5 also calls for OSI-approved, commercially permissive licensing of winning code. The [staff reply](https://www.kaggle.com/competitions/name-that-llm/discussion/752084) accepts open licensing for documentation. Prepare permissively licensed code and clearly attributed documentation. Confirm exact deliverable terms with the sponsor if selected. There are limited exceptions for commercially obtainable software and incompatible input data or pretrained weights. They do not grant rights to reuse third-party work.
- Monitor the registered email. Respond within **one week of first notification**. If offered remediation for compliance problems, the stated window is one week. Return requested prize documents within **two weeks of their notification**. These may include eligibility declarations, licenses, releases and US tax forms such as W-9 or W-8BEN as applicable. Payment is described as approximately 30 days after required documents are received. Tax responsibility and applicable withholding remain with winners. Awards are conditional and nontransferable.
- The remaining foundational terms address applicable law, publicity and use of likeness, privacy and cross-border transfer to the sponsor, warranties, indemnity, releases, technical failures, cancellation or modification, disqualification and absence of an employment relationship. The specific rules name California law and Santa Clara County courts. Consult the [full clauses](https://www.kaggle.com/competitions/name-that-llm/rules) for their scope.
