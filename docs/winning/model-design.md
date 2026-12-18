# Model experiments that could improve the shared pipeline

**The main hypothesis is that the right author is often already under consideration, but the best evidence is arriving too late or was learned on the wrong collection.** Test one training change and one scoring change independently. A positive result must survive the standard public stages and the actual notebook clock.

The comparisons below are proposals. Check the [experiment record](README.md#experiment-priorities) first. The [timing trials](../evidence/kaggle.md#running-the-two-gpus-concurrently) measured scheduling. They leave the effect of early versus late placement unresolved.

**Design constraint for the [0.950 final goal](../evidence/gap-math.md#what-0950-requires).** In the released V2 matrix a fixed provider and a two-label shortlist each rule out reaching 0.950. Measure candidate coverage on all rows and after any routing or time cutoff. Compare a wider shortlist, an unrestricted initial classifier and a path that can change provider. A component can contribute to the combined score even if its standalone ceiling is lower.

## 1. Choose which question each model should answer

| Failure in the [published final scores](../evidence/final-stack.md) | Best first comparison | Strong result that would change the plan |
|---|---|---|
| Gemini 3.7 versus 3.8 has 93 swaps and only .713 pair AUC | A four-model Google reader trained on audited sources, plus token contrasts across 3.6/3.7/3.8 | A gain on two independent settings with short 3.7 recall improving without losing 3.8. A bias correction alone winning would deprioritize a generative model. |
| Luna, Sol and Terra have 75 internal swaps despite high pair AUC | A simultaneous comparison of 5.5 and all 5.6 variants, with an optional Astra condition | Improvement over the existing four GPT tags on close rows, with the same training examples. Test all five to catch spillover, keep Astra unchanged if the extra condition harms it. |
| 106 errors inside Claude and 31 between Fable and the two GLMs | A matched Claude objective with a Fable/GLM decision based on both style and likelihood | Evidence that reranking helps Claude while preserving correct GLM assignments. Check both directions. |
| 230 errors in the shortest quarter | A wider shortlist, position-aware hidden states and a specialist trained on complete short responses | A rise in correct short answers at matched total compute that survives a change of prompt source. Cutting long answers into fake short ones must be a separate control. |
| GLM vs Flash is almost saturated in the final matrix | Reproduce the GLM contrast and check throughput, fidelity and false positives on other authors | A faster pass at the same accuracy may buy more closed-model comparisons. A better binary AUC alone warrants no extra budget. |

## 2. Separate better features from better placement

The [0.752 author](https://www.kaggle.com/code/paysis/ntl-743-pub27lp20/comments) reports a weaker score from a late use of the new reader than from putting it in the initial blend. Other stages changed too. Earlier scores can change which rows receive scarce GLM, Kimi and ATLAS calls. A reader can be valuable even if it rarely changes the first prediction directly.

Set up a small factorial comparison. Keep the same reader weights, probability transform, strength, decision safeguards and late ATLAS coefficient. Use the same evaluation rows and deadline.

| Variant | Reader evidence | Downstream queues | What it isolates |
|---|---|---|---|
| A | Off | Original | Reference |
| B | Add after expensive evidence, before final decision | Original | Direct change to decisions |
| C | Add before expensive evidence | Frozen to A's rows and candidates | Effect of passing the changed margin through existing stages |
| D | Same as C | Rebuild under the same time budget | Net selection effect including displaced rows |

Begin on a small held-out sample with complete features for the union of all proposed queues. Replay only calls each strategy could afford. Record cases where evidence for a newly considered author was never computed. A missing result cannot be treated as a vote against that author. Then rehearse D end to end because actual runtime depends on length, batching and I/O. Separately vary probability versus log-score averaging and only then the late ATLAS coefficient. The published V1/V57 comparison does not isolate these effects.

## 3. Learn version differences under controlled conditions

### A discriminative model with access to the training design

Use a trainable text reader with the [matched loss](data-strategy.md) and 18-way single-answer cross-entropy. A low-cost first test fits heads on frozen token representations. The stronger test adapts the backbone on permitted external data, then separately tries official adaptation inside each training split. Use same-author positives across topics and collectors, and same-topic wrong-version negatives. Preserve an independent fallback for every passage.

Two useful decisions are whether matching teaches any transferable signal beyond ordinary classification, and whether the learned differences survive a collector change. Contrast against identical rows and optimizer steps with shuffled pairings. Add a source classifier as a **diagnostic**. Improving a source classifier alongside the author classifier is a warning if gains disappear on unseen collectors. Compare input text, style-only text with content suppressed, and an encoder retaining both. Preserve raw punctuation in the main path.

[Contra-X](https://aclanthology.org/2022.aacl-main.84/) motivates supervised contrastive representations while documenting uneven effects across authors. [Through the Looking Glass](https://aclanthology.org/2021.eacl-main.155/) supports the broader premise that synthetic texts contain generator information. Neither study establishes performance on 18 near-contemporary versions. Review each class after applying equal recall weights.

### A generative model that can compare more than two candidates

The [ATLAS paper](https://arxiv.org/html/2610.19583v1) uses a shared frozen language model, learned source prefixes, source-specific adaptations and clipped token comparisons. It focuses on identifying *families* across changes of version and domain. Our problem requires preserving version differences. The public notebook already has a pairwise ATLAS step. Test the following extensions against that step, including its length, mean-likelihood and paired calibration features.

**Start with the same small backbone for every condition.** Predict each next response token given earlier response tokens and a learned author condition. Train on the true author. Compare a shared model with only a learned label prefix against family parameters plus a regularized version-specific component. Give each root controlled weight, use the same tokenizer, and match token counts and number of updates. An author's data volume must not determine its prior. Fine-tuning separate full models is expensive and makes cross-author calibration harder.

For a candidate author a let `l(a,t)` be the conditional log probability of observed response token t. A proposed comparison is

`d(a,b) = sum over t of clip(l(a,t) − l(b,t), −c, c) / sqrt(T)`

where T counts eligible response tokens. Compare this with the unclipped sum, the mean, and the public calibration on the same underlying scores. Fit a shared scale on inner predictions, including a length interaction only if reliable. Make the handling of the end token explicit. Use identical token indices for both conditions. If the response hit the truncation limit, never append a false end token. Treat clipping each token separately and clipping a final score as distinct experiments.

**Avoid a common algebraic trap.** Subtracting the same reference likelihood from every candidate then taking an untransformed difference changes nothing. A reference is informative for absolute fit, distinguishing a candidate from all others, estimating difficulty, normalizing by reference uncertainty or learning which token contrasts transfer. In a direct pair, first measure the plain contrast. For different tokenizers, compare scores over identical text spans using byte offsets, or use a separately calibrated score per byte. Never subtract the same token index in two incompatible vocabularies.

**Multiway extension.** Select the top three or four labels using predicted scores only. On effective ties or short answers compare a wider list with flat top-k at equal cost. One pass per candidate gives all pairwise differences. Compute antisymmetric pair margins and estimate candidate offsets by minimizing the weighted sum of `(u_a − u_b − d(a,b))²` with zero-sum offsets and shrinkage toward zero. Unclipped common-scale differences already agree. Clipping and separate calibration can introduce cycles. Inspect the residual disagreement and fall back on unreliable comparisons. A simpler control averages pair margins per author. Choose between them on inner folds.

**Protect the other 18-way probabilities.** For each reviewed set, start from the incoming log scores. Add a shrunk adjustment from the new evidence, normalize inside the set and preserve the original total probability of that set. Leave excluded authors’ probabilities unchanged. Take the largest probability over all 18, including excluded labels. Test a second option allowing family mass to move for Fable, GLM, Kimi and Qwen. A pair-only correction cannot promote an unscored third rival inside the pair. Retrain any combiner on the actual prediction-defined route. Calibration on rows selected by true family would be unusable at test time.

### Train for the specific near-ties without discarding the full vocabulary

A second experiment adds a ranking loss to token prediction. For each training passage compare its score under the true version with a sibling sampled from a frozen, cross-fitted confusion table. Mix in random alternatives. For matched pairs also compare correct and swapped author assignments. Start with ordinary likelihood only and keep the ranking variant only if it improves single-passage decisions on another collection. Optimizing solely the likelihood difference can artificially lower a rival's scores on arbitrary content. Monitor plain held-out response likelihood, author calibration and wrong-provider rates.

### Reconstructing context without depending on it

Compare a response-only prefix with a generic paragraph instruction and with a compact topic description inferred automatically from *other* high-confidence related answers. Never include the target passage in its own reconstructed instruction. Remove author names, use the same context for every candidate and never supply a known training ID. Compare true-prompt context on external held-out panels only as an oracle. Replace missing neighbors with the generic prefix and train with dropped context. Include mismatched topics and a permuted-neighbor placebo. A gain with shuffled topics suggests the gain comes from formatting or calibration.

If different plausible instructions matter, score a small fixed mixture chosen without labels. For a proper sequence mixture, combine **whole sequence** likelihoods using weighted log-sum-exp with the same prior over prefixes for every candidate. Average bounded margins as a separate robust heuristic. Reusing an answer to guess its exact length or phrasing can inflate likelihoods spuriously. Evaluate this on the [independent-length protocol](../evidence/gemini.md). Do not send competition text or reconstructed instructions to third-party services.

## 4. Get different evidence from a pass we already pay for

**Position matters.** [READER](https://arxiv.org/html/2606.10794v4) describes a frozen proxy model with a mean hidden state and a first cosine component tracking gradual change across the answer. Compare mean pooling against mean plus `sum h_t cos(π(t−0.5)/T) / T` with t from 1 to T, standardized inside folds. Use unpadded response tokens only. A simpler control uses first/last thirds and opening/closing punctuation. Compare an early, middle and late layer from one forward pass. [A participant’s Qwen study](https://www.kaggle.com/competitions/name-that-llm/discussion/750462) found an early-layer advantage on a much weaker setup. Check for redundancy with the existing multi-layer readers. The research paper's multi-response accumulation assumes repeated evidence about a common author, which unrelated competition answers do not provide.

**Model the difficult tokens.** For native GLM, Kimi or proxy Qwen passes, retain token-level contrasts, reference entropy, rank, punctuation type, distance from the beginning or end, and change across adjacent tokens. Compare the public summary head to a small order-sensitive head trained on those same features. Shuffle token order as a control. Exclude prompt, padding and packing artifacts. Verify cross-batch consistency before trusting conspicuous low-probability runs. Compare quantized and higher-precision features on an identical stratified sample before paying for a full pass.

**A different low-data approach.** [One-shot style transfer with log probabilities](https://aclanthology.org/2026.findings-emnlp.14/) motivates the following experiment. Condition the same offline proxy on an unrelated verified reference passage by each candidate, then score the target. Balance reference length and source, prohibit shared roots and repeat over a few reference panels. Compare with random author assignments and unconditioned scores. A gain sensitive to which reference was chosen is weak evidence. Restrict to unresolved pairs if inference is costly. The paper does not test this competition.

## 5. Other approaches and when to stop

| Approach | Useful test | Reason to retire or limit |
|---|---|---|
| Character, byte and tokenizer patterns | Compare raw versus normalized quote, whitespace, hyphenation and punctuation views. Contrast token fertility across public tokenizers with character-count controls. | Normalization erases information, or a gain disappears on a new template. No need to assume a secret watermark. |
| Individual model behavior | Stress opening formulae, sentence length, contractions, moderation language, uncertainty, point of view, spelling variants and list-like structures under matched topics. | A signature identifies a prompt family or publisher, or is too rare to improve many decisions. |
| Feature diversity and retrieval | Compare a differently trained encoder with nearest style prototypes or neighbors from other roots. Use training data only in the index. Estimate unique correct weight before fitting a selector. | The helper and baseline fail on the same rows, or retrieval depends on near-duplicates. |
| Perturbation and consistency | Compare the score change after small deterministic punctuation masks or neutral formatting. Preserve the original as the main input. | Expensive paraphrasing replaces generator style. Binary human-versus-AI detection gains give no evidence of exact version attribution. |
| Domain adaptation | Cap source weights, match length and request protocol, compare source-balanced sampling with an adversarial source head on labels having real overlap. | Suppression removes genuine version information or needs a source label absent at inference. |
| Distillation | Cross-fit an expensive teacher, then train a cheap all-row student on soft targets and true labels. Compare identical student with hard labels alone. | Student copies teacher bias, teacher has seen held-out roots, or an equivalent direct model wins. |
| Unlabeled batch adaptation | Compare frozen scoring against conservative consistency or prototype updates on high-confidence examples in simulated batches. Leave the target out of its own prototype. | Confidence mistakes reinforce themselves, scarce versions disappear or performance depends on a fixed hidden mix. |
| Group reasoning | Compare independent decisions, context only, bounded exclusion and [uncertain membership](joint-inference.md) on sparse and repeated-author layouts. | Only complete oracle groups help. Do not enforce one use of each label globally. |
| More native checkpoints | Measure fidelity on a pilot and total reachable error per second of loading and inference. Full weights may be useful as offline teachers. | Extra precision crowds out an entire branch, or test and proxy versions cannot be matched. |
| Public-score fitting | Use an authorized submission to check a predeclared complete pipeline after offline validation. | Do not infer hidden labels, construct probes, optimize row IDs or reverse-engineer score membership. |

**Selection rule.** Measure incremental 18-class balanced accuracy against the strongest traceable system, corrections and regressions on the same prompts, route coverage, loss on correct high-confidence predictions, result by source, and end-to-end runtime. First compare one variable at a time. Then retest the two strongest changes together and separately remove each from the combined model. This distinguishes complementary improvements from two solutions to the same errors.
