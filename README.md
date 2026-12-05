---
layout: default
permalink: /
---

# The Shape of Sound: What Audio Features Reveal About Music Genres

<nav class="report-nav" aria-label="Report sections">
<a href="#introduction">Introduction</a>
<a href="#data-cleaning-and-exploratory-data-analysis">Cleaning &amp; EDA</a>
<a href="#assessment-of-missingness">Missingness</a>
<a href="#hypothesis-testing">Hypothesis Testing</a>
<a href="#framing-a-prediction-problem">Prediction</a>
<a href="#baseline-model">Baseline</a>
<a href="#final-model">Final Model</a>
<a href="#fairness-analysis">Fairness Analysis</a>
</nav>

## Introduction

**Which audio characteristics distinguish classical, hip-hop, jazz, metal, and pop, and how accurately can those characteristics classify an unseen track into one of these five genres?**

Genre labels are useful for finding music, but songs in different genres can share the same instruments, rhythms, and production styles.

The [adapted Spotify dataset](https://dsc80.com/proj04/project4-music/) contains **114,000 records and 21 data columns**, with 1,000 records for each of 114 genre labels. We focus on **classical, hip-hop, jazz, metal, and pop**. Together, these labels contain 5,000 records representing 4,795 track IDs. Cleaning leaves **4,676 unique tracks**.

These five genres offer contrasts in instrumentation, rhythm, vocal content, and production. Those associations motivate investigation rather than define every song. We keep the exact five labels separate. Hip-hop and pop can overlap in vocals and dance rhythms, but merging them would erase the distinction we want to investigate. Classical and jazz can share acoustic instrumentation while differing in musical traditions and performance practices, so shared descriptors do not justify combining their labels. We do not split any genre into subgenres: the selected table provides no consistent subgenre labels to support such a change. Removing tracks with conflicting selected labels is an observation-cleaning rule, distinct from merging or splitting the genre classes.

A row represents a track listed under a genre, so the same recording can appear more than once. The dataset is not documented as a random sample of all Spotify music. Our findings apply to tracks with one unambiguous label among these five genres; excluding crossover tracks may make the classification problem easier.

### Relevant columns

The audio features are estimates extracted from recordings. The table gives the columns used to describe the music, examine missingness, or evaluate the model.

| Column | Scale or units | Meaning |
| --- | --- | --- |
| `track_id` | N/A | Spotify's unique identifier for the track. |
| `popularity` | 0–100 | Spotify popularity score based on total plays and their recency; higher values mean greater popularity. |
| `danceability` | 0–1 | Estimated suitability for dancing from rhythmic properties. |
| `energy` | 0–1 | Estimated intensity and activity. |
| `key` | N/A | Musical key encoded as pitch classes: 0 = C, 1 = C♯, …, 11 = B; −1 means no key was detected. |
| `loudness` | decibels (dB) | Average track loudness, typically −60 to 0 dB. |
| `mode` | N/A | Musical mode: 1 = major and 0 = minor. |
| `speechiness` | 0–1 | Strength of spoken-word content. |
| `acousticness` | 0–1 | Confidence in an acoustic sound. |
| `instrumentalness` | 0–1 | Estimated absence of vocal content. |
| `liveness` | 0–1 | Evidence of an audience in the recording. |
| `valence` | 0–1 | Estimated musical positivity. |
| `tempo` | beats per minute (BPM) | Estimated beat rate; unavailable values remain missing. |
| `time_signature` | beats per measure | Estimated number of beats per measure, typically 3 or 4; zero is treated as unavailable. |
| `track_genre` | N/A | Genre label assigned to the track. |

Artist names, album names, and track names are checked for missing values but are not predictors. Release dates are used only to choose among duplicate records. The modeling sections below explain which audio columns enter each model.

## Data Cleaning and Exploratory Data Analysis

### One track, one genre label

Each of the five selected genres contributes 1,000 records, but a track can appear more than once. We want **one track with one genre label per row**.

1. **Remove conflicting genre labels:** 119 track IDs appear under more than one selected genre. Excluding all 238 records for these IDs avoids choosing an arbitrary label and leaves **4,762 records**.
2. **Keep the earliest release per track:** For each repeated `track_id`, keep the entire record with the earliest `release_date`. This removes 86 extra records and leaves **4,676 unique tracks**.

Thus, **5,000 − 238 − 86 = 4,676**. Excluding tracks with multiple selected labels limits the analysis to this single-label cohort; the findings do not describe crossover tracks or all Spotify music.

Release dates have different levels of precision. We parse a year-only date as the start of that year and a year-and-month date as the start of that month; ties keep the first CSV row. We keep the entire earliest record rather than taking values from different releases. In particular, a missing tempo stays missing even if a later duplicate has one.

Zero beats per minute and zero beats per measure are not usable tempo or meter measurements, so they are treated as missing. Both occur on the same jazz track. The missing-key code `−1` is also handled, although it does not occur in the selected cohort. Zeros in other audio descriptors, such as instrumentalness, remain valid values.

The audio columns already load as numeric values; IDs and genre labels are text. We do not join `artists.csv` because the question uses audio features, not artist identities or artist genre tags. This avoids adding information that could reveal the genre label and avoids having to match artists by potentially ambiguous names.

### Cleaned data

The table below previews the **4,676 cleaned tracks** used for EDA.

For readability, the head below shows a subset of the cleaned columns. A dash denotes a missing tempo; no values have been imputed for these summaries.

|   Row | Genre     |   Energy |   Acousticness |   Danceability | Tempo (BPM)   |
|------:|:----------|---------:|---------------:|---------------:|:--------------|
|     0 | classical |    0.268 |          0.593 |          0.643 | —             |
|     1 | classical |    0.638 |          0.581 |          0.608 | 140.109       |
|     2 | classical |    0.308 |          0.581 |          0.583 | 118.226       |
|     3 | classical |    0.268 |          0.593 |          0.643 | —             |
|     4 | classical |    0.562 |          0.584 |          0.642 | 149.82        |

All four EDA plots and the grouped summary use the full cleaned dataset, before the train/test split. Hover over a plot for values. Wide plots and tables can be scrolled horizontally on smaller screens.

### Univariate distributions

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/energy-distribution.html' | relative_url }}" title="Energy distribution" width="100%" height="460" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/energy-distribution.html' | relative_url }}">Open interactive figure</a></p>

