# Open Pool screening and transfer

**December 18, 2026 · pool-02 · exploratory.** Screening retained **43,561 passages across 7,876 linked prompt groups and all 18 labels**. Adding the external classifier improved the [encoder with specialists](encoder.md) on all three local prompt splits. A separate collector test showed much weaker transfer. These scores measure released or external data only. The same screened responses later entered [fallback encoder training](gpu-validation.md#encoder-training). See the [register](../data-sources.md#open-pool-contributors) for attribution and additional collections.

## What was screened

Carrot Production's [Open Pool version 25](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool/versions/25) (internal release v23, CC BY-SA 4.0) contains 482,593 rows from 87 datasets. Archive SHA-256 is `551115eea39729c2fffaf6dbd1c12160d28d954b057b6e20fc91e2b4d3e82b28`. The pair of dataset and ID is unique. IDs alone collide. 147,825 rows have no canonical prompt ID. The publisher used official training labels for source selection. The screen discards all five newly assessed sources including known copies and replaces the published weights. Earlier collection decisions and undocumented prompt ancestry remain unresolved.

Compared normalized words and five-word sequences against the 2,699 released training responses. No exact matches or near matches at 20% Jaccard or 40% containment of the shorter sequence set. Additional checks used publisher flags, available earlier prompts, earlier generation archives and connected groups. No hidden test rows were used. The first pilot over-linked unrelated prompts through source and filename fields and missed some earlier prompt matches. Discarded it. The corrected grouping joins canonical IDs, meaningful source groups, normalized prompts and normalized responses. The largest component fell from 93,572 to 1,009 rows.

| Exclusion in order | Newly excluded | Remaining |
|---|---:|---:|
| Groups with official or replay evidence | 14,412 | 468,181 |
| Groups linked to previous panels or archives | 80,737 | 387,444 |
| Unusable source or filename group | 32,035 | 355,409 |
| License outside the accepted set | 17,507 | 337,902 |
| Sources selected using official labels | 7,651 | 330,251 |
| Proxy or aggregate evidence | 98,586 | 231,665 |
| Missing direct prompt evidence | 148,533 | 83,132 |
| Missing generation route | 27,583 | 55,549 |
| Missing served model | 11,443 | 44,106 |
| Model inconsistent with label after alias mapping | 544 | 43,562 |
| Outside 36–274 whitespace-delimited words | 1 | 43,561 |

No known earlier prompt or response matches survived the checks. Metadata cannot verify the actual model behind every endpoint, rule out paraphrases or eliminate prior selection effects. For each author, repeated responses to one linked prompt share unit mass. Divide by the square root of the resulting collector mass within each label and rescale labels to equal total weight.

## Transfer measurements

A word and character classifier combined with style features and randomized trees trained on 32,298 rows in 6,918 prompt groups from six collectors. Held out all 11,030 willrice rows in 958 groups and quarantined 233 additional rows for this comparison. Balanced accuracy was **0.3118** over the 12 represented labels with all 18 outputs available. This fit scored **0.3730** on the official release. Refitting on all 43,561 rows raised the latter to **0.4045**.

On the same 2,699 official rows and five prompt folds per seed, mix standardized external and independent encoder scores equally before applying the existing Claude and Gemini specialists. The paired 95% intervals resample whole prompts against the previous specialist blend. Seeds reuse the same examples.

| Seed | Prior with specialists | New without specialists | New with specialists | Fixes / losses | Paired change interval |
|---|---:|---:|---:|---:|---:|
| 2026 | 0.4423 | 0.4553 | 0.4708 | 223 / 146 | +0.0152 to +0.0419 |
| 2027 | 0.4367 | 0.4515 | 0.4664 | 226 / 146 | +0.0163 to +0.0430 |
| 2028 | 0.4382 | 0.4619 | 0.4768 | 243 / 139 | +0.0241 to +0.0534 |

On seed 2026 the winning provider was correct 75.80% of the time and the top three covered 77.61% of the true labels by class weight. Exact accuracy for the short slice was 37.91% versus 50.19% for longer passages. CPU fitting and comparisons took 123 seconds with the earlier predictions already available. Larger pretrained models need to improve both provider and exact version identification.

## Source credits

All nine retained sources are marked CC BY 4.0 in the archive. The table reports counts after our exclusions. The [aggregate release](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool/versions/25) also carries its own attribution and share-alike terms.

| Collector and dataset | Rows |
|---|---:|
| [prvsiyan/name-that-llm-claude-paragraphs](https://www.kaggle.com/datasets/prvsiyan/name-that-llm-claude-paragraphs) | 11,862 |
| [arxitekton/ntl-claude-gen-v1](https://www.kaggle.com/datasets/arxitekton/ntl-claude-gen-v1) | 9,034 |
| [willrice/name-that-llm-openrouter-harvest](https://www.kaggle.com/datasets/willrice/name-that-llm-openrouter-harvest) | 11,030 |
| [kiffaz210/ntl-glm53-nebius-gens](https://www.kaggle.com/datasets/kiffaz210/ntl-glm53-nebius-gens) | 4,442 |
| [prvsiyan/prvsiyans-extended-name-that-llm-dataset](https://www.kaggle.com/datasets/prvsiyan/prvsiyans-extended-name-that-llm-dataset) | 265 |
| [lxdlxdlxd/ntl-synth-generations-v1](https://www.kaggle.com/datasets/lxdlxdlxd/ntl-synth-generations-v1) | 4,334 |
| [arxitekton/ntl-claude-gen-v2](https://www.kaggle.com/datasets/arxitekton/ntl-claude-gen-v2) | 425 |
| [zeminglii/ntl-own-exact-route-generations](https://www.kaggle.com/datasets/zeminglii/ntl-own-exact-route-generations) | 560 |
| [tadeuhayashida/ntl-claude-fable-5-generations](https://www.kaggle.com/datasets/tadeuhayashida/ntl-claude-fable-5-generations) | 1,609 |
