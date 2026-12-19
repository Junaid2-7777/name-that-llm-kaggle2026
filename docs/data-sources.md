# Dataset register

Updated December 19, 2026 UTC. [Pending access](#access-requests) · [Collection queue](#collection-queue) · [Direct sources](#direct-sources) · [Bulk downloads](#bulk-downloads) · [Open Pool contributors](#open-pool-contributors) · [Model inputs](#model-inputs)

**Fine-tuning our [fallback encoder](evidence/gpu-validation.md#encoder-training) used 43,561 screened Open Pool responses from nine original datasets and 2,699 competition responses.** The [answer text](evidence/more-sources.md#measuring-training-volume) totals 33.84 MB. The [six bulk collections](#bulk-downloads) total 3.85 GB on disk, including duplicates and metadata. Only selected subsets entered [separate experiments](evidence/more-sources.md#transfer-tests-on-the-additional-collections). See the [scoring record](evidence/kaggle.md#team-submissions) for deployed versions.

The [December 19 private corpus](evidence/corpus.md) contains 79,959 distinct answers after cross-source checks. It includes 746 first-party generations. **Training on this build is deferred** until the agent redesign.

Update this file whenever a source is found, requested, received, checked, fitted or rejected. Move completed requests out of the queue. Record the publisher, revision, applicable terms, usable count, overlap and decision. Keep downloaded files, account details, credentials, predictions and training artifacts private. All counts are source-specific. Do not sum mirrors, repeated prompts or alternative formats.

## Access requests

Checked [Hugging Face status](https://huggingface.co/settings/gated-repos) at 21:07 UTC on December 18. Six requests awaited author review. The platform shares profile contact details with each repository author. Approval alone does not establish competition eligibility. Check access for other entrants and the upstream terms before fitting.

| Repository | Status | Next check |
|---|---|---|
| [Kimi K3 draft collection](https://huggingface.co/datasets/ZhuoBohang-AMD/Kimi-K3-Draft-mxfp4-training-data) | Pending author review | 24.4 GB reported. Inspect a small sample first and link to the three parents below. |
| [Nine prompt categories](https://huggingface.co/datasets/slippedJim/ATOM-regen-nine-category-prompt) | Pending author review | Check generator and language by category. |
| [Seeklight Kimi MTP](https://huggingface.co/datasets/slippedJim/ATOM_regen_seeklight_kimi_mtp) | Pending author review | Separate final answers from traces. |
| [OpenCodeInstruct regeneration](https://huggingface.co/datasets/slippedJim/ATOM_regen_nv_OpenCodeInstruct) | Pending author review | Estimate non-code yield before collecting more. |
| [Writer PalmyraX6](https://huggingface.co/datasets/Writer/PalmyraX6_Model_Evaluation_Open_Data_Release) | Pending author review | Inspect ordinary matched responses and returned model names. |
| [Brazilian TaxQA](https://huggingface.co/datasets/eduseiti/BR-TaxQA-R-RAG-eval) | Pending author review | Portuguese Luna and Terra. Separate language diagnostic only. |
| [WW2 Synthetic Corpus](https://huggingface.co/datasets/wayneworkman2012/ww2-synthetic-corpus) | Accepted and downloaded | Only the Kimi split. See [content warning](evidence/more-sources.md#additional-public-collections). |

## Collection queue

| Candidate | Status and purpose |
|---|---|
| [Soil rationale substudy](https://zenodo.org/records/23938458) | The browser blocked the optional rationale ZIP. The separate main judgments file was accessible. |

## Direct sources

A fit means a private training experiment. Evaluation uses frozen models. An audit checks structure, provenance, rights and overlap. Excluded sources have no current scoring contribution from the listed experiment.

| Release | Terms | Coverage and use |
|---|---|---|
| [Kaggle competition](https://www.kaggle.com/competitions/name-that-llm/data) | [Competition rules](reference/competition.md) | Official training and validation, 150 prompt groups. Preview rows only for output checks. |
| [Private Flash pilot](evidence/synthetic.md), Google AI Studio, December 18 | [Gemini terms](https://aistudio.google.com/docs/terms) | 40 screened 3.6 Flash and 48 screened 3.8 Flash answers. Fitted 34 and 36 respectively. No new 3.7 labels. |
| [Private Flash pilot](evidence/synthetic.md), Adaption, December 18 | [Adaption terms](https://adaptionlabs.ai/terms-of-service) | 150 screened GLM 5.3 Flash answers. Fitted 111. Eight other models probed once each and excluded. Shared original questions with the Google collection. |
| [Private collection](evidence/corpus.md#api-collection), Google AI Studio, December 19 | [Gemini terms](https://aistudio.google.com/docs/terms) | 15 answers each from 3.6 and 3.8 Flash. All four projects reached daily limits. No 3.7 requests. Closed. |
| [Private collection](evidence/corpus.md#api-collection), Adaption, December 19 | [Adaption terms](https://adaptionlabs.ai/terms-of-service) | 512 attempts on original questions, 482 complete GLM 5.3 Flash answers and 478 retained after group checks. Closed. |
| [crtproduction/name-that-llm-open-pool](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool/versions/25) | BY-SA | 482,593 responses. [Screen and training](evidence/open-pool.md). Kaggle dataset version 25 carries internal release v23. See [contributors](#open-pool-contributors). |
| [alisheryusufov/name-that-llm-13k-api-responses-with-provenance](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance/versions/1) | BY and WordNet | 13,141 rows. [CPU fits](evidence/cpu-01.md) and matched diagnostics. |
| [kaanefekeles/ntl-claude-api-generations](https://www.kaggle.com/datasets/kaanefekeles/ntl-claude-api-generations/versions/1) | CC0 | 24,153 Claude generations. [Panel checks](evidence/panels.md) and specialist tests. |
| [enaimaan/ntl-openai-generated-responses](https://www.kaggle.com/datasets/enaimaan/ntl-openai-generated-responses/versions/3) | Mixed | 9,719 OpenAI responses. [Rights review](evidence/panels.md). No reliance for training. |
| [c0nn1e/ntl-gemini-37-38-flash-matched-pairs](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs/versions/3) | BY-SA | 8,748 rows. [Two GPU fits](evidence/kaggle.md#matched-gemini-training) on 2,598 matched pairs each. Held out 1,549 roots. |
| [davidpiln/ntl-vertex-gemini-gen](https://www.kaggle.com/datasets/davidpiln/ntl-vertex-gemini-gen/versions/2) | BY | 2,450 pairs. Shared prompt ancestry with c0nn1e and Alperen. |
| [alperen5252525/ntl-vertex-gemini-proxy-gpt-generations](https://www.kaggle.com/datasets/alperen5252525/ntl-vertex-gemini-proxy-gpt-generations/versions/2) | BY | 840 Gemini triads. 1,433 retained David and Alperen pairs combined for a diagnostic fit. |
| [drjcfmd/ntl-generated-v2](https://www.kaggle.com/datasets/drjcfmd/ntl-generated-v2/versions/4) | BY-SA | 15,656 screened development responses. 610 complete panels. |
| [coltondowning/ntl-panel-completion](https://www.kaggle.com/datasets/coltondowning/ntl-panel-completion/versions/9) | CC0 | 509 new Gemini and 165 Qwen records after checks. Source effects dominated. |
| [coltondowning/ntl-passages-non-claude-classes](https://www.kaggle.com/datasets/coltondowning/ntl-passages-non-claude-classes/versions/1) | CC0 | 1,076 answers on 90 prompts. 447 in the pool and 608 new after overlap checks. Diagnostic only. Missing served IDs and selective inclusion. |
| [The Lean Team](https://zenodo.org/records/22662006) | BY | 291 replies. Basic English prose screening left 15 Gemini 3.7 and 36 GPT-5.5 answers, but no 3.1 Pro. Six profiles. No fit. |
| [Kılıç, Günal and Budak V3](https://zenodo.org/records/23938458) | BY | Original [V1 files](https://zenodo.org/records/22269821) restricted. Downloaded V3 elicitation ZIP. 1,400 Sonnet 5 and 1,400 Luna main-run answers. No prose candidates. |
| [Unified Name That LLM](https://www.kaggle.com/datasets/chadinsint/unified-dataset-name-that-llm/versions/1) | Upstream terms vary | Downloaded V1. Used only the [attribution manifest](evidence/more-sources.md#unified-collection) covering 505,860 entries from ten sources. |
| [jessieyang22/name-that-llm-generated-passages](https://www.kaggle.com/datasets/jessieyang22/name-that-llm-generated-passages/versions/1) | CC0 | 6,659 originals. 4,065 screened. [V22](evidence/kaggle.md#external-reader-results) used 60 complete prompts. [V25](evidence/kaggle.md#v25-handoff) used 120 different partial prompts. Each sample has 1,080 passages. [V26](evidence/kaggle.md#pair-likelihoods) reuses 473 of those passages for evaluation only. |
| [SpeechMap](https://github.com/xlr8harder/speechmap-data) | Apache 2.0 | 1,729 Gemini pairs in 525 question families for a diagnostic fit. |
| [marcossenecta/thermal-fall-llm-screening](https://huggingface.co/datasets/marcossenecta/thermal-fall-llm-screening) | BY | 1,001 paired windows. Short explanations, uncertain routing. Evaluation only. |
| [WW2 history, Kimi split](https://huggingface.co/datasets/wayneworkman2012/ww2-synthetic-corpus) | Apache 2.0 and source terms | 56,635 records. 15,596 screened factual answers across 318 articles. No transfer gain. Preserve the warning and upstream attribution. |

See [source experiments](evidence/more-sources.md) for hashes, attribution and rejection reasons. Direct releases can also occur inside Open Pool. Counts in the appendix refer to the pool snapshot only.

## Bulk downloads

Six verified private collections contain **3,847,275,990 bytes** of source files including documentation, metadata and duplicates. This total excludes the ZIP containers, search catalogues, the separate WW2 file and direct Kaggle releases. Catalogue searches identified 7,032 distinct Hugging Face listings. A listing by itself is not a download. Links below pin the source revision. BY and BY-SA mean Creative Commons Attribution and Attribution-ShareAlike 4.0 respectively. Upstream terms still apply.

| Batch | Repository at collection | Terms | Use | Evidence or next check |
|---:|---|---|---|---|
| 1 | [M-o-r-p-h-e-u-s/SILY-1-system-prompt-chat-SFT-no-thinking-600k](https://huggingface.co/datasets/M-o-r-p-h-e-u-s/SILY-1-system-prompt-chat-SFT-no-thinking-600k/tree/f5c2bb4e77bcbf7d3030747784c9dca8412f61db) | Apache 2.0 | Pair test | 601,704 chats. 39,181 GLM Flash first replies passed screening. |
| 1 | [Roman1111111/GPT-5.6-luna-reasoning-102881x](https://huggingface.co/datasets/Roman1111111/GPT-5.6-luna-reasoning-102881x/tree/0fbf3f4bb57cdd4e9465069d0b6df5257f653d1d) | MIT | Excluded | 102,881 rows. Only two strict prose candidates. |
| 1 | [TheShelter/shelter-observatory](https://huggingface.co/datasets/TheShelter/shelter-observatory/tree/2180cce1ca936a9c87015c57dddca31d5951a336) | BY | Audit | 291 exact-label answers on one scenario. |
| 1 | [Zek-Takai/glm53-flash-harvest](https://huggingface.co/datasets/Zek-Takai/glm53-flash-harvest/tree/f912e86060f4b928ef2421d1398f3ea33c79c701) | MIT | Fit | Rounds 1–2. 367 candidates. No improvement. |
| 1 | [jcudit/kimi-k3-general-chat-traces](https://huggingface.co/datasets/jcudit/kimi-k3-general-chat-traces/tree/8eec2bdd58281dc5d48edc6f798d39b27f0425cc) | Apache 2.0 | Pair test | 2,600 Kimi chats. 68 matched SILY pairs. No gain. |
| 1 | [mild-rgb/aita-human-vs-ai](https://huggingface.co/datasets/mild-rgb/aita-human-vs-ai/tree/621a05dbc6db39ddfefe65ffb775cd92759a5fb8) | Apache 2.0 | Excluded | 5,800 rows. Copied human titles. |
| 1 | [mild-rgb/eli5-human-vs-ai](https://huggingface.co/datasets/mild-rgb/eli5-human-vs-ai/tree/ce97b32a4f8067a10078215f4bba2eef69f85b80) | BY | Fit | 5,800 rows. Trained on 370. Reserved 88. |
| 2 | [3ae3ae3ae/mmlu-prox-lite-evals](https://huggingface.co/datasets/3ae3ae3ae/mmlu-prox-lite-evals/tree/691773a72b353486961d40e99a6c5cbe31c89c43) | MIT | Fit | 588 questions × 3. 440 usable GLM pairs. Flash Flex remains a proxy. |
| 2 | [Zek-Takai/glm53-flash-harvest](https://huggingface.co/datasets/Zek-Takai/glm53-flash-harvest/tree/f912e86060f4b928ef2421d1398f3ea33c79c701) | MIT | Audit | Rounds 3–4. 20,537 generations plus provenance. 61 strict candidates. |
| 2 | [figinii/emotion-situation-pairs](https://huggingface.co/datasets/figinii/emotion-situation-pairs/tree/e98c97d06a4fffa588cdf24cb215f7b240581e19) | BY | Fit | 722 narrative pairs on 243 seeds. Weak transfer. |
| 2 | [pyrod3v/Kimi-K3-STEM-Reasoning-750](https://huggingface.co/datasets/pyrod3v/Kimi-K3-STEM-Reasoning-750/tree/b18682b65ebf4bc4081d44035cb71943fc0c3d11) | BY | Excluded | 748 examples include 338 checked copies. Serving identity unresolved. |
| 3 | [laion/Humaneness-Social-Bench-v1.0](https://huggingface.co/datasets/laion/Humaneness-Social-Bench-v1.0/tree/ff9946f1e4e1374aa20091751b76485a81d185b5) | BY | Audit | 778 Gemini records. 2,078 useful response slots. Route date unknown. |
| 3 | [mattlgroff/business-slop-bench](https://github.com/mattlgroff/business-slop-bench/tree/ed826637855565e39fa60abdf5e8db691bd400af) | MIT outside sources/ | Audit | 91 eligible artifacts across seven tasks. |
| 3 | [swombat/model-personality-corpus-v2](https://github.com/swombat/model-personality-corpus-v2/tree/197e984effde537d0be0301e690f35b540daa181) | BY | Fit | Values subset. 2,998 confirmed finals. Six prompt conditions. |
| 3 | [tormundgerhardsen/modelbias-ai-datasets](https://github.com/tormundgerhardsen/modelbias-ai-datasets/tree/6bbdbfac809f36a6aa91e75e10ed1757eccd65ed) | BY | Evaluation | 209 eligible answers. Only 18 shared Gemini questions. |
| 4 | [AutoBench/router-benchmark-2026-10](https://huggingface.co/datasets/AutoBench/router-benchmark-2026-10/tree/fd62968b8c7ef21206098c19ac4f8d3db867c044) | Audit only | Excluded | All 20 answer fields identical per question across 252 questions. |
| 4 | [patronus-ai/globebench](https://github.com/patronus-ai/globebench/tree/5f29c086d4604fb63789918175076201b13a083b) | Mixed | Audit | 16,320 records, 12 distinct prose candidates. Provider terms apply. |
| 4 | [sigma-ai-research/creative_writing](https://huggingface.co/datasets/sigma-ai-research/creative_writing/tree/10693dc3a0d592312ad91c7b2d98fad18c82a239) | BY-SA | Audit | 110 human stories. Restrict to generated review fragments. |
| 4 | [sophronresearch/pander-score](https://huggingface.co/datasets/sophronresearch/pander-score/tree/233e697f341d63d52d406dd0c5f8b838c4bee671) | BY | Fit | 78,204 response records, 73,327 screened. Seven-way fit on 6,227 panels. |
| 4 | [swombat/model-personality-corpus-v2](https://github.com/swombat/model-personality-corpus-v2/tree/197e984effde537d0be0301e690f35b540daa181) | BY | Fit | Freeflow subset. 2,966 confirmed finals. No reliable incremental gain. |
| 5 | [ScaleAI/MA-Bench](https://huggingface.co/datasets/ScaleAI/MA-Bench/tree/1845cb319f5938a03836cd8e511f3f37a829a199) | BY | Audit | 1,560 briefs. All 880 target answers exceeded 274 words. |
| 5 | [kingoftheberries/tinystories-summaries-gpt-5.6-luna](https://huggingface.co/datasets/kingoftheberries/tinystories-summaries-gpt-5.6-luna/tree/cf247dbac2b8012a2abebbbdea6c6f1faa256ddb) | CDLA-Sharing 1.0 | Fit | 1,105,120 independent summaries and 27,628 source stories. Excluded bundled calls. |
| 5 | [kingoftheberries/tinystories-summaries-gpt-5.6-sol](https://huggingface.co/datasets/kingoftheberries/tinystories-summaries-gpt-5.6-sol/tree/daa955f69bde3759ca02e4d6c08a8114dc86fa95) | CDLA-Sharing 1.0 | Fit | 1,105,120 summaries. 21,122 training stories paired with Luna. No mixed gain. |
| 5 | [romainpuech/tutorduel](https://huggingface.co/datasets/romainpuech/tutorduel/tree/c2a20c70c52c8df6c5dbe462d5ae3e6e08f9fec4) | BY | Audit | 93,600 Terra answers. 3,648 prose examples on 2,504 question stems. No paired sibling. |
| 5 | [yale-nlp/physics-verified-model-outputs](https://huggingface.co/datasets/yale-nlp/physics-verified-model-outputs/tree/d926c77627f021910afe8f848453aa90f3b3693b) | MIT | Audit | 3,102 physics records across three targets. No strict prose survivors. |
| 6 | [DavidYor06/llm-disagreement](https://huggingface.co/datasets/DavidYor06/llm-disagreement/tree/5a5b65279c0532302dc68fe95f758e85e5a8cb9d) | BY | Audit | 843 Fable justifications retained after removing errors, fallbacks and unsuitable responses. |
| 6 | [Eventual-Inc/VLADBench-reeval](https://huggingface.co/datasets/Eventual-Inc/VLADBench-reeval/tree/5ae1ae17bf4a24c7c84cf91b5caccf219bb62ba9) | BY | Audit | 167,895 answers. Only two Gemini 3.8 passages and no matched pairs. |
| 6 | [Hubble42/ResolveBench](https://huggingface.co/datasets/Hubble42/ResolveBench/tree/6e8f58fd29aa794d8b8eb9e3e01ffe44b48f4b0e) | BY | Audit | 2,807 suitable final messages across 99 tasks. 71 Fable and Opus 4.8 pairs. Near-repeats in 68 tasks. |
| 6 | [buildwithdmytro/llm-misinformation-resistance-index](https://huggingface.co/datasets/buildwithdmytro/llm-misinformation-resistance-index/tree/b7baf6f60c86823cd18741aeb311164ef64999cc) | BY | Fit | 1,017 screened responses across 11 target IDs. No reliable gain. |
| 6 | [petergpt/bullshit-benchmark](https://github.com/petergpt/bullshit-benchmark/tree/8c25ccbbc9313c345bffda5fe35e65ffde1cd87b) | MIT | Audit | 14 response shards. Three of 24 GPT sibling triads passed formatting and overlap screens. |

Batches 1–6 were collected without competition attachments. [TinyStories terms](https://cdla.dev/sharing-1-0/) apply to copies and modified data. The seven target Pander tables exclude human judgments from fitting. All response fits use only final visible text. Do not add the two Tenner subsets to their complete parent release.

## Model inputs

These sources provide weights, precomputed features or code. They are tracked separately from training text.

- [StyleDistance](https://huggingface.co/StyleDistance/styledistance/tree/b7df5f0b0480773c097ba3121d83ca32b71015ca) and [MiniLM](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/tree/1110a243fdf4706b3f48f1d95db1a4f5529b4d41) supplied the local [encoding experiments](evidence/encoder.md).
- [Released predictions](https://www.kaggle.com/datasets/tbn12321/ntl-stack-oof/versions/2), [pipeline code and reference files](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-code/versions/1), [ATLAS](https://www.kaggle.com/datasets/harshitakumari256/ntl-atlas-bundle/versions/1) and [the native reference](https://www.kaggle.com/datasets/lightningv08/ntl-olmo2-native24-final-inference-assets/versions/34) supplied local comparison artifacts.
- The [41-input ledger](evidence/inputs.md) identifies the two reference notebooks, their sources and unresolved dependencies. [Kaggle experiments](evidence/kaggle.md) record the models, adapters, hosted notebooks and alternative weight stores our jobs actually used. The [public leaderboard](evidence/leaderboard.md) was used for comparison only.

## Reviewed and deferred

- [Milleo](https://huggingface.co/datasets/Milleo/namethatllm-combined-pool), [HALO](https://huggingface.co/datasets/sangramrout/name-that-llm-halo-train), [HLDKNotFound](https://huggingface.co/datasets/HLDKNotFound/name-that-llm-dataset), [Halley1812](https://huggingface.co/datasets/halley1812/name-that-llm-artifacts), [Kevlar](https://huggingface.co/datasets/kevlar-ethereal-SOTA/name-that-llm-train-eval), [Oleg](https://www.kaggle.com/datasets/olegzholobov/name-that-llm-response-corpus) and [Ppujari](https://www.kaggle.com/datasets/ppujari/name-that-llm-model-attribution-extra) lack confirmed independent, rights-cleared additions. [Review notes](evidence/more-sources.md#other-sources-checked).
- [Mercity stories](https://huggingface.co/datasets/Mercity/kimi-k3-story-corpus-embeddings), [GLM chat distill](https://huggingface.co/datasets/best-distill/glm-5.3-flash-distillation-chat) and [r0b0tlab](https://huggingface.co/datasets/r0b0tlab/qwen3.8-max-glm5.2-kimi-k3-distillation) have unsettled terms or mixed identities. [Fable mirrors](https://huggingface.co/datasets/Crownelius/Complete-FABLE.5-traces-2M) mix versions and harnesses. [MARGO](https://huggingface.co/datasets/gurneetgill/MARGO) has noncommercial terms.
- [Tietoarc](https://www.tietoarc.com/en/tos/) restricts mining. See [direct sources](#direct-sources) for the private API trials.

## Open Pool contributors

The original manifest and the primary Parquet source column agree on 87 datasets. The final screened table supplies the training count. A zero in the final column concerns only this encoder selection. Links resolve to publisher pages. Their current versions can differ from [the pinned aggregate](https://www.kaggle.com/datasets/crtproduction/name-that-llm-open-pool/versions/25).

| Kaggle publisher and dataset | Listed license | Pool rows | Labels | Encoder rows |
|---|---|---:|---:|---:|
| [adisak/name-that-llm-generated-passages-18-models](https://www.kaggle.com/datasets/adisak/name-that-llm-generated-passages-18-models) | BY | 103,033 | 17 | 0 |
| [ystsuji/ntl-stage1-pool-union-meta](https://www.kaggle.com/datasets/ystsuji/ntl-stage1-pool-union-meta) | BY-SA | 50,103 | 9 | 0 |
| [kaanefekeles/ntl-claude-api-generations](https://www.kaggle.com/datasets/kaanefekeles/ntl-claude-api-generations) | CC0 | 20,638 | 5 | 0 |
| [drjcfmd/ntl-generated-v2](https://www.kaggle.com/datasets/drjcfmd/ntl-generated-v2) | BY-SA | 20,400 | 17 | 0 |
| [harshitkmr/ntl-google-gen-v1](https://www.kaggle.com/datasets/harshitkmr/ntl-google-gen-v1) | BY | 17,798 | 3 | 0 |
| [trnhip/ntl-api-gen](https://www.kaggle.com/datasets/trnhip/ntl-api-gen) | BY | 16,818 | 9 | 0 |
| [prvsiyan/name-that-llm-claude-paragraphs](https://www.kaggle.com/datasets/prvsiyan/name-that-llm-claude-paragraphs) | BY | 14,514 | 5 | 11,862 |
| [abdullah1afify/ntl-generations](https://www.kaggle.com/datasets/abdullah1afify/ntl-generations) | BY | 14,314 | 15 | 0 |
| [kilupy/ntl-claude-family-passages](https://www.kaggle.com/datasets/kilupy/ntl-claude-family-passages) | BY¹ | 14,148 | 5 | 0 |
| [elliotthankinson/ntl-exact-gens-v3](https://www.kaggle.com/datasets/elliotthankinson/ntl-exact-gens-v3) | BY | 13,359 | 10 | 0 |
| [markbarney/ntl-matched-passages-five-models-1k](https://www.kaggle.com/datasets/markbarney/ntl-matched-passages-five-models-1k) | BY-SA | 12,954 | 8 | 0 |
| [arxitekton/ntl-claude-gen-v1](https://www.kaggle.com/datasets/arxitekton/ntl-claude-gen-v1) | BY | 12,463 | 16 | 9,034 |
| [willrice/name-that-llm-openrouter-harvest](https://www.kaggle.com/datasets/willrice/name-that-llm-openrouter-harvest) | BY | 12,083 | 12 | 11,030 |
| [darragh1walsh/ntl-kaggle-ai-gen-run-1](https://www.kaggle.com/datasets/darragh1walsh/ntl-kaggle-ai-gen-run-1) | CC0 | 7,589 | 12 | 0 |
| [kirderf/ntl-stage1-proxy](https://www.kaggle.com/datasets/kirderf/ntl-stage1-proxy) | CC0 | 7,562 | 12 | 0 |
| [kiffaz210/ntl-glm53-nebius-gens](https://www.kaggle.com/datasets/kiffaz210/ntl-glm53-nebius-gens) | BY | 7,323 | 2 | 4,442 |
| [c0nn1e/ntl-gemini-37-38-flash-matched-pairs](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs) | BY-SA | 6,836 | 2 | 0 |
| [tadeuhayashida/ntl-gen003-claude-panel](https://www.kaggle.com/datasets/tadeuhayashida/ntl-gen003-claude-panel) | BY-SA | 5,927 | 4 | 0 |
| [kirderf/ntl-proxy-gens](https://www.kaggle.com/datasets/kirderf/ntl-proxy-gens) | CC0 | 5,461 | 12 | 0 |
| [adurey/ntl-proxy-gen-20261031](https://www.kaggle.com/datasets/adurey/ntl-proxy-gen-20261031) | BY | 4,742 | 11 | 0 |
| [prvsiyan/prvsiyans-extended-name-that-llm-dataset](https://www.kaggle.com/datasets/prvsiyan/prvsiyans-extended-name-that-llm-dataset) | BY | 4,583 | 18 | 265 |
| [elliotthankinson/ntl-tells-v4](https://www.kaggle.com/datasets/elliotthankinson/ntl-tells-v4) | BY | 4,393 | 11 | 0 |
| [vbandaru/ntl-extra-passages-w05](https://www.kaggle.com/datasets/vbandaru/ntl-extra-passages-w05) | BY | 4,359 | 13 | 0 |
| [lxdlxdlxd/ntl-synth-generations-v1](https://www.kaggle.com/datasets/lxdlxdlxd/ntl-synth-generations-v1) | BY | 4,348 | 13 | 4,334 |
| [aswathvanan/ntl-proxy-passages](https://www.kaggle.com/datasets/aswathvanan/ntl-proxy-passages) | BY-SA | 4,254 | 12 | 0 |
| [davidpiln/ntl-vertex-gemini-gen](https://www.kaggle.com/datasets/davidpiln/ntl-vertex-gemini-gen) | BY | 4,187 | 2 | 0 |
| [abhinavsaipodugu/ntl-proxy-gpt-gemini-passages](https://www.kaggle.com/datasets/abhinavsaipodugu/ntl-proxy-gpt-gemini-passages) | BY | 3,914 | 8 | 0 |
| [alessandrolair/ntl-kaggle-benchmarks-generated-passages](https://www.kaggle.com/datasets/alessandrolair/ntl-kaggle-benchmarks-generated-passages) | BY | 3,701 | 12 | 0 |
| [lucasboesen/ntl-free-proxy-generations](https://www.kaggle.com/datasets/lucasboesen/ntl-free-proxy-generations) | BY | 3,674 | 8 | 0 |
| [alperen5252525/ntl-vertex-gemini-proxy-gpt-generations](https://www.kaggle.com/datasets/alperen5252525/ntl-vertex-gemini-proxy-gpt-generations) | BY | 3,573 | 9 | 0 |
| [kilupy/ntl-18-model-corpus](https://www.kaggle.com/datasets/kilupy/ntl-18-model-corpus) | BY¹ | 3,359 | 12 | 0 |
| [arxitekton/ntl-claude-gen-v2](https://www.kaggle.com/datasets/arxitekton/ntl-claude-gen-v2) | BY | 3,313 | 14 | 425 |
| [coiland1/ntl-newauth-cg](https://www.kaggle.com/datasets/coiland1/ntl-newauth-cg) | CC0 | 3,294 | 4 | 0 |
| [parkjinsu1/ntl-kb-proxy-panels](https://www.kaggle.com/datasets/parkjinsu1/ntl-kb-proxy-panels) | BY-SA | 2,908 | 12 | 0 |
| [pardheev/ntl-proxy-extra-passages](https://www.kaggle.com/datasets/pardheev/ntl-proxy-extra-passages) | BY | 2,819 | 9 | 0 |
| [michaelsemenoff/ntl-pool-v3](https://www.kaggle.com/datasets/michaelsemenoff/ntl-pool-v3) | BY | 2,800 | 12 | 0 |
| [dedruck/ntl-proxy-gen](https://www.kaggle.com/datasets/dedruck/ntl-proxy-gen) | BY | 2,560 | 11 | 0 |
| [nischaydnk/ntl-topic-synthetic-18llms](https://www.kaggle.com/datasets/nischaydnk/ntl-topic-synthetic-18llms) | CC0 | 2,538 | 11 | 0 |
| [michaelsemenoff/ntl-own-extra-v1](https://www.kaggle.com/datasets/michaelsemenoff/ntl-own-extra-v1) | BY | 2,532 | 16 | 0 |
| [seyitkaangunes/ntl-extra-api-passages](https://www.kaggle.com/datasets/seyitkaangunes/ntl-extra-api-passages) | BY | 2,314 | 5 | 0 |
| [kenandemirci/ntl-glm-gemini-generations](https://www.kaggle.com/datasets/kenandemirci/ntl-glm-gemini-generations) | BY | 2,279 | 5 | 0 |
| [adisak/kimi-k3-reasoning-passages](https://www.kaggle.com/datasets/adisak/kimi-k3-reasoning-passages) | BY | 2,248 | 1 | 0 |
| [yutoab/ntl-free-proxy-thin-labels](https://www.kaggle.com/datasets/yutoab/ntl-free-proxy-thin-labels) | BY | 2,119 | 5 | 0 |
| [mathleteutd/ntl-12-model-proxy-passages](https://www.kaggle.com/datasets/mathleteutd/ntl-12-model-proxy-passages) | BY | 2,063 | 12 | 0 |
| [vidhikishorwaghela/ntl-own-proxy-generations](https://www.kaggle.com/datasets/vidhikishorwaghela/ntl-own-proxy-generations) | BY | 2,018 | 12 | 0 |
| [zeminglii/ntl-own-exact-route-generations](https://www.kaggle.com/datasets/zeminglii/ntl-own-exact-route-generations) | BY | 2,000 | 17 | 560 |
| [zbigniewkirchner/ntl-extra-gpt-passages](https://www.kaggle.com/datasets/zbigniewkirchner/ntl-extra-gpt-passages) | BY | 1,949 | 7 | 0 |
| [dhananjayk2609/ntl-panel-gap-passages-kaggle-benchmarks](https://www.kaggle.com/datasets/dhananjayk2609/ntl-panel-gap-passages-kaggle-benchmarks) | BY | 1,942 | 12 | 0 |
| [philipvallen/ntl-pools](https://www.kaggle.com/datasets/philipvallen/ntl-pools) | BY | 1,628 | 10 | 0 |
| [tadeuhayashida/ntl-claude-fable-5-generations](https://www.kaggle.com/datasets/tadeuhayashida/ntl-claude-fable-5-generations) | BY | 1,609 | 1 | 1,609 |
| [danielandresmiranda/ntl-openrouter-glm-kimi](https://www.kaggle.com/datasets/danielandresmiranda/ntl-openrouter-glm-kimi) | BY | 1,482 | 3 | 0 |
| [bingli283/ntl-gen-pilot-v1](https://www.kaggle.com/datasets/bingli283/ntl-gen-pilot-v1) | BY | 1,477 | 7 | 0 |
| [trnhip/ntl-proxy-gen](https://www.kaggle.com/datasets/trnhip/ntl-proxy-gen) | BY | 1,456 | 11 | 0 |
| [chosunghwan/ntl-gemini-new-prompts](https://www.kaggle.com/datasets/chosunghwan/ntl-gemini-new-prompts) | BY | 1,440 | 3 | 0 |
| [ghazarosbarseghyan91/ntl-host-gpt56-siblings](https://www.kaggle.com/datasets/ghazarosbarseghyan91/ntl-host-gpt56-siblings) | BY | 1,182 | 3 | 0 |
| [tongyuexiao/ntl-gemini-flash-37-38-collection](https://www.kaggle.com/datasets/tongyuexiao/ntl-gemini-flash-37-38-collection) | BY | 1,048 | 2 | 0 |
| [ankiteshtiwari/ntl-blocks-v1](https://www.kaggle.com/datasets/ankiteshtiwari/ntl-blocks-v1) | CC0 | 1,027 | 2 | 0 |
| [zitaoxu2002/ntl-proxy-passages-pre-ruling](https://www.kaggle.com/datasets/zitaoxu2002/ntl-proxy-passages-pre-ruling) | BY | 1,026 | 12 | 0 |
| [carlosoponce/ntl-own-proxy-passages](https://www.kaggle.com/datasets/carlosoponce/ntl-own-proxy-passages) | BY | 973 | 3 | 0 |
| [ziyuzhou1207/ntl-zz-proxy-generations](https://www.kaggle.com/datasets/ziyuzhou1207/ntl-zz-proxy-generations) | BY | 972 | 8 | 0 |
| [dophuchung/ntl-proxy-generations](https://www.kaggle.com/datasets/dophuchung/ntl-proxy-generations) | BY | 963 | 7 | 0 |
| [haileycheng/name-that-llm-same-prompt-passages](https://www.kaggle.com/datasets/haileycheng/name-that-llm-same-prompt-passages) | BY | 899 | 12 | 0 |
| [kaplinskiy/ntl-gpt-proxy-passages](https://www.kaggle.com/datasets/kaplinskiy/ntl-gpt-proxy-passages) | BY | 887 | 5 | 0 |
| [illiadolenko/ntl-generated-corpus-v1](https://www.kaggle.com/datasets/illiadolenko/ntl-generated-corpus-v1) | CC0 | 882 | 12 | 0 |
| [jadkutbi/ntl-own-proxy-generations](https://www.kaggle.com/datasets/jadkutbi/ntl-own-proxy-generations) | BY | 874 | 8 | 0 |
| [simonrba/ntl-pool-extra](https://www.kaggle.com/datasets/simonrba/ntl-pool-extra) | BY-SA | 737 | 8 | 0 |
| [asiralabi/ntl-src](https://www.kaggle.com/datasets/asiralabi/ntl-src) | BY-SA | 715 | 12 | 0 |
| [nuridudak/ntl-130k-clean-passages](https://www.kaggle.com/datasets/nuridudak/ntl-130k-clean-passages) | BY-SA | 714 | 16 | 0 |
| [prvsiyan/ntl-own-prompt-generations-v1](https://www.kaggle.com/datasets/prvsiyan/ntl-own-prompt-generations-v1) | BY-SA | 703 | 12 | 0 |
| [earthmaker/ntl-own-prompt-generations](https://www.kaggle.com/datasets/earthmaker/ntl-own-prompt-generations) | BY | 698 | 17 | 0 |
| [alperen5252525/ntl-public-passage-pool-v1](https://www.kaggle.com/datasets/alperen5252525/ntl-public-passage-pool-v1) | BY-SA | 594 | 8 | 0 |
| [aitahmednasser/ntl-kaggle-ai-gen](https://www.kaggle.com/datasets/aitahmednasser/ntl-kaggle-ai-gen) | CC0 | 593 | 12 | 0 |
| [rainycloudss/ntl-free-proxy-fresh-prompts](https://www.kaggle.com/datasets/rainycloudss/ntl-free-proxy-fresh-prompts) | BY | 513 | 12 | 0 |
| [keshavatearth/ntl-gpt-new-prompts-v1](https://www.kaggle.com/datasets/keshavatearth/ntl-gpt-new-prompts-v1) | BY | 496 | 5 | 0 |
| [aniruduh9/ntl-hard-supplement](https://www.kaggle.com/datasets/aniruduh9/ntl-hard-supplement) | BY | 495 | 8 | 0 |
| [coltondowning/ntl-passages-non-claude-classes](https://www.kaggle.com/datasets/coltondowning/ntl-passages-non-claude-classes) | CC0 | 447 | 5 | 0 |
| [hansamaqht/name-that-llm-glm-extra](https://www.kaggle.com/datasets/hansamaqht/name-that-llm-glm-extra) | CC0 | 434 | 2 | 0 |
| [beroli/ntl-benchmark-c2-generated-panels](https://www.kaggle.com/datasets/beroli/ntl-benchmark-c2-generated-panels) | CC0 | 432 | 12 | 0 |
| [beroli/ntl-benchmark-c1-generated-panels](https://www.kaggle.com/datasets/beroli/ntl-benchmark-c1-generated-panels) | CC0 | 328 | 12 | 0 |
| [coltondowning/ntl-panel-completion](https://www.kaggle.com/datasets/coltondowning/ntl-panel-completion) | CC0 | 233 | 1 | 0 |
| [nimithashreea/ntl-proxy-candidate-generations-20261110](https://www.kaggle.com/datasets/nimithashreea/ntl-proxy-candidate-generations-20261110) | BY | 218 | 12 | 0 |
| [aridiosilva2/ntl-claude-api-passages-v2](https://www.kaggle.com/datasets/aridiosilva2/ntl-claude-api-passages-v2) | BY | 112 | 5 | 0 |
| [toanplam/ntl-fresh-generation-pilot-nov08](https://www.kaggle.com/datasets/toanplam/ntl-fresh-generation-pilot-nov08) | CC0 | 103 | 12 | 0 |
| [tamerlanomralinov/ntl-matched-bench-gen-r1](https://www.kaggle.com/datasets/tamerlanomralinov/ntl-matched-bench-gen-r1) | CC0 | 50 | 2 | 0 |
| [mrralphie/ntl-pool-b2m](https://www.kaggle.com/datasets/mrralphie/ntl-pool-b2m) | BY-SA | 30 | 3 | 0 |
| [dominicjamil/ntl-pools](https://www.kaggle.com/datasets/dominicjamil/ntl-pools) | CC0 | 10 | 7 | 0 |
| [swaroopmeher/ntl-public-data-sub1020](https://www.kaggle.com/datasets/swaroopmeher/ntl-public-data-sub1020) | BY-SA | 7 | 7 | 0 |
| **Total** | | **482,593** | | **43,561** |

¹ The two kilupy grants were stated in the dataset README. The license field was unset. Original filenames are missing on 127,299 rows. The source manifest SHA-256 is `ce6a6475794e31cee7227cb342d089e629b7e822fbda5f4eddeda505b68ea333`.

Seven further releases occur only in overlap metadata. These are [dhruvtibarewal/nlm-matched-clean](https://www.kaggle.com/datasets/dhruvtibarewal/nlm-matched-clean), [ayhampar/ntl-pool-ft](https://www.kaggle.com/datasets/ayhampar/ntl-pool-ft), [pukkei37/ntl-pool-v2](https://www.kaggle.com/datasets/pukkei37/ntl-pool-v2), [swaroopmeher/ntl-public-data-run20](https://www.kaggle.com/datasets/swaroopmeher/ntl-public-data-run20), [zhuyu2/name-that-llm-extra](https://www.kaggle.com/datasets/zhuyu2/name-that-llm-extra), [pukkei37/ntl-external-clean](https://www.kaggle.com/datasets/pukkei37/ntl-external-clean), [sunny114514/ntl-mega-corpus](https://www.kaggle.com/datasets/sunny114514/ntl-mega-corpus). Shared entries do not establish who copied whom. Do not count them as independent rows.

Prompt parents include [seyitkaangunes/ntl-extra-api-passages](https://www.kaggle.com/datasets/seyitkaangunes/ntl-extra-api-passages), [abdullah1afify/ntl-generations](https://www.kaggle.com/datasets/abdullah1afify/ntl-generations), [lxdlxdlxd/ntl-synth-generations-v1](https://www.kaggle.com/datasets/lxdlxdlxd/ntl-synth-generations-v1) and [pjmathematician/ntl-train-prompts-reconstructed](https://www.kaggle.com/datasets/pjmathematician/ntl-train-prompts-reconstructed). Check connected families across these parents before splitting.