Energy spans almost the full scale and is broadly distributed, with somewhat more tracks above 0.8 (1,076) than at or below 0.2 (842). The pooled distribution mixes quiet and intense recordings; the genre-specific box plots below clarify which groups contribute to that variation.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/acousticness-distribution.html' | relative_url }}" title="Acousticness distribution" width="100%" height="460" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/acousticness-distribution.html' | relative_url }}">Open interactive figure</a></p>

Acousticness concentrates near the extremes, with fewer tracks in the middle. A single pooled mean would hide this shape; values near zero and one represent low and high acoustic confidence, not missing observations.

### Bivariate comparisons with genre

Boxes show each genre's median and middle 50%; whiskers extend to observations within 1.5 interquartile ranges, and dots mark values beyond them. A plotted outlier is not automatically an error, so these tracks remain in the data. The colors and genre order are consistent across plots.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/acousticness-by-genre.html' | relative_url }}" title="Acousticness by genre" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/acousticness-by-genre.html' | relative_url }}">Open interactive figure</a></p>

Classical tracks have a high acousticness median (0.973) and metal tracks a very low one (0.00316).

Hip-hop and pop overlap substantially, and tails across genres show why acousticness alone cannot assign every track a correct label.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/energy-by-genre.html' | relative_url }}" title="Energy by genre" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/energy-by-genre.html' | relative_url }}">Open interactive figure</a></p>

Metal has the highest median energy (0.890) and classical the lowest (0.142). Jazz, hip-hop, and pop have overlapping energy ranges, and even the contrasting genres contain unusual tracks.

### Grouped summary

The table compares medians rather than means because several features have skewed distributions. Counts also show that the five genres remain fairly balanced after cleaning.

