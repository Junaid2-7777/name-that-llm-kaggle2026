# Do new API answers improve attribution?

**December 18, 2026 UTC.** This pilot closed with the scoring model unchanged. StyleDistance with synthetic data gained just 0.00006 over the unchanged readers in the local mixed replay. The 95% interval spanned a loss and a gain. The [verified public score](kaggle.md#team-submissions) is separate from every comparison below. None of this pilot's data entered a Kaggle submission.

The [December 19 dataset](corpus.md) retains these 238 pilot answers alongside 508 additional accepted answers. That build has no training results. See the [combined cost record](corpus.md#api-collection) for both batches.

## What the new data can address

A classifier that only fixes swaps among the three available labels has little room to help. In [V25](kaggle.md#sparse-reader-results) only three mistakes had both the true and predicted model in that set. Correcting all three without losing any answers would add 0.00321 to this external result. This calculation does not bound a classifier that also changes predictions for other labels.

| Swaps within the named set | V22 complete groups | V25 incomplete groups | Local mixed replay |
|---|---:|---:|---:|
| Gemini 3.6 Flash, Gemini 3.8 Flash and GLM 5.3 Flash | 0.00278 | 0.00321 | 0.00407 |
| Gemini 3.7 and 3.8 Flash | 0.03241 | 0.04180 | 0.03288 |
| GLM 5.3 and GLM 5.3 Flash | 0.01667 | 0.02795 | 0.00277 |
| Both GLMs, Kimi K3 and Claude Fable 5 | 0.09167 | 0.09748 | 0.03498 |

Each entry is the fraction of balanced accuracy lost to that specific confusion. Rows overlap. The [external readers](kaggle.md#external-reader-results) omit later corrections. The local replay includes the two GLM likelihood checks and uses different prompts and readers. The difference between columns cannot establish the effect of a stage.

On the local replay the correct model ranked second for about 90% of the weighted 3.7/3.8 swaps. Prioritize a better choice between those candidates. Use [historical matched Gemini data](gemini.md) and verify collection dates and serving routes. AI Studio redirects requests for 3.7 to 3.8, so no new example was labeled 3.7.

## Collection and screening

The four Gemini projects each had a fixed set of 48 original questions. The first three sets were for training and the last was for evaluation. Adaption received the same original questions for GLM Flash. We varied the target lengths independently for each pair across 58, 94, 138 and 192 words. Each pair of target lengths appeared three times per set in the plan. Response failures broke that balance. No official text or reconstructed prompt went to an API.

| Returned model ID | Attempts | Completed | Training | Held out |
|---|---:|---:|---:|---:|
| `gemini-3.6-flash` | 53 | 41 | 34 | 6 |
| `gemini-3.8-flash` | 74 | 49 | 36 | 12 |
| `glm-5.3-flash` | 193 | 157 | 111 | 39 |
| Total | 320 | 247 | 181 | 57 |

There were 46 incomplete responses, ten timeouts, 14 unavailable-service responses and three rate limits. Each project kept its own questions. Eight additional Adaption availability checks used one question each. The two Gemma models, GLM 5.2, Qwen 3.5, Qwen 4, DeepSeek and two SEA-LION models fell outside the official labels. We excluded them from training and counted their costs.

We required a matching API model ID and a completed answer. Provider metadata cannot independently prove the underlying model. The prose and length filter removed seven answers. Identity, refusal, contact or formatting checks removed two. The remaining **238 answers span 164 questions**, with 124 training questions and 40 held out. Only 23 questions have all three models. Exact and five-word similarity screens found no additional exclusions across questions, official training, known replay prompts or the historical Gemini collection. Normalized exact hashes also cleared the local Open Pool snapshot. These checks cannot rule out common ancestry.

## Do paired answers transfer?

The paired linear classifier used word counts and character trigrams with TF-IDF. On the 150 released prompt pairs per comparison, it scored the following AUCs. The final column measures the full-answer classifier's change to **18-way** balanced accuracy after calibration. It accounts for what the readers already know.

| Pair | Training / held-out pairs | Length alone | First 36 words | Full answer | Mixed change |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 vs 3.8 Flash | 24 / 5 | 0.4306 | 0.4885 | 0.5382 | −0.00012 |
| Gemini 3.6 Flash vs GLM Flash | 23 / 6 | 0.5313 | 0.7755 | 0.8762 | 0.00000 |
| Gemini 3.8 Flash vs GLM Flash | 28 / 11 | 0.4059 | 0.7693 | 0.8596 | −0.00020 |

Adding 36 new 3.8 answers to 2,598 [c0nn1e V3](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs/versions/3) training pairs changed 3.7/3.8 AUC from 0.5808 to 0.5792 on official answers. On 1,549 historical holdout pairs it moved from 0.5850 to 0.5858. Both models identified seven of 12 fresh held-out 3.8 answers. The mixed change was −0.00011 [−0.00042, +0.00017]. This asymmetric addition can mix model and collector differences.

## All 181 training answers

Two classifiers compared the three Gemini Flash versions and the four GLM, Kimi and Fable labels. Each classifier adjusted relative probabilities within its own set and kept the set's total probability unchanged. We fitted the same kernel ridge model with and without fresh answers. Each class kept equal weight. Fresh examples received at most one quarter of any class's weight. We tested word and character features first and the existing [StyleDistance encoder](encoder.md) as a follow-up.

We kept official prompts together in five folds, calibrated only on inner held-out predictions and repeated the comparison with seeds 2026, 2027 and 2028. The local reference combines six readers, the native model, dual GLM likelihoods and style. It omits several later scoring stages. The archived readers can have prior exposure to development data. We also applied the fitted changes to the two frozen external reader samples. Each estimate below compares **adding the synthetic answers** with training the same classifier on released competition answers alone.

| Evaluation | Words and characters, change [95% interval] | StyleDistance, change [95% interval] |
|---|---:|---:|
| Mixed | −0.00008 [−0.00063, +0.00047] | +0.00028 [−0.00015, +0.00073] |
| Singletons | +0.00049 [−0.00012, +0.00123] | +0.00050 [+0.00012, +0.00099] |
| Pairs | +0.00079 [+0.00001, +0.00171] | +0.00003 [−0.00033, +0.00043] |
| Fours | +0.00062 [−0.00003, +0.00128] | +0.00039 [−0.00003, +0.00087] |
| V22 grouped | −0.00185 [−0.00556, +0.00185] | −0.00370 [−0.00926, +0.00093] |
| V25 grouped | +0.00101 [0.00000, +0.00303] | +0.00454 [−0.00000013, +0.00957] |

Compared directly with the unchanged readers, the changes on the mixed replay were −0.00073 [−0.00143, −0.00006] for text features and +0.00006 [−0.00075, +0.00092] for StyleDistance.

With StyleDistance, adding synthetic data corrected six decisions and lost one on V25. It corrected two and lost six on V22. The changes came from the group containing GLM, Kimi and Fable. Adding the Gemini examples alone produced no net change in grouped accuracy on either external sample.

The 95% intervals use 5,000 paired resamples of whole prompts. Local mixed scores average 24 layouts. The follow-up reused the same development samples. These results cannot predict the hidden score. Before testing the joint addition, we set a practical threshold of +0.005 mixed balanced accuracy over both controls, a positive lower interval, no singleton loss and supporting external evidence.

## Cost record

The separate one-time ceilings were $10 for Gemini and $300 for Adaption. Based on returned token counters, the estimates are **$0.123 for Gemini** and **0.201 Adaption credits**, including the eight off-label checks. Reserving the full request allowance for calls without counters brings the estimates to $0.309 and 0.203 credits, rounded up. These are estimates. We did not verify invoices or a credits-to-dollars conversion. No billing settings changed and no credits were purchased.

The calculation used the December [Gemini 3.6](https://aistudio.google.com/docs/models/gemini-3.6-flash) and [3.8](https://aistudio.google.com/docs/models/gemini-3.8-flash) rates, with priority pricing reserved for priority requests, and the [Adaption hosted catalog](https://docs.adaptionlabs.ai/inference-stacks/models). The [source register](../data-sources.md#direct-sources) records provenance. All raw data, fitted artifacts and credentials stay private.
