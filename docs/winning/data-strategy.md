# Learn the author from matched answers

**Proposed 18-way comparison.** Train an 18-way classifier to tell two authors apart when they answer the same question. Require the classifier to identify either answer on its own. Compare it to the same model trained on exactly the same passages without the paired objective. If the difference survives a change of collection source and adds value to a strong ensemble, scale that training recipe.

The full 18-way matched objective remains untested. [V21](../evidence/kaggle.md#matched-gemini-training) compared two Gemini authors with a shuffled control. Separate five-author trials tested [GPT](../evidence/kaggle.md#training-a-five-way-gpt-classifier) and [Claude](../evidence/kaggle.md#claude-transfer) across collections. None justified adding those adapters. A successful single-passage objective would add no pairing step at inference.

## What the current evidence justifies

| Observation | Decision it changes |
|---|---|
| The [official data audit](../reference/data-audit.md) found 149 prompts with all 18 labels and one with 17. A different answer to the same prompt was the closest word-trigram match for 92.9% of passages. | Treat topic as a serious confounder. Use prompt identity in training and validation design. The [test schema](https://www.kaggle.com/competitions/name-that-llm/data) omits it. |
| Those groups yield 149 × 153 + 136 = **22,933** unordered answer pairs. Of these, **4,046** are within a provider, counting 27 such pairs per complete group and four fewer in the incomplete group. | These comparisons reuse just 150 prompts. Count uncertainty in prompts. A pair loss can reach all 18 models, including the singleton providers through cross-provider comparisons. |
| The [local baseline](../evidence/benchmark.md) made 91 reciprocal Gemini 3.7/3.8 errors and identified the provider for only 88 of 300 GLM passages. | Include close siblings and confusing authors from different providers in the first diagnostic. Recompute priorities with a strong classifier before investing in any specialist. |
| The [Gemini pairs report](https://www.kaggle.com/competitions/name-that-llm/discussion/763835) found fresh responses that differed in punctuation and length from official ones. Its extra pair classifier did not improve an existing strong ensemble. | Test whether the *differences between authors* transfer across sources. Extra volume and good within-source performance are insufficient evidence. |
| The [public data inventory](../reference/public-evidence.md) describes replayed competition prompts, row-level license differences, strong class imbalance and external data selected using all official labels. | Maintain a traceable comparison using sources independent of official labels. Evaluate broader public resources separately. |

### A clue about how lengths were chosen

The [audit](../reference/data-audit.md) attributes 5.04% of total word-count variation to differences between prompt means. Some variation appears even with random grouping. With a fixed nonconstant feature randomly permuted over fixed groups, the expected between-group fraction is

$$
\frac{G-1}{N-1}=\frac{149}{2698}\approx 5.52\%.
$$

To see why, let the overall sample variance be $s^2$. The mean of a group of size $m$ drawn without replacement has variance $(1/m - 1/N)s^2$. Multiplying by $m$ and summing over groups gives $(G-1)s^2$. The total sum of squares is $(N-1)s^2$.

### A stronger reference that preserves each author's habits

The calculation above ignores the nearly complete author balance in every prompt. Instead, consider randomly reassigning each author's answers among just that author's prompt slots, independently across authors. This leaves the missing Fable answer in the same place. Let $A$ be the fraction of feature variation explained by model means in the [audit](../reference/data-audit.md). For 18 authors per prompt, the expected fraction explained by prompt means is $(1-A)/18$. The one missing answer adds less than **0.04 percentage points** to this expression.

| Feature | Actual prompt share | Approximate author-preserving reference |
|---|---:|---:|
| Word count | 5.04% | 5.50% |
| Characters per word | 55.45% | 4.76% |
| Contains a digit | 50.19% | 5.43% |
| Contains an em dash | 5.36% | 2.99% |
| Em dashes per 100 words | 7.31% | 3.54% |
| Contains U+2019 | 11.15% | 4.23% |

These are analytical expectations derived from the published aggregate audit, with approximate values rounded. They are not simulated outcomes or significance tests. Two observations change the proposed experiment.

- Word count gives little descriptive support for a *strongly obeyed, broadly varying, shared* target in every group. Length instructions, obedience, topic difficulty and counting conventions can all change the result. Avoid assuming that all answers to one question should have similar lengths.
- Even strong author signals such as curly apostrophes and em dashes show more variation between prompt means than this reference predicts. A question can create more opportunities for contractions, quotations or parenthetical remarks. Test whether differences between authors transfer better than raw counts. No hidden-set generation setting is established by these comparisons.

<details>
<summary>Why the missing answer has little effect on this reference</summary>

Let $T$ be the feature's total sum of squared deviations from its grand mean. Let $W_j$ be author $j$'s within-author sum of squares, $n_j$ its answer count, $m_i$ the size of prompt group $i$, and $d_j$ the difference between the author's mean and the grand mean. The share explained by prompt means is the sum over groups of the squared group deviations in **totals**, divided by $m_i T$ for each group.

Each shuffled author's contribution to the variance of a group's total is $W_j/n_j$. In a complete panel, summing with weight $1/18$ over that author's slots gives $W_j/18$. Across authors, dividing by $T$ gives $(1-A)/18$. A 17-answer group adds at most $(1-A)/(150\times17\times18)$ because only the 17 authors with 150 slots receive this extra weight.

The mean of a group's total also matters. Write $F$ for the author with 149 slots. Since the count-weighted sum of $d_j$ is zero, the expected total deviation in a complete group is $d_F/150$ and in the incomplete group it is $-149d_F/150$. Their combined contribution is

$$
\frac{149 d_F^2}{150^2 T}\left(\frac{1}{18}+\frac{149}{17}\right)
\leq
\frac{A}{150^2}\left(\frac{1}{18}+\frac{149}{17}\right).
$$

The last inequality follows from $149d_F^2 \leq AT$. Adding the two corrections gives less than 0.0004 for every $A$ between zero and one.

</details>

**Next test.** Compare the observed group fractions and median pairwise rank correlation of lengths with their distributions across 5,000 model-preserving shuffles on development prompts. Repeat within broad subjects if independently assigned categories are available. Use controlled panels to check whether these statistics can discriminate the proposed generation mechanisms before drawing conclusions.

## Build the training population

### 1. Keep the provenance attached

For each candidate source, record the Kaggle version and checksum, original collector, upstream dataset, license and attribution chain, prompt ancestry, requested and served model, API or local route, date window, reasoning setting, system and user templates, requested length, sampling settings, failures, retries and cleanup. Mark unknown fields explicitly. A source means the original collection process, even if its rows appear under several Kaggle dataset names.

Use provenance to split, filter and sample. Only the answer enters the production classifier. A model trained on route, collection ID, generation time or prompt instructions can perform well on an external file for reasons irrelevant to the task.

| Data source | Proposed role | Hold back or exclude |
|---|---|---|
| [13,141 responses across all 18 labels](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance) | Inspect ancestry groups for matched panels and same-author repeats under different settings. | Keep repeated settings in the same fold. Never treat two responses from one model as different authors. |
| [Claude generations](https://www.kaggle.com/datasets/kaanefekeles/ntl-claude-api-generations) | Compare closely related authors on fresh, matched requests. | Exclude the 3,857 reported prompt replays and related descendants from strict comparisons. |
| [Gemini pairs](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs) | Test transfer from a different date and generation route. | Keep an unfiltered control. An em-dash filter could hide the very discrepancy being measured. |
| [OpenAI panel](https://www.kaggle.com/datasets/enaimaan/ntl-openai-generated-responses) | Test Luna, Sol, Terra and Astra on shared prompts where rights allow. | Check prompt and response rights separately. GPT-5.5 needs another source. |
| [Open Pool](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool) | The [completed screen](../evidence/open-pool.md) retained nine sources for exploratory training. | The v23 card describes filtering new additions with a classifier trained on all official labels. Mark that dependency even after deduplication. Select independently obtained unfiltered inputs for a strict comparison. |

See the independent [Gemini length and filter checks](../evidence/gemini.md) and [Claude and OpenAI coverage audit](../evidence/panels.md) before choosing any of these sources. The OpenAI archive is on hold for rights review. The Claude card discloses settings chosen using official examples, which limits its role in independent validation.

These are candidates subject to inspection. Their public descriptions alone cannot prove independence or permit every use. Apply the [competition rules](https://www.kaggle.com/competitions/name-that-llm/rules) and [staff clarifications](https://www.kaggle.com/competitions/name-that-llm/discussion/752084). Keep competition text, derived prompts, row-level diagnostics and identifiers in authorized storage. Never send those records to an outside generation service. Use new independently authored prompts if generation is later approved. No Benchmarks proxy training runs, private sharing outside the team, hand labels for validation or test, or attempts to infer hidden labels through submissions.

### 2. Split by ancestry before sampling

Group exact copies, normalized copies, paraphrases, translated variants, replays and common parent instructions across publishers. Separate repeated suffixes such as boilerplate formatting instructions from the actual question before linking prompt families. Otherwise one common template could join unrelated topics. Use explicit ancestry first, then conservative similarity checks. Audit ambiguous matches and quarantine uncertain overlaps. For official passages with no original question, compare to known replay mappings and screen for response-level overlap. Residual uncertainty remains.

When holding out a source, remove its descendants and prompt relatives from every training source, including mixtures and mirrors. Keep a raw-count and post-filter coverage table. Each label needs counts of distinct prompt roots, independent collections and matched opponents. For each difficult pair, record how often both models answered the same root under comparable conditions. A large marginal count for both labels can coexist with zero matched comparisons.

### 3. Separate the author from the collection process

For each pair, check whether its labels occur under overlapping collector, template and date conditions. Start with same-collector, same-instruction pairs where possible. Use single passages when exact matching is unavailable. If two authors only occur in different collections, label and source are confounded. Mark that comparison as unresolved and seek a source containing both authors. Cross-provider API routes can remain tied to the author even in a shared collection.

Use two separate samples in training. Draw single passages by label, then source, then root, preserving coverage for sparse classes. Draw matched comparisons by label pair, then root, capping repetitions per root. Give each root a bounded total weight so a complete 18-author panel cannot overwhelm smaller panels solely by generating 153 comparisons. Report raw support, repeat rate and effective sample size $(\sum w)^2 / \sum w^2$ by class and source. This last quantity measures weight concentration. It does not count independent observations.

## Test whether matched training adds information

Let $s_a(x)$ be a classifier's score for author $a$ on passage $x$. For two answers $x_a,x_b$ to the same question, compare the correct and swapped author assignments.

$$
D = [s_a(x_a)-s_b(x_a)] - [s_a(x_b)-s_b(x_b)].
$$

Add the average $\log(1+\exp(-D))$ to ordinary 18-class cross-entropy with a small coefficient selected in development. If a topic contributes a common offset to both answers' score for author $a$, that offset cancels. This cancellation also removes a constant author bias. Interactions between author and topic, different requested lengths, and collection artifacts associated with one author can remain.

**Why keep the ordinary objective?** Suppose the two $a$-versus-$b$ margins are +5 and +3. The relative order is correct while both passages would independently be labeled $a$ in a binary decision. Measure the fraction of held-out pairs with correct ordering and the fraction with **both** individual answers correct. A growing gap between them signals poor absolute calibration or competing labels. Keep the primary endpoint as [18-way balanced accuracy](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation).

Start with a linear head on fixed embeddings and a separate raw punctuation view. A linear pair margin depends on the difference between the two embeddings. This tests whether there is a reusable direction separating writers at low training cost. If it transfers, repeat with trainable upper layers or low-rank adapters on a single encoder. Predict each test passage independently. Any joint inference experiment should have a separate ablation.

### Two alternatives if the linear comparison fails

- **Match the same author across sources.** Train a representation that brings together answers by the same verified author on different topics from independent collectors. Use a different author's answer to the same request as the hard negative. Balance batches so that matching the collector or template cannot solve the training exercise. Test whether the representation retrieves the correct author from a new source with prompts excluded. Drop the auxiliary objective if retrieval improves while full-task recall stalls.
- **Separate model traits from collection effects.** On a fixed representation, compare each author's mean with the means of the same opponents on common prompts within each collection. Fit a shared author contrast and a regularized collection-specific deviation. At inference retain the shared part. This can help only where authors overlap across collections. Reject it if the apparent improvement disappears when a collector is held out or if suppressing collection information also destroys genuine author differences.

## Which generation hypotheses can we actually distinguish?

Run the following diagnostics on development data. Each is designed to identify a decision about data selection. Even a positive result cannot reveal the organizers' exact hidden prompt or decoding settings.

| Hypothesis | Control and measurement | Decision if the signal fails to transfer |
|---|---|---|
| Different requested lengths explain apparent model differences. | Within a fixed topic and instruction, compare panels with identical requested lengths to panels using independent requested lengths. Measure pairwise length ranks, repeated-word rates and single-passage recall. Assign targets before generation to avoid selection on realized length. | Mix both assignment schemes during paired training. If length-only gains reverse by source, drop that correction. |
| A repeated phrase reflects the instruction template. | Change only the instruction wording on the same roots. Hold one template out, and compare full passages with the first and last sentences masked separately on sufficiently long answers. | Downweight the affected source or vary templates. Avoid suppressing openings across every source on the basis of a single failure. |
| Typography comes from a cleanup step. | Compare original and consistently normalized text at evaluation. Repeat training and evaluation with both views normalized. Contrast within-author shifts across sources and within-source shifts across authors. | Maintain a raw channel only where its contribution survives transfer. Normalization sensitivity alone cannot identify who introduced a character. |
| Version, route or reasoning mode changes the signature. | On requests with verified served-model metadata, compare repeated answers with one setting varied at a time. Reserve later snapshots and separate collectors for transfer tests. [Staff confirmed the official Gemini 3.7 examples predate the reported routing change](https://www.kaggle.com/competitions/name-that-llm/discussion/752084). | Keep uncertain aliases outside the clean set. Treat unresolved differences between API routes and model versions as confounded. |
| A source improves style matching but removes hard examples. | Compare equal token budgets from an unfiltered source, a random subset and a filtered subset. Derive any supervised filters from inner training prompts only. Report performance on hard and easy official rows defined by a frozen, independently fitted model. | Use the broader sample if filtering only improves recognition by the filter itself. Never select individual rows using the eventual evaluation labels. |

For every matched pair and source, record the mean within-prompt difference in an interpretable feature, such as dash frequency per 100 words. Compare it with the same difference on official **training** prompts, with uncertainty resampled by root. A shift affecting both authors equally may leave their contrast stable. A reversal of the contrast is stronger evidence against reuse for that pair. Confirm any source choice with full-task predictions.

### Optional controlled pilot if public panels cannot answer the question

Begin with existing permitted data and zero paid generation. If a missing comparison later justifies expenditure, one possible pilot would use 48 independent roots, eight per [official subject](https://www.kaggle.com/competitions/name-that-llm/overview/description). Choose three disjoint difficult pairs from development errors subject to verified access to the six exact models. Use two requested lengths, for example 70 and 180 words, and two differently worded instructions with the same semantics. Randomize call order across authors and log the actual served version.

- **48 × 6 × 2 × 2 = 1,152 completions.** Reserve two roots per subject before generation, leaving 36 development and 12 sealed roots. Keep every variation of a root together. The 288 sealed answers share only 12 underlying topics and could diagnose a large failure. They cannot certify a small gain or an 18-class score.
- **Reuse the factorial design.** For each author pair and fixed root and wording, compare short–short and long–long pairings with short–long and long–short pairings. Each answer appears equally often on both sides. For independent random length requests, mix the matched and crossed comparisons equally. The single-passage data stay identical. Any change must arise from the pairing or training stochasticity. Resampling two target lengths does not reconstruct the full official length distribution.
- **Price before purchase.** At an illustrative 120 input and 320 billable output tokens per call, the pilot uses 138,240 input and 368,640 output tokens. Under equal coverage that is 192 calls per model. Apply each provider's actual rates separately, including billed reasoning, retries, minimum charges and licensing. Stop if a snapshot is unavailable, permissions are unclear or the approved budget would be exceeded. The [staff cost guidance](https://www.kaggle.com/competitions/name-that-llm/discussion/752084) gives no blanket safe spending level.

## Falsifiable experiment order

All comparisons use the same scoring rows. Match training tokens, optimizer updates, preprocessing, seeds and model capacity within each comparison. When the number of unique training passages changes, record how often examples repeat. Keep an external-only model as a control before adapting to official training prompts.

| Test | Intervention and control | What would justify the next step? |
|---|---|---|
| A. Data selection | Compare official-only, independent external data followed by official adaptation, and the broad public pool followed by the same adaptation. | External examples improve held-out prompts across more than one subject or author. Report the broad pool's filtering dependency separately. |
| B. Pairing | With identical batches, compare single-passage cross-entropy, the added matched loss, and a loss that re-pairs the same authors within source and protocol across **different** roots. | Matched beats both controls on single-passage predictions. If both pair variants win equally, ordinary pair training may explain the gain. |
| C. Cross-source transfer | Repeat the winning treatment with one independent collection removed. Evaluate that collection on supported labels and the official validation rows across all labels. | The improvement survives a collector change. Report unsupported comparisons explicitly. |
| D. Representation | Compare the stronger of the two auxiliary approaches above, selected within development data, against B using a fixed encoder. Train adapters only for a surviving approach. | Gains persist beyond a small linear model and survive a fresh split or the sealed panel. |
| E. Added value | Blend the selected proposal with a strong existing classifier, choosing weights on inner held-out predictions. Compare against that same classifier alone, including its usual corrections. | Positive net changes in weighted correct decisions survive changes of prompt mix and source. A standalone score increase with no blend gain is insufficient. |

**Affordable first pass.** With a frozen independent encoder, cache permitted single-passage embeddings once in private storage. Three variants of B over five folds require 15 head fits per seed at one fixed loss weight. For an exploratory screen reserve a development partition only. Compare adapters at full cost after a positive screen. If the public reference model lacks reliable out-of-sample predictions, record its results separately and use an independently validated comparator for E.

### How to keep the deciding comparison blind

1. Treat [existing training diagnostics](../evidence/benchmark.md) as development evidence. All 150 official prompts have already informed some aggregate findings. They cannot be described as completely untouched.
2. Freeze the primary contrast, sources, thresholds and evaluation procedure before running outer predictions. For five outer prompt folds, use inner grouped splits for weights, source filters, calibration and early stopping. Keep outer outcomes masked until all predictions are locked. Select hypotheses using inner results only. A redesign after reading outer results is exploratory.
3. Retain a genuinely unused collection or independently generated panel, if available, with ancestry excluded from all earlier stages. Open it once after model and comparator are frozen. A small or partial panel tests robustness on its supported labels only. If unavailable, explicitly report that independent confirmation is missing.
4. Report pooled balanced accuracy, corrected and newly wrong rows weighted by inverse class support, per-class recall, and a paired 95% interval resampling whole official prompts. Repeat the primary comparison across seeds. Bootstrap intervals from fixed predictions do not capture training randomness, prior model selection or an unknown hidden distribution.
5. Advance a costly model when the primary change is positive across seeds, robust to source removal and useful to the strong comparison in E. If the interval includes zero, record the result as inconclusive and require an independent check before expanding the budget. Retire approaches that need true prompt IDs at inference, fail on singleton passages or depend on one unverifiable source. Check the [nine-hour offline requirement](../reference/competition.md) before any final commitment. These criteria govern whether to keep testing a component. Use the [score decisions](../evaluation.md#score-decisions) for team outcomes.