| Genre     |   Tracks |   Energy median |   Acousticness median |   Danceability median |   Instrumentalness median |
|:----------|---------:|----------------:|----------------------:|----------------------:|--------------------------:|
| classical |      916 |           0.142 |                 0.973 |                 0.377 |                     0.862 |
| hip-hop   |      889 |           0.700 |                 0.121 |                 0.757 |                     0.000 |
| jazz      |      989 |           0.332 |                 0.787 |                 0.499 |                     0.000 |
| metal     |      992 |           0.890 |                 0.003 |                 0.472 |                     0.000 |
| pop       |      890 |           0.616 |                 0.300 |                 0.629 |                     0.000 |

Hip-hop has the highest median danceability (0.757), while classical has much higher median instrumentalness (0.8625) than the other groups. Rhythm and vocal content show differences beyond the energy and acousticness patterns above. The table reports rounded medians, so a displayed zero can represent a small positive value.

## Assessment of Missingness

### What is missing?

We assess missing values in all **4,676 cleaned tracks**, before the modeling split and imputation.

The cleaned cohort has **1,040 missing tempos (22.24%)** and **one missing time
signature (0.021%)**. Tempo-null counts decrease from **22,114** source records
to **1,116** selected records, **1,066** unambiguous records, and **1,039**
earliest-release tracks. Converting one zero tempo to missing gives **1,040**.
Values are not filled from later duplicates.

Each of `artists`, `album_name`, and `track_name` has one null in the 114,000 source rows, about 0.000877%. All three nulls occur in the same excluded k-pop record. For each field, the cause could be a metadata retrieval or processing problem, but the data cannot distinguish MCAR, MAR, or NMAR. With no missing values for these fields in the selected cohort, there is no missingness variation to test.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/tempo-missingness.html' | relative_url }}" title="Tempo missingness by genre" width="100%" height="470" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/tempo-missingness.html' | relative_url }}">Open interactive figure</a></p>

Missing-tempo rates are **34.8% for classical, 31.5% for jazz, 17.9% for hip-hop, 17.3% for pop, and 9.7% for metal**. These within-genre rates show that tempo availability differs across the music being compared; dropping all missing-tempo tracks would change the genre mix.

### Dependency tests

For each comparison, **H0** states that missingness is independent of the
comparison variable; **H1** states that they are associated. We use **total
variation distance (TVD)** for categorical variables and the **absolute difference
in means** for numeric variables. Larger statistics support H1. Key codes 0–11
are nominal categories, so key uses TVD rather than a mean of its codes.

Each test shuffles the missingness indicator across the same 4,676 tracks, preserving the missing count, with **10,000 permutations and seed 80**. Ties count as extreme. The p-value is **(extreme count + 1) / 10,001**, compared with **alpha = 0.05**; the added ones avoid a zero simulation p-value. These p-values are unadjusted for multiple comparisons.

The six original comparisons are retained. **Liveness and key were selected after
reviewing earlier results and remain exploratory**.
Liveness represents recording ambience; key represents tonal center, which can
change without changing beat rate. These rationales do not assume independence.
No new comparisons are added to obtain nonsignificance.

| Missing column | Comparison | Statistic | Observed value | Raw p-value | Conclusion at α = 0.05 |
| --- | --- | --- | ---: | ---: | --- |
| tempo | track_genre | TVD | 0.256346 | 0.000100 | Reject |
| tempo | energy | Absolute mean difference | 0.190107 | 0.000100 | Reject |
| tempo | acousticness | Absolute mean difference | 0.222022 | 0.000100 | Reject |
| tempo | popularity | Absolute mean difference | 7.562459 | 0.000100 | Reject |
| tempo | mode | TVD | 0.068969 | 0.000100 | Reject |
| time_signature | track_genre | TVD | 0.788663 | 0.794321 | Fail to reject |
| tempo | liveness | Absolute mean difference | 0.015358 | 0.001800 | Reject |
| tempo | key | TVD | 0.078946 | 0.002100 | Reject |

All **seven tempo comparisons** have raw **p < 0.05**, providing evidence of
association in each comparison.

Missing-tempo tracks have lower mean energy and popularity and higher mean acousticness. This matters for the research question: restricting analysis to tracks with observed tempo would favor some audio profiles over others. Genre TVD compares genre shares between the missing and observed groups, whereas the plot above shows the missing percentage within each genre.

