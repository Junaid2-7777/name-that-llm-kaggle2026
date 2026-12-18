# Which Claude and OpenAI collections are useful?

The Claude bulk prompts provide **33,898 within-prompt comparisons among five authors** after excluding replays and pilot rows. The OpenAI release is useful for diagnosing collection effects. Its two subsets differ in system messages, requested lengths and prompt origins, and the publisher explicitly leaves rights to the responses unresolved.

These are aggregate checks of downloaded public archives against the [official data](../reference/data-audit.md). They do not certify independence, provenance or legal eligibility. No response or prompt is reproduced. This audit preceded the [CPU transfer pilots](cpu-01.md#transfer-pilots). Later tests of five-way adapters on screened Open Pool groups found no reliable incremental gain for [GPT in V16](kaggle.md#training-a-five-way-gpt-classifier) or [Claude in V18](kaggle.md#claude-transfer).

## Claude

[kaanefekeles, NTL Claude API Generations V1](https://www.kaggle.com/datasets/kaanefekeles/ntl-claude-api-generations/versions/1), listed CC0. [Author discussion](https://www.kaggle.com/competitions/name-that-llm/discussion/765509). ZIP SHA-256 `cc3086258ae89203b797ca0100a06f337afee8ea1997c65f5b8d15fec7ab6938`. The CSV contains 24,153 distinct IDs and distinct response strings. All API model fields agree with their labels and all stop reasons are end-of-turn. There are zero exact text matches to official training.

**A zero-overlap check on text alone misses 3,857 replays.** Those rows belong to 146 prompt IDs in official training. Remove them from the strict arm and screen other sources for descendants. Among 20,296 `new_prompt` rows, 200 are pilot examples. The remaining 20,096 bulk responses cover 4,650 prompts with no duplicated author inside a prompt.

| Authors present per new bulk prompt | Prompts | Unordered comparisons |
|---|---:|---:|
| 5 | 1,508 | 15,080 |
| 4 | 3,132 | 18,792 |
| 3 | 8 | 24 |
| 2 | 2 | 2 |
| Total | 4,650 | 33,898 |

For each group with m distinct authors, count `m(m−1)/2`. These are correlated within prompt. For example, there are 4,643 bulk Opus 4.8 / Sonnet comparisons and 4,646 Fable / Sonnet comparisons, but only 1,508 Fable / Opus 5. Draw by pair and root, and compare equal-root with equal-pair weighting. Restricting training to complete groups would discard over two thirds of available prompt roots.

**Two remaining dependencies.** The [publisher's README](https://www.kaggle.com/datasets/kaanefekeles/ntl-claude-api-generations?select=README.md) says the prompt writer used the style of official prompts and settings were selected using a pilot informed by real training texts. Removing the pilot rows does not undo those choices. Treat this as a development source. Reserve an independently collected validation source. The two bulk Sonnet settings give 2,353 low-effort and 2,294 default examples. Compare leaving one setting out at a time. Most other models lack this same control.

### Where the collection looks plausible

| Pair | Official mean absolute word gap | Bulk mean gap | Official length correlation | Bulk correlation |
|---|---:|---:|---:|---:|
| Fable / Opus 4.8 | 70.42 | 67.66 | −.044 | −.005 |
| Fable / Opus 5 | 68.71 | 67.86 | .006 | −.018 |
| Fable / Sonnet 5 | 73.30 | 69.89 | −.065 | −.027 |
| Opus 4.8 / Sonnet 5 | 67.76 | 70.39 | .045 | −.024 |

The independent length targets reproduce one aspect of the official pairs better than the [Gemini release](gemini.md). That does not guarantee a style match. The following rates compare official passages with **all new Claude prompts**, including the 200 pilot examples. The spaced em dash counts only an em dash with a literal space on both sides. Each cell is official percentage / external percentage.

| Model | Any em dash | Spaced em dash | Semicolon | ASCII apostrophe |
|---|---:|---:|---:|---:|
| Fable | 83.2 / 78.8 | 0 / 0 | 33.6 / 33.4 | 59.7 / 52.8 |
| Opus 4.6 | 75.3 / 79.8 | 26.7 / 32.8 | 15.3 / 17.3 | 57.3 / 47.4 |
| Opus 4.8 | 62.7 / 69.8 | 0 / 0 | 24.0 / 25.6 | 60.0 / 44.0 |
| Opus 5 | 81.3 / 80.6 | 25.3 / 13.4 | 54.0 / 49.3 | 63.3 / 46.4 |
| Sonnet 5 | 73.3 / 85.4 | 0 / 0.1 | 23.3 / 25.9 | 72.7 / 62.1 |

Semicolon ordering and the contrast between spaced and unspaced dashes deserve a robustness test. The absolute rates move substantially. Opus 4.8 and Sonnet 5 have almost identical semicolon rates, despite their [21 reciprocal errors](final-stack.md). Compare full-text with punctuation-masked inputs, per-position style and likelihoods. Retire rules whose payoff depends on an absence observed just 150 times.

## OpenAI

[enaimaan, NTL OpenAI Generated Responses V3](https://www.kaggle.com/datasets/enaimaan/ntl-openai-generated-responses/versions/3). ZIP SHA-256 `de2162cca54e1872455a32cfd46612143ce033a2f21c3e2b76bbab2d9d2eefda`. All nine internal checksums pass. I joined the CSV and JSONL by response ID and verified the prompt group and provider label. There are 9,719 distinct IDs and texts, no exact response overlap with official training, and **no GPT-5.5**. Map the supplied aliases before pooling across sources. Within this file, 2,739 canonical groups remain, with no model duplicated within a group and no canonical overlap between the two subsets.

**Hold for rights review.** The [license file](https://www.kaggle.com/datasets/enaimaan/ntl-openai-generated-responses?select=LICENSE.md) separates the compilation and publisher contributions from upstream prompts, including Dolly under CC BY-SA 3.0. The generated response grant is intended but marked unverified in **9,719/9,719** rows. This is not a finding that use is prohibited. Keep a training path with traceable alternatives and no dependency on this release. Review any Open Pool copies under the same standard.

| Subset | Responses | Canonical groups | Full four-model groups | Pair comparisons | Application roles |
|---|---:|---:|---:|---:|---|
| Additional panels | 5,408 | 1,352 | 1,352 | 8,112 | System plus user on all |
| Gaps in community sources | 4,311 | 1,387 | 956 | 5,801 | User only on all |

The second subset includes nine triples, 38 pairs and 384 singleton groups. Requests there are marked as reconstructed from a documented template with unverified historical bytes. The additional panels have an experimental system instruction. Reasoning was requested as none for the three 5.6 versions and low for Astra. Collection and label coverage are entangled. Never pass settings, prompt IDs, system text or batch names to the deployed classifier.

### Independent targets and shared targets give different problems

Each entry below shows complete pair count, mean absolute gap in observed words, and Pearson correlation of those lengths.

| Pair | Official | Additional panels | Gap requests |
|---|---|---|---|
| Luna / Sol | 150 · 63.00 · .142 | 1,352 · 69.13 · .001 | 962 · 4.37 · .995 |
| Sol / Terra | 150 · 63.09 · .043 | 1,352 · 71.20 · −.028 | 962 · 5.15 · .994 |
| Luna / Terra | 150 · 58.87 · .086 | 1,352 · 69.33 · −.011 | 961 · 5.43 · .993 |
| Terra / Astra | 150 · 66.23 · −.020 | 1,352 · 66.50 · .014 | 972 · 5.39 · .993 |

All 962 Luna/Sol gap pairs share a target. Only ten additional Luna/Sol pairs do. The subset with more realistic length differences also has a different style. For **Sol**, 62.0% of official passages contain a semicolon, compared with 18.3% in additional responses and 33.1% in gap responses. For **Luna** the rates are 42.7%, 20.3% and 33.5%. A strong difference between the versions in official data disappears or reverses. The source and system instruction change together here. We cannot identify which caused that shift.

## What to do with this evidence

1. **Measure both alignment and utility.** For every prospective source, record target coupling, model coverage by root, punctuation and per-label drift. A corpus can match the joint distribution of lengths while erasing the relevant author difference. Evaluate on independent sources under identical token budgets.
2. **For a new Claude source, test Opus 4.8 versus Sonnet and Fable versus its rivals.** The bulk corpus supports these contrasts. Compare an 18-way model with and without a matched Claude training objective. Include GLM and Flash in the evaluation because Fable often crosses that boundary. The proposed test is detailed in [matched training](../winning/data-strategy.md).
3. **For OpenAI, require a source with GPT-5.5 and comparable settings before treating it as a five-way panel.** Restrict incomplete panels to the comparisons they actually support. Keep an all-label escape option for Kimi, Qwen and 5.5. Separate changes due to provenance, loss and late calibration.
4. **Check source overlap before counting additional examples.** The new Claude prompts contain 4,690 distinct stripped, case-folded instructions and none match the Gemini archive on that exact test. Semantic near-duplicates, replay descendants across collections and full Open Pool ancestry remain unresolved. No row count here is a count of independently verified new topics.
