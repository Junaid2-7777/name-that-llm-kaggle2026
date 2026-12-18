# Frozen encoder on unseen prompts

**18 December 2026 · local grouped validation · encoder-02.** The independent blend trained with official labels alone reached **0.425618** on the reference split. Adding the exploratory external specialists reached **0.442294**. Comparing related answers increased that to **0.461549** on nearly complete prompt groups. Keep this last step optional. It can change a decision on an unrelated passage.

**The 0.752 minimum remains open.** Even picking the correct author whenever it appears among the independent model’s first three candidates would reach only 0.7435 here. The [0.950 objective](../evaluation.md#score-decisions) requires at least eight candidates if the shortlist length is fixed on this ranking even with perfect selection. All figures here come from the same released training data. The team has no verified Kaggle score.

## What improved

We used the [CPU study’s splits](cpu-01.md#method-and-split-checks), with 30 entire prompts held out in each of five folds. Each seed scores all 2,699 passages once. The other seeds reshuffle the same 150 prompts. They measure split sensitivity. Candidate selection on these results can overstate generalization.

| Local system | 2026 | 2027 | 2028 |
|---|---:|---:|---:|
| CPU control | 0.375613 | 0.382635 | 0.388213 |
| Previous two specialists | 0.395986 | 0.400425 | 0.402292 |
| StyleDistance ridge alone | 0.344121 | 0.344124 | 0.345966 |
| StyleDistance nonlinear SVM alone | 0.344509 | 0.333030 | 0.331902 |
| Control + last layer mean, ridge | 0.390070 | 0.384509 | 0.394514 |
| Control + three layers, ridge | 0.405983 | 0.411519 | 0.409309 |
| Also add position to ridge | 0.401899 | 0.403748 | 0.405245 |
| Control + SVM | 0.412645 | 0.414134 | 0.417470 |
| **Control + both heads** | 0.425618 | 0.423008 | 0.421526 |
| Add the original top-two specialists | 0.438215 | 0.433015 | 0.433756 |
| **Expand Claude to five candidates** | 0.442294 | 0.436729 | 0.438208 |
| Both heads and context, no specialists | 0.451168 | 0.439667 | 0.447094 |
| Context and expanded specialists | 0.461549 | 0.454514 | 0.458588 |
| Stricter context and expanded specialists | 0.451916 | 0.446366 | 0.450808 |

**Independent comparison.** Each passage gets its own prediction from three 18-way score vectors. Standardize each vector across labels. Weight the [control](cpu-01.md) by one half, ridge by one quarter and the nonlinear support vector machine by one quarter. With only one encoder head, give half the weight to each side.

On the reference split the two heads together recovered 304 CPU errors at a cost of 169 previously correct predictions. That amounts to 135 net fixes. Recall improved for 16 labels, stayed flat for GPT-5.5 and declined for Gemini 3.6 Flash. The extra gain over the SVM blend alone varied from 0.41 to 1.30 percentage points. Two of three paired ranges for this smaller difference included zero.

**Exploratory specialists.** Keep the [previous external training sets and exclusions](cpu-01.md#transfer-pilots). The expanded rule activates when the independent winner is Claude. Average the standardized five-Claude scores from the base and specialist and swap the winner with the best Claude. Gemini still compares only 3.7 and 3.8 Flash when they are the top two. The two rules changed 168 of 779 and 85 of 165 eligible predictions respectively on seed 2026. This rule followed analysis of the earlier failures. The sources also have unresolved prompt ancestry and development dependencies. Keep the official-supervision comparison separate.

### Paired changes

Balanced gains, losses and differences below are **percentage points**. Intervals use 5,000 paired resamples of whole prompts, recomputing the 18 recalls for each draw. They condition on fitted predictions and exclude uncertainty from choosing among variants.

| Change | Seed | Fixed / spoiled | Weighted fixes / losses | Net | 95% paired range | Fold wins |
|---|---:|---:|---:|---:|---:|---:|
| Both heads vs CPU | 2026 | 304 / 169 | +11.26 / −6.26 | +5.00 | 3.56 to 6.37 | 5/5 |
| Both heads vs CPU | 2027 | 292 / 183 | +10.82 / −6.78 | +4.04 | 2.52 to 5.52 | 5/5 |
| Both heads vs CPU | 2028 | 294 / 204 | +10.89 / −7.56 | +3.33 | 1.81 to 4.89 | 4/5 |
| Expanded vs previous specialists | 2026 | 302 / 177 | +11.19 / −6.56 | +4.63 | 3.11 to 6.08 | 5/5 |
| Expanded vs previous specialists | 2027 | 292 / 194 | +10.82 / −7.19 | +3.63 | 2.11 to 5.19 | 5/5 |
| Expanded vs previous specialists | 2028 | 290 / 193 | +10.74 / −7.15 | +3.59 | 2.04 to 5.19 | 5/5 |
| Context vs independent with specialists | 2026 | 128 / 76 | +4.74 / −2.82 | +1.93 | 0.85 to 2.93 | 4/5 |
| Context vs independent with specialists | 2027 | 122 / 74 | +4.52 / −2.74 | +1.78 | 0.81 to 2.78 | 5/5 |
| Context vs independent with specialists | 2028 | 150 / 95 | +5.56 / −3.52 | +2.04 | 0.89 to 3.19 | 5/5 |

## Candidate coverage

Reference split, percentages. The provider column counts a correct provider even if the version was wrong. Short means at most 64 whitespace-separated words, 683 rows. The other 2,016 are longer. Normalize inverse full-class frequencies within each slice.

| Model | Top 1 | Top 2 | Top 3 | Top 4 | Top 7 | Top 8 | Provider | Short | Longer |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| CPU control | 37.56 | 56.16 | 69.39 | 78.35 | 92.10 | 94.51 | 72.21 | 30.59 | 39.92 |
| Previous specialists | 39.60 | 56.16 | 69.39 | 78.35 | 92.10 | 94.51 | 72.21 | 31.91 | 42.20 |
| Both heads | 42.56 | 60.83 | 74.20 | 82.17 | 94.33 | 96.07 | 73.95 | 33.81 | 45.53 |
| Expanded specialists | 44.23 | 61.27 | 74.35 | 82.17 | 94.33 | 96.07 | 73.95 | 33.96 | 47.71 |
| Context and expanded specialists | 46.15 | 63.23 | 74.91 | 83.06 | 94.44 | 96.00 | 74.47 | 35.28 | 49.84 |

The default model got **1,194** right. Keeping its predicted provider fixed caps accuracy at **73.95%** here. Better version ranking alone cannot reach the minimum. A model that reaches the minimum here must also be able to change providers. The context variant got **1,246** right. Its provider ceiling still missed the minimum.

### Recall by label

Seed 2026, percentages. The final two columns both use external specialists.

| Author | CPU | Both heads | Expanded | With context |
|---|---:|---:|---:|---:|
| claude-fable-5 | 15.44 | 16.78 | 19.46 | 18.12 |
| claude-opus-4-6 | 51.33 | 60.67 | 73.33 | 73.33 |
| claude-opus-4-8 | 32.67 | 40.00 | 43.33 | 44.67 |
| claude-opus-5 | 70.00 | 74.00 | 74.67 | 75.33 |
| claude-sonnet-5 | 38.00 | 39.33 | 50.00 | 51.33 |
| gemini-3.1-pro-preview | 76.67 | 79.33 | 79.33 | 84.67 |
| gemini-3.6-flash | 43.33 | 41.33 | 41.33 | 44.00 |
| gemini-3.7-flash | 35.33 | 40.00 | 39.33 | 38.67 |
| gemini-3.8-flash | 36.00 | 40.67 | 41.33 | 40.67 |
| glm-5.3 | 18.00 | 22.00 | 22.00 | 20.67 |
| glm-5.3-flash | 17.33 | 21.33 | 21.33 | 23.33 |
| gpt-5.5 | 36.00 | 36.00 | 36.00 | 43.33 |
| gpt-5.6-luna | 30.67 | 37.33 | 37.33 | 41.33 |
| gpt-5.6-sol | 17.33 | 22.00 | 22.00 | 21.33 |
| gpt-5.6-terra | 27.33 | 33.33 | 33.33 | 34.67 |
| gpt-6-astra | 58.00 | 70.00 | 70.00 | 76.67 |
| kimi-k3 | 28.67 | 36.67 | 36.67 | 40.00 |
| qwen3.8-max | 44.00 | 55.33 | 55.33 | 58.67 |

## Context experiment

The test file gives no prompt IDs. For each held-out fold, hash English word unigrams of at least three characters into 1,048,576 columns, removing English stopwords. Use sublinear term frequency and smoothed IDF from the fitting prompts only. Within the prediction batch keep reciprocal top-six cosine neighbors at or above 0.19. Drop a tie at the boundary if retaining it would exceed six.

Standardize each initial score vector across authors. Subtract a similarity-weighted mean of neighboring vectors, multiplying by `0.65 × n / (n + 2)` where `n` is the reciprocal sum of squared normalized neighbor weights. Clip each correction to ±0.65. An isolated passage keeps its ranking. Rerun both specialists on the adjusted vectors. No true prompt ID, held-out author, group size, unique-author constraint or overall class count enters prediction.

The stricter variant keeps an edge only when both endpoints also link to a common third answer. It recomputes weights on the remaining edges. We introduced this rule after seeing false links. It is a secondary test.

### Sparse batches

For each seed and scenario, rebuild the graph within each validation fold on each of 64 draws, pool the held-out results and recompute balanced accuracy. Mixed sizes are sampled uniformly from 1, 2, 4, 6 and 9 per prompt. Skew also varies the per-label log sampling weights uniformly from −0.7 to 0.7. All pooled draws included every label. The table gives **mean changes in points** against independent predictions with specialists on the same selected rows.

| Answers per prompt | Context 2026 | 2027 | 2028 | Stricter context, same seed order |
|---|---:|---:|---:|---:|
| 1 | −0.01 | 0.00 | 0.00 | 0.00 / 0.00 / 0.00 |
| 2 | 0.73 | 0.80 | 0.65 | 0.00 / 0.00 / 0.01 |
| 4 | 1.51 | 1.73 | 1.57 | 1.19 / 1.43 / 1.23 |
| 6 | 1.82 | 2.17 | 2.11 | 1.62 / 1.99 / 1.75 |
| 9 | 2.25 | 2.29 | 2.33 | 1.93 / 2.15 / 1.87 |
| mixed | 1.63 | 2.09 | 1.95 | 1.31 / 1.77 / 1.56 |
| skew | 1.72 | 2.19 | 1.91 | 1.50 / 1.97 / 1.57 |

- Ordinary context changed 2 of 28,800 singleton choices in singleton-only batches, 3 of 5,649 in mixed batches and 7 of 5,754 in skewed batches. Counts include repeated samples. Stricter context preserved all 40,203 after specialist decisions, but still attached six singleton rows and changed one pre-specialist decision. Leave context off by default under the [component screen](../winning/joint-inference.md).
- A split can favor different models on the two sides. Across 64 reference-seed draws of pairs, ordinary context reversed its ranking against independent inference in 46.9% of simulated 40/60 prompt splits and 48.4% of passage splits. Mixed batches reduced those rates to 28.1% and 17.2%. All 64 of each qualified. Singleton-only splits had complete class coverage in just 33 and 32 draws. Treat them as inconclusive.
- An earlier one-head SVM check without specialists replaced 20% of neighbors by low-similarity donors of roughly matched length. Mean gains in mixed batches fell from 2.42–2.72 points to 1.76–2.06. Replacing all neighbors cost 0.83–1.21 points. Near-topic false links, repeated authors, more unrelated prompts and the true hidden layout remain unresolved for the two-head model.

## Training and cost

Use [StyleDistance at the pinned revision](https://huggingface.co/StyleDistance/styledistance/tree/b7df5f0b0480773c097ba3121d83ca32b71015ca). Both the [model card](https://huggingface.co/StyleDistance/styledistance) and [RoBERTa parent](https://huggingface.co/FacebookAI/roberta-base) list MIT. [Patel and colleagues](https://arxiv.org/abs/2410.12757) describe the style training. These checks do not establish independent provenance for every pretraining example. Keep the source manifest and license information with the private files. Review redistribution terms and external-source eligibility before any remote use.

- Extract features in evaluation mode with the pretrained weights frozen. Preserve raw text and pool over content tokens only, excluding padding and boundary tokens. Use the mean and population standard deviation at layers 4, 8 and 12, giving 4,608 features. A separate position test adds the first cosine moment at each layer. These are custom token summaries.
- Standardize each feature on the fitting fold only. Fit kernel ridge to centered one-hot targets on the mean linear kernel, penalty 0.25. Separately train an RBF SVM with C = 5 and scale-based gamma. Use the mean signed margin against the 17 other labels per author. A direct primal check and a direct RBF check agreed with the kernel implementations. Training inputs for these two heads exclude every validation prompt.
- The CPU used six threads for StyleDistance on a Ryzen 9 5900HX. Python 3.12.15, PyTorch 2.9.1 CPU in float32, Transformers 4.57.6, Tokenizers 0.22.2, safetensors 0.7.0, NumPy 2.5.5, SciPy 1.18.1, scikit-learn 1.7.2 and PyArrow 26.0.0. No GPU or paid service. The private manifest verifies downloaded file hashes. The weights’ SHA-256 is `6cd0908217a8110f068a1502f7e7157303bffbf965427f4a0b88a48b1b6544b1`.
- Loading the checkpoint took 0.70 s. A mixed-length batch of 16 took 1.73 s and matched reversed, singleton inference at minimum cosine 0.99999988. The released rows contained 399,355 content tokens, median 130, maximum 385. All fit within 512 positions. No truncation. Full extraction took 207.03 s, 211.81 s including startup and checks, peak process working set 1.21 GB.
- With features cached, all three ridge views over 15 folds took 21.91 s total, peak 486 MB. The SVM took 24.62 s, peak 380 MB. The full-data refits are for inference only. Compiling ridge reproduced every held-out winner across 15 folds. Compiling the SVM reproduced every winner on the reference split. Both maximum score differences were below 5 × 10⁻¹⁴. The checkpoint folder plus both numeric heads occupies about 298 MB. The SVM contains private response-derived support vectors. Keep it out of Git.

### Rejected alternatives

- The [MiniLM semantic encoder](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/tree/1110a243fdf4706b3f48f1d95db1a4f5529b4d41), listed Apache 2.0, took 45.02 s for extraction on four threads. We split 334 passages across windows without dropping tokens. Its equal ridge blend scored 0.344852, 0.345580, 0.357447. Replacing half the StyleDistance SVM contribution with MiniLM also reduced all three scores.
- A word-shape reader helped top-two coverage but reduced first-choice accuracy on two of three splits. Adding position features to the StyleDistance ridge blend lost on all three.
- Reusing the [13k reader](cpu-01.md#all-author-transfer) only when the winner was GLM also failed. Add equal standardized external and base scores and choose between the two GLMs. It fixed 16, 14 and 18 errors while spoiling 19, 17 and 22 independent decisions. Even perfect GLM swaps under this rule could only raise 0.442294 to 0.461183 on the reference split.
- An extra ridge loss on residuals centered within training prompts reduced mean accuracy with specialists from 0.439077 to 0.437963. Shuffling the groups while preserving author slots gave 0.439200. All three matched fits lost to ordinary ridge. The paired 95% range for their mean change was −0.31 to +0.07 points. This test kept the encoder frozen.

## Offline verification

We tested private notebooks with local input paths. They require a verified checkpoint folder plus fitted heads, and the specialist version also needs both external panels. CPU-only fallback notebooks remain separate. Asset checks stop execution if a required file differs. No inputs were uploaded. Timing is local wall time, with other work running on the same computer. Synthetic rows test execution and ordering only.

| Check | Observed outcome |
|---|---|
| One encoder head, no external specialists, three released examples | 18.84 s, peak 1.16 GB |
| SVM and expanded specialists, three examples | 60.43 s, peak 1.43 GB |
| Same SVM notebook, 4,000 synthetic rows with full encoding | 393.49 s, peak 1.48 GB. The three preview predictions stayed the same after reversal. |
| Current two-head notebook with expanded specialists, three examples | 99.56 s, peak 1.40 GB. Output passed schema and ID checks. |
| Saved held-out CPU, SVM and ridge scores passed through the current notebook | 5,398 decisions matched across the independent and context cases. The largest score difference was below 5 × 10⁻¹⁶. Context was recomputed inside each held-out fold. |
| Current two-head notebook, 4,000 synthetic rows, cached repeated training features | 72.69 s, peak 1.56 GB. Used 3,997 cached rows and freshly encoded the preview and 16 cross-checks. Preview and repeated predictions agreed. |

The current two-head notebook has no built-in feature cache. An uncached 4,000-row run of this exact version, hosted dependencies, real test layout, submission and leaderboard score remain unverified. See [next work](../plan.md#next-experiment) for the larger source audit and [the score rules](../evaluation.md#score-decisions) before interpreting any local result.