Liveness averages **0.167552** when tempo is missing and **0.182910** when
observed, a small difference of **0.015358**. Its **17** extreme permutations give
raw **p ≈ 0.001800**. Key gives **TVD = 0.078946** and **20** extremes, with raw
**p = 21/10,001 ≈ 0.002100**. Both comparisons remain exploratory.

For missing time signature versus genre, **TVD = 0.788663**, with **7,943**
extreme permutations and raw **p = 0.794321**. Only one track is missing
time signature, so a large TVD is common under permutation. The result provides
little evidence about independence or the missingness mechanism.

None of the tempo comparisons provides an example without evidence of dependency. The nonsignificant time-signature result cannot establish independence for tempo, and we did not add comparisons until a nonsignificant result appeared.

### Possible missingness mechanisms

**Tempo:** MAR is plausible if the observed audio and genre variables explain
availability. An **NMAR** alternative is that unusually slow, fast, unstable, or
unclear true tempo makes extraction fail, even after accounting for observed
variables. Dataset-specific processing could also create the pattern. Without
source logs, the mechanism is unknown.

**Time signature:** The one missing meter accompanies zero tempo, suggesting
possible shared difficulty identifying rhythm. Dependence on observed traits
would support MAR; dependence on unavailable meter or rhythm could be NMAR.
One event cannot distinguish these from MCAR, and its nonsignificant test gives
little evidence about mechanism.

To investigate these explanations, we would want audio-extraction confidence scores, API error logs, collection batches, and repeated independent tempo or meter measurements. If these observed factors explained why a value was unavailable, MAR would become a more plausible working assumption. Associations with the current columns alone cannot rule out NMAR.

The permutation tests assume that tracks are exchangeable under the null. Shared artists or collection batches could violate that assumption. The numeric tests compare means, so they may miss other differences in the distributions.

## Hypothesis Testing

We use a **permutation test with the ANOVA F statistic** to examine whether acousticness differs across the five genres.

The test uses `acousticness` and `track_genre` for all **4,676 cleaned tracks**. It asks whether the separation visible in the EDA is larger than we would expect after randomly reassigning genre labels.

- **Null:** Acousticness has the same distribution across all five genres.
- **Alternative:** At least one genre’s distribution differs.

The F statistic compares how far apart the genre means are with how much acousticness varies within each genre. It is useful here because we are comparing five groups and want to measure their overall separation, without selecting a single genre pair after looking at the plots. It is sensitive to differences in means, so it does not detect every possible distributional difference.

We shuffle genre labels **10,000 times**, keeping acousticness values and genre counts unchanged, and calculate F after each shuffle. This breaks the observed association between genre and acousticness. The permutation reference avoids relying on a parametric F distribution, but still assumes the labels are exchangeable under the null. We use **seed 80** and **alpha = 0.05**, a conventional threshold for deciding whether the observed result is unusual under that null.

| Quantity | Result |
| --- | ---: |
| Observed F | 3,180.212373 |
| Permutations at least as extreme | 0 / 10,000 |
| Corrected Monte Carlo p-value | 1 / 10,001 ≈ 0.000100 |
| Descriptive η² | 0.731426 |

Since **p < 0.05**, we reject the null: evidence suggests that acousticness differs across at least some genres.

We also report **η² = 0.7314**: approximately **73.1% of acousticness variation** in this dataset lies between genre means. This describes the size of the association.

This test does NOT identify which genre pairs differ significantly or establish causation.

The pattern was already visible in the full-cohort EDA, so this test is an exploratory analysis of the same data. Shared artists and the source’s sampling process also limit how broadly we can generalize the result.

## Framing a Prediction Problem

Our problem is a **multi-class classification** problem, where we will predict a track's `track_genre` (classical, hip-hop, jazz, metal, and pop) based on its audio features.

The primary metric is **macro-F1** score, which is the unweighted mean of the five per-genre
F1 scores. F1 is a suitable metric for this problem because it balances precision and recall, and because we care about both false positives and false negatives of the model. Furthermore, equal genre weighting fits the context of our problem: poor recognition of pop matters as much as poor recognition of metal.

For modeling, we will use a stratified **80% train / 20% test split** with seed 80. Both models use this same training and testing set.

