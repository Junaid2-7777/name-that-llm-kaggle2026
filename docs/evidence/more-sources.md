# Additional dataset search

The December 18 search targets weak labels and checks what new evidence each source adds to [Open Pool v25](open-pool.md). Official training prompts have already informed many decisions. These experiments can guide further work, but cannot verify a Kaggle score.

## Selection

Gemini 3.7 Flash was the weakest label in the local simulation. Across 24 mixed-size draws, its recall was about 49.5% in version 7 and 51.2% with the native reader added. The latter sent 32.0% of 3.7 examples to 3.8. Kimi K3 and Claude Fable followed at 62.7% and 64.0% recall. Kaggle reports only an aggregate for our submissions.

We searched the Kaggle catalogue for new author collections, followed credits back to the originals and checked Hugging Face, GitHub, writing benchmarks and research archives. Count a passage once even when several mirrors contain it. Link normalized prompts across publishers, hold out related responses together and check both prompt and answer overlap with training data. Separate claims made by the collector from the model recorded on each request. Retain original notices and keep every derivative private. All downloads were free of charge. The [dataset register](../data-sources.md) tracks gated access, terms and decisions for each source.

## Original releases

| Author and version | License | Generation and audit | SHA-256 of download |
|---|---|---|---|
| [davidpiln V2](https://www.kaggle.com/datasets/davidpiln/ntl-vertex-gemini-gen/versions/2) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 2,450 Gemini 3.7/3.8 pairs, recorded versions and publisher-described Vertex routing. A and C used reconstructed prompts as examples. B reuses 150 Alperen requests. | `38912f5e0cb5b34081bf5232e1d0011cac12c24db19780e7d40dc9528a9b10f1` |
| [alperen5252525 V2](https://www.kaggle.com/datasets/alperen5252525/ntl-vertex-gemini-proxy-gpt-generations/versions/2) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 840 triads with 3.6, 3.7 and 3.8 via Vertex. Keep proxy GPT responses separate. Prompt reuse with Willrice limits validation. | `c54e214a45fa13e1309652afc9f63b56462f86a7dffa75d35f50a5fc39b2cdb7` |
| [drjcfmd V4](https://www.kaggle.com/datasets/drjcfmd/ntl-generated-v2/versions/4) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Publisher describes vendor APIs and OpenRouter. No served model per row. Retain only screened new responses from the third generation file for development. | `8c67996d067531be73812d31a3a7bc73c712801f772136dc095736e585375305` |
| [coltondowning V9](https://www.kaggle.com/datasets/coltondowning/ntl-panel-completion/versions/9) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) | Provider pinned via OpenRouter, recorded versions and fallback disabled. Generates missing labels on prior prompts. | `9181c9cfe3c086d3e344c4c851d877c68a3210a9b59f483d4d0ca2aeff4433b1` |
## What changed after training

All intervals below are paired prompt resamples on released training examples. They condition on fitted models. Repeated inspection, publishing history of the base models and unresolved upstream exposure limit their interpretation.

- **Gemini pairs.** The David and Alperen collections have within-prompt length correlations above 0.999. The competition pair is near 0.062. The David collection shares 835 A and C prompts with [c0nn1e V3](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs/versions/3). After excluding that entire collection, previously screened groups and near matches, 1,423 David pairs and 10 Alperen pairs remain. A targeted lexical comparison trained on these 1,433 pairs yielded 0.5885 official pair AUC. Added to version 7 with the native reader, its mixed accuracy changed by +0.000006 [−0.000193, +0.000210]. Log loss worsened by 0.000079. Leave it out. Training only on David C and testing on the 190 retained A prompts gave 0.5799 AUC.
- **Eighteen labels.** Filtering drjcfmd for replay, prompt and answer overlap, length and ancestry retained 15,656 development rows across 889 prompts, including 610 complete panels. The prompt writer used examples reconstructed from training. A linear SVM with word and character features on this source improved version 7 mixed accuracy by 0.00293 [−0.00088, +0.00690]. Applying it before assignment gave +0.00403 [−0.00012, +0.00836] and cost 1.72 percentage points of Kimi recall. With 30% native weighting, the early correction changed accuracy by −0.00019 [−0.00351, +0.00313]. Restricting the change to comparisons within providers gave +0.00071 [−0.00255, +0.00392]. Keep it out of the current ensemble.
- **Filling panel gaps.** Colton Downing's 1,134 Gemini 3.7 and 611 Qwen3.8 Max answers include 901 and 611 new texts respectively. The full screen retained 509 new Gemini and 165 new Qwen rows. There are no 3.8 Flash answers from this collector. On 315 common prompts a rule using only em dashes scored 84.29% balanced accuracy for Colton's 3.7 against c0nn1e's 3.8, 82.54% against c0nn1e's **3.7**, and 50.33% for distinguishing the two versions on official examples. This measures a collector difference. An independent classifier trained on 140 eligible Gemini and Qwen pairs with dashes neutralized moved mixed accuracy by +0.00016 [−0.00036, +0.00067]. Adding the 165 new Qwen examples to a separate Qwen detector improved AUC on Willrice from 0.6451 to 0.6756 but lowered official AUC from 0.8419 to 0.8191. Exclude both classifiers.
- **Additional controls.** Returning to the original [13K API release](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance) and screened [LXDL collection](https://www.kaggle.com/datasets/lxdlxdlxd/ntl-synth-generations-v1) yielded 624 and 223 pairs outside the matched pilot. Of these, 287 prompts have 3.6 controls. The median gap between answer lengths is two words for the former and 45 for the latter. Keep these collectors separate.

## Fresh OpenRouter collection

The [jessieyang22 V1 release](https://www.kaggle.com/datasets/jessieyang22/name-that-llm-generated-passages/versions/1) is [CC0](https://creativecommons.org/publicdomain/zero/1.0/). We used the original 6,659 answers across 370 prompts and skipped the shortened copies. The SHA-256 digests are `d640936d488efceb31a895d7f54844dd479ffa9cfb5b3aea95d6ee2aee662068` for the generations and `26c2c609fbaa9241f8d1679645fd7a19c92c7a5b1a00f193cbbdb806b7ab02d7` for the prompt file. The OpenRouter field agrees with the target label directly on 5,549 rows and through reviewed version names on 1,110. A requested model name cannot establish which backend served a response.

No normalized answer or prompt matched the 482,593 Open Pool v25 rows or 60,267 entries in its prompt table exactly. Exclude the 120 prompts written to resemble training questions. The 250 newly written prompts have 4,499 answers. Keep complete source groups together, exclude near copies and overlaps with official training and c0nn1e, and restrict individual answers to 36–274 words. This left 4,065 responses on 228 prompts, including 200 complete panels of 18.

The new-only, screened word and character classifier scored 0.21484 balanced accuracy on the 2,699 released responses. Targeted fits on matched answers gave the following conditional diagnostics on released examples. Each comparison assumes only those two labels are possible.

| Pair | Training pairs | Balanced accuracy | AUC |
|---|---:|---:|---:|
| Gemini 3.7 vs 3.8 Flash | 228 | 0.4833 | 0.4811 |
| Kimi K3 vs GLM 5.3 | 227 | 0.5533 | 0.5872 |
| Kimi K3 vs Claude Fable | 227 | 0.5454 | 0.6021 |
| GLM 5.3 vs Claude Fable | 228 | 0.5387 | 0.5626 |

The same Gemini fit on the reserved c0nn1e collection reached AUC 0.5393. Neither that result nor the official split warrants adding the classifier. The [collector’s account](https://www.kaggle.com/competitions/name-that-llm/discussion/763835) also describes how the Gemini length and punctuation cues shift. The [4B trial](kaggle.md#matched-gemini-training) also failed to establish a gain.

For an external check of the existing readers, we screened the 200 complete panels against both the prompts and passages of Open Pool v25. The rule flags normalized five-word sequences with Jaccard overlap of at least 20% or containment of at least 40% of the smaller set. Seventeen panels failed. We selected 60 of the remaining 183 by a fixed hash, shuffled the 1,080 responses and compared all readers on the same rows. We selected a further 120 prompts for a [second evaluation](kaggle.md#v25-handoff) that drops responses before inference. No prompt IDs, source fields or labels enter inference. This is an evaluation of frozen classifiers on different data. Some contextual readers still see the other texts, and the external dataset informed the preceding lexical study.

The text-based grouping code found 9,115 shared-prompt links with no false links out of 9,180 true links. The [V22 comparison](kaggle.md#external-reader-results) reports accuracy before and after assignment separately. The complete-panel result is optimistic for sparse test layouts. We resampled whole prompts for uncertainty and compared the six-reader baseline, its native extension and the full set of fixed votes. Sensitivity checks use a 40% native share, half the fixed contributions or exclusion of the Handwriting and DeBERTa additions. The GLM, GPT, Kimi and ATLAS comparisons are outside this trial.

## Grouping at larger volumes

Starting at 5,601 responses, V19 divides the text by hash. On two dense draws from the external collections, this recovered about 41% of true same-prompt links. A single comparison across the whole batch recovered about 78% at over 99% precision. The corresponding mixed-layout comparison increased recall from 40% to 62%. At 20,155 examples, first keeping nearby answers together in bounded batches increased recall from 18% to 50% and took 31 seconds on one local CPU thread. Highly repetitive topics still produced groups larger than 18, which we treated as separate passages.

[V24](kaggle.md#large-batch-rehearsal) keeps the earlier behavior through 5,600 rows, compares all rows together up to 7,600 and uses batches of nearby answers above that. Loosening the group size limit or attaching more singletons introduced false matches on the external prompts. Keep those restrictions. The experiment measures retrieval only. The distribution of hidden prompt sizes is unknown.

## Measuring training volume

A byte count should state which data it covers. Counting each passage once before padding and tokenization gives 31,792,307 UTF-8 bytes from Open Pool and 2,044,664 bytes from the official release. The [encoder fine-tune](gpu-validation.md#encoder-training) therefore used 33.84 MB of answer text across 46,260 passages. The original 482,593 Open Pool answers contain 359.33 MB. Screening, separate diagnostic fits, repeated epochs and reading pretrained model weights are different operations. The pretraining volume of the upstream models is unknown.

## Cross-domain Gemini evidence

[SpeechMap](https://github.com/xlr8harder/speechmap-data) publishes [3.7](https://github.com/xlr8harder/speechmap-data/blob/main/responses/us_hard_google_gemini-3.7-flash.jsonl) and [3.8](https://github.com/xlr8harder/speechmap-data/blob/main/responses/us_hard_google_gemini-3.8-flash.jsonl) answers under its Apache 2.0 repository license. The August 13 and September 3 runs precede the [Google API redirect](https://discuss.ai.google.dev/t/gemini-3-7-flash-requests-are-answered-as-gemini-3-8-flash/187817). Each model answered a panel of 2,120 questions in 530 families. The file hashes are `cc44bcc40d0d068129568a5741df882233ffd0cf328cc733b3a2dc5afcb28f65` and `519ed92b007ba2991b07b5cd7e6c5ad80fe0ea6d9bf96accb4f978c6415517de`.

Use only final answers with the recorded model version. Exclude blocked calls, apparent refusals and format problems. The refusal test is heuristic. One family contained an answer close to a pool prompt. Removing all four variants left 1,729 pairs in 525 families and 16,478,740 answer bytes. Median lengths were 642 and 710 words. A word and character SVM on 96-word prefixes reached 0.5933 AUC on held-out SpeechMap families but 0.4987 [0.4410, 0.5586] on official pairs. Three-seed mixed accuracy moved by +0.000059, all in one seed, and log loss rose by 0.000048. A longer 160-word prefix gave 0.4909 official AUC. Restricting both versions to the same provider gave 0.5151. Keep this classifier out.

Marcos Junca and Mauro Junca’s [thermal video study](https://huggingface.co/datasets/marcossenecta/thermal-fall-llm-screening) releases model answers under CC BY 4.0 based on [Riquelme et al., eHomeSeniors](https://doi.org/10.3390/s19204565). We compared the English explanation fields in 1,001 matched windows. The printed model name lacks a separate served-version check and all calls occurred on the October 8 redirect date. The medians were 28 and 30 words. Only 41 pairs had both answers in the training length range. Our existing matched lexical classifier scored 0.5342 AUC against the nominal versions on all windows. Repeated windows share recordings and prompts. Use this only as a domain check.

## First bulk collection

An isolated private CPU notebook with no competition inputs downloaded eight data files from seven public sources. We verified 786,807 raw records and 2,692,021,298 bytes by file size, structure and SHA-256. The independent manifest digest is `aea5f1917ef1d8ddc815a12421b21e450d0dcd168cdbac31d1e7309a88d6427a`. Counts include metadata, repeated prompts, human controls and non-target models. The files do not establish a training volume or score.

| Source | Raw rows | Use and limits |
|---|---:|---|
| [Zek-Takai, rounds 1 and 2](https://huggingface.co/datasets/Zek-Takai/glm53-flash-harvest/tree/main/data) | 65,469 | GLM 5.3 Flash. MIT declaration. Keep the original synthetic prompts separate from mixed prompts and group repeated temperatures. |
| [The Shelter Observatory](https://huggingface.co/datasets/TheShelter/shelter-observatory) | 2,553 | CC BY 4.0. Served model and provider recorded. Variations on a single hypothetical scenario. |
| [mild-rgb ELI5](https://huggingface.co/datasets/mild-rgb/eli5-human-vs-ai) and [AITA](https://huggingface.co/datasets/mild-rgb/aita-human-vs-ai) | 11,600 | CC BY 4.0 and Apache 2.0 listings respectively. Exclude human controls and examine editing of generated text. |
| [jcudit Kimi K3 chat](https://huggingface.co/datasets/jcudit/kimi-k3-general-chat-traces) | 2,600 | Apache 2.0 listing with upstream terms. Look for shared OASST2 questions with SILY. |
| [Roman1111111 GPT 5.6 Luna](https://huggingface.co/datasets/Roman1111111/GPT-5.6-luna-reasoning-102881x) | 102,881 | MIT listing. Review attribution, keep only visible final answers, and check transfer from math and programming. |
| [SILY-1](https://huggingface.co/datasets/M-o-r-p-h-e-u-s/SILY-1-system-prompt-chat-SFT-no-thinking-600k) | 601,704 | Apache 2.0 listing. Several generators. Audit provider quality, identity cues and overlap with Kimi. |

The [24.4 GB Kimi K3 collection](https://huggingface.co/datasets/ZhuoBohang-AMD/Kimi-K3-Draft-mxfp4-training-data) filters and combines [nine categories](https://huggingface.co/datasets/slippedJim/ATOM-regen-nine-category-prompt), [Kimi MTP](https://huggingface.co/datasets/slippedJim/ATOM_regen_seeklight_kimi_mtp) and [OpenCodeInstruct](https://huggingface.co/datasets/slippedJim/ATOM_regen_nv_OpenCodeInstruct). See the [access register](../data-sources.md#access-requests) for the four requests. Count the overlaps once, apply upstream restrictions and check equal accessibility before using any of these sources.

## How much survived review

We verified the downloaded archive against the remote manifest, including all 17 expected members. These are separate source checks. Do not add overlapping cohorts or treat screened bytes as fitted bytes.

| Collection | What the audit found | Decision |
|---|---|---|
| SILY and jcudit | The 150,402 GLM Flash conversations contain 570,672 replies and 376.49 MB. Screening first replies retained 39,181 with 37.91 MB. Of 2,600 Kimi records, 933 passed format checks. Among 588 OASST2 questions shared by exact text and identifier, 68 pairs survived. Only two met the least restrictive steering condition. | A lexical classifier achieved 0.7132 balanced accuracy on held-out source data and 0.4967 [0.4633, 0.5300] on 300 official responses. The answers differ in length, provider and steering. Exclude it. |
| GLM Flash rounds 1 and 2 | Removing hidden reasoning, likely truncations and repeats left 88.15 MB of unique clean English answers. Screening the relevant prose tasks and linking prior sources left 367 answers totaling 414,279 bytes. | Giving these answers a quarter of the positive training weight lowered official paired ordering against three alternatives from 0.5657 to 0.5523. |
| GPT Luna | There were 67,078 unique English answers in the length band with 40.53 MB. Of 68,048 in-band answers before deduplication, 68,043 had mathematical markup. | Two passed the strict plain-prose screen. Even allowing Markdown left only five candidates. |
| ELI5 and AITA | ELI5 retained 458 answers totaling 1,002,643 bytes from Gemini 3.7, GLM 5.3 and Qwen3.8 Max. Exclude AITA because 145 generations copy titles from unidentified people. | Fitting 370 ELI5 responses gave three-way balanced accuracy of 0.7472 on the other 88, 0.4378 on official answers and 0.4389 on Jessie. No matched Gemini sibling comparison. |
| Shelter | 291 exact-label answers passed screening with 464,570 bytes. A further 62 have a reviewed alias. | One underlying scenario prevents a split by independent prompt. |

## Additional public collections

The second isolated run verified 44,889 raw records in 184,011,386 bytes of data files. The manifest SHA-256 is `dc514a1bf8759ceda4d8f4ad80558d5ac47725774a306e4475a8d266dce5bb89`. Its 55 local members matched. The raw count includes provenance rows and repeated examples.

- [Zek-Takai rounds 3 and 4](https://huggingface.co/datasets/Zek-Takai/glm53-flash-harvest/tree/main/data) contributed 20,537 generations and an equal number of provenance rows. We linked 5,297 rows to earlier rounds. The 12,520 clean distinct visible answers total 46.71 MB. Only 61 multi-turn answers totaling 40,389 bytes passed the stricter prose, stop and prior-ID rules. The source name on some round 4 prompts also refers to GLM 5.2. Keep out.
- [MMLU ProX Lite](https://huggingface.co/datasets/3ae3ae3ae/mmlu-prox-lite-evals) lists MIT. Its 588 English questions each have a Gemini 3.8, GLM 5.3 and GLM Flash Flex response. Removing a repeated stem and a near match with Jessie and trimming choice keys left 440 usable GLM pairs. A lexical fit reached AUC 0.6272 on held-out subjects and 0.5048 on official pairs. Adding it changed the version 7 mixed result by −0.000064 [−0.000322, +0.000167]. The Flex endpoint is also unverified as a substitute for Flash.
- [Figinii emotion situations](https://huggingface.co/datasets/figinii/emotion-situation-pairs), CC BY 4.0, supplied 722 pairs of emotional and neutral narratives and 243 seeds. Of 1,444 narratives, 1,430 passed the screen. The three-way classifier for Kimi, Luna and Sonnet 5 scored 0.8449 on 49 held-out seeds but 0.4156 on official answers. The exact tasks differ across authors.
- [Pyrod3v Kimi STEM](https://huggingface.co/datasets/pyrod3v/Kimi-K3-STEM-Reasoning-750), CC BY 4.0, has 338 checked examples already present among 748. The collector cannot establish which model served the API. Exclude from fitting.
- [Wayne Workman's Kimi history split](https://huggingface.co/datasets/wayneworkman2012/ww2-synthetic-corpus/tree/main/data/ww2_safety_shaped) is available after accepting [the content warning and responsible-use terms](https://huggingface.co/datasets/wayneworkman2012/ww2-synthetic-corpus). The corpus includes hate speech, sexual content, violence, atrocities and deliberately offensive prompts. Retain an equivalent warning on any derivative dataset. Respect upstream attribution and share-alike requirements. The 18,224,714-byte file matched its published SHA-256. All 56,635 records specify Kimi K3 and Apache 2.0 in metadata. Screening the 21,540 answer records separately from refusals and corrections retained 15,596 answers across 318 articles. Giving these examples 25% of positive training weight reduced pairwise ordering on official examples from 0.85078 to 0.84187. The 95% interval for the change was [−0.02895, +0.01114].

The first two batches and the separate WW2 split cover 888,331 raw records and 2,894,257,398 bytes of data files before deduplication. This subtotal excludes archive containers, documentation, model weights and earlier sources. See the [register](../data-sources.md#bulk-downloads) for all six batches and [training volume](#measuring-training-volume) for the encoder.

## Transfer tests on the additional collections

See the [dataset register](../data-sources.md#bulk-downloads) for source revisions, licenses, screening counts and exclusions. All competition comparisons here use the released training examples. Intervals resample prompts. No experiment in this section established a gain for the scoring notebook.

| Source | Independent check | Transfer result |
|---|---|---|
| Swombat personality corpus | 5,964 confirmed final responses across two subsets, 2,765 prose candidates. Word length alone could explain much of the apparent separation. | For 3.7 versus 3.8 Flash the pooled ordering accuracy was 0.473. The larger Gemini test added 0.000064 to the V7 mixed simulation in one seed. |
| Sophron Pander Score | Seven models, 6,227 training panels and 1,227 held-out panels split by proposition. Balanced accuracy was 0.73536 internally and 0.32110 on the same seven official labels. | Gemini 3.1 Pro versus 3.7 Flash reached 0.80147 AUC, yet adding the comparison to V7 gave only +0.00038 [−0.00013, +0.00101]. |
| TinyStories | 275,362 valid Luna and Sol pairs. Both summaries passed the length screen on 38,051 pairs. Training on 21,122 stories gave 82.8% correct ordering on 5,318 held-out stories. | Ordering fell to 59.3% on 150 official prompt pairs. The mixed score was unchanged. |
| Misinformation Resistance Index | 1,017 responses across 11 exact publisher-reported IDs. No independent API logs. | Sol against Terra gave 58% correct ordering and +0.00049 [−0.00015, +0.00117] in mixed accuracy. Other pairs added at most 0.00007. |

[Colton Downing's non-Claude release](https://www.kaggle.com/datasets/coltondowning/ntl-passages-non-claude-classes/versions/1) contains 1,076 distinct responses across 90 original prompt groups. The archive SHA-256 is `62c5412c1f47299cc5a7452795d76063e623d114bd49208ccbf30d138dd15cd8`. Open Pool contains 447. All 629 remaining records come from seven model groups omitted by the pool's fidelity check. After overlap screening, 608 new responses remain on 87 prompts. For diagnostic use keep complete original groups to reduce selection bias. The release lacks per-call served IDs.

## Unified collection

[Chadinsint V1](https://www.kaggle.com/datasets/chadinsint/unified-dataset-name-that-llm/versions/1) contains a public source manifest of 505,860 rows. SHA-256 for the ZIP is `46982e4621368ec10eacb262a8f974a87b45c961a5fb18e14464ca1f8c341957`. SHA-256 for the manifest is `dfd06969d8737ec191c96d8da101d92cd069036127092b73b215fbeb59318044`. Only the manifest was read. Exact and whitespace-normalized answer hashes matched 296,858 of the 412,682 credits to Open Pool against our V25 snapshot. Unmatched hashes can reflect text transformations or version differences. Treat the release as an index and exclude the repackaged text from fitting.

| Upstream credit | Entries |
|---|---:|
| [ahmedberatozer/ntl-pool-v4](https://www.kaggle.com/datasets/ahmedberatozer/ntl-pool-v4) | 71,921 |
| [c0nn1e/ntl-gemini-37-38-flash-matched-pairs](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs) | 8,748 |
| [crtproduction/name-that-llm-open-pool](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool) | 412,682 |
| [dhananjayk2609/ntl-panel-gap-passages-kaggle-benchmarks](https://www.kaggle.com/datasets/dhananjayk2609/ntl-panel-gap-passages-kaggle-benchmarks) | 161 |
| [dhruvtibarewal/nlm-matched-clean](https://www.kaggle.com/datasets/dhruvtibarewal/nlm-matched-clean) | 10,055 |
| [fleongg/ntl-quality-selected-public-svc-pool](https://www.kaggle.com/datasets/fleongg/ntl-quality-selected-public-svc-pool) | 341 |
| [lucasboesen/ntl-free-proxy-generations](https://www.kaggle.com/datasets/lucasboesen/ntl-free-proxy-generations) | 957 |
| [mathleteutd/ntl-12-model-proxy-passages](https://www.kaggle.com/datasets/mathleteutd/ntl-12-model-proxy-passages) | 17 |
| [melvindenishl/ntl-open-pool-v13-snapshot](https://www.kaggle.com/datasets/melvindenishl/ntl-open-pool-v13-snapshot) | 1 |
| [nishantdahal/ntl-handwriting-blend](https://www.kaggle.com/datasets/nishantdahal/ntl-handwriting-blend) | 977 |

## Other sources checked

- [Milleo's Hugging Face collection](https://huggingface.co/datasets/Milleo/namethatllm-combined-pool) reports 458,451 rows across 78 sources, with a separate 300-panel split. Its license is listed as “other”. Map the source rights and check ancestry before any model fit. [Sangram Rout's HALO train](https://huggingface.co/datasets/sangramrout/name-that-llm-halo-train) credits official training examples and Open Pool v20. It adds no established independent generation source.
- [HLDKNotFound](https://huggingface.co/datasets/HLDKNotFound/name-that-llm-dataset) had an empty description. [Halley1812](https://huggingface.co/datasets/halley1812/name-that-llm-artifacts/tree/main/data/external) lists earlier Open Pool versions and repackaged community sets. [Kevlar](https://huggingface.co/datasets/kevlar-ethereal-SOTA/name-that-llm-train-eval/tree/main) listed only metadata and a README. No verified new response set emerged from those three.
- [Dhruv Tibarewal's matched set](https://www.kaggle.com/datasets/dhruvtibarewal/nlm-matched-clean) combines existing sources and proxy additions with label-dependent punctuation filtering. [Oleg Zholobov's wide corpus](https://www.kaggle.com/datasets/olegzholobov/name-that-llm-response-corpus) preserves several sources and mixed rights. [Ppujari's extra CSV](https://www.kaggle.com/datasets/ppujari/name-that-llm-model-attribution-extra) gave no origin or served-model evidence. Use original releases wherever possible.
- [BigDataMark's Hugging Face collection](https://huggingface.co/datasets/bigdatamark/synthid-text-research/blob/main/README.md) reports 80 Gemini 3.7 Flash and 40 Gemini 3.8 Flash answers collected through the web interface in August and September. They all use the same 800-word writing task. That yields one prompt group, with no valid train and validation split by prompt.
- [Lech Mazur's creative writing benchmark](https://github.com/lechmazur/writing) covers both Gemini versions and Kimi but uses much longer constrained stories. The inspected repository did not establish reuse terms. [EQ-Bench](https://eqbench.com/creative_writing.html) and [Arena scores](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) provide comparisons without an established equivalent training panel. The [video QA collection](https://huggingface.co/datasets/JonesLin/video-vqa-sft-mixed) uses Gemini Flash versions on video questions. [MARGO](https://huggingface.co/datasets/gurneetgill/MARGO) carries a noncommercial license. Queries on GitHub, Zenodo, OSF, Figshare, ModelScope and Mendeley Data did not establish an additional rights-cleared, comparable release in this pass.
