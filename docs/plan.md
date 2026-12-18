# Work plan

**Final goal ≥ 0.950 private balanced accuracy. Minimum ≥ 0.752.** Follow the [score decisions](evaluation.md#score-decisions) and [current phase](state.json). The minimum is the starting point for further improvement. Success requires a verified final result. The 0.818 and 0.842 public scores are [historical comparisons](evidence/leaderboard.md).

## Inventory

**Completed December 18.** Both [pinned versions](reference/public-evidence.md#the-exact-0752-versions) attach the same 41 input versions. See the [source ledger](evidence/inputs.md) for stages, licensing gaps and replacements. The 2.15 TB of listed files belong to a Kaggle-hosted design. Keep that design as an architectural reference while building a smaller independent path.

## Next experiment

**Paused at the [V25 handoff](evidence/kaggle.md#v25-handoff).** When the user resumes, check the [team submissions](evidence/kaggle.md) and the private V25 log. Verify the output digest and score the 120-prompt evaluation locally. V25 has no competition submission file. The [Open Pool audit and CPU trial](evidence/open-pool.md) retained 43,561 rows. The [GPU training run](evidence/gpu-validation.md) produced the fallback encoder.

1. Best public score after checking run 3 is 0.710. The shortfall to 0.752 is 0.042. Evaluate transfer before committing another scoring attempt. Verify any outstanding results and recheck the quota before submitting.
2. The [expanded rehearsal](evidence/kaggle.md#expanded-rehearsal) completed all stages. Check the remaining results for versions 11 and 19. The [larger offline diagnostic](evidence/kaggle.md#larger-offline-diagnostic) finished its Kimi pass. The [position test](evidence/kaggle.md#position-and-token-scores) did not establish a gain. The [GPT classifiers](evidence/kaggle.md#training-a-five-way-gpt-classifier) received zero weight. The [Claude classifiers](evidence/kaggle.md#claude-transfer) also fell short. The [combined rehearsal and Kimi retry](evidence/kaggle.md#combined-rehearsal) succeeded. All five scoring attempts for December 18 are used.
3. The [paired refit](evidence/kaggle.md#refit-on-kaggle) passed on Kaggle. Compare the official results and check for any execution failures. Wait for the next quota window before another attempt.
4. Continue the [additional dataset search](evidence/more-sources.md) using the [dataset register](data-sources.md). The [version 24 rehearsal](evidence/kaggle.md#large-batch-rehearsal) passed. Compare version 25 with the [version 22 reader study](evidence/kaggle.md#external-reader-results) before changing weights. [Version 21](evidence/kaggle.md#matched-gemini-training) did not support the new Gemini comparison.

The private notebook, verification and rebuild instructions are in `docs/local/README.md` on the original workstation.

## Milestones

| Milestone | Exit evidence | If it falls short |
|---|---|---|
| Reference | Reproducible, rights-checked offline path plus [honest prompt-held-out scores](evaluation.md#validation-protocol) | Identify substitute components and distinguish exploratory comparisons. |
| Minimum | Our own successful public run at or above 0.752, checked provisionally | Diagnose missing stages, timeouts, source drift and scoring errors. A lower result stays below minimum. |
| Improvement | Repeated positive changes on comparable held-out examples and a credible plan for [the remaining errors](evidence/gap-math.md#what-0950-requires) | Broaden candidate retrieval or change training evidence when a method cannot cover enough errors. |
| Final selection | Confirm chosen versions on Kaggle, using [the selection procedure](evaluation.md#submissions-and-selection) | Preserve a scored fallback. Record unresolved score or reliability gaps. |
| Outcome | Official final private balanced accuracy ≥ 0.950 | Report the actual final score, minimum status and remaining gap separately from placement. |

## Proposed sequence

The dates below are internal targets in UTC. Only the dates in the [competition guide](reference/competition.md) reflect posted deadlines. Private Kaggle notebooks, necessary private uploads, free GPU runs and up to five scoring attempts per day are authorized. Keep spending at zero and check the available team quota before submitting. If time is shorter, drop optional research branches before cutting rehearsal or the final buffer.

| Internal dates | Work and comparison | Evidence required before moving on |
|---|---|---|
| Dec 18–20 | Freeze label order, prompt splits and reporting. Inventory compute, disk, source rights and all [reference stages](reference/public-evidence.md#the-exact-0752-versions). | Identify the strongest auditable comparator, separate exploratory artifacts from clean ones, and list every missing dependency or replacement. |
| Dec 21–24 | Profile a complete offline reference and its lightweight fallback. In parallel build an independent prompt-held-out comparison, rechecking source ancestry. | Recreate [the mistake and coverage tables](evidence/final-stack.md) before and after each available stage. If the reference cannot be recreated honestly, name the validated substitute and never add its gains to .752. |
| Dec 25–29 | Test [reader placement](winning/model-design.md), matched training and one all-row representation. Run early sparse-group stress tests. After full rehearsal and with authorization, aim to verify the provisional 0.752 minimum by Dec 29. | Inspect fixed versus regenerated queues, cost and weighted corrections. Keep source and placement changes separate. Confirm actual offline scoring completes before relying on any reference. |
| Dec 30–Jan 3 | Compare the best broad reader with token-level version comparisons and three, four and adaptive candidates at equal cost. Test two stronger branches jointly. | Track the gap to 0.950 on each evaluation set. Keep robust changes or document a fallback. Use time saved from discarded branches for a new training source or cheaper inference. |
| Jan 4–6 | Freeze the strongest two designs. Rehearse at full size and under slow reads. Resolve any team changes well before Jan 6 at 23:59. | Complete outputs, no online dependency, reproducible training, documented rights and a timing margin. Stop adding marginal branches. |
| Jan 7–10 | Vary class proportions, prompt sizes and grouping errors. Test runtime limits, input versions and failure recovery. Compare two materially different final candidates. | Retain candidates that remain competitive without privileged prompt information or a particular label mix. Check saved versions and completed scores. |
| Jan 11–13 | Aim to select two successful entries by Jan 11. Preserve reproducibility records and monitor notices. | Confirm selections and successful scoring. The final objective remains pending until private results. Treat Jan 13 at 23:59 UTC as the deadline unless organizers update it. |

## How to validate each change

Apply the [shared validation protocol](evaluation.md#validation-protocol) and [run record](evaluation.md#record-a-result). The [winning strategy](winning/README.md) sets research priorities. The following tests come from the original, much weaker local baseline.

## Where to look for useful differences

| First hypothesis | Why it is worth testing | Evidence against keeping it |
|---|---|---|
| Punctuation and raw character features complement semantic models | The baseline gained 3.89 points from style on top of lexical features. Dash spacing and quote styles vary widely. | Incremental value disappears on an independently trained encoder or on a separate source. |
| Better generation provenance helps adjacent versions | Local predictions confused Gemini 3.7 and 3.8 in 91 cases across both directions. New API outputs can have different punctuation, lengths and routing. | The specialist wins only on its own corpus, or corrects fewer official errors than it introduces. |
| GLM likelihood contrasts resolve Claude and GLM overlap | Only 88 of 300 GLM rows received the right provider in the local blend. Published ensembles target GLM, GLM Flash and Fable jointly. | A baseline reader already resolves most of those errors, runtime fails or model rights are unclear. |
| Conditional scoring improves nearby GPT labels | Local Sol recall was 22/150, with Luna the most frequent error. A reference model can help separate easy text from genuinely author-specific likelihood. | Pairwise separation improves but overall 18-way balanced accuracy falls. |
| High-confidence prompt relations can help | Assignment with perfect 18-way groups gained 8.91 points locally. With pairs it gained 0.43. Shuffling full groups cost 6.66. | Grouping inferred from text alone fails on sparse or noisy batches. A rule depends on one occurrence of every author or on equal global counts. |

Do not assume those rankings persist in stronger models. Rebuild the error table after each material change. Compare gains per added minute against the best simpler candidate.

## API keys and compute

**Start with zero paid API calls.** Use the official archive, eligible public training data and public weights, with local analysis and available Kaggle accelerators. A signed-in Kaggle browser session supports the notebook workflow. No separate Kaggle API token is needed for that route. Verify accelerator access and remaining quota before scheduling training. [Kaggle scoring](https://www.kaggle.com/competitions/name-that-llm/overview/code-requirements) runs offline, so package every required model and dependency ahead of time.

**Adaption is optional during development.** Its [public inference catalog](https://docs.adaptionlabs.ai/inference-stacks/models) on December 18 listed one exact competition model ID, `glm-5.3-flash`. The catalog did not list the Gemini, GPT or Claude versions we most need to distinguish. Account access and the serving snapshot are unverified. [AutoScientist](https://docs.adaptionlabs.ai/autoscientist/supported-models/) supports some trainable backbones and [checkpoint downloads](https://docs.adaptionlabs.ai/autoscientist/download-the-model/). Consider a small pilot only if the free path reveals a concrete data or compute bottleneck. Require permitted independent inputs, a cost cap, reproducibility and offline compatibility first. Keep competition records and reconstructed prompts off external services. Keep keys out of chat, Git and the scoring notebook.

- **CPU or limited GPU time.** Begin with sparse features and a compact encoder. Test a representative workload before committing to more training. The [CPU report](https://www.kaggle.com/competitions/name-that-llm/discussion/761763) is a feasibility reference. It does not establish the maximum attainable score.
- **Moderate GPU access.** Start with one base model, one adapter recipe and one clean evaluation protocol. Test transfer from external passages separately from fine-tuning on the official folds. Quantization, sequence length and batching need accuracy and timing measurements.
- **Large likelihood models.** Check license and artifact availability first. Estimate cold loading and scoring costs on the actual Kaggle environment. Run optional scorers in order of expected benefit on uncertain examples. Preserve complete fallback predictions if a component cannot finish safely. Avoid spending the nine-hour allocation on stages already demonstrated to be redundant.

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
| Written deadline and countdown differ by one day | Use the earlier written deadline and leave a queue buffer. |
| Test answers per prompt, repeated models and partitioning | Start with independent predictions. Require grouping benefits under several plausible layouts. |
| Full generation and cleanup protocol | Preserve raw typography, log external generation settings, and test drift by source. |
| Data or pretrained weights with ambiguous license terms | Keep a traceable replacement and exclude the ambiguous input until clarified. |
| Public score variation versus real private improvement | Treat the public score as limited evidence. Favor repeatable held-out results and complementary errors. |
| Available accelerator, queue and disk reliability | Profile on the intended runtime and preserve a smaller viable candidate. |