We choose `track_genre` as the response because predicting it from audio features directly addresses the question of how distinct these genres sound. Accuracy is useful as a secondary measure, but it weights each track equally rather than each genre. Weighted-F1 also gives more influence to the larger classes; macro-F1 keeps recognition of all five genres equally important.

At prediction time, we assume the audio descriptors have been extracted but the genre label is unknown. These descriptors are therefore available for a new track. Artist genre tags would reveal the answer, and names or other identities could let the model memorize artists. We leave those fields out, along with album/release metadata, explicit status, and popularity. Popularity is used only for the later subgroup analysis.

The split contains **3,740 train tracks and 936 test tracks**, with no track ID in both sets. Model development uses five shuffled stratified folds within the training set, with seed 80. Each fit learns its preprocessing from that fold’s training rows. After model selection, the pipelines are fitted on all training tracks and evaluated on the same test tracks. This measures performance on unseen tracks, which may still share artists with training tracks.

## Baseline Model

Our baseline model is a multinomial **logistic regression** model.

It uses `energy`, `acousticness`, `danceability`, `instrumentalness`, `speechiness`, `loudness`, `liveness`, and `valence`: **8 quantitative, 0 ordinal, and 0 nominal inputs**. We exclude `tempo` because a large proportion of its values are missing. There are no categorical inputs to encode.

All eight features are quantitative descriptors extracted from audio and available at prediction time without the genre label.

| Feature | Musical relevance |
| --- | --- |
| `energy` | Contrasts quiet classical passages with intense metal and other energetic recordings. |
| `acousticness` | Contrasts acoustic classical/jazz profiles with amplified or electronic production. |
| `danceability` | May separate groove-oriented hip-hop/pop from less regular rhythmic profiles. |
| `instrumentalness` | May separate instrumental classical/jazz from vocal-centered genres. |
| `speechiness` | May identify rap-like delivery while allowing overlap with sung/spoken recordings. |
| `loudness` | Captures production/intensity differences beyond energy, though the two are correlated. |
| `liveness` | May capture performance-setting differences, without treating the score as proof of a live recording. |
| `valence` | May distinguish tonal/mood profiles alongside rhythm and instrumentation. |

One sklearn pipeline selects the columns, fills any missing values with training-fold medians, standardizes the features, and fits logistic regression. Standardization puts measurements such as loudness and the 0–1 scores on comparable scales for regularization. The classifier uses **C = 1, lbfgs, and max_iter = 2,000**; C is fixed rather than tuned.

Mean five-fold validation macro-F1 is approximately **0.7302**. Each training track receives a prediction from a model fitted without that track. In those pooled out-of-fold predictions, F1 is highest for metal (**0.8716**) and classical (**0.8578**) and lowest for pop (**0.4893**).

On the same 936 test tracks later used for the final model, the baseline reaches **0.7314 macro-F1**, **0.7404 accuracy**, and **0.6823 log loss**. It is a useful baseline: eight audio features recognize much of the genre structure. It still misses many pop tracks, and its linear decision boundaries may not capture combinations of rhythm, vocals, and production. That motivates trying a tree model with additional features.

## Final Model

The final model is **XGBoost**, a gradient boosting tree model.

The final model retains the baseline descriptors and adds `tempo` and four new engineered quantitative features.

Tempo measures beat rate and may capture rhythmic differences that the other descriptors miss. Its availability can also reflect collection artifacts, so better predictions from tempo would not necessarily mean that beat rate alone explains the improvement.

### Added features

| Interaction | Formula | Musical relevance |
| --- | --- | --- |
| `acoustic_energy` | `acousticness * energy` | May distinguish energetic acoustic recordings from quiet acoustic or amplified tracks. |
| `vocal_danceability` | `(1 - instrumentalness) * danceability` | May distinguish vocal dance-oriented hip-hop/pop profiles from instrumental tracks. |
| `speech_valence` | `speechiness * valence` | May capture genre differences in how spoken content combines with musical positivity. |
| `live_danceability` | `liveness * danceability` | May distinguish danceable recordings with stronger audience evidence from other performance profiles. |

These interactions describe combinations of audio properties. For example, high acousticness can occur in both quiet and energetic music; multiplying it by energy distinguishes those cases. The vocal-danceability term gives less weight to tracks with high instrumentalness. These are simple representations of the musical ideas in the table, not direct measurements of vocal presence or live performance.

