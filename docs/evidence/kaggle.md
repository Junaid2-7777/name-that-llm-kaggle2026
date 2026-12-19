# Kaggle scoring and rehearsal record

## Team submissions

**Checked December 19, 2026 at 07:11 UTC** on [team submissions](https://www.kaggle.com/competitions/name-that-llm/submissions). All five December 18 submissions succeeded. V11 leads at **0.721**, up 0.011 from V7 and 0.031 below the minimum. V19 scored **0.719**, down 0.002 from V11. Several stages changed together and their hidden execution remains unknown. The difference cannot identify which stages helped. No new submission appeared on December 19 and no final version was manually selected. Check live quota before any further attempt.

Times are UTC on December 18 unless marked otherwise. They record when success was observed. A notebook version number identifies a saved run. The attempt column counts only notebooks submitted for competition scoring.

| Attempt | Private notebook and version | Status | Public balanced accuracy | Quota before | Manual selection |
|---|---|---|---:|---:|---|
| 1 | NTL Calibrated Qwen ensemble v1 | Succeeded by 13:15 | 0.642 | 5 | None |
| 2 | NTL Extended model validation v4 | Succeeded by 15:45 | 0.679 | 4 | None |
| 3 | NTL Extended model validation v7 | Succeeded by 16:46 | 0.710 | 3 | None |
| 4 | NTL Extended model validation v11 | Succeeded by 23:33 | 0.721 | 2 | None |
| 5 | NTL Extended model validation v19 | Succeeded by Dec 19, 07:11 | 0.719 | 1 | None |

## Pair likelihoods

On December 19 the [private V26 run](https://www.kaggle.com/code/junaidahamed7777/ntl-extended-model-validation?scriptVersionId=384784345) completed all three stages in 5,578.8 seconds on two T4s with internet off. Both numerical files matched the SHA-256 digests in the log. We verified positions, lengths, shapes, finite values and the Gemini token means. The run used no scoring attempt. The measurements remain separate from the [private text corpus](corpus.md). Refitting and further comparisons wait for the redesign.

The Gemini stage measured both versions on 473 external passages from [V22](#external-reader-results) and [V25](#sparse-reader-results). Only reader scores route decisions. Extra true Gemini rows support a separate discrimination check. GLM supplied 512 references on released training data. The Kimi pass covered 504 of those rows, including all 334 priority contrasts, within 67,486 token positions. Both sides omitted the published layer-69 classifier because it may have seen the training labels. These counts measure coverage. They give no accuracy estimate.

### Earlier local comparisons

The first comparison used only scores already available on the workstation. A regularized adjustment combined disagreements between six readers, relative scores for the other labels, length and the available ATLAS or GLM evidence. Training folds excluded entire prompts. We kept the same pair shortlist and inference cost, preserved pair mass and left the other scores unchanged. The unchanged six-reader replay reproduced **0.789237** across 24 mixed layouts. It omits some live components and may inherit upstream training exposure. These are repeated development comparisons on 150 released prompts.

| Combined adjustment | Eligible decisions | Fixed | Lost | Change in balanced accuracy | 95% prompt interval |
|---|---:|---:|---:|---:|---:|
| Gemini 3.7 vs 3.8 | 1,282 | 42 | 67 | −0.001429 | [−0.003364, +0.000550] |
| Kimi vs either GLM | 150 | 2 | 3 | −0.000037 | [−0.000411, +0.000303] |
| GLM vs GLM Flash | 15 | 0 | 0 | 0 | [0, 0] |
| Kimi vs Fable | 118 | 0 | 4 | −0.000317 | [−0.000675, −0.000056] |

The intervals resample whole prompts 5,000 times across three seeds and eight layouts per seed. The same passage can appear more than once. None earned a change to inference. The [synthetic pilot](synthetic.md#what-the-new-data-can-address) identified the Gemini confusion but did not supply the missing 3.7 comparison.

Before the dataset-only phase, a second local comparison added two reference versions to the Gemini likelihood calculation. On mixed layouts it fixed 13 decisions and lost six. The gain was +0.000447 [−0.000097, +0.001035], log loss rose 0.000244 and groups of four lost 0.000460. Four reference scores for Kimi against GLM lost 0.000263. The GLM siblings showed no change. The position budget used character-based length estimates. Keep the deployed rule.

## V25 handoff

The [private V25 run](https://www.kaggle.com/code/junaidahamed7777/ntl-extended-model-validation?scriptVersionId=384733728) succeeded in 7,526.4 seconds. We verified the saved archive against the SHA-256 in the job log, checked all 20 score matrices and reproduced the reported model blend and group assignments. It has no competition submission file.

| Version | Role | How to interpret it |
|---|---|---|
| [V19](#combined-rehearsal) | Latest scoring attempt | [0.719 public](#team-submissions). Actual coverage of optional stages remains unknown. |
| [V22](#external-reader-results) | External reader comparison | 0.57037 before assignment and 0.72870 after grouping on 60 complete prompts. These scores exclude the late specialists. |
| [V24](#large-batch-rehearsal) | Unsubmitted scoring candidate | Passed a three-row preview with recovery and timing changes. Hidden runtime remains unknown. |
| V25 | External reader comparison | Same V19 reader blend as V22. We kept 1–17 answers per prompt **before inference** on 120 different prompts. [Measured 0.64216 after assignment](#sparse-reader-results). |

V25 uses 12 prompts at each width of 1, 2, 4, 6, 8, 10, 12, 14, 16 and 17 answers. The two 1,080-passage samples have no prompts in common.

**Why the estimate was about 0.66.** We kept V22’s reader predictions fixed, split each of its 60 actual prompts into two subsets and respected the original inferred group boundaries during assignment. Matching V25’s group sizes gave 0.66389, 0.66204 and 0.66019 across three layouts, averaging **0.66204**. The models still saw the original context. V25 changes both the prompts and the context available to the readers. The replay estimates sensitivity to grouping. It cannot establish a regression or predict a leaderboard result.

The measurement was 0.01988 below that projection. Compare weights **within** the same 1,080 passages. See [next steps](../plan.md#next-experiment).

## First three scoring runs

The first offline preview on two T4 cards completed the [four readers](gpu-validation.md) and validated a three-row Parquet file against the preview IDs. The inference script took 190.5 seconds. Correlations between the three stage-one readers and published training log scores on 54 diagnostic passages were 0.96892, 0.97281 and 0.99995. The fourth reader uses full training weights for prediction, so we excluded it from that check. The preview verifies compatibility only. A scoring rerun receives a different test file.

The second preview completed in 16 min 31 s. It verified all six readers and the style adjustment. The recomputed 300 GLM training responses yielded a held-out pair AUC of 0.78738 and log loss of 0.55734. The published columns yielded 0.79498 and 0.55282 on the same prompt folds. The refit passed the discrimination check. None of the three preview rows reached the GLM threshold. Scoring coverage and use of optional stages during the hidden rerun remain unknown.

Version 4 gained 0.037 over the initial public score. The corresponding mixed-size replay increased by 0.03353. Several stages changed together. This one pair of scores cannot isolate how much came from the larger readers, GLM or the style comparison. In particular, the gap of 0.06882 between its replay and its public result is specific to this comparison.

The third preview completed in 23 min 48 s. It verified both likelihood passes on the 449 relevant training passages and fitted the style adjustment. The three preview passages again left the optional queue empty. The output has the correct three IDs. The hidden runtime, queue size and actual use of optional stages are unknown.

Version 7 improved our public score by 0.031 to **0.710**. The corresponding mixed-size training replay improved by 0.02822 to 0.77604. Across the first three runs, the difference between that replay and our public score ranged from 0.06604 to 0.07229. Three related experiments do not establish a reliable adjustment for future estimates.

## Additional readers

A separate private rehearsal loaded [Qwen3.8 27B](https://www.kaggle.com/models/ugvfpdcuwfnh/qwen3-8-27b) in 138 seconds, converting the text backbone to NF4 with [bitsandbytes](https://pypi.org/project/bitsandbytes/0.51.0/). Two adapters from the [published weights](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-weights/versions/1) share that backbone. The first agreed with 70 of 72 reference decisions, with a log-score correlation of 0.99993. It processed those probes and the three preview rows in 53.9 seconds. Peak allocations were 8,132 and 8,026 MiB. The adapted reader also completed the preview. These tests do not cover hidden batch sizes.

## Paired simulations

The table uses three five-fold prompt splits and eight draws per split for each thinned layout. It holds the [published reader predictions](reader-audit.md#source-and-verification) fixed across layouts. Each comparison uses the same rows and adaptive grouping. Changes in the draws explain differences from the [earlier stress test](gpu-validation.md#sparse-and-corrupted-groups).

| Answers per prompt | Four readers | Six readers | Six plus GLM | With style adjustment |
|---|---:|---:|---:|---:|
| 2 | 0.68270 | 0.69542 | 0.70522 | 0.71188 |
| 4 | 0.69707 | 0.71603 | 0.72493 | 0.73014 |
| 9 | 0.72653 | 0.74055 | 0.75009 | 0.75645 |
| Mixed sizes | 0.71429 | 0.73560 | 0.74258 | 0.74782 |
| All available | 0.80368 | 0.81480 | 0.82826 | 0.83405 |

The likelihood correction redistributes probability between GLM-5.3 and GLM-5.3 Flash when their combined probability reaches 0.20. It uses the published GLM-5.3 likelihood features. The final adjustment compares typography and sentence structure against other inferred answers. We trained that adjustment on inner prompt folds using several group sizes. Splitting inferred groups larger than 18 into singletons changed six full-panel decisions over the three seeds, lowering the full-panel simulation from 0.83455 to 0.83405. No thinned group exceeded 18.

On mixed sizes the improvement from four readers to six plus GLM was 2.83 percentage points. A paired bootstrap resampling 150 prompts 5,000 times gave a 95% interval of 1.73 to 3.92 points. The incremental style gain was 0.52 points with an interval of 0.17 to 0.90 points. Upstream training, source selection and any neighboring examples already used by a reader are outside these intervals. The original reader folds may differ from the calibration splits. These are exploratory local measurements. They cannot establish a Kaggle score.

## Likelihood transfer

The [GLM-5.3 INT4 store](https://www.kaggle.com/models/rameshln/ntl-glm53-int4-store) by Ramesh Arvind streamed all 78 layers on Kaggle. With 512 reference passages and 89,428 tokens the run took 609 seconds and peaked at 3,687 MiB per GPU. The average token log probability had correlation 0.99926 to its published counterpart. Its maximum absolute difference of 0.11558 exceeded the 0.05 substitution limit. We rejected direct substitution and switched to fitting the likelihood classifier on training examples recomputed with the inference code. Check discrimination on held-out prompts and retain a complete earlier candidate on failure.

The published Flash features came from a different quantization than the [Flash INT4 store](https://www.kaggle.com/models/rameshln/ntl-glm53-flash-int4-store). The following paired simulation uses the published features. We measured transfer to the mounted models separately.

| Answers per prompt | GLM alone | Both models, two labels | Both models, three labels |
|---|---:|---:|---:|
| 2 | 0.71188 | 0.73066 | 0.74040 |
| 4 | 0.73014 | 0.74661 | 0.75858 |
| 9 | 0.75645 | 0.77258 | 0.78395 |
| Mixed sizes | 0.74782 | 0.76532 | 0.77604 |
| All available | 0.83405 | 0.85381 | 0.86594 |

The three-label method updates relative odds among Claude Fable, GLM-5.3 and GLM-5.3 Flash if their combined probability reaches 0.35. It preserves their total probability. Both models score the same whole passages. The style adjustment follows assignment as above. Mixed-size balanced accuracy improved by 2.82 percentage points over the single model with a paired 95% interval from 2.16 to 3.51 points. The improvement held over 96 thinned trials that reused the same 150 prompts. Extending the correction to all 18 authors worsened log loss. A separate adjustment within model families reversed direction across group sizes. We excluded both alternatives.

Even perfect decisions within the Claude, Gemini and GPT families would raise this mixed-size result only to 0.9108 with the other errors unchanged. To reach 0.950 on that simulation we would also need to correct mistakes across families or elsewhere.

## Refit on Kaggle

The large Flash rehearsal finished the model computation on 1,235 released passages with 216,113 tokens in 800 seconds. Peak allocation was 10,579 MiB. Its correlation check failed on the discrimination statistic (0.9117) and top-token frequency (0.9405) across the 300 GLM passages. Both fell below 0.95, so the old Flash features cannot be substituted directly. A comparison using freshly fitted models gave pair AUC of 0.8492, up from 0.8124 on the older Flash features. Log loss fell from 0.5308 to 0.4792.

In version 7 we recomputed both models on all 449 labeled responses from the three target authors. We compared the old and new features on the same five held-out prompt folds. The deployed classifier then refits on all 449 responses. It uses the same implementation and quantization for those examples and for the requested predictions.

| Diagnostic | Published features | Recomputed features |
|---|---:|---:|
| AUC for GLM vs Flash by difference in mean log probabilities | 0.99111 | 0.99258 |
| Balanced accuracy among Fable, GLM and Flash | 0.76603 | 0.77491 |
| Three-author log loss | 0.57930 | 0.57500 |

These diagnostics measure a conditional three-author comparison on released examples. They exclude the effect of missing the correct shortlist and the other 15 authors. They do not qualify for the team minimum.

## Further checks on released examples

Version 8 was a diagnostic run on two T4 GPUs. It did not write a submission. On 108 passages from six prompts, [Dhruv Tibarewal’s two-stage adapters](https://www.kaggle.com/datasets/dhruvtibarewal/nlm-l24-adapters-v5/versions/1) completed in 127 seconds for Qwen3 14B and 64 seconds for Qwen3 8B including loading. The [e162 adapter](https://www.kaggle.com/datasets/nischaydnk/ntl-27b-adapters-pub/versions/2) took another 80 seconds after the 27B backbone was resident. Peak allocation across the two-stage checks reached 10,139 MiB on the busier card. The 27B stage-one check still matched 70 of 72 decisions with log-score correlation 0.99993 after the attention change. Processing those 72 examples and three other passages took 50.3 seconds.

The median top probabilities on those 108 answers were 0.993, 0.954 and above 0.999 respectively. None of these is an estimate of accuracy. These adapters may have trained on the same answers. Their full-training predictions cannot supply a calibration target. The proposed weights on their log scores are fixed, with a limit on how far each can move the existing prediction.

The [ATLAS release](https://www.kaggle.com/datasets/harshitakumari256/ntl-atlas-bundle/versions/1) by Harshita Kumari provides held-out author likelihoods. A correction to close Claude, Gemini, Qwen and within-GPT decisions after style improved mixed-size simulation from 0.77604 to 0.78115. The paired 95% interval for this change was +0.00217 to +0.00814. The all-available result changed from 0.86594 to 0.86730 with an interval spanning zero. The deployed parameters are different from those behind the archived predictions. On the same 108 passages their likelihoods for the two highest archived authors had correlation 0.528, below the 0.90 check. The 30 answers with up to 64 words had correlation 0.491. We withheld the correction pending the independent checks below.

In a separate stress test, rotating 25% of the inferred group memberships reduced mixed-size accuracy on short passages from 0.65265 to 0.61153. On passages over 157 words it fell from 0.87205 to 0.85425. These are pooled recalls over the draws with the archived ATLAS correction. Holding published logits fixed can understate the impact of changing neighbors for a reader that itself uses a set of responses. Limiting each of the six global coefficients to 0.40 failed to improve mixed-size accuracy, so we kept the existing calibration.

## Independent likelihood and embedding checks

Version 9 tested ATLAS on five unequal-length passages with the model’s built-in shifted loss and the batched implementation on the same weights. The maximum difference was 0.000786 in mean log probability. Reversing routes and changing the batch size changed the values by at most 0.000963. The median difference between the true author and a fixed distant alternative rose from 0.308 in archived predictions to 1.204 on the full training checkpoint. The latter chose the true author on all 108 such pairs. On the 38 pairs whose two highest archived choices both missed the truth, the live correlation to the archive was 0.941. This is consistent with the full model recognizing its training examples. It does not demonstrate the same quality on unseen responses. V11 used the weaker 0.40 coefficient for close pairs among Claude, Gemini and Qwen. GPT comparisons used a separate model.

For the [fivefold embedding reader](https://www.kaggle.com/code/concyclics/0-679?scriptVersionId=365653660) by CHEN Han, the [version 34 mirror](https://www.kaggle.com/datasets/lightningv08/ntl-olmo2-native24-final-inference-assets/versions/34) provided a small reference archive. Its digest matched the original output. We used the author’s own notebook output for the model, metadata and calibration inputs and the [official 8B embedding base](https://www.kaggle.com/models/qwen-lm/qwen-3-embedding/Transformers/8b/1) for the backbone. No code from the mounted notebooks was run.

Version 10 checked the class order and split lists and recomputed **every held-out plain-head prediction**. Each fold held out 30 prompts, each example appeared in one validation fold, and no prompt crossed that fold’s training boundary. Upstream generation and source selection remain outside this check.

| Training-split diagnostic | Published archive | Live replay |
|---|---:|---:|
| Balanced accuracy, all 2,699 rows | 0.65164 | 0.65052 |
| Log loss, all rows | 0.95534 | 0.95474 |
| Balanced accuracy, 683 rows up to 64 words | 0.51216 | 0.51116 |

The live reader agreed on 2,677 of 2,699 decisions. Every fold had log-score correlation above 0.9999. Each fold took 86–102 seconds after model loading. At most 7,797 MiB was allocated on either GPU. Adding 30% of the embedding logits to the six-reader scores before the paired likelihood stage increased the mixed-size simulation with style from 0.77604 to 0.78074. This replay used one held-out prediction per training response. The deployment averages up to five completed folds and can therefore behave differently.

## Expanded rehearsal

Version 11 combines the six earlier readers, five embedding folds, e162 and the two L24 checkpoints, followed by the two likelihood models and style adjustment. The extra adapters lack held-out predictions, so the combined gain is unknown. The [class-tagged GPT model](https://www.kaggle.com/datasets/sanpier/ntl-classlm-gpt4/versions/1) by Saner Turhaner uses four competing author tags. Its author reports using external examples for the adapter and official training labels for the logistic classifier. We check its published classifier only for numerical consistency, then fit our own classifier with five prompt folds. A failed comparison leaves the previous candidate intact. ATLAS follows for the other eligible pairs. All steps run offline.

The version 11 preview finished all listed stages in 1,887.9 seconds on two T4s. It wrote a single Parquet file with the three expected IDs. Both likelihood passes reproduced the version 7 training diagnostics. One example reached each of the GPT and ATLAS stages. Neither changed that decision. The preview cannot tell us how many examples will reach each specialist on the full run.

The largest absolute difference in the GPT reference probabilities on eight probes was 0.03114, within the published tolerance of 0.05. Processing the 600 labeled responses through the feature check took 273.7 seconds including setup. The following comparison covers only GPT-5.5 and the three GPT-5.6 versions. Five folds each held out all four responses to 30 prompts. Upstream training and selection remain outside this check.

| Four-author diagnostic | Balanced accuracy | Log loss |
|---|---:|---:|
| Six readers | 0.76833 | 0.61770 |
| Tagged model with a new head | 0.67833 | 0.80364 |
| Six readers and the tagged model | 0.78167 | 0.62030 |

The combination gained eight correct answers but increased log loss by 0.00260. It passed the predefined accuracy and loss checks. We kept the adjustment within the four labels and restricted it to responses with a leading prediction in that set.

## Larger offline diagnostic

Version 12 is a training-only trial. It mounts all eight parts of [NguyenThanhNhan’s Kimi K3 conversion](https://www.kaggle.com/models/andy2709/kimi-k3-int3-t4), using V1 for parts 0–6 and V2 for part 7. The weights stay on Kaggle under the Moonshot AI Kimi K3 license. We use the [released prefix and model specification](https://www.kaggle.com/datasets/siddhantrajhans/name-that-llm-pipeline-code/versions/1) and the [reference notebook](https://www.kaggle.com/code/paysis/ntl-743-pub27lp20?scriptVersionId=383651168) for timing and comparison conventions. The validation classifiers use freshly computed features and hold out prompts. They exclude the released fitted classifier.

The local packing check kept all 150 Kimi responses and one alternative author per prompt. Reusing the GLM prefix packed 1,531 responses into 219,995 positions, saving 42,812. The [additional two-stage adapters](https://www.kaggle.com/datasets/nishantdahal/ntl-handwriting-blend/versions/1) by Nishant Dahal have a separate timing check. These adapters may have seen all released responses. No hidden score comes from this trial.

Version 12 verified the eight manifests, loaded the tokenizer and produced 43,054 positions from 300 training responses. The Kimi computation then failed during concurrent initialization of the triangular solver. Both other GPU workers tried to reset memory counters before their first GPU allocation. Kaggle marked the notebook complete because it catches individual worker exceptions. We excluded its model results and did not submit it. Version 13 preallocates a tensor before each reset. For the small triangular systems it uses a finite matrix product, which is exact in real arithmetic because a strictly triangular matrix of width 16 has zero sixteenth power.

Version 13 completed all 93 Kimi layers on 43,054 token positions. The read and forward pass took 2,468.7 seconds. The two T4s reported peak allocations through the last layer of 6,322 and 6,407 MiB. We paired each of 150 Kimi responses with a different author's answer to the same prompt. Each fold excludes both answers for each held-out prompt. The embedding head uses 7,168 features at layer 69. The likelihood head uses 24 full-response and tail statistics. The last row averages their decision scores.

| Kimi versus another author | Balanced accuracy | AUC | Log loss |
|---|---:|---:|---:|
| Likelihood | 0.70000 | 0.76547 | 0.58059 |
| Embedding | 0.77667 | 0.87413 | 0.43792 |
| Average | 0.80667 | 0.90924 | 0.42859 |

The alternative answer was sampled independently of the ensemble. Those examples may be easier than its actual mistakes. This two-class check establishes that the features contain useful information. [V20](#combined-rehearsal) later measured the additional benefit on the closer decisions.

Using one GLM prefix per GPU saved 42,812 positions on 1,531 training passages. The two likelihood models completed the comparison in 2,245.5 seconds, including setup. The three-author transfer check gave 0.77937 balanced accuracy. Both models covered all 150 Kimi pairs.

A separate binary comparison used the whole-response and tail mean log probabilities alone. The tail omits the first 16 response tokens. Using Kimi's two means gave 0.63667 balanced accuracy and 0.67911 AUC. Adding GLM's two means and their differences increased balanced accuracy to 0.83000 and AUC to 0.90444. Log loss fell from 0.64406 to 0.38615. This comparison uses fewer Kimi features than the likelihood row in the table. It measures an easy-to-interpret contrast on randomly matched authors. Version 14 attempted the harder decisions where six readers considered Kimi plausible. [Version 20](#combined-rehearsal) completed that comparison after a timeout.

The separate handwriting hardware check finished both adapters on 108 training passages. The Qwen3 14B and Qwen2.5 14B adapters agreed on 90 of 108 decisions. Their respective inference times were 26.32 and 25.53 seconds after loading. Total elapsed time was 786.71 seconds including a slow search for model files. The timing check did not measure accuracy. [V22](#external-reader-results) later evaluated both adapters on the external sample.

## Comparing nearby versions

For Claude, Gemini and GPT, we tested 26 comparisons within the same provider. Each comparison takes the differences between two candidates’ six reader scores, word count and scores for the other labels. It fits a linear discriminant with a shared covariance matrix on the training side of each split. We reduce the adjustment as the family's two leading scores separate. The adjustment preserves the provider’s total probability.

The baseline is six readers, a 30% share of the [native embedding scores](#independent-likelihood-and-embedding-checks), both likelihood tables, grouping and relative style. The table uses three prompt splits. Each thinned layout has eight draws per split. Intervals resample the 150 prompts, averaging the repeated measurements for each prompt before resampling.

| Layout | Baseline | With version comparisons | Change after also applying ATLAS to both | 95% interval after ATLAS |
|---|---:|---:|---:|---:|
| One | 0.74727 | 0.74998 | +0.00197 | −0.00124 to +0.00531 |
| Two | 0.74454 | 0.74799 | +0.00065 | −0.00323 to +0.00441 |
| Four | 0.76492 | 0.76742 | +0.00182 | −0.00068 to +0.00433 |
| Mixed sizes | 0.78074 | 0.78318 | +0.00242 | −0.00001 to +0.00490 |

Before ATLAS all 12 split and layout combinations improved. After ATLAS the mixed gain reversed to −0.00076 in a stress test that reduced the differences within two pairs of readers by 75%. These are exploratory comparisons after testing several alternatives. They use archived reader scores with uncertain upstream exposure and exclude e162, L24, the GPT specialist and Kimi. The mixed-size gain is small enough that the other readers could reverse it.

A separate calibration using the sharpness and agreement of reader scores failed to improve both singleton and mixed layouts consistently. Replacing the existing style fit with an average incorporating punctuation and expression overlap moved mixed accuracy from 0.78074 to 0.78088. We retained the existing style fit.

## GLM against the other authors

The existing three-way classifier changes the order of Fable, GLM and Flash while preserving their combined probability. A second, binary classifier adjusts the probability assigned to the two GLM labels together. Training includes 449 examples from the three original labels and a sample of likely confusions from the other 15. Selection uses held-out reader scores. The full training fit adds 68 such examples at a cost of 7,942 positions. The main limit is 195,000 positions for both likelihood models. GLM alone can use up to another 25,000 to compare Kimi candidates.

These local comparisons include the six readers, native embedding scores, assignment, style, the version comparisons and an ATLAS estimate. They exclude the GPT specialist, e162, L24 and Kimi. Each comparison uses three prompt splits and eight group draws per split. The cutoff for running both token models falls from 0.35 to 0.20 of the three labels’ combined probability. The last column uses the **same widened set of responses** on both sides. Intervals use 5,000 paired resamples of the 150 prompts.

| Responses per prompt | Original | Wider set | Wider set and binary fit | Binary gain on the wider set, 95% interval |
|---|---:|---:|---:|---:|
| Two | 0.75022 | 0.75022 | 0.75393 | +0.00372 [0.00155, 0.00623] |
| Mixed | 0.78602 | 0.78666 | 0.78924 | +0.00258 [0.00048, 0.00486] |

The mixed comparison against the original fixed 96 decisions and spoiled 44 across repeated draws. The combined gain was +0.00322 [0.00104, 0.00558]. Increasing the sharpness of the incoming scores by 20% reduced it to +0.00148. Adding noise with a 0.35 standard deviation in log scores reduced it to +0.00161. Both stress intervals included zero. This comparison reuses the same upstream predictions and includes several development choices.

The code intended for Kaggle matched the study within 2.1 × 10⁻¹⁰ in log probability over all 15 folds. A separate six-reader training replay using archived token scores and one five-fold split fixed 23 and lost 11, raising balanced accuracy from 0.73913 to 0.74357. Version 14 repeated the comparison with fresh model outputs. Each of the 150 prompts appears on exactly one validation fold. All 2,699 responses contribute to the final scores, including responses left unchanged. The upstream exposure caveat still applies.

| Six-reader comparison on Kaggle | Balanced accuracy | Log loss | Brier score for GLM membership |
|---|---:|---:|---:|
| Original subset of the evaluation queue | 0.73838 | 0.74250 | 0.03529 |
| Wider set, conditional only | 0.73838 | 0.73842 | 0.03511 |
| Wider set, conditional and binary | 0.74320 | 0.72833 | 0.03187 |

The added classifier fixed 20 responses and lost 7. The GLM run processed 1,542 responses in 1,459.6 seconds. Flash processed 1,377 in 913.0 seconds. Total time including setup and comparisons was 2,383.9 seconds. The auxiliary binary discrimination check was weak, with AUC falling from 0.58774 in the archive to 0.57524 on the live features. That comparison uses only the token summaries on selected anchors. It passed the prespecified transfer check. The paired improvement supported the bounded correction in V19. Retain the conditional fallback in case the live transfer check fails.

## Running the two GPUs concurrently

In version 14 each 27B adapter scored the same 108 released passages twice. While the second GPU finishes one batch, the first GPU starts the next. All 34 batches produced byte-identical scores. The new schedule allocated at most 8,266 MiB on either card. Times exclude initialization, loading the weights and warmup. The full scoring notebook must recheck numerical agreement and speed before switching schedules.

| 27B adapter | Sequential seconds | Overlapped seconds | Identical batches |
|---|---:|---:|---:|
| Stage one | 77.41 | 54.43 | 11/11 |
| Adapted | 86.50 | 54.13 | 11/11 |
| e162 | 87.03 | 57.83 | 12/12 |

Version 14's separate position test stopped at import because the packaged script omitted the layer loading helper. The local source directory had supplied it during development. A separate rebuild includes the dependency and passed import checks with the local directory excluded from the Python search path. Neither the speed check nor the import test measures accuracy.

Version 15 repeated this test on the initial four readers. Scores matched exactly across all 64 batches. Timing for those batches fell from 153.66 to 85.73 seconds, a 44% reduction. This includes inference only. The set reader processes inferred answer groups together, so its row count refers to groups.

| Reader | Examples or groups | Sequential seconds | Overlapped seconds | Identical batches |
|---|---:|---:|---:|---:|
| Qwen3 14B | 108 | 31.78 | 17.32 | 13/13 |
| Qwen3 14B set | 26 | 80.39 | 44.93 | 25/25 |
| Qwen3 8B | 108 | 17.45 | 10.22 | 13/13 |
| Qwen2.5 14B | 108 | 24.04 | 13.26 | 13/13 |

## Position and token scores

Version 15 repeated the failed test in isolation. A frozen reader measured position and token statistics. We compared those features to six readers plus the native embedding and the two GLM models on all 2,699 released passages, with no group assignment or style adjustment. Three independent partitions each held out entire prompts in five folds. The 95% intervals resample prompts and do not cover the effects of selecting features or upstream training exposure.

| Additional features | Balanced accuracy | Change, 95% interval | Change in log loss |
|---|---:|---:|---:|
| None | 0.74628 | — | — |
| Joint token surprise | 0.74307 | −0.00321 [−0.00655, +0.00013] | +0.00469 |
| Position moments | 0.74727 | +0.00099 [−0.00310, +0.00519] | −0.00441 |
| Both | 0.74430 | −0.00198 [−0.00605, 0.00000] | +0.00518 |
| Moments centered by training prompt | 0.74900 | +0.00271 [−0.00186, +0.00741] | −0.00278 |

The joint token correction lost accuracy on all three splits. Centering during training helped on each split, but its interval includes a loss. We left these features out of V19.

## Training a five-way GPT classifier

The screened [Open Pool](open-pool.md) contains 415 complete five-author GPT prompt groups from arxitekton and 919 from willrice. The two sets have no shared prompt groups under our linking rules. Version 16 trained one 4B adapter per source, checked it on the other source and froze both before measuring their contribution on released training prompts. A frozen lower-layer classifier provides a comparison.

Version 14 ran an initial hardware check on synthetic sequences 256 tokens long. Each GPU trained 1,595,392 parameters, processing 24 five-answer groups in 23.52 to 25.33 seconds. Peak allocation reached 9,798 MiB per card. This establishes that a training step fits. It says nothing about whether the adapters will improve the competition score.

The full private trial finished in 1,447.8 seconds. The two 4B adapters completed 415 and 460 optimizer updates respectively, with none skipped. Each source contributed one answer per author to each prompt. The table measures **five-way** accuracy on the other source. The first classifier uses earlier layers of a frozen backbone. The second uses the adapted upper layers.

| Training source | Evaluation source | Frozen accuracy | Adapted accuracy | Frozen loss | Adapted loss |
|---|---|---:|---:|---:|---:|
| arxitekton | willrice | 0.4115 | 0.4002 | 1.3768 | 1.4136 |
| willrice | arxitekton | 0.4164 | 0.4034 | 1.3634 | 1.3929 |

We verified the four private output files against the training log and artifact digests. On the 2,699 released passages we fitted nonnegative weights on the GPT logits after accounting for the starting scores. Three fivefold runs held out prompts and kept the calibration data separate from the validation rows. Both sources received zero weight in both comparisons. Mixed-size balanced accuracy stayed at 0.78074 for the six readers with native embeddings, both GLM models and style. Exclude the new GPT adapters. This result does not evaluate the separate four-label GPT model used in version 11.

## Additional reader checks

The [0.754 public notebook by Kydyrbek Kozykorpesh](https://www.kaggle.com/code/kozykappa/lb-0-754-ntl-qwen3-8-27b-nf4-weight-2-20?scriptVersionId=384386284) increased a 27B coefficient from 2.0 to 2.2. We verified the public score and the author's stated change on December 18. That coefficient is specific to the author's blend. Our readers have different score scales and share some training sources. We use clipped differences in log probability and cap the combined weight of the extra adapters.

Version 17 tested a faster schedule for the embedding reader and four more adapters. Each row uses the same 108 training passages for both schedules. The comparison excludes model loading, warmup and the extra runtime checks. Each completed batch must match byte for byte.

| Reader | Sequential seconds | Overlapped seconds | Identical batches |
|---|---:|---:|---:|
| Qwen3 Embedding 8B | 17.36 | 10.68 | 11/11 |
| L24 Qwen3 14B | 18.34 | 9.55 | 10/10 |
| L24 Qwen3 8B | 11.27 | 7.02 | 10/10 |
| Handwriting Qwen2.5 14B | 20.82 | 13.61 | 13/13 |
| Handwriting Qwen3 14B | 22.28 | 15.26 | 13/13 |

All 57 batches matched. Kaggle reported 480.5 seconds for the complete trial. Five additional fold checkpoints for each L24 model passed file-format checks. Each reader retains its previous complete vote if the extra folds run out of time. The [DeBERTa-v3-large reader](https://www.kaggle.com/datasets/nishantdahal/ntl-handwriting-blend/versions/1) ran in 21.72 seconds including loading and scored the 108 passages in 5.87 seconds. On nine repeated examples the decisions agreed and the largest probability difference under changed padding was below 0.000001. These readers may have seen all the training examples. This test supports their use for inference but cannot estimate their contribution.

## Claude transfer

Version 18 trained two 4B classifiers on 12,195 screened [Open Pool responses](open-pool.md#source-credits) in 2,439 complete prompt groups. The first uses 184 groups from arxitekton V1 and 297 from lxdlxdlxd. The second uses 1,958 groups from prvsiyan's Claude paragraphs. Within the former sources, correlations between the lengths of different authors' answers average 0.004 and −0.038. Within the latter they average 0.971. On released training prompts they average 0.011.

We evaluated each frozen adapter on the other collection and on the official training responses. We measured selection among Claude versions separately from provider choice. The high length correlation, uneven reasoning settings and unresolved ancestry could all impair transfer. A control using unrelated GPT scores improved the mixed provider comparison by 0.00069 with an interval spanning zero and worse log loss. A similar change on its own is insufficient evidence for adding the Claude adapters.

Version 18 completed in 1,720.9 seconds. The varied-length adapter scored 0.54761 on the matched-length collection and 0.56736 on the released training responses. The matched-length adapter scored 0.57297 on the varied collection and 0.59136 on the released responses. In three repeated fivefold comparisons the mixed-size, 18-label baseline of 0.780738 moved to 0.780800 with the five-way change. The paired 95% interval for the change was [−0.000561, +0.000654]. Changing the provider decision as well gave +0.000467 [−0.000676, +0.001590]. The five-way change hurt performance for singletons, pairs and groups of four. Omit both Claude adapters.

## Combined rehearsal

Version 19 started on two T4 cards at 17:33 UTC. It retains the six base readers and combines the native classifier, the two GLM likelihoods, style comparison, GPT specialist and incremental readers with the [tested scheduling changes](#additional-reader-checks). It adds the binary GLM refit, tries extra L24 folds and reads the two Handwriting variants and DeBERTa. Extra reader votes are bounded and use only completed stages. The Kimi comparison comes late and may run out of time. The three preview rows passed ID and Parquet checks in 5,185.8 seconds. GPT and ATLAS each reviewed one case and changed none. No case qualified for the Kimi queue. Kaggle accepted this version for the fifth scoring attempt. The earlier simulations cannot measure the contribution of every component.

Version 14 ended after 2 hours and 32 minutes. The Kimi worker reported a read timeout after layer 80 of 93. The comparison produced no final Kimi estimate. Version 20 started at 17:58 UTC and repeated the GLM and Kimi comparison in isolation with a 9,900-second Kimi budget and concurrent reads. This experiment produced no submission.

Version 20 finished all 93 Kimi layers. Its concurrent loader read 1,185 GB of weights in about 1,603 seconds and the comparison finished in 1,614 seconds. The notebook took 3,556 seconds overall. This is inference traffic. It does not measure the amount of text used in training.

Using the GLM three-way adjustment, the replay had evidence for 137 of 146 targeted rows. The published Kimi rule changed 29 decisions, correcting 20 and losing three. Balanced accuracy over released examples increased by 0.00630 [0.00297, 0.00964]. The new paired and tail fits increased it by 0.00778 and 0.00741 but changed 37 and 41 decisions. Both exceeded the limit of a quarter of eligible cases. Retain the published rule. Substituting the six-reader reference also gave +0.00630 for that rule. These simulations do not measure the effect of adding Kimi to the hidden rerun.

The [additional dataset trials](more-sources.md) cover Gemini, Qwen and the full set of 18 labels. Do not combine those estimates with a public score.

## Additional calibration check

The [scored version 66 by areebbb](https://www.kaggle.com/code/areebbb/0-754-every-model-leaves-a-fingerprint?scriptVersionId=384539072) displayed 0.754. Its description discusses fitting a three-feature comparison for Claude and Gemini on matched prompts. We tested our own regularized logistic version on the same 150 prompt groups as the earlier local replay. Each fit used only complete response pairs on the training side of its split. We kept the 1.75 margin, the 0.40 contribution and the decision limits fixed.

The V19 Gaussian adjustment gave 0.789237 on the mixed simulation. The logistic version gave 0.788731, a change of −0.000506 [−0.001590, +0.000542]. It reduced accuracy in each seed and increased log loss on singletons, pairs, fours and mixed layouts. It corrected three Claude decisions but lost twelve across repeated masks. For Gemini the counts were 21 and 20. Rescaling the likelihood differences by 25% in either direction did not give a reliable improvement. Keep the current adjustment. These are local comparisons of archived evidence and omit the independent fixed votes, GPT classifier and Kimi.

## Timing safeguards

Version 19 verified the initial readers, all five native folds, both full L24 adapters and ten additional fold passes, both Handwriting classifiers and DeBERTa on the three preview rows. The additional readers finished after 2,322.8 seconds of notebook inference. Throughput on larger files can differ substantially.

The [V24 rehearsal](#large-batch-rehearsal) tested a candidate that keeps completed first-stage predictions when a second 14B or 27B reader fails validation or times out. Corrections that require all six predictions still require all six. Simulated reader failures and normal runs verified rejection of malformed checkpoints and identical results when all readers succeeded. The candidate also stops optional L24 folds earlier on slower machines. A fatal stop of the main process can still invalidate the entire run. No hidden execution or score is available for these changes.

## Matched Gemini training

Version 21 trained two independent [Qwen3 4B Base](https://www.kaggle.com/models/qwen-lm/qwen-3/Transformers/4b-base/1) adapters on [c0nn1e V3](https://www.kaggle.com/datasets/c0nn1e/ntl-gemini-37-38-flash-matched-pairs/versions/3). Keep Apache 2.0 and CC BY-SA 4.0 attribution and adaptation notices with private derivatives. Both runs saw the same 5,196 passages and 434 updates with no skips. One contrasted real Gemini 3.7 and 3.8 pairs. The other rotated partners within each optimizer batch. The independent batch had 1,549 prompt families, including 1,171 collector-clean families.

The frozen-prefix readout reached AUC 0.6223 on that holdout and 0.6603 on official training answers. The shuffled control reached 0.6254 and 0.6698. After nested calibration the full matched addition reduced the binary AUC from 0.7101 to 0.7085 and raised conditional log loss from 0.6331 to 0.6356.

Across three seeds, mixed 18-way balanced accuracy moved by +0.000202 [−0.000234, +0.000672] versus the previous six-reader, native, dual-likelihood and style combination. The difference versus rotating the partners was +0.000427 [−0.000077, +0.000987]. Both intervals resample whole official prompts. The experiment does not justify a new scoring component. Keep both adapters out. No submission was made from this trial.

## Large batch rehearsal

Version 23 measured a classifier on Kimi layer 69 for 473 training responses across 149 official prompts. Its average change in mixed balanced accuracy was +0.000363 [−0.000868, +0.001592]. Singletons lost 0.000740. Keep this classifier out.

Version 24 passed the three-row rehearsal in 2,043 seconds of notebook inference. It combines [the timing safeguards](#timing-safeguards) and the [large batch grouping change](more-sources.md#grouping-at-larger-volumes). Batches of up to 5,600 rows still use the original algorithm. Both inference paths pass the same synthetic grouping, permutation and failure tests. The six earlier readers, native classifier, e162, L24, Handwriting, DeBERTa, GLM, style, GPT, and ATLAS stages completed. The Kimi queue was empty. A faster preview can reflect a different read speed. The larger hidden run remains unmeasured. This rehearsal used no submission.

## External reader results

Version 22 ran the frozen readers on [60 screened Jessie prompts](more-sources.md#fresh-openrouter-collection) and 1,080 passages. All 20 score matrices passed digest, ordering and numerical checks. The rows below exclude the later likelihood, style and specialist stages. The columns measure external balanced accuracy. The sparse replay used three layouts with small groups. The [V25 projection](#v25-handoff) uses different group sizes.

| Reader configuration | Before assignment | Inferred groups | Sparse replay |
|---|---:|---:|---:|
| First six | 0.56667 | 0.69815 | 0.58086 |
| With 30% native | 0.57407 | 0.71296 | 0.58951 |
| V19 reader blend | 0.57037 | 0.72870 | 0.58827 |
| With 10% more relative e162 weight, same cap | 0.57222 | 0.72963 | 0.58858 |
| With native raised from 30% to 40% alone | 0.57407 | 0.71852 | 0.59105 |

The V19 reader blend lowered ungrouped log loss from 1.21575 to 1.16545 relative to six plus native. Its grouped accuracy gain was +0.01574 [0.00093, 0.03056] when resampling prompts. From 60 actual prompts the algorithm inferred 61 groups. It recovered 59 complete sets of 18 and split the last set into groups of 13 and five. The sparse replay breaks up inferred groups after computing contextual scores. It cannot measure the full effect of removing answers before inference.

The extra e162 weight added one correct grouped answer. All three 95% accuracy intervals for that change contain zero. Transferring offsets fitted on official examples also showed no reliable gain. In reverse, offsets learned from this source reduced accuracy on official scores by 0.02445 on singletons. Keep the current calibration while testing unseen groups.

## Sparse reader results

V25 measured 1,080 responses across 120 [Jessie prompts](more-sources.md#fresh-openrouter-collection) with 52–66 examples per label. Each model contributes equally to balanced accuracy. The grouping code inferred 124 groups. It missed 17 true links and introduced 16 false ones. The table compares changes to the V19 reader blend on the **same** sample. Intervals resample whole prompts 5,000 times and recompute class denominators. Later likelihood checks, style corrections and specialists are absent.

| Reader configuration | Before assignment | After assignment | Grouped change and 95% interval |
|---|---:|---:|---|
| V19 reader blend | 0.57941 | 0.64216 | Reference |
| First six | 0.57383 | 0.64981 | +0.00764 [−0.01078, +0.02606] |
| First six plus 30% native | 0.56881 | 0.64966 | +0.00750 [−0.00588, +0.02119] |
| 10% more relative e162 weight, same cap | 0.57668 | 0.64389 | +0.00172 [0.00000, +0.00432] |
| 40% native | 0.57654 | 0.64156 | −0.00060 [−0.00941, +0.00807] |
| Both weight changes | 0.57832 | 0.64324 | +0.00108 [−0.00700, +0.00925] |
| Half the additional reader weights | 0.58347 | 0.64586 | +0.00370 [−0.00659, +0.01406] |
| Omit Handwriting and DeBERTa | 0.58482 | 0.64442 | +0.00226 [−0.00549, +0.01003] |

The V19 blend got 695 answers right. Grouped log loss was 0.90946, compared with 0.95406 for the first six readers. Every accuracy interval includes zero. Keep the reader weights unchanged.

Kimi K3 had the lowest grouped recall at 10/58. The readers assigned 18 Kimi responses to Fable and 11 to each GLM version. Gemini 3.7 and 3.8 exchanged 44 answers, followed by the GLM pair with 31. In the complete V22 groups, those pairs exchanged 35 and 18 respectively. These are reader errors on external data. The later Kimi and GLM checks can change them in the scoring notebook.

## Candidate coverage

On December 19 we counted the true label’s rank in the archived grouped reader scores. Coverage is the mean across the 18 labels of the fraction present in the first *k* choices. It bounds what perfect selection within that list could achieve on the given sample. These runs omit the late specialists. They cannot tell us the leaderboard ceiling.

| External sample | Top 1 | Top 2 | Top 3 | Top 4 | Top 5 |
|---|---:|---:|---:|---:|---:|
| V22 complete groups | 0.72870 | 0.89907 | 0.95556 | 0.98148 | 0.99352 |
| V25 incomplete groups | 0.64216 | 0.82456 | 0.91389 | 0.96248 | 0.97895 |

When Gemini 3.7 and 3.8 swapped, the true label was second in 31 of 35 V22 cases and 36 of 44 V25 cases. For Kimi, the true label appeared in the top three for 49 of 60 V22 passages and only 29 of 58 V25 passages. Top five covered 58 and 51 respectively.

One idea is to check Kimi whenever Fable or either GLM leads and Kimi is outside the top three. On V25 that would add 124 checks, restoring Kimi to consideration on 22 of the 29 misses. The original winner was correct on 55 of those 124 passages. On V22 the same rule would add 81 checks, recover eight candidates and expose 42 correct decisions. These are retrospective counts. No rule was fitted or deployed. Compare any such proposal against a wider shortlist at equal runtime and measure both corrections and losses.

## Checking late corrections

We also tested passing late style, version and ATLAS evidence to other members of the same inferred group. The mixed training replay gained 0.000363 [−0.000672, +0.001390] across three seeds, fixing 39 and losing 35 decisions across repeated samples. Pairs and fours lost 0.000375 and 0.000217 respectively. Leave this change out.
