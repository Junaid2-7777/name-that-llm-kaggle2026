# Gemini 3.7 versus 3.8 · why more pairs may disappoint

**The public archive controls a variable the competition appears to vary.** Two responses to the same external prompt usually have almost identical lengths. In official training, the median absolute difference is **50 words**. The recommended filter amplifies the mismatch and changes the distribution of requested lengths. Treat this archive as one controlled source. It offers a useful way to separate style from length and a poor simulation of the joint test distribution unless new evidence shows otherwise.

This matters beyond one pair. In the [0.758 team's released training outputs](final-stack.md), the two versions swap **93** times, with the correct one ranked second in 85 cases and within the first three in 92. In contrast to the GLMs, the pair margin still has AUC .7131. Better retrieval alone has little room here. We need to change which candidate wins.

## Verify the actual endpoint

- [Competition staff](https://www.kaggle.com/competitions/name-that-llm/discussion/752084) say the official 3.7 passages predate October 8 and were not rerouted.
- On December 18, [Google AI Studio’s model page](https://aistudio.google.com/docs/models/gemini-3.7-flash) said requests for 3.7 on that service automatically go to 3.8. A file labeled by requested model only could contain mislabeled training data.
- The [Google Cloud Gemini platform page](https://docs.cloud.google.com/gemini/platform/models/gemini/3-7-flash) lists 3.7 Flash with retirement on **January 28, 2027**. Cloud support and AI Studio routing are separate. Verify any actual served model and terms before spending. A current endpoint also need not reproduce a September snapshot.
- The [archive publisher](https://www.kaggle.com/competitions/name-that-llm/discussion/763835) reports that a specialist with about 5,600 matched pairs failed to improve a strong public pipeline. [Another team’s ranker](https://www.kaggle.com/competitions/name-that-llm/discussion/767293) had .568 AUC versus .708 for its main system. Different designs can fail. No evidence here warrants buying a large batch.

## Independent audit of the released pairs

[c0nn1e, NTL Gemini 3.7 / 3.8 Flash Matched Pairs, V3](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs/versions/3), CC BY-SA 4.0, generations dated November 28. ZIP SHA-256 `679a6844408d5dbc3a04e755ef25351671f9e196e7e6c552486daa429e264f49`. Compared the CSV against the [official archive](../reference/data-audit.md) in memory. All numbers below summarize data, with no classifier trained.

- 8,748 unique IDs, 4,377 rows labeled 3.7 and 4,371 labeled 3.8. All recorded served versions agree with the requested label. These are publisher-supplied fields. I cannot independently verify the calls.
- 4,371 complete pairs have identical user messages within each prompt. Exclude six unpaired rows for paired comparisons. 3,418 pairs have the publisher’s `clean_pair` flag, requiring two format-valid answers with no em dash.
- Word counts by whitespace agree with the supplied field on all rows. Zero exact passage matches against official training. Near-duplicate ancestry still requires a source audit. These prompts come from Open Pool v16, so treating that pool and this file as independent replications would be a mistake.

| Within-prompt word counts | Official | All complete external | Clean external |
|---|---:|---:|---:|
| Pairs | 150 | 4,371 | 3,418 |
| Mean 3.7 / 3.8 | 117.11 / 100.68 | 112.58 / 113.03 | 102.18 / 102.35 |
| Pearson correlation between lengths | .062 | .997 | .9997 |
| Mean absolute gap | 62.20 | 0.97 | 0.47 |
| Median absolute gap | 50 | 0 | 0 |
| Identical word counts | 0 | 2,775 | 2,610 |
| Within five words inclusive | 5.3% | 96.9% | 99.0% |
| 3.8 shorter | 60.0% | 12.8% | 8.3% |

For comparison, average the absolute length gap over **all** cross-author combinations, giving each possible pairing equal weight. This gives 63.86 words for official data and 57.86 for clean external data. Official within-prompt gaps are close to that independent-pairing reference. This agrees with the [18-label variance check](../winning/data-strategy.md). It suggests varying the requested length separately by answer when designing experiments. We do not observe the actual official target, prompt wording or rejection procedure.

### The filter changes more than punctuation

| Requested words in the external file | Complete pairs | Clean pairs | Retained |
|---|---:|---:|---:|
| 40–64 | 1,152 | 1,066 | 92.5% |
| 65–101 | 1,055 | 904 | 85.7% |
| 102–157 | 1,102 | 872 | 79.1% |
| 158–250 | 1,062 | 576 | 54.2% |

Mean target is 102.49 words in accepted pairs and 152.41 in rejected pairs. Conditioning on both answers affects which prompts survive for both authors. An improvement after filtering may come from matching length or changing topic mix. Matching only the marginal dash rate cannot isolate that effect.

**An additional source marker.** Split by whether the requested length is divisible by five. This was an exploratory check. The difference persists in each of the four length bands above.

| Target | Complete pairs | Kept | 3.7 hits target exactly | 3.8 hits target exactly |
|---|---:|---:|---:|---:|
| Multiple of five | 875 | 56.3% | 18.4% | 26.1% |
| All others | 3,496 | 83.7% | 79.3% | 91.0% |

Only 6.1% and 6.3% of the **observed** lengths in the clean pairs are divisible by five, versus 18.7% and 19.3% in official 3.7 and 3.8. Both authors share the shift. Test whether a model recognizes the collection process by length endings. Do not use the external target or a fixed divisibility rule to predict the hidden label. The cause is unknown.

### Which differences are worth retesting?

For each feature take the average 3.8 minus 3.7 difference over complete prompt pairs. Binary features use percentage points. A plus sign means a larger value for 3.8. A single collection cannot identify a stable mechanism.

| Feature | Official | All external | Clean external |
|---|---:|---:|---:|
| Contains ASCII hyphen | −8.0 | −6.4 | −6.5 |
| Contains semicolon | +4.7 | +4.1 | +4.1 |
| Comma within first 12 words | +5.3 | +3.2 | +3.2 |
| Contains colon | −4.7 | +2.9 | +2.2 |
| Contains U+2019 | −6.0 | +1.6 | +0.6 |
| Literal periods per 100 words | +0.300 | +0.153 | +0.157 |
| Characters including spaces per word | −0.040 | −0.037 | −0.028 |

Hyphen direction agrees despite a large baseline shift. Official 3.7 uses a hyphen on 18.0% versus 42.9% in clean external 3.7. Several deltas are noisy. For example, the paired standard error for the official semicolon difference is 4.6 points. These are selected descriptive comparisons, with no correction for multiple inspection. Validate **relative** stylistic differences on fresh prompts. Do not make hard exclusions from punctuation.

## The experiment this justifies

[V21](kaggle.md#matched-gemini-training) compared real pairs with rotated partners on identical passages. The matched adapter failed to improve on the control reliably. Both were excluded. The broader controls below would require a new trial.

1. **Hold the author and source pool, root splits and evaluation examples fixed.** Compare all complete pairs, clean pairs, and a size-matched sample drawn to reproduce the clean target-length histogram and batch distribution without selecting on punctuation. Report the different training roots retained and the loss of support in each cell. Cap weights or restrict to common support. Apply identical exclusions to every source sharing these prompt roots.
2. **Separate marginal style from the pairing mechanism.** Compare standard single-passage training against the [matched loss](../winning/data-strategy.md) and a control matching authors and length buckets across unrelated roots. Equal-length paired data can be valuable for learning style. It cannot validate a test rule that pairs texts by similar lengths. Measure both singleton and sparse-group scores.
3. **Protect against version confusion.** Compare dated, verified served-version records with an inclusive arm that flags uncertain routes. Quarantine suspected aliases and prompt replays in the strict arm. If clean independent evidence for a historical version is insufficient, report that limitation. Keep a Google head covering 3.1, 3.6, 3.7 and 3.8.
4. **Audit the short end.** Among official rows up to 64 words the final matrix gets 9/36 correct on 3.7 and 37/49 on 3.8. At 158+ words the corresponding counts are 27/41 and 15/26. Compare within-length discrimination and predicted prior by version on outer folds. Never set the decision bias on these published labels.
5. **Only if extra generation later becomes worthwhile**, use independent prompts under two paired designs. Give both models the same target in one arm. In the other, independently permute a balanced list of targets for each model so the marginal target distribution is identical. Match date, route, request settings, root, total calls and acceptance rules. Keep failures. Test on an untouched collection and official grouped folds. A version-sensitive effect that survives only the same-route panel has low priority. No API requests or purchases were made.