The complete pipeline selects the **nine original audio columns**, learns their median imputation, calculates the **four interactions**, and fits XGBoost. Imputation happens before the interactions so their formulas have defined inputs, and it is learned separately in each training fold. Scaling is not needed for tree models.

### Hyperparameter selection

We use **50 sequential Optuna trials**, the **TPE sampler**, and the same five validation folds as the baseline. Each trial is scored by mean macro-F1. TPE uses completed trials to suggest later parameter combinations; the search stops at the fixed trial budget. The sampler uses seed 80, ten startup trials, and no pruning.

The search ranges and selected values are below. Selected values are reported at the precision saved in the notebook. XGBoost trains with `multi:softprob` and `mlogloss`; macro-F1 is the separate criterion used to choose among configurations.

| Hyperparameter | Search range | Selected value |
| --- | --- | ---: |
| `n_estimators` | Every integer 150–600 | 187 |
| `max_depth` | Every integer 2–6 | 6 |
| `learning_rate` | 0.02–0.20, logarithmic | 0.093559 |
| `min_child_weight` | 1–12, logarithmic | 1.877817 |
| `subsample` | 0.65–1.0 | 0.737661 |
| `colsample_bytree` | 0.65–1.0 | 0.658039 |
| `reg_alpha` | 0.0001–3.0, logarithmic | 0.308994 |
| `reg_lambda` | 0.1–20.0, logarithmic | 0.796825 |

Tree count and learning rate control how much the ensemble learns over successive rounds. Depth and minimum child weight limit how specific its splits can become. Row and column subsampling reduce reliance on particular tracks or features, while the L1 and L2 penalties regularize the leaf weights. See [Optuna’s documentation](https://optuna.readthedocs.io/en/stable/) for the search framework.

The selected model reaches **0.8133 mean validation macro-F1**, compared with about **0.7302** for the baseline, and improves on all five shared folds. These validation scores guide selection; the test scores below compare the selected models on the same tracks.

### Test performance

| Model             |   Macro-F1 |   Accuracy |   Log loss |   Test tracks |
|:------------------|-----------:|-----------:|-----------:|--------------:|
| Logistic baseline |     0.7314 |     0.7404 |     0.6823 |           936 |
| Tuned XGBoost     |     0.8146 |     0.8162 |     0.4707 |           936 |

Test macro-F1 increases from **0.7314 to 0.8146**, a gain of about **8.32 percentage points** using the saved rounded scores. Accuracy rises from **74.04% to 81.62%**. The final model improves on the baseline, but the estimator, original features, and interactions change together, so this comparison cannot tell us how much of the gain comes from the engineered features alone.

The test partition has already been evaluated in earlier model revisions. These scores describe the current models on that known partition; they are not a new independent confirmation. Selection uses training-fold scores, and both models are fitted on the training set only.

Final-model results by genre are shown below. Support is the number of true test tracks in each genre.

| Genre     |   Precision |   Recall |     F1 |   Support |
|:----------|------------:|---------:|-------:|----------:|
| classical |      0.9471 |   0.8798 | 0.9122 |       183 |
| hip-hop   |      0.7701 |   0.7528 | 0.7614 |       178 |
| jazz      |      0.7972 |   0.8535 | 0.8244 |       198 |
| metal     |      0.9231 |   0.9045 | 0.9137 |       199 |
| pop       |      0.6486 |   0.6742 | 0.6612 |       178 |

<div class="figure-scroll wide-figure">
<iframe src="{{ '/assets/genre-confusions.html' | relative_url }}" title="Baseline and final model confusion matrices" width="100%" height="550" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/genre-confusions.html' | relative_url }}">Open interactive figure</a></p>

Classical and metal have the highest final-model F1 scores; pop remains the weakest class. The largest directed confusions are **hip-hop → pop (33 tracks)** and **pop → hip-hop (32 tracks)**, consistent with the overlap seen in the EDA. The colors show recall within each true genre, and hover gives the counts.

## Fairness Analysis

**Does the final genre classifier perform worse for low-popularity tracks (Group X) than for high-popularity tracks (Group Y)?**

We use Spotify’s 0–100 popularity score to define the two groups:

- **Group X — low popularity:** score **below 11**.
- **Group Y — high popularity:** score **11 or above**.

The cutoff of **11** is the median popularity in the **3,740 training tracks**, fixed before examining group errors. Popularity is not a model input. This is an assessment of performance across track groups, rather than demographic fairness.

The metric is **macro recall**, the unweighted mean of the five genre-specific recalls. It measures how reliably each true genre is recognized. This is useful because the popularity groups contain different genre proportions: overall accuracy would give more weight to whichever genres are more common in a group.

The cutoff of **11** gives **1,869 low / 1,871 high** train tracks and **485 low / 451 high** test tracks. All five genres occur in both groups. Test genre/group sizes range from **45 to 153**; high-popularity jazz is smallest, so one prediction changes its recall by 2.22 percentage points.

| Genre     |   Low n |   High n |   Low recall |   High recall |
|:----------|--------:|---------:|-------------:|--------------:|
| classical |     124 |       59 |       0.9516 |        0.7288 |
| hip-hop   |      80 |       98 |       0.9250 |        0.6122 |
| jazz      |     153 |       45 |       0.9346 |        0.5778 |
| metal     |      63 |      136 |       1.0000 |        0.8603 |
| pop       |      65 |      113 |       0.8462 |        0.5752 |

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/popularity-recall.html' | relative_url }}" title="Recall by popularity group" width="100%" height="490" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/popularity-recall.html' | relative_url }}">Open interactive figure</a></p>

