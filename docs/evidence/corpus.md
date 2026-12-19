# Private attribution corpus v1

**Verified December 19, 2026 UTC.** The corpus contains **79,959 distinct answers** covering all 18 competition labels, 19,562 normalized questions and 18,094 linked families. The answer text occupies 58,226,017 UTF-8 bytes. The candidate training split has 61,528 rows and the development split has 18,431. Both contain every label. No one has trained on this build or submitted it to Kaggle. The [previous experiments](kaggle.md#team-submissions) used some of the source material.

## Files on the original workstation

Under the ignored `docs/outputs/` directory, `attribution-corpus-v1.zip` contains the full dataset and `flash-answers-v1.zip` contains just the 746 API answers. The second ZIP is a subset. Its rows also appear in the full archive.

The unpacked `attribution-corpus-v1/` directory includes the following files.

| File | Purpose |
|---|---|
| `train.parquet`, `validation.parquet` | One row per answer. Use `text` as the passage, `model` as the target and `family_id` to keep related questions together. All other fields are for audits and grouping. |
| `pairs/*.parquet` | Five comparison tables with both texts, row references, split, question and instruction checks. |
| `panels.parquet` | All alternatives grouped by collector and base question. Every answer ID occurs exactly once in this index. |
| `synthetic/` | Combined API Parquet, separate pilot and fresh JSONL files, original requests, model identifiers and counts. |
| `manifest.json`, `sources.csv`, `models.csv`, `notices/` | Source versions, counts, file hashes, exclusions, attribution, licenses and the WordNet notice. |

Both archives were unpacked in memory and each member matched its local file. Keep the data and private scripts off Git. No official passages, Kaggle prediction arrays, model weights or secrets are included. The [source register](../data-sources.md) records rights and access. Different upstream terms apply, so keep both archives private.

## Sources after screening

| Source | Train | Validation | Total |
|---|---:|---:|---:|
| [Open Pool v25](open-pool.md), nine contributors | 30,028 | 10,993 | 41,021 |
| [alisheryusufov v1](../data-sources.md#direct-sources), responses with provenance | 5,266 | 1,938 | 7,204 |
| [kaanefekeles v1](panels.md), new bulk prompts only | 17,962 | 1,883 | 19,845 |
| [c0nn1e v3](gemini.md), historical Gemini | 5,183 | 3,096 | 8,279 |
| [Vertex archives](../data-sources.md#direct-sources), davidpiln v2 and alperen5252525 v2 | 2,464 | 400 | 2,864 |
| [December 18 pilot](synthetic.md) | 181 | 57 | 238 |
| [December 19 collection](#api-collection) | 444 | 64 | 508 |
| **Total** | **61,528** | **18,431** | **79,959** |

The Vertex subset retains 2,844 davidpiln and 20 alperen5252525 answers. Proxy GPT rows were excluded. The provenance collection excludes unverified routes and known replay families. Historical labels rely on publisher metadata. Matching identifiers cannot independently confirm the model snapshot. Keep route and date available for auditing. The [Gemini routing risk](gemini.md#verify-the-actual-endpoint) particularly affects 3.7. Check results with and without the historical and Vertex subsets after redesign.

## Leakage checks

The initial screen compared responses and prompts locally with released training answers, known replay prompts and prior group IDs. It excluded suspect routes, malformed passages, identity cues, contacts and refusals. The cross-source comparison started with 82,786 candidates. It linked common roots, normalized questions and similar answers, including comparisons against all 6,659 reserved Jessie responses.

Two responses link when their sets of consecutive five-word phrases have Jaccard similarity of at least 0.20 or share at least 40% of the smaller set. Near-matched questions also require four shared phrases, including two found in at most three questions. These rules link some otherwise distinct questions and can miss paraphrases.

One Jessie match excluded its five-row family. Another 2,822 training candidates belonged to groups touching validation. We dropped those candidates and preserved the validation assignments. Final checks found zero duplicate normalized answers and zero shared family IDs, question keys or available instruction hashes across splits. Prior experiments have seen some examples. Treat validation as development evidence only.

## Matched questions

Each comparison requires the same collector and normalized base question. The last column counts cases with matching full normalized instructions recorded for every named author. Missing instructions remain unconfirmed. Effort, date or serving route may differ even when instructions match.

| Authors | Train | Validation | Total | Same instruction confirmed |
|---|---:|---:|---:|---:|
| Gemini 3.7 and 3.8 Flash | 4,472 | 1,916 | 6,388 | 6,160 |
| Kimi K3 and GLM 5.3 | 814 | 937 | 1,751 | 69 |
| Kimi K3 and GLM 5.3 Flash | 837 | 940 | 1,777 | 69 |
| GLM 5.3 and GLM 5.3 Flash | 1,763 | 945 | 2,708 | 187 |
| Kimi K3 and Claude Fable 5 | 938 | 14 | 952 | 53 |
| Kimi K3 and both GLMs | 794 | 908 | 1,702 | 69 |
| Kimi K3, both GLMs and Fable 5 | 738 | 12 | 750 | 40 |

These views overlap. The 19,965 source and question groups include 16,895 with multiple labels. Of the 908 validation groups with Kimi and both GLMs, 886 contain repeat answers for at least one of the three. Only 16 of the 908 have identical instructions confirmed for all three. Use the grouped index to inspect alternatives and avoid overweighting repeated questions. The two Gemini labels have 1,916 confirmed matches in validation.

## API collection

We wrote 512 original questions across eight subjects and 128 topic families. Each family has four task variants and one split. We varied the requested lengths across 52, 83, 127 and 188 words. No competition text went to either service. We required completed answers and matching returned model IDs. The four Google projects had fixed question sets. Each stopped at its daily limit. Adaption attempted every planned GLM question.

| Returned label requested | Attempts | Complete | Retained | Train | Validation |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 20 | 15 | 15 | 12 | 3 |
| Gemini 3.8 Flash | 19 | 15 | 15 | 12 | 3 |
| GLM 5.3 Flash | 512 | 482 | 478 | 420 | 58 |
| **Total** | **551** | **512** | **508** | **444** | **64** |

The ledger contains 31 incomplete answers, four daily limit responses, two timeouts and two service errors. Four completed GLM answers were linked to validation and excluded. The 508 retained answers span 479 questions. Nineteen questions have at least two models and ten have all three. With the [pilot](synthetic.md), the API subset contains 746 answers across 643 questions. The strong GLM skew limits what it can establish about other models.

No new 3.7 calls were made because [Google documents 3.7 routing to 3.8](https://aistudio.google.com/docs/models/gemini-3.7-flash). No fresh Kimi K3 or full GLM 5.3 answers were available from the verified routes. The corpus uses existing archives for those three labels.

| Usage estimate | Gemini USD | Adaption credits |
|---|---:|---:|
| December 19, returned usage | 0.031380 | 0.464944 |
| Both batches, returned usage | 0.154361 | 0.665982 |
| Both batches, including full allowance for missing usage | 0.407341 | 0.667672 |
| Both batches, full allowance for every attempted call | 1.179418 | 1.499532 |

These are alternative calculations for the same requests. Do not add them. The ledger applies the published [3.6](https://aistudio.google.com/docs/models/gemini-3.6-flash), [3.8](https://aistudio.google.com/docs/models/gemini-3.8-flash) and [Adaption](https://docs.adaptionlabs.ai/inference-stacks/models) rates to the recorded usage. Invoices and the dollar value of Adaption credits remain unverified. No purchases or billing changes were made. Both collections are closed.
