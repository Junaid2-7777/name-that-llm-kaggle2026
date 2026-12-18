# Can the other answers identify the author?

**Test a decoder that can ignore individual neighbors.** Two passages can share a prompt even when their authors may repeat. Conversely, two passages about the same topic can answer different prompts. Use separate estimates for shared content and for when two answers probably have different authors. Keep a complete, independent prediction available for every passage.

**Decoder used in V22 and V25.** Our decoder blends independent probabilities with exact distinct-author marginals, adjusting their weight for group size and conflicting predictions. [V22](../evidence/kaggle.md#external-reader-results) measured the effect on complete groups. [V25](../evidence/kaggle.md#v25-handoff) tests partial groups with less context during inference. The [late correction trial](../evidence/kaggle.md#checking-late-corrections) hurt pairs and fours and was excluded.

The learned reliability estimates and alternative decoders below are research proposals.

## Evidence and the size of the opportunity

- [Kaggle's Data tab](https://www.kaggle.com/competitions/name-that-llm/data) gives the test notebook text and IDs, omitting prompt IDs. The [metric](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) averages 18 recalls and the public and private author mixes differ. [Staff welcomed exploring relationships between passages](https://www.kaggle.com/competitions/name-that-llm/discussion/752084). The [questions on hidden layout](https://www.kaggle.com/competitions/name-that-llm/discussion/758516) leave group size, author repetition and split membership unresolved. Keep all inference automatic, offline and inside the notebook.
- In the [local stress test](../evidence/group-stress.md), enforcing distinct labels gained 8.91 percentage points on known groups of 18, gained 0.43 on known pairs and lost 6.66 on shuffled groups of 18. The underlying classifier achieved about 34.6%. Transferring the 8.91-point gain to a 75.2% ensemble would be unjustified.
- The [0.752 notebook](https://www.kaggle.com/code/paysis/ntl-743-pub27lp20?scriptVersionId=383651168) already mixes exact and approximate probabilities under distinct-author assignments. The [pipeline report](https://www.kaggle.com/competitions/name-that-llm/discussion/767293) and [another team's observations](https://www.kaggle.com/competitions/name-that-llm/discussion/766982) show mixed results from joint corrections. Evaluate incremental gains over a comparably strong grouped baseline as well as over independent decisions.

**First calculate the maximum recoverable error.** Freeze the proposed gate without looking at outer validation labels. Let $E$ be the rows the gate permits changing. For each model $k$, count baseline errors in $E$ among its $n_k$ true examples. Divide each count by $n_k$ and average across 18 classes. This is the largest possible improvement for any method restricted to $E$, even with perfect corrections and no newly introduced errors. Repeat for each scenario and for the stronger grouped baseline. If the bound is 0.03, this intervention alone cannot deliver a 0.09 gain on that distribution. Count errors that the candidate set excludes separately. They reduce the attainable improvement further.

### How much evidence survives when prompt groups shrink?

In the [published final matrix](../evidence/final-stack.md), a **collision** means two answers to the same official prompt have the same first choice. It flags 472 of 548 mistakes and 414 of 2,151 correct rows. Of the 149 complete prompts, 148 contain collisions. In those 149 groups, 470 of 545 errors collide. Of these 470, 292 have truth second, 100 third, and 78 deeper. Restricting to collisions whose top two labels share a provider leaves 221 second-choice fixes against 300 correct answers exposed. Flipping all such rows would **lose 79 hits** even with perfect prompt matching.

For a complete group, let `r` count all occurrences of the focal answer's first choice, including itself. If `m` of 18 answers are sampled uniformly without replacement, conditional on retaining this answer the probability of another such prediction is `1 − C(18−r,m−1) / C(17,m−1)`. Average over errors and correct rows separately. For the last columns sum probabilities over errors whose truth is available and divide by all 2,682 rows. This gives raw accuracy ceilings in points for a perfect selector, using a ratio of expected counts. It does not give expected balanced accuracy on a randomly thinned sample.

| Answers retained | Errors flagged | Correct exposed | Perfect switch to second | Perfect choice of second or third | Perfect same-provider switch to second |
|---|---:|---:|---:|---:|---:|
| 2 | 6.174% | 1.261% | 0.759 | 1.040 | 0.579 |
| 4 | 18.052% | 3.730% | 2.228 | 3.042 | 1.698 |
| 8 | 40.043% | 8.468% | 4.978 | 6.759 | 3.786 |
| 18 | 86.239% | 19.279% | 10.887 | 14.616 | 8.240 |

This holds the original scores fixed. Some may already encode group information. The corresponding error coverage on the [seven-reader mean](../evidence/reader-audit.md) is 6.939%, 19.738%, 41.673% and 81.236%. Both calculations use true groups and uniform thinning, without repeated authors. These are oracle diagnostics for collision-triggered corrections only. A soft decoder may also change rows without an exact collision. Future tests need to rerun the entire inference path on each new batch.

## 1. Choose the decision rule before choosing the solver

For a fixed evaluation set with known positive counts $n_k$, a correct prediction in class $k$ contributes $1/(18n_k)$. Given posterior marginals $M_{ik}=P(Y_i=k\mid X)$ conditional on those counts, choose the label maximizing $M_{ik}/n_k$ for each row. A most likely assignment maximizes the probability of getting the **entire group** right. Individual recalls can favor a different decision. Repeated predicted labels are allowed.

The actual counts and split membership are unavailable. In a simulation with a random scored subset $D$, the exact expected utility of predicting $k$ on row $i$ is proportional to

$$
\mathbb E\left[\frac{\mathbf 1\{i\in D,\;Y_i=k\}}{N_k(D)} \,\middle|\, X\right].
$$

Here $N_k(D)$ counts true examples of $k$ in $D$ and the simulation keeps all classes represented. Replacing a random denominator with its mean is an approximation. Use this identity to audit decision rules in labeled simulations. Never try to recover the membership of actual scoring subsets.

**Independent control.** Let $q_i(k)$ be a calibrated classifier posterior under a known reference prevalence $\rho_k$. Under pure class-prior shift, the class-conditional density is proportional to $q_i(k)/\rho_k$ for a fixed passage. The population balanced-accuracy decision maximizes this ratio. A model calibrated with equal class weights on equally sampled labels already targets a uniform prior. Applying another inverse-frequency correction would distort its decisions. Always document the effective prior after resampling, loss weighting and calibration.

**Joint control.** Start with equal author weights and row evidence proportional to $q_i(k)/\rho_k$. For a sensitivity test, estimate a marginal class mix $\tau$ from held-out class score distributions and an unlabeled simulated batch. Distinguish this from strictly positive draw probabilities $\pi$ **before** any distinct-author constraint. With uninformative evidence $b_{ik}=\pi_k$, average the resulting marginals over rows to get $\bar M(\pi)$. In a full group of 18 forced distinct authors this is always uniform. Only if identifiable, fit regularized $\pi$ so $\bar M(\pi)$ approximates $\tau$. Revert to the equal-weight control if the match is infeasible or unstable. Ensure all active $c_s$ below are positive.

For the experiment use $b_{ik}=\pi_k q_i(k)/\rho_k$ for every row, then divide the resulting posterior marginal by $\bar M_k(\pi)$ once for a population balanced-accuracy approximation. Under independence the prior cancels. The overall mix need not match the scored subset. Drop this variant if modest shifts in source or class composition reverse its gains.

## 2. Recover likely prompts from content

Use the same cross-fitted, calibrated 18-class scores for all decoder comparisons. Separately estimate the probability that two texts answer the same instruction.

1. Retrieve candidate neighbors using rare shared phrases, semantic embeddings and distinctive entities, numbers, equations or requested output formats. Compare a cheap lexical-only version against a frozen embedding model. Rerank only the nearest candidates. A 4,000-row batch has about eight million unordered pairs, while 12 candidates per row require at most 48,000 directed reranking calls. Start with a cheap pair classifier.
2. Fit a pair classifier on training prompts. Include hard negatives such as different questions about the same theorem, overlapping named entities, or stories with similar constraints. Include positives with little lexical overlap. Split by prompt before generating any pairs, then calibrate on the pairs that survive retrieval. The proportion of matches among retrieved pairs changes with batch size and answers per prompt.
3. Estimate cluster reliability from reciprocal matches, the weakest supporting edge, the gap to a competing cluster and agreement between lexical and semantic retrieval. Compare conservative reciprocal pairs, complete-link clustering and a few alternative partitions. Avoid chaining unrelated questions through one popular passage. Keep an isolated-row option.
4. Report edge precision and recall, proportion of rows in groups, group purity, false merges and splits, and how many label changes follow each kind of error. A high global pair accuracy is easy when almost every possible pair is unrelated. Measure errors where the decoder actually changes a decision.

**Control for optimistic pair precision.** In a 540-row validation fold with 30 full prompts, each answer has about 17 matches among 539 possible neighbors. In a hypothetical 4,000-row batch of pairs, it has one among 3,999. Even a detector with 90% true-positive rate and 0.1% false-positive rate on *all pairs* would have expected precision of roughly 97% in the first setting and 18% in the second. This example assumes constant rates. Real retrieval changes the candidate population. Rebuild the evaluation batch before retrieval and measure its actual candidate precision.

Use many unrelated prompts from an authorized, independently held-out source for full-size distractor tests. Never refill sparse groups by duplicating validation answers. For diagnostic runs with outside distractors, score official rows separately and report the source mismatch.

## 3. Separate content context from author exclusion

### Context without a uniqueness assumption

Estimate which stylistic choices a question may elicit from *any* author. For each passage, compare its own features with a similarity-weighted, leave-one-out summary of likely neighbors. Useful candidates include overlap with common phrases, answer length relative to the group, punctuation around equations, list structure, shared preambles and use of vocabulary forced by the topic. Retain absolute features alongside deviations. A true author signal can also appear in several responses.

First fit a small regularized residual correction to the independent logits, using predicted neighborhoods in training and evaluation. Shrink the correction toward zero when neighbors disagree or effective sample size is small. Compare with a permutation-invariant set model if the simple correction helps. Train with thinned groups, unrelated distractors and repeat-author examples. Test shuffled neighbors matched on length and topic. A similar gain with sham neighbors suggests a simpler individual recalibration may explain it.

### A two-answer test of distinct authors

Suppose the independent posteriors are $p_1$ and $p_2$ under a uniform author prior. Conditioning on distinct authors gives

$$
P(Y_1=k\mid X,Y_1\ne Y_2)
=\frac{p_1(k)[1-p_2(k)]}{1-\sum_j p_1(j)p_2(j)}.
$$

Consider a pair whose probabilities concentrate on A and B. The first answer has $(0.60,0.40)$ and the second $(0.99,0.01)$. The first answer's probability for A falls to $0.006/0.402\approx 0.015$ under strict exclusion. If repetitions are possible or the answers were incorrectly paired, this change can do considerable harm.

Under the uniform 18-label model, the evidence ratio for the distinct-author hypothesis relative to independent labels is $0.402/(17/18)\approx 0.426$. With prior probability 0.5 for that hypothesis, its posterior weight is about 0.299. Mixing the two predictions leaves A at about 0.425 and flips the first answer to B. With prior probability 0.1, A stays around 0.574. **A near-certain neighbor can overturn a weak decision only when the pairing and the distinctness assumption are sufficiently credible.** If the distinct hypothesis has zero support, fall back to the independent distribution.

### Extend to a group with unreliable members

Proposed model for groups of $m$ answers, initially $2\le m\le10$. Let $K=18$. Treat each row's evidence $b_{ik}$ as nonnegative, with row sum $t_i$. With a uniform prior, $b_{ik}$ can be the calibrated equal-prior posterior. Keep all 18 candidates. A latent subset $S$ of rows has mutually distinct labels. All other rows draw labels independently and may repeat any label, including an author in $S$.

- Put a prior $w_S$ on subsets. A simple choice is independent inclusion with probabilities $r_i$, plus a separate whole-group probability of switching off exclusion. A row's $r_i$ should reflect the reliability of its attachment and empirical support for uniqueness. Even a correct prompt match may have repeated authors.
- Let $Z(S)$ sum $\prod_{i\in S}b_{i,y_i}$ over all distinct label assignments on $S$. Set $Z(\varnothing)=1$. For $s=|S|$ independent uniform draws, the prior probability of distinct labels is $c_s=K(K-1)\cdots(K-s+1)/K^s$, with $c_0=1$. A nonuniform prior instead gives $c_s=s!\,e_s(\pi)$, where $e_s$ sums products of the prior probabilities over all subsets of $s$ labels. In that case include the same prior in $b$.
- Compare explanations using the normalized sum below. Dividing by $c_s$ matters. Without it, larger subsets lose weight solely because collisions become more likely as group size increases, even when the text contains no author information.

$$
V(b)=\sum_{S\subseteq\{1,\dots,m\}}
w_S\,\frac{Z(S)}{c_{|S|}}\prod_{i\notin S}t_i,
\qquad
M_{ik}=\frac{b_{ik}}{V(b)}\,\frac{\partial V(b)}{\partial b_{ik}}.
$$

The derivative collects all assignments using $k$ for row $i$. Treat the entries as free weights when differentiating, including the row sums even if their numerical values are one. Hold the subset priors fixed. These are exact marginals for the stated model. Estimating neighborhoods and the weights from overlapping text signals makes the full system an approximation. Validate the scale of the correction on unseen prompts.

**Why the extra work could pay.** One bad attachment can distort an entire forced assignment. This model can selectively exempt that row while the reliable core still competes for labels. A cheaper control puts all mass on either the full group or the empty subset. Adopt member-level exceptions only if they outperform that two-component mixture.

### Computational feasibility

Process labels in sequence. Let $F_k(S)$ be the total weight of assigning distinct labels from the first $k$ labels to the rows in $S$. Either label $k$ is unused or it serves exactly one of those rows.

$$
F_k(S)=F_{k-1}(S)+\sum_{i\in S}b_{ik}F_{k-1}(S\setminus\{i\}).
$$

Initialize $F_0(\varnothing)=1$ and all other states at zero. The final table supplies $Z(S)=F_K(S)$ for **every** subset. One reverse pass through the same sum gives the derivatives of $V$. For $m=10$, the forward table has $19\times 2^{10}=19,456$ entries and at most $18\times10\times2^9=92,160$ weighted transitions plus the unused-label copies. Even 400 ten-row groups would take about 37 million forward weighted transitions. This is an operation estimate. Benchmark index overhead, numerical stability and wall time before budgeting it.

For larger components, compare three alternatives.

| Variant | When it helps | Main risk |
|---|---|---|
| Keep a reliable core of at most ten and give remaining rows the independent prediction | Several weak bridges or many singletons | Loses genuine long-range competition |
| Mix the fully distinct and independent explanations, using a dynamic program over used labels for the distinct part | Highly coherent groups up to 18 | A single repeated author can downweight the whole distinct explanation |
| Average a few plausible partitions or randomized small cores, retaining independent mass | Boundary membership is uncertain | Correlated partitions can amplify one false edge |

For a complete 18-answer group, processing rows and tracking the set of used labels takes at most $18\times2^{17}=2,359,296$ forward additions of weighted terms for strict uniqueness. That smaller state space works for the full-group comparison. It does not compute all unreliable-member subsets at once. A component larger than 18 is a warning against global exclusion. Split only at well-supported boundaries or retain context without exclusion.

## 4. Protect the strongest existing signals

- **Calibration.** Fit global temperature scaling first. Compare it against separate, regularized temperatures for provider mass and the conditional model distribution within each provider. Preserve the combined 18-way uncertainty. A provider gate can eliminate the right label, especially across Claude and GLM in the [local diagnostic](../evidence/benchmark.md). Calibrate correction size on the same kinds of difficult cases that will trigger it.
- **Sibling models.** If a two-label specialist updates A versus B, initially conserve their combined probability and redistribute it using calibrated conditional odds. Keep a control that allows the pair to lose mass to a third label. Measure both on the entire 18-label task. Counting only cases whose true author is inside the selected pair hides routing errors.
- **Double counting.** A reader trained on grouped answers may already account for likely author collisions. Compare independent evidence, context only, exclusion only, and both. Never feed a decoder its own corrected probabilities repeatedly. A limited top-two specialist can run after the joint stage, with the previous decision retained for ambiguous or unsupported flips.
- **Safety checks.** A singleton and a group with zero inclusion probabilities must reproduce independent decisions. Equal evidence under uniform priors must give uniform marginals. Validate small cases by enumeration, verify each marginal sums to one, and demand row and label permutation invariance. Scores must stay finite when predictions almost coincide. Apply a small probability floor and fall back on numerical failure.

## 5. Experiments in order

Use [nested, prompt-held-out evaluation](../plan.md). Produce inputs to every learned calibrator from models that have never fitted those prompts. Freeze the base predictions for each stage comparison. Keep all rows in a simulated batch together during inference, then compute the public-like and private-like scores separately. Do not give the decoder any label, prompt ID or split indicator from held-out data. Only the explicitly labeled true-group oracle may use held-out prompt membership. Run retrieval and prediction independently inside each outer fold. Pool held-out predictions for each scenario across the five folds. Simulate the 40/60 scoring split on this pooled set, keeping prompts together for the prompt-level scenario. Score only draws with every class represented on both sides, and report the rejection rate and resulting conditioning. If coverage is infeasible or draws are rarely valid, report unsplit pooled results and mark the split comparison unsupported. For instance, 30 singleton prompts in one fold give only 12 public-like rows.

| Order | Compare | What would change the decision |
|---|---|---|
| 1 | Calibrated independent baseline, simple recalibration and the strongest reproducible grouped baseline | Stop if the latter already captures almost all eligible errors. |
| 2 | True-group diagnostic, predicted pairs, shuffled pairs, context only and soft pair exclusion | Stop improving retrieval if even correct pairs produce little gain on a strong model. If only true pairs help, invest in matching first. |
| 3 | Whole-group mixture, member-level mixture and strict assignment | Keep extra complexity only when it handles false links or repeated authors better without relying on 18-answer groups. |
| 4 | Equal priors, mildly shifted priors, source shift and repeated-model prompts | Reject a prevalence correction that only succeeds when the true simulated counts are supplied. |
| 5 | Best variant with and without the final likelihood and sibling stages | Keep it only if the fully assembled candidate retains an advantage at measured offline cost. |

**Scenario grid.** Use singletons, the existing mixed singleton/pair case, groups of 2, 4, 6, 9 and 18, and uneven mixtures. Vary per-model retention and preferentially drop entire families for selected prompts. Test 0%, 5%, 10% and 20% false attachments, including near-topic false merges. Include repeated responses from one author where permitted data supports it, for example the [multi-setting API corpus](https://www.kaggle.com/datasets/alisheryusufov/name-that-llm-13k-api-responses-with-provenance). Isolate its source shift in a separate table. Simulate both prompt-level and passage-level splits. Run the retrieval step again after thinning.

**Decision record.** Report paired balanced-accuracy changes, class-weighted corrections and regressions, number of decisions changed, coverage, recall per author, log loss and runtime. Summarize each scenario separately. Cluster uncertainty by original prompt and repeat batch construction with different distractors. Incorrect merges couple several prompts, so include whole-batch sensitivity. Resampling the same underlying scores many times does not create independent evidence.

**Suggested component screen.** Set these thresholds before observing new results. Apply them only to the decoder. The [project minimum and final goal](../evaluation.md#score-decisions) are separate. Favor a primary candidate only if its incremental gain over the stronger existing decoder averages at least 0.3 percentage points across predeclared sparse and mixed scenarios, has the same sign on a second split design and survives a paired uncertainty check. Reject it as the primary choice if plausible contamination causes a loss over 0.5 points, a singleton changes, or runtime endangers the complete prediction path. Treat smaller, unstable or large-group-only gains as exploratory. Revisit these thresholds when the stronger baseline's uncertainty and compute costs are known. A credible second candidate can deliberately omit exclusion and retain the context features.

**Bottom line.** Correcting an uncertain assignment is a plausible incremental improvement. The public notebook already performs joint inference. Nothing in the available evidence identifies this as the top teams' secret or establishes that it can explain the full gap.
