# Name That LLM data audit

Measured on 18 December 2026 from the ZIP on the [Kaggle Data tab](https://www.kaggle.com/competitions/name-that-llm/data). The figures describe the downloadable files. The hidden scoring passages were unavailable. For later downloads and external training sources see the [dataset register](../data-sources.md). For the notebook runs see [team submissions](../evidence/kaggle.md#team-submissions).

**Keep all answers to a prompt in the same validation fold. Preserve punctuation and whitespace.** Among 2,699 training passages, 2,507 (92.9%) have a closer lexical match to a sibling answer than to any other prompt. Meanwhile, a single punctuation feature, the presence of an em dash, varies substantially across model families.

## What the files contain

| File | Rows | Bytes | Columns in order |
| --- | ---: | ---: | --- |
| `train.csv` | 2,699 | 2,139,418 | `id`, `prompt_id`, `text`, `model` |
| `test.csv` | 3 | 2,218 | `id`, `text` |
| `sample_submission.parquet` | 3 | 899 | `id`, `model` |

- All CSV fields are populated. All 2,702 passage IDs are unique 12-character lowercase hexadecimal strings. Both CSVs are sorted by ID. Preserve IDs as strings, including any leading zeroes. Keep them out of the features.
- All 2,702 texts remain distinct after case folding and collapsing whitespace. There are no exact duplicates or overlaps between the training and example sets under either comparison.
- All 18 [official labels](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) occur in training. There are 150 distinct prompt groups and no repeated prompt–model pairs. Of these groups, 149 contain all 18 models and one contains 17. Only `claude-fable-5` has 149 answers.
- Both Parquet columns read as Arrow `large_string`. Sample IDs match the three example IDs in order. All three placeholder labels are `gpt-5.5`. They convey no ground truth.
- The [evaluation page](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) mentions one interactive row. The downloaded files agree with the [Data page](https://www.kaggle.com/competitions/name-that-llm/data) on three. Build predictions from the current test file's IDs. Never reuse the sample's row count, labels or IDs for scoring.

## How much prompt content repeats

For each passage, case-fold the text, extract Unicode word tokens with Python's `\w+`, then make a set of consecutive three-token sequences. Compare sets by Jaccard similarity, the size of their intersection divided by the size of their union. Exclude self-matches.

| Comparison for each training row | Median best similarity | Highest similarity |
| --- | ---: | ---: |
| Other answers to its own prompt | 0.02844 | 0.19767 |
| Answers to any different prompt | 0.00826 | 0.03630 |

The same prompt wins 2,507 comparisons, different prompts win 185 and seven tie. The largest similarity across any training–example pair is 0.01456. This check measures shared phrasing. It cannot detect every paraphrase or establish the hidden split's composition.

The [Data page](https://www.kaggle.com/competitions/name-that-llm/data) says scoring prompts are unseen. A random row split lets models see answers on the validation topic from competing authors. Because a training prompt has at most one answer per author, a neighboring answer from the same prompt always has a different label. This can distort validation in either direction.

Use `prompt_id` for grouped validation and diagnostics. Keep it out of model inputs. The scoring file omits it. Fitting on 120 prompts and holding out 30 in each of five folds gives four validation sets of 540 passages and one of 539. Fit text transforms and scaling inside each fold. Check that each validation fold contains all labels. The [evaluation page](https://www.kaggle.com/competitions/name-that-llm/overview/evaluation) explicitly describes unequal test counts and different leaderboard mixes. A hard rule assigning exactly one answer per model to every inferred group would force assumptions the scoring data need not satisfy.

## Length and formatting

| Training measure | Minimum | 25th percentile | Median | 75th percentile | Maximum | Mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Whitespace-separated words | 36 | 64 | 101 | 157 | 274 | 114.66 |
| Unicode code points, spaces included | 230 | 429 | 670 | 1,027 | 1,900 | 755.29 |

The [description](https://www.kaggle.com/competitions/name-that-llm/overview/description) says 40–250 words. Python's `str.split()` puts 18 passages below 40 words and 23 above 250. Counting conventions can differ. Retain all 41 outliers and check actual tokenizer lengths before truncation. No training passage contains a carriage return, newline, two consecutive ordinary spaces or a double asterisk.

### Where the variation comes from

Each column reports the share of total squared deviation captured by the respective group means. For a feature with overall mean μ, sum the group sizes times each group's squared mean difference from μ, then divide by the total sum of squared deviations from μ. The two columns use separate groupings. They are in-sample descriptive statistics, with different numbers of groups and no adjustment for chance.

| Per-passage feature | Between 18 models | Between 150 prompts |
| --- | ---: | ---: |
| Word count | 1.00% | 5.04% |
| Characters including spaces divided by word count | 14.31% | 55.45% |
| Contains a digit | 2.33% | 50.19% |
| Contains an em dash | 46.10% | 5.36% |
| Em dashes per 100 words | 36.24% | 7.31% |
| Contains U+2019 | 23.95% | 11.15% |

Digit use and characters per word are sensitive to the topic. Raw length alone separates these model means poorly. Test a version of the classifier that keeps Unicode punctuation intact alongside a normalized text version. Compare by grouped balanced accuracy, including separate diagnostics for short passages and for confusions within each family.

### Per-model evidence

The last six columns count **passages containing at least one match**, so each model's denominator is its row count. “Spaced” means an em dash with an ordinary space on each side. It is a subset of the preceding column. The two single-quote columns distinguish U+2019 (curly) from U+0027 (straight).

| Model | Rows | Mean words | Em dash | Spaced | U+2019 | U+0027 | Colon | Semicolon |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-fable-5` | 149 | 112.5 | 124 | 0 | 0 | 89 | 88 | 50 |
| `claude-opus-4-6` | 150 | 115.1 | 113 | 40 | 0 | 86 | 63 | 23 |
| `claude-opus-4-8` | 150 | 123.6 | 94 | 0 | 0 | 90 | 74 | 36 |
| `claude-opus-5` | 150 | 123.4 | 122 | 38 | 0 | 95 | 104 | 81 |
| `claude-sonnet-5` | 150 | 120.0 | 110 | 0 | 0 | 109 | 76 | 35 |
| `gemini-3.1-pro-preview` | 150 | 119.3 | 0 | 0 | 9 | 16 | 25 | 29 |
| `gemini-3.6-flash` | 150 | 111.2 | 0 | 0 | 29 | 32 | 30 | 34 |
| `gemini-3.7-flash` | 150 | 117.1 | 1 | 0 | 46 | 21 | 34 | 35 |
| `gemini-3.8-flash` | 150 | 100.7 | 0 | 0 | 37 | 17 | 27 | 42 |
| `glm-5.3` | 150 | 110.3 | 123 | 5 | 0 | 87 | 93 | 51 |
| `glm-5.3-flash` | 150 | 119.2 | 119 | 3 | 0 | 101 | 98 | 72 |
| `gpt-5.5` | 150 | 110.3 | 20 | 0 | 63 | 17 | 98 | 91 |
| `gpt-5.6-luna` | 150 | 115.4 | 55 | 0 | 77 | 1 | 106 | 64 |
| `gpt-5.6-sol` | 150 | 118.9 | 41 | 0 | 79 | 0 | 96 | 93 |
| `gpt-5.6-terra` | 150 | 113.3 | 34 | 0 | 70 | 8 | 110 | 78 |
| `gpt-6-astra` | 150 | 117.8 | 13 | 0 | 66 | 13 | 98 | 79 |
| `kimi-k3` | 150 | 107.4 | 78 | 0 | 48 | 35 | 116 | 92 |
| `qwen3.8-max` | 150 | 108.3 | 5 | 0 | 43 | 18 | 71 | 59 |

Em dashes occur in 563 of 749 Claude passages, 242 of 300 GLM passages and only one of 600 Gemini passages. Of the 86 passages with a spaced em dash, 78 come from two Opus variants. U+2019 occurs in 355 of 750 GPT passages and none of the 1,049 Claude or GLM passages. These patterns can narrow candidates while leaving substantial ambiguity between related models. A zero count in 150 examples is insufficient grounds to eliminate a label.

## Release identification

Use the [authorized Kaggle download](https://www.kaggle.com/competitions/name-that-llm/data) under the [competition data rules](https://www.kaggle.com/competitions/name-that-llm/rules). The audit used Python 3.14 and PyArrow 26.0.0. It read the ZIP in memory and checked the parsed fields, Parquet schema, ID sets, label coverage and pairwise similarities described above. The ZIP itself was 874,800 bytes with SHA-256 `7c375db7dfeea6b36cefc7b48a290dd48c54c7fe03bfd402390728a6a2bb9386`.

These SHA-256 hashes cover the uncompressed files, so re-zipping the same contents leaves them unchanged.

| File | SHA-256 |
| --- | --- |
| `train.csv` | `40a22ce8d88c5f46feb4637a099db815bef5f713ffe53e89dbe1b7b21de77707` |
| `test.csv` | `4545aa3a3459f4c0724f97ad5bd06c4caa3506bdfea5fab905e8203184fc0c57` |
| `sample_submission.parquet` | `ccf86796b80fd7f83d8463664603fd1208e17559abcf416f198776b819646188` |
