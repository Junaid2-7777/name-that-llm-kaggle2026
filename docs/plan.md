# Work plan

The [score decisions](evaluation.md#score-decisions) define the 0.752 minimum and 0.950 final private goal. [State](state.json) records verified results. The [run history](evidence/kaggle.md#team-submissions) separates scoring attempts from research runs.

## Inventory

The [two original 0.752 notebooks](reference/public-evidence.md#the-exact-0752-versions) share 41 input versions. Their [2.15 TB inventory](evidence/inputs.md) describes hosted inputs. Exact reproduction remains unverified. We developed a separate pipeline with Kaggle-hosted readers and a [fallback encoder](evidence/gpu-validation.md#encoder-training).

## Next experiment

**Paused at the [V25 handoff](evidence/kaggle.md#v25-handoff).** Resume only when requested. Work through these checks in order.

1. Refresh [team submissions](https://www.kaggle.com/competitions/name-that-llm/submissions). Reconcile V11 and V19 with the [attempt table](evidence/kaggle.md#team-submissions) and update [state.json](state.json) from successful scores. Record failures separately. Confirm the actual daily quota and final selections.
2. Check V25. Verify its private output against the logged digest and run the local evaluator on all 120 prompt groups. If a worker failed, record the failed stage and leave the validation result unknown. Keep the [V22 comparison](evidence/kaggle.md#external-reader-results) separate because it used different prompts.
3. Decide whether the [V24 rehearsal](evidence/kaggle.md#large-batch-rehearsal) warrants a scoring attempt. It tested recovery and timing safeguards. The three preview rows never exercised the Kimi queue. Check the completed submissions for timing issues and compare the available evidence before using quota. V25 produces no submission.
4. For a further model change, start from the [tested and rejected ideas](winning/README.md#experiment-priorities). Require an improvement on comparable held-out data. Consult the [dataset register](data-sources.md) for source overlap, permission and pending access.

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
| Dec 18–20 | Reconcile the five December 18 attempts and the separate validation jobs. | Preserve the strongest verified notebook and record which parts of hidden inference remain unknown. |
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

**The authorized budget is $0.** Use the official archive, eligible public training data and public weights, with local analysis and available Kaggle accelerators. A signed-in Kaggle browser session supports the notebook workflow. No separate Kaggle API token is needed for that route. Verify accelerator access and remaining quota before scheduling training. [Kaggle scoring](https://www.kaggle.com/competitions/name-that-llm/overview/code-requirements) runs offline, so package every required model and dependency ahead of time.

**Gemini API setup.** The project owner reports that the four Gemini keys belong to separate projects on individually paid accounts and that Google permits this arrangement. The owner prefers switching to another authorized project when one reaches its limit. Automatic switching is not configured. All four keys returned Gemini 3.8 Flash metadata. See the [3.7 routing warning](evidence/gemini.md#verify-the-actual-endpoint) before labeling generated responses.

**Adaption is optional during development.** The configured key returned nine hosted models. Only `glm-5.3-flash` matched a competition label in the [inference catalog](https://docs.adaptionlabs.ai/inference-stacks/models). [AutoScientist](https://docs.adaptionlabs.ai/autoscientist/supported-models/) supports some trainable backbones and [checkpoint downloads](https://docs.adaptionlabs.ai/autoscientist/download-the-model/).

The five checks read model metadata only. Generation access, available quota and served versions remain unverified. Any pilot must fit the authorized budget, use independent prompts and produce reproducible outputs compatible with offline scoring. Keep competition records and reconstructed prompts off external services. Keep keys out of chat, Git and the scoring notebook.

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