Low-popularity macro recall is **0.931481 (93.15%)**; high-popularity macro recall is **0.670870 (67.09%)**. The high-minus-low gap is **−0.260611 (−26.06 percentage points)**. Correct counts are **453/485 low** and **311/451 high**; macro recall averages genre-specific rates rather than these overall fractions.

Low-popularity recall is higher in **all five genres**. Jazz has the largest gap: **143/153 (93.46%) low** versus **26/45 (57.78%) high**, or **−35.69 points**. Plot hover shows group sizes. These per-genre comparisons are descriptive, not separate tests.

### Permutation test

**Null hypothesis (H0):** Within each true genre, the final model has the same probability of correctly classifying a track in Group X and Group Y. Observed recall differences arise from random variation under this null.

**Alternative hypothesis (H1):** The final model has lower **macro recall for Group X (low popularity)** than for **Group Y (high popularity)**. This concerns the average of the five genre-specific recalls; it does not require a disadvantage in every genre.

Use the one-sided test statistic **T = macro recall for Group Y − macro recall for Group X**. Large positive values support H1 because they indicate worse recognition of low-popularity tracks. Negative values indicate the opposite observed disparity.

For each permutation, shuffle popularity-group assignments **within each true genre**, preserving its group sizes, and recompute T. Keep each track's true label and final prediction paired and fixed, so its correctness does not change. This generates a reference distribution under the stated within-genre null while retaining the groups' genre composition. The fitted model is never retrained or modified during this test.

We use **10,000 permutations, seed 80, and alpha = 0.05**. The p-value is **(1 + number of permuted gaps at least as large as the observed gap) / 10,001**, including ties. This keeps the test in the declared direction and avoids reporting a zero Monte Carlo p-value.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/fairness-null.html' | relative_url }}" title="Fairness permutation null distribution" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/fairness-null.html' | relative_url }}">Open interactive figure</a></p>

The permutation null distribution is centered near zero. All **10,000 permuted statistics** are at least as large as the observed negative statistic, giving the upper-tail **p = (10,000 + 1)/(10,000 + 1) = 1.000000**.

At **alpha = 0.05**, we **do not reject H0 in favor of the declared alternative**: this test provides no evidence that the final model recognizes low-popularity tracks less reliably. **This does not establish equal performance or show that the model is fair.**

The observed difference is **−26.06 percentage points**, so low-popularity tracks have higher macro recall in this sample, opposite to the declared alternative. We keep the declared test direction rather than reverse it after seeing the results.

Shared artists, recording styles, and measurement availability may differ within a genre, limiting the exchangeability assumption. The smallest groups are also sensitive to a few predictions. These results apply to the selected five-genre dataset and this previously evaluated test partition, not to every Spotify track.
