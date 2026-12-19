# Work plan

The [score decisions](evaluation.md#score-decisions) define the 0.752 minimum and 0.950 final private goal. [State](state.json) records verified results. The [run history](evidence/kaggle.md#team-submissions) separates scoring attempts from research runs.

## Inventory

The [two original 0.752 notebooks](reference/public-evidence.md#the-exact-0752-versions) share 41 input versions. Their [2.15 TB inventory](evidence/inputs.md) describes hosted inputs. Exact reproduction remains unverified. We developed a separate pipeline with Kaggle-hosted readers and a [fallback encoder](evidence/gpu-validation.md#encoder-training).

## Next experiment

**Plan the redesign from first principles.** The [private dataset](evidence/corpus.md) is frozen. Use existing evidence and keep the [V26 measurements](evidence/kaggle.md#pair-likelihoods) separate. Stop after presenting the plan. Defer implementation, training, refits, new collection, API spending and Kaggle runs.

[Candidate coverage](evidence/kaggle.md#candidate-coverage) suggests two different problems. Gemini often ranks second, while Kimi can miss the shortlist entirely. Compare designs that address both, including ways to avoid counting repeated answers as independent evidence. The [comparison sets](evidence/corpus.md#matched-questions) contain 6,388 Gemini 3.7 versus 3.8 pairs and 1,702 questions shared by Kimi and both GLMs. Keep V11 as the scored fallback.

Recommend one architecture and rank the experiments by likely impact, uncertainty and cost. Give separate arguments for clearing 0.752 and for whether [0.950 is plausible](evidence/gap-math.md#what-0950-requires). Define validation, rejection criteria and an offline runtime budget for each major change. Check quota and final selections on [team submissions](https://www.kaggle.com/competitions/name-that-llm/submissions) when scoring resumes.

Private commands, manifests and artifacts live on the original workstation. The runbook is `docs/local/README.md`. The shared repository contains the documentation.

## Milestones

| Milestone | Exit evidence | If it falls short |
|---|---|---|
| Reference | Reproducible, rights-checked offline path plus [honest prompt-held-out scores](evaluation.md#validation-protocol) | Identify substitute components and distinguish exploratory comparisons. |
| Minimum | Our own successful public run at or above 0.752, checked provisionally | Diagnose missing stages, timeouts, source drift and scoring errors. A lower result stays below minimum. |
| Improvement | Repeated positive changes on comparable held-out examples and a credible plan for [the remaining errors](evidence/gap-math.md#what-0950-requires) | Broaden candidate retrieval or change training evidence when a method cannot cover enough errors. |
| Final selection | Confirm chosen versions on Kaggle, using [the selection procedure](evaluation.md#submissions-and-selection) | Preserve a scored fallback. Record unresolved score or reliability gaps. |
| Outcome | Official final private balanced accuracy ≥ 0.950 | Report the actual final score, minimum status and remaining gap separately from placement. |

## Proposed sequence

These are internal planning windows in UTC. The [competition guide](reference/competition.md#dates-to-plan-around) owns the official deadlines. Keep the selection buffer even if optional experiments slip.

| Internal dates | Work | Decision |
|---|---|---|
| Dec 18–20 | All five December 18 results are recorded. Discuss the redesign using the completed diagnostic runs. | Preserve V11 and distinguish measured errors from unobserved hidden inference. |
| Dec 21–24 | Compare V22 and V25 failure patterns, then test one change with identical prompts and scoring conditions. | Keep timing improvements separate from model changes. Measure both under representative load. |
| Dec 25–29 | Aim to verify the provisional minimum. Test broad versus selective changes on the same held-out examples. | Use successful official scores for the minimum. Check complementarity and short-answer recall before expanding a method. |
| Dec 30–Jan 3 | Compare wider candidate lists and token-level version checks at equal cost. | Keep improvements that survive shifts in source, prompt size and author mix. |
| Jan 4–6 | Freeze two promising designs and resolve any team changes before the entry and merger cutoff. | Confirm rights, reproducible training, pinned inputs and offline inference. |
| Jan 7–10 | Stress-test cold reads, missing stages, grouping errors and recovery. | Retain a reliable fallback and check that both versions scored successfully. |
| Jan 11–14 | Aim to select two entries by Jan 11, then verify selections and monitor official notices. | Use the remaining time for recovery. Record the final result when Kaggle publishes it. |

## How to validate each change

Apply the [validation protocol](evaluation.md#validation-protocol) and [run record](evaluation.md#record-a-result). The [error analysis](evidence/final-stack.md) describes another team’s released scores. Recompute priorities on our own comparable examples. The [original baseline](evidence/benchmark.md) supplies historical controls.

## Where to look for useful differences

| Question | Evidence to use |
|---|---|
| Can more training data distinguish adjacent versions? | [Source transfer tests](evidence/more-sources.md#transfer-tests-on-the-additional-collections) and [matched Gemini controls](evidence/kaggle.md#matched-gemini-training) |
| Do additional readers help after grouping? | [External comparison](evidence/kaggle.md#external-reader-results) and [sparse-group research](winning/joint-inference.md) |
| Can the likelihood checks finish in time? | [GLM and Kimi measurements](evidence/kaggle.md#combined-rehearsal) and [timing safeguards](evidence/kaggle.md#timing-safeguards) |
| How much room does a proposed fix have? | [Candidate coverage and error bounds](evidence/gap-math.md#what-0950-requires) |

## API keys and compute

**Default spend is $0.** The [private pilot](evidence/synthetic.md) and [December 19 collection](evidence/corpus.md#api-collection) shared the original $10 Gemini and $300 Adaption ceilings. Both batches are closed. The combined allowance for requests actually attempted was $1.180 and 1.500 Adaption credits, rounded up. See the cost record for metered estimates and the unresolved credit conversion. No purchases or billing changes.

**Gemini API setup.** The owner reports four individually paid projects and prefers switching between authorized projects if limited. Each project received its own fixed question set. The pilot paused limited requests and kept each question on its assigned project. All four returned 3.6 and 3.8 Flash answers. The [3.7 routing warning](evidence/gemini.md#verify-the-actual-endpoint) rules out using a requested alias as evidence for that label.

**Adaption coverage.** Only `glm-5.3-flash` matched a competition label among the nine models returned by the [inference service](https://docs.adaptionlabs.ai/inference-stacks/models). Exclude the eight other models from supervised training.

**Kaggle runs.** Check free accelerator quota before scheduling. A signed-in browser session supports the notebook workflow. [Scoring](https://www.kaggle.com/competitions/name-that-llm/overview/code-requirements) runs offline, so package every required model and dependency ahead of time. Keep keys out of chat, Git and the scoring notebook.

**Measured compute.** The [compact CPU pipeline](evidence/encoder.md) and [free dual-T4 training run](evidence/gpu-validation.md) are complete. The larger readers use Kaggle mounts. Recheck GPU availability and cold loading before another job. Keep the last complete predictions when an optional component fails. Estimate the added cost and net correct decisions for each new component.

Nine hours is 32,400 seconds. For 4,000 rows that is 8.1 seconds per passage averaged over the full run, including loading, preprocessing and output. An internal eight-hour target leaves an hour of margin. If startup and finalization take 30 minutes, the eight-hour target permits 6.75 seconds per passage on average. Measure throughput on mixed-length batches and rerun with a larger synthetic workload before relying on the estimate.

**Stop optional work in time to exit successfully.** A file written early cannot rescue a notebook that times out or crashes. Check the remaining budget before loading another model. Allow for its worst observed cold start, completion of the current batch, cleanup, output validation and process exit. Predefine behavior for an incomplete stage. Keep the previous complete result unless partial coverage has been validated. Test interruption and fallback at every optional boundary.

## Final checks and rollback

- Run from a fresh, internet-disabled session. Confirm all artifacts load at pinned versions and the notebook handles tiny and large batches through the same prediction path. Validate ID and prediction alignment after batching and any reordering.
- Rehearse file checks with leading-zero IDs, repeated valid model names, nulls, duplicate and missing IDs, extra IDs, invalid labels, an accidental index and a truncated output. The [competition guide](reference/competition.md) describes the required Parquet schema. Keep the last successful candidate available.
- Prefer a robust primary entry supported by multiple grouped splits. Choose a second candidate with similar evidence and meaningfully different failure modes, such as weaker dependence on joint assignment or expensive late stages. Check both explicit selections in [Submissions](https://www.kaggle.com/competitions/name-that-llm/submissions). In paired simulations record how often the second clears a predeclared local improvement target when the first misses, together with lower-tail losses for each candidate by scenario. Prefer a strong alternate with observed complementary wins. Disagreement alone has no value. Use a separate confirmation set where possible.
- Archive the exact legal inputs, version identifiers, training and inference instructions and environment needed for prize verification. Do not publish restricted inputs. Escalate unresolved license or data-source questions through the [competition forum](https://www.kaggle.com/competitions/name-that-llm/discussion) before relying on them.

## Open questions that change the plan

| Unknown | Conservative working assumption |
|---|---|
| Competition dates can change | Use the [written timeline](reference/competition.md#dates-to-plan-around). Recheck it before final selection. |
| Test answers per prompt, repeated models and partitioning | Start with independent predictions. Require grouping benefits under several plausible layouts. |
| Full generation and cleanup protocol | Preserve raw typography, log external generation settings, and test drift by source. |
| Data or pretrained weights with ambiguous license terms | Keep a traceable replacement and exclude the ambiguous input until clarified. |
| Public score variation versus real private improvement | Treat the public score as limited evidence. Favor repeatable held-out results and complementary errors. |
| Available accelerator, queue and disk reliability | Profile on the intended runtime and preserve a smaller viable candidate. |
