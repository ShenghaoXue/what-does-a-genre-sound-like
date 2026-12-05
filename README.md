---
layout: default
permalink: /
---

# The Shape of Sound: What Audio Features Reveal About Music Genres

<nav class="report-nav" aria-label="Report sections">
<a href="#introduction">Introduction</a>
<a href="#data-cleaning-and-exploratory-data-analysis">Cleaning &amp; EDA</a>
<a href="#assessment-of-missingness">Missingness</a>
<a href="#hypothesis-testing">Hypothesis test</a>
<a href="#framing-a-prediction-problem">Prediction</a>
<a href="#baseline-model">Baseline</a>
<a href="#final-model">Final model</a>
<a href="#fairness-analysis">Fairness</a>
</nav>

## Introduction

The [adapted Spotify dataset](https://dsc80.com/proj04/project4-music/) contains **114,000 records and 21 data columns**, spanning 114 genre labels. A source row is a genre-labeled record, not necessarily a distinct recording. The five selected genres contain **5,000 records representing 4,795 track IDs**; cleaning leaves **4,676 unique tracks**.

**Potential Research Questions:** 

- Are shorter songs more popular, and does that relationship differ by genre?

- To what extent are audio characteristics distinct across different music genres?

- Are songs in a major key “happier” than songs in a minor key?

- Does higher energy mean greater danceability across all genres?

- Do explicit songs have a recognizable audio profile without examining their lyrics?

- Are collaborations more popular than solo-artist tracks?

- Does artist reach explain popularity better than a song’s audio characteristics?


**Selected Research question:** 

Which audio characteristics distinguish classical, hip-hop, jazz, metal, and pop, and how accurately can those characteristics classify an unseen track into one of these five genres?

These five genres offer contrasts in instrumentation, rhythm, vocal content, and production. Those associations motivate investigation rather than define every song. We keep the exact five labels separate. Hip-hop and pop can overlap in vocals and dance rhythms, but merging them would erase the distinction we want to investigate. Classical and jazz can share acoustic instrumentation while differing in musical traditions and performance practices, so shared descriptors do not justify combining their labels. We do not split any genre into subgenres: the selected table provides no consistent subgenre labels to support such a change. Removing tracks with conflicting selected labels is an observation-cleaning rule, distinct from merging or splitting the genre classes.

**Variable Definitions**

| Column | Scale or units | Meaning |
| --- | --- | --- |
| `track_id` | N/A | Spotify's unique identifier for the track. |
| `artists` | N/A | Artist name(s); multiple artists are separated by semicolons. |
| `album_name` | N/A | Name of the album. |
| `track_name` | N/A | Name of the track. |
| `popularity` | 0–100 | Spotify popularity score based on total plays and their recency; higher values mean greater popularity. |
| `duration_ms` | milliseconds (ms) | Duration of the track. |
| `release_date` | N/A | Track release date; format may be `YYYY-MM-DD`, `YYYY-MM`, or `YYYY`. |
| `explicit` | N/A | Whether the track contains explicit content: `True` or `False`. |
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

## Data Cleaning and Exploratory Data Analysis

We see that the raw dataset contains **114 unique genre labels** with exactly **1000 records** per label.

We will focus on the following **5** genres for further analysis:

1. Classical

2. Hip-hop

3. Jazz

4. Metal

5. Pop

Each of the five selected genres contributes 1,000 records, but a track can appear more than once. We want **one track with one genre label per row**.

1. **Remove conflicting genre labels:** 119 track IDs appear under more than one selected genre. Excluding all 238 records for these IDs avoids choosing an arbitrary label and leaves **4,762 records**.
2. **Keep the earliest release per track:** For each repeated `track_id`, keep the entire record with the earliest `release_date`. This removes 86 extra records and leaves **4,676 unique tracks**.

Thus, **5,000 − 238 − 86 = 4,676**. Excluding tracks with multiple selected labels limits the analysis to this single-label cohort; the findings do not describe crossover tracks or all Spotify music.

| Stage                           |   rows |   unique_tracks |   rows_removed |
|:--------------------------------|-------:|----------------:|---------------:|
| Five selected genres            |   5000 |            4795 |              0 |
| Remove conflicting genre labels |   4762 |            4676 |            238 |
| Keep one row per track          |   4676 |            4676 |             86 |

Release dates are parsed before choosing the earliest record: a year-only or year-and-month date uses the start of that year or month, and ties retain the first CSV row. Each retained row stays intact; missing values are not filled from later duplicates.

Zero tempo and zero time signature are treated as unavailable; `key == -1` is also treated as missing. Legitimate zeros in the other audio descriptors remain unchanged. The audio columns are numeric, and IDs and genre labels are text. We do not join `artists.csv`: the audio-only predictors do not require artist metadata or artist genre tags.

The table below previews the **4,676 cleaned tracks** used for EDA.

|   Row | track_id               | track_genre   |   energy |   acousticness |   danceability |   instrumentalness |   speechiness |   loudness | tempo   |   liveness |   valence |   popularity |
|------:|:-----------------------|:--------------|---------:|---------------:|---------------:|-------------------:|--------------:|-----------:|:--------|-----------:|----------:|-------------:|
|     0 | 7wrYBASu0OoxoDErd4Edxd | classical     |    0.268 |          0.593 |          0.643 |              0     |         0.09  |    -15.073 | —       |      0.316 |     0.62  |           58 |
|     1 | 7JGgKHHDgJCJkQCQxyHHdl | classical     |    0.638 |          0.581 |          0.608 |              0.017 |         0.029 |     -6.008 | 140.109 |      0.448 |     0.439 |           54 |
|     2 | 3tp3ij9dtY3CacQgd1OvRf | classical     |    0.308 |          0.581 |          0.583 |              0.011 |         0.046 |    -18.303 | 118.226 |      0.257 |     0.241 |           59 |
|     3 | 4Q7Q9bmbY5Lo7YamHngO4O | classical     |    0.268 |          0.593 |          0.643 |              0     |         0.09  |    -15.073 | —       |      0.316 |     0.62  |           62 |
|     4 | 6APAPsBCutqTFJ9OFTbeCa | classical     |    0.562 |          0.584 |          0.642 |              0     |         0.061 |     -9.304 | 149.82  |      0.104 |     0.671 |           59 |

### Grouped summaries on all cleaned tracks

| Genre     |   tracks |   tempo_observed |   energy_median |   acousticness_median |   danceability_median |   instrumentalness_median |   speechiness_median |   loudness_median |   tempo_median |   liveness_median |   valence_median |
|:----------|---------:|-----------------:|----------------:|----------------------:|----------------------:|--------------------------:|---------------------:|------------------:|---------------:|------------------:|-----------------:|
| classical |      916 |              597 |           0.142 |                 0.973 |                 0.377 |                     0.862 |                0.043 |           -20.538 |        102.941 |             0.119 |            0.343 |
| hip-hop   |      889 |              730 |           0.7   |                 0.121 |                 0.757 |                     0     |                0.095 |            -5.817 |        108.516 |             0.129 |            0.552 |
| jazz      |      989 |              677 |           0.332 |                 0.787 |                 0.499 |                     0     |                0.039 |           -10.673 |        111.673 |             0.125 |            0.504 |
| metal     |      992 |              896 |           0.89  |                 0.003 |                 0.472 |                     0     |                0.055 |            -4.986 |        126.756 |             0.144 |            0.402 |
| pop       |      890 |              736 |           0.616 |                 0.3   |                 0.629 |                     0     |                0.047 |            -6.942 |        120.045 |             0.114 |            0.499 |

<details markdown="1">
<summary>Quartiles and pooled descriptive statistics</summary>

| Genre     |   Quantile |   energy |   acousticness |   danceability |   instrumentalness |   speechiness |   loudness |   tempo |   liveness |   valence |
|:----------|-----------:|---------:|---------------:|---------------:|-------------------:|--------------:|-----------:|--------:|-----------:|----------:|
| classical |       0.25 |    0.054 |          0.919 |          0.284 |              0.135 |         0.037 |    -24.705 |  82.955 |      0.096 |     0.137 |
| classical |       0.75 |    0.261 |          0.991 |          0.478 |              0.915 |         0.05  |    -15.271 | 130.088 |      0.181 |     0.585 |
| hip-hop   |       0.25 |    0.566 |          0.046 |          0.677 |              0     |         0.058 |     -7.166 |  94.024 |      0.097 |     0.388 |
| hip-hop   |       0.75 |    0.8   |          0.268 |          0.825 |              0     |         0.181 |     -4.457 | 138.364 |      0.252 |     0.731 |
| jazz      |       0.25 |    0.21  |          0.652 |          0.422 |              0     |         0.033 |    -14.186 |  88.534 |      0.098 |     0.262 |
| jazz      |       0.75 |    0.497 |          0.892 |          0.602 |              0.001 |         0.051 |     -8.318 | 131.18  |      0.199 |     0.683 |
| metal     |       0.25 |    0.776 |          0     |          0.385 |              0     |         0.036 |     -6.45  | 103.026 |      0.098 |     0.252 |
| metal     |       0.75 |    0.946 |          0.021 |          0.546 |              0.016 |         0.084 |     -3.867 | 149.018 |      0.266 |     0.558 |
| pop       |       0.25 |    0.47  |          0.086 |          0.533 |              0     |         0.035 |     -8.73  |  95.055 |      0.094 |     0.338 |
| pop       |       0.75 |    0.727 |          0.593 |          0.715 |              0     |         0.079 |     -5.12  | 147.06  |      0.178 |     0.685 |

| Statistic   |   energy |   acousticness |
|:------------|---------:|---------------:|
| count       | 4676     |       4676     |
| mean        |    0.535 |          0.444 |
| std         |    0.289 |          0.388 |
| min         |    0.001 |          0     |
| 25%         |    0.287 |          0.037 |
| 50%         |    0.564 |          0.369 |
| 75%         |    0.781 |          0.85  |
| max         |    0.998 |          0.996 |

</details>

### Univariate distributions

Hover over plots for values and use the Plotly controls to zoom. On narrow screens, wide figures and tables can be scrolled horizontally; each figure also has a full-page link.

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

Classical tracks have a high acousticness median (0.973) and metal tracks a very low one (0.00316). Jazz is also relatively acoustic (median 0.787), with more variation than classical; pop has the widest middle 50% of values. Hip-hop and pop overlap substantially, and tails across genres show why acousticness alone cannot assign every track a correct label.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/energy-by-genre.html' | relative_url }}" title="Energy by genre" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/energy-by-genre.html' | relative_url }}">Open interactive figure</a></p>

Metal has the highest median energy (0.890) and classical the lowest (0.142). Jazz, hip-hop, and pop have overlapping energy ranges, and even the contrasting genres contain unusual tracks. Classical includes four tracks above 0.8 energy; these are valid tails, not automatically errors. The separation suggests useful descriptive information, but it is not a measured classification result or a causal effect of genre.

The grouped table shows other contrasts: hip-hop has the highest median danceability (0.757) and speechiness (0.0948), while classical has much higher median instrumentalness (0.8625) than the other groups and lower median loudness (−20.538 dB). Median liveness is similar across genres (0.114–0.1445), which does not rule out differences elsewhere in its distributions. Medians and quartiles expose skew hidden by a mean alone; for example, classical energy has a longer upper tail and metal energy a longer lower tail.

## Assessment of Missingness

We assess missing values in all **4,676 cleaned tracks**, before the modeling
split and imputation.

The cleaned cohort has **1,040 missing tempos (22.24%)** and **one missing time
signature (0.021%)**. Tempo-null counts decrease from **22,114** source records
to **1,116** selected records, **1,066** unambiguous records, and **1,039**
earliest-release tracks. Converting one zero tempo to missing gives **1,040**.
Values are not filled from later duplicates.

Artist, album, and track names are missing only in one excluded k-pop record,
so their missingness cannot be tested within the selected genres.

Missing-tempo rates are **34.8% for classical, 31.5% for jazz, 17.9% for hip-hop,
17.3% for pop, and 9.7% for metal**. The table and plot show these within-genre
rates. They describe association, not a causal effect of genre.

| Genre     |   missing_tracks |   total_tracks |   missing_percent |
|:----------|-----------------:|---------------:|------------------:|
| classical |              319 |            916 |            34.825 |
| hip-hop   |              159 |            889 |            17.885 |
| jazz      |              312 |            989 |            31.547 |
| metal     |               96 |            992 |             9.677 |
| pop       |              154 |            890 |            17.303 |

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/tempo-missingness.html' | relative_url }}" title="Tempo missingness by genre" width="100%" height="470" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/tempo-missingness.html' | relative_url }}">Open interactive figure</a></p>

For each comparison, **H0** states that missingness is independent of the
comparison variable; **H1** states that they are associated. We use **total
variation distance (TVD)** for categorical variables and the **absolute difference
in means** for numeric variables. Larger statistics support H1. Key codes 0–11
are nominal categories, so key uses TVD rather than a mean of its codes.

The plan below contains all **eight comparisons**. Each test shuffles the
missingness indicator across the same 4,676 tracks, preserving the missing count,
with **10,000 permutations** and the shared seed 80. Ties count as extreme, allowing
the code's small numerical tolerance. We use

$$
p = \frac{\text{extreme count} + 1}{10{,}001}
$$

and compare each raw p-value with **alpha = 0.05**. These p-values are
unadjusted for multiple comparisons.

The six original comparisons are retained. **Liveness and key were selected after
reviewing earlier results and remain exploratory**.
Liveness represents recording ambience; key represents tonal center, which can
change without changing beat rate. These rationales do not assume independence.
No new comparisons are added to obtain nonsignificance.

|   Comparison | missing_column   | comparison   | statistic                |   seed |
|-------------:|:-----------------|:-------------|:-------------------------|-------:|
|            0 | tempo            | track_genre  | TVD                      |     80 |
|            1 | tempo            | energy       | Absolute mean difference |     80 |
|            2 | tempo            | acousticness | Absolute mean difference |     80 |
|            3 | tempo            | popularity   | Absolute mean difference |     80 |
|            4 | tempo            | mode         | TVD                      |     80 |
|            5 | time_signature   | track_genre  | TVD                      |     80 |
|            6 | tempo            | liveness     | Absolute mean difference |     80 |
|            7 | tempo            | key          | TVD                      |     80 |

The tables report the complete eight-test family. All 12 pitch classes occur in
both tempo-availability groups; the unavailable-key code −1 is absent.

<details markdown="1">
<summary>Pitch-class support by tempo availability</summary>

|   Key |   tempo observed |   tempo missing |
|------:|-----------------:|----------------:|
|     0 |              381 |             123 |
|     1 |              370 |             123 |
|     2 |              318 |              96 |
|     3 |              173 |              54 |
|     4 |              288 |              67 |
|     5 |              309 |             108 |
|     6 |              316 |              54 |
|     7 |              383 |              98 |
|     8 |              287 |              96 |
|     9 |              324 |              97 |
|    10 |              236 |              71 |
|    11 |              251 |              53 |

</details>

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

The first five tempo tests each have **0 of 10,000** extreme permutations, giving
raw **p = 1/10,001 ≈ 0.000100**. Genre TVD is **0.256346** and mode TVD is
**0.068969**. Mean differences are **0.190107 energy units**, **0.222022
acousticness units**, and **7.562459 popularity points**. Missing-tempo tracks
have lower mean energy and popularity and higher mean acousticness. Genre TVD
compares genre shares between missing and observed groups; it differs from the
within-genre missingness rates shown above.

Liveness averages **0.167552** when tempo is missing and **0.182910** when
observed, a small difference of **0.015358**. Its **17** extreme permutations give
raw **p ≈ 0.001800**. Key gives **TVD = 0.078946** and **20** extremes, with raw
**p = 21/10,001 ≈ 0.002100**. Both comparisons remain exploratory.

For missing time signature versus genre, **TVD = 0.788663**, with **7,943**
extreme permutations and raw **p = 0.794321**. Only one track is missing
time signature, so a large TVD is common under permutation. The result provides
little evidence about independence or the missingness mechanism.

The Markdown table summarizes counts and the raw test evidence for each missing column.

| Summary | tempo | time_signature |
| --- | --- | --- |
| Missing cleaned tracks | 1,040 | 1 |
| Missing cleaned percent | 22.241% | 0.021% |
| Possible mechanism | MAR is plausible; NMAR remains possible | Insufficient evidence to distinguish MCAR, MAR, or NMAR |
| Possible cause | Availability varies with audio and genre traits | The zero meter occurs with zero tempo, suggesting shared extraction difficulty |
| Tests used | TVD for genre, mode, and key; mean differences for numeric variables | TVD for genre |
| Raw permutation p-values | 0.000100–0.002100 | 0.794321 |
| Main limitation | Associations with observed features do not rule out dependence on unobserved tempo | One missing track gives little power; nonsignificance does not establish MCAR |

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

Source-processing logs, extraction confidence, collection batches, and independent repeated tempo or meter estimates could help identify observed causes of missingness. No reported tempo comparison supplies an example without evidence of dependency; the nonsignificant time-signature result cannot establish independence for tempo.

## Hypothesis Testing

We use a **permutation test with the ANOVA F statistic** to examine whether acousticness differs across the five genres.

1. **Use all 4,676 cleaned tracks.**  
   The test uses each track’s `acousticness` and `track_genre`.

2. **State the hypotheses.**  
   - **Null:** Acousticness has the same distribution across all five genres.
   - **Alternative:** At least one genre’s distribution differs.

3. **Measure the observed separation.**  
   The F statistic compares how far apart the genre means are with how much acousticness varies within each genre:

   $$
   F=\frac{\text{variation between genre means, adjusted for group count}}
   {\text{variation within genres, adjusted for sample size}}
   $$

   A larger F indicates stronger separation. Our observed **F is 3,180.21**.

4. **Simulate what we would see under the null.**  
   Shuffle the genre labels **10,000 times**, keeping acousticness values and genre counts unchanged. Calculate F after each shuffle. This breaks the observed association between genre and acousticness and assumes labels are exchangeable under the null. Seed **80** makes the results reproducible.

5. **Calculate the p-value and conclude.**  
   **None** of the shuffled datasets produced an F as large as the observed value:

   $$
   p=\frac{0+1}{10{,}000+1}\approx0.0001
   $$

   Since **p < 0.05**, we reject the null: evidence suggests that acousticness differs across at least some genres.

   **The added ones prevent reporting a zero simulation p-value.**

We also report **η² = 0.7314**: approximately **73.1% of acousticness variation** in this dataset lies between genre means. This describes the size of the association.

This test does NOT identify which genre pairs differ significantly or establish causation.

## Framing a Prediction Problem

Our problem is a **multi-class classification** problem, where we will predict a track's `track_genre` (classical, hip-hop, jazz, metal, and pop) based on its audio features.

The primary metric is **macro-F1** score, which is the unweighted mean of the five per-genre
F1 scores. F1 is a suitable metric for this problem because it balances precision and recall, and because we care about both false positives and false negatives of the model. Furthermore, equal genre weighting fits the context of our problem: poor recognition of pop matters as much as poor recognition of metal.

For modeling, we will use a stratified **80% train / 20% test split** with seed 80. Both models use this same training and testing set.

The split contains **3,740 train tracks and 936 test tracks**. A prediction is made after extracting the audio descriptors and before knowing the genre label. Track IDs, names, artist metadata, popularity, and explicit status are excluded from the predictors; popularity is reserved for the subgroup audit. Accuracy and weighted-F1 give more influence to frequent genres than macro-F1 does.

## Baseline Model

`BASELINE_FEATURES` selects the baseline's original audio feature columns.

We exclude `tempo` because of large proportion of missing values.

All eight features are quantitative descriptors extracted from audio and available at prediction time without the genre label.

| Feature | Type | Meaning | Musical relevance |
| --- | --- | --- | --- |
| `energy` | Quantitative | Intensity/activity, 0–1. | Contrasts quiet classical passages with intense metal and other energetic recordings. |
| `acousticness` | Quantitative | Acoustic confidence, 0–1. | Contrasts acoustic classical/jazz profiles with amplified or electronic production. |
| `danceability` | Quantitative | Rhythmic suitability for dancing, 0–1. | May separate groove-oriented hip-hop/pop from less regular rhythmic profiles. |
| `instrumentalness` | Quantitative | Estimated absence of vocals, 0–1. | May separate instrumental classical/jazz from vocal-centered genres. |
| `speechiness` | Quantitative | Spoken-word content, 0–1. | May identify rap-like delivery while allowing overlap with sung/spoken recordings. |
| `loudness` | Quantitative | Average loudness, dB. | Captures production/intensity differences beyond energy, though the two are correlated. |
| `liveness` | Quantitative | Evidence of an audience, 0–1. | May capture performance-setting differences, without treating the score as proof of a live recording. |
| `valence` | Quantitative | Estimated musical positivity, 0–1. | May distinguish tonal/mood profiles alongside rhythm and instrumentation. |

Our baseline model is a multinomial **logistic regression** model.

The baseline has **8 quantitative, 0 ordinal, and 0 nominal inputs**, so no categorical encoding is needed. One pipeline selects these columns, learns median imputation from the training fold, standardizes the features, and fits logistic regression with **C = 1, lbfgs, and max_iter = 2,000**. Both models use the same five shuffled stratified training folds with seed 80; preprocessing is fitted within each fold.

### Baseline validation results

|   Fold |   macro_f1 |   accuracy |   log_loss |
|-------:|-----------:|-----------:|-----------:|
|      1 |     0.7338 |     0.7393 |     0.7184 |
|      2 |     0.7412 |     0.7460 |     0.6883 |
|      3 |     0.7645 |     0.7701 |     0.6344 |
|      4 |     0.7105 |     0.7206 |     0.7194 |
|      5 |     0.7011 |     0.7086 |     0.7272 |

Each training track contributes one held-out prediction to the following out-of-fold report.

| Genre     |   precision |   recall |   f1-score |   support |
|:----------|------------:|---------:|-----------:|----------:|
| classical |      0.9059 |   0.8145 |     0.8578 |       733 |
| hip-hop   |      0.6870 |   0.7595 |     0.7214 |       711 |
| jazz      |      0.6866 |   0.7396 |     0.7121 |       791 |
| metal     |      0.8458 |   0.8991 |     0.8716 |       793 |
| pop       |      0.5350 |   0.4508 |     0.4893 |       712 |

Mean validation macro-F1 is approximately **0.7302**. The baseline is a useful reference, but its out-of-fold F1 is much lower for pop (**0.4893**) than for metal (**0.8716**) or classical (**0.8578**). On the same 936 test tracks used for the final model, it achieves **0.7314 macro-F1** and **0.7404 accuracy**.

The training-set popularity median is **11**; this threshold is fixed here for the later subgroup audit.

## Final Model

`ADDITIONAL_FEATURES` selects original audio columns to add to the baseline.

`SELECTED_INTERACTIONS` maps each engineered feature name to its formula.

`FINAL_FEATURES` combines those original columns in `AUDIO_FEATURES` order.

The final model retains the baseline descriptors and adds `tempo` and four new engineered quantitative features.

| Added feature | Type | Meaning | Musical relevance |
| --- | --- | --- | --- |
| `tempo` | Quantitative | Estimated beat rate, BPM. | May capture rhythmic differences; missingness can also carry collection artifacts. |

The new features are defined as below:

| Interaction | Inputs | Formula | Meaning | Musical relevance |
| --- | --- | --- | --- | --- |
| `acoustic_energy` | `acousticness`, `energy` | `acousticness * energy` | Joint acoustic-confidence and intensity score. | May distinguish energetic acoustic recordings from quiet acoustic or amplified tracks. |
| `vocal_danceability` | `instrumentalness`, `danceability` | `(1 - instrumentalness) * danceability` | Danceability weighted by a heuristic for vocal content. | May distinguish vocal dance-oriented hip-hop/pop profiles from instrumental tracks. |
| `speech_valence` | `speechiness`, `valence` | `speechiness * valence` | Joint score for spoken content and musical positivity. | May capture genre differences in how spoken content combines with musical positivity. |
| `live_danceability` | `liveness`, `danceability` | `liveness * danceability` | Danceability weighted by evidence of an audience. | May distinguish danceable recordings with stronger audience evidence from other performance profiles. |

The final model is **XGBoost**, a gradient boosting tree model. 

We will use the nine original audio features and four engineered interactions. Scaling is not needed for tree models.

XGBoost trains with `multi:softprob` and `mlogloss`; we compare configurations using **mean five-fold macro-F1**.

**Optuna** is a fast Hyper-parameter tuning framework. We use **50 sequential
trials**, the **TPE sampler**, and the same five validation folds. 

See [Optuna’s official documentation](https://optuna.readthedocs.io/en/stable/).

| Hyperparameter | Search range |
| --- | --- |
| `n_estimators` | Every integer from 150 to 600 |
| `max_depth` | Every integer from 2 to 6 |
| `learning_rate` | 0.02–0.20, logarithmic |
| `min_child_weight` | 1–12, logarithmic |
| `subsample` | 0.65–1.0 |
| `colsample_bytree` | 0.65–1.0 |
| `reg_alpha` | 0.0001–3.0, logarithmic |
| `reg_lambda` | 0.1–20.0, logarithmic |

Optuna is faster because later trials use completed trials to guide the search.

If GridSearchCV was used instead, it will test every combination of the fixed values in the alternative grid (which is extremely slow!):

- **Configurations:** 5 × 3 × 2 × 3 × 2 × 2 × 3 × 3 = **3,240**.
- **GridSearchCV fits:** 3,240 configurations × 5 folds = **16,200**.

The final pipeline selects the nine original columns, imputes their training-fold medians, constructs the four interactions, and fits XGBoost. Selection uses training-fold scores. The selected hyperparameters below are shown at the precision saved in the notebook.

| Hyperparameter   |   selected value |
|:-----------------|-----------------:|
| n_estimators     |       187.000000 |
| max_depth        |         6.000000 |
| learning_rate    |         0.093559 |
| min_child_weight |         1.877817 |
| subsample        |         0.737661 |
| colsample_bytree |         0.658039 |
| reg_alpha        |         0.308994 |
| reg_lambda       |         0.796825 |

### Validation comparison

|   Fold |   Logistic baseline |   Tuned XGBoost |   Final minus baseline |
|-------:|--------------------:|----------------:|-----------------------:|
|      1 |              0.7338 |          0.8107 |                 0.0769 |
|      2 |              0.7412 |          0.8134 |                 0.0722 |
|      3 |              0.7645 |          0.8431 |                 0.0786 |
|      4 |              0.7105 |          0.8246 |                 0.1140 |
|      5 |              0.7011 |          0.7750 |                 0.0739 |

The selected model has **0.8133 mean validation macro-F1**, with improvement over the baseline on all five shared folds.

### Same-track test evaluation

Both selected pipelines are refit on all 3,740 training tracks and evaluated on the same 936 test tracks.

| Model             |   macro_f1 |   accuracy |   log_loss |   test_tracks |
|:------------------|-----------:|-----------:|-----------:|--------------:|
| Logistic baseline |     0.7314 |     0.7404 |     0.6823 |           936 |
| Tuned XGBoost     |     0.8146 |     0.8162 |     0.4707 |           936 |

Using the saved rounded scores, test macro-F1 increases from **0.7314 to 0.8146**, approximately **8.32 percentage points**. The classifier, original features, and engineered features change together, so this difference does not isolate the contribution of the interactions.

**Evaluation history matters:** This test partition has already been evaluated in earlier model revisions. These same-track scores describe the current models on that known partition; they are not a fresh independent confirmation.

### Performance by genre

| Model             | Genre     |   precision |   recall |   f1-score |   support |
|:------------------|:----------|------------:|---------:|-----------:|----------:|
| Logistic baseline | classical |      0.8988 |   0.8251 |     0.8604 |       183 |
| Logistic baseline | hip-hop   |      0.6919 |   0.7697 |     0.7287 |       178 |
| Logistic baseline | jazz      |      0.6909 |   0.7677 |     0.7273 |       198 |
| Logistic baseline | metal     |      0.8233 |   0.8894 |     0.8551 |       199 |
| Logistic baseline | pop       |      0.5630 |   0.4270 |     0.4856 |       178 |
| Tuned XGBoost     | classical |      0.9471 |   0.8798 |     0.9122 |       183 |
| Tuned XGBoost     | hip-hop   |      0.7701 |   0.7528 |     0.7614 |       178 |
| Tuned XGBoost     | jazz      |      0.7972 |   0.8535 |     0.8244 |       198 |
| Tuned XGBoost     | metal     |      0.9231 |   0.9045 |     0.9137 |       199 |
| Tuned XGBoost     | pop       |      0.6486 |   0.6742 |     0.6612 |       178 |

<div class="figure-scroll wide-figure">
<iframe src="{{ '/assets/genre-confusions.html' | relative_url }}" title="Baseline and final model confusion matrices" width="100%" height="550" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/genre-confusions.html' | relative_url }}">Open interactive figure</a></p>

The largest directed confusions in the final model are **hip-hop → pop (33 tracks)** and **pop → hip-hop (32 tracks)**. The table below lists the five largest errors; plot hover shows counts and the colors show recall within each true genre.

| true_genre   | predicted_genre   |   tracks |
|:-------------|:------------------|---------:|
| hip-hop      | pop               |       33 |
| pop          | hip-hop           |       32 |
| pop          | jazz              |       20 |
| jazz         | pop               |       16 |
| classical    | jazz              |       15 |

## Fairness Analysis

**Does the final genre classifier perform worse for low-popularity tracks (Group X) than for high-popularity tracks (Group Y)?**

`popularity` is Spotify's existing 0–100 score, based mainly on total plays and how recently those plays occurred. Keep the grouping rule established in the Baseline Model section:

- **Group X — low popularity:** score **below 11**.
- **Group Y — high popularity:** score **11 or above**.

The cutoff **11** is the median of the **3,740 training set**, fixed before examining group errors.

This is a subgroup performance assessment. Popularity is not a fitted predictor. Macro recall gives equal weight to recognition of each true genre; the audit does not establish demographic or causal fairness.

**Null hypothesis (H0):** Within each true genre, the final model has the same probability of correctly classifying a track in Group X and Group Y. Observed recall differences arise from random variation under this null.

**Alternative hypothesis (H1):** The final model has lower **macro recall for Group X (low popularity)** than for **Group Y (high popularity)**. This concerns the average of the five genre-specific recalls; it does not require a disadvantage in every genre.

Use the one-sided test statistic **T = macro recall for Group Y − macro recall for Group X**. In terms of genre-specific recalls $r$,

$$
T = \frac{1}{5}\sum_{g=1}^{5}(r_{g,\mathrm{high}}-r_{g,\mathrm{low}}).
$$

Large positive values support H1 because they indicate worse recognition of low-popularity tracks. Negative values indicate the opposite observed disparity.

For each permutation, shuffle popularity-group assignments **within each true genre**, preserving its group sizes, and recompute T. Keep each track's true label and final prediction paired and fixed, so its correctness does not change. This generates a reference distribution under the stated within-genre null while retaining the groups' genre composition. The fitted model is never retrained or modified during this test.

Use **10,000 permutations, seed 80, and significance level alpha = 0.05**. Count upper-tail ties with a $10^{-12}$ numerical tolerance and use the corrected Monte Carlo p-value

$$
p = \frac{1 + \#\{T_{\mathrm{perm}} \geq T_{\mathrm{observed}}\}}{10{,}001}.
$$

| Genre      |   Train: low popularity |   Train: high popularity |   Test: low popularity |   Test: high popularity |
|:-----------|------------------------:|-------------------------:|-----------------------:|------------------------:|
| classical  |                     464 |                      269 |                    124 |                      59 |
| hip-hop    |                     338 |                      373 |                     80 |                      98 |
| jazz       |                     569 |                      222 |                    153 |                      45 |
| metal      |                     232 |                      561 |                     63 |                     136 |
| pop        |                     266 |                      446 |                     65 |                     113 |
| All genres |                    1869 |                     1871 |                    485 |                     451 |

The cutoff of **11** gives **1,869 low / 1,871 high** train tracks and **485 low / 451 high** test tracks. All five genres occur in both groups. Test genre/group sizes range from **45 to 153**; high-popularity jazz is smallest, so one prediction changes its recall by 2.22 percentage points.

The groups have different genre mixtures. Equal genre weights and within-genre shuffling account for this composition.

| Genre     |   low_tracks |   high_tracks |   low_correct |   high_correct |   low_recall |   high_recall |   high_minus_low |
|:----------|-------------:|--------------:|--------------:|---------------:|-------------:|--------------:|-----------------:|
| classical |          124 |            59 |           118 |             43 |       0.9516 |        0.7288 |          -0.2228 |
| hip-hop   |           80 |            98 |            74 |             60 |       0.9250 |        0.6122 |          -0.3128 |
| jazz      |          153 |            45 |           143 |             26 |       0.9346 |        0.5778 |          -0.3569 |
| metal     |           63 |           136 |            63 |            117 |       1.0000 |        0.8603 |          -0.1397 |
| pop       |           65 |           113 |            55 |             65 |       0.8462 |        0.5752 |          -0.2709 |

| Popularity group   |   test_tracks |   correct_predictions |   macro_recall |
|:-------------------|--------------:|----------------------:|---------------:|
| Low popularity     |           485 |                   453 |         0.9315 |
| High popularity    |           451 |                   311 |         0.6709 |

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/popularity-recall.html' | relative_url }}" title="Recall by popularity group" width="100%" height="490" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/popularity-recall.html' | relative_url }}">Open interactive figure</a></p>

Low-popularity macro recall is **0.931481 (93.15%)**; high-popularity macro recall is **0.670870 (67.09%)**. The high-minus-low gap is **−0.260611 (−26.06 percentage points)**. Correct counts are **453/485 low** and **311/451 high**; macro recall averages genre-specific rates rather than these overall fractions.

Low-popularity recall is higher in **all five genres**. Jazz has the largest gap: **143/153 (93.46%) low** versus **26/45 (57.78%) high**, or **−35.69 points**. Plot hover shows group sizes. These per-genre comparisons are descriptive, not separate tests.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/fairness-null.html' | relative_url }}" title="Fairness permutation null distribution" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/fairness-null.html' | relative_url }}">Open interactive figure</a></p>

The observed **T = −0.260611** corresponds to **93.15% macro recall for Group X (low popularity)** and **67.09% for Group Y (high popularity)**. The negative high-minus-low difference means the low-popularity group performed better by **26.06 percentage points**, opposite to the declared alternative.

The permutation null distribution is centered near zero. All **10,000 permuted statistics** are at least as large as the observed negative statistic, giving the upper-tail **p = (10,000 + 1)/(10,000 + 1) = 1.000000**.

At **alpha = 0.05**, we **do not reject H0 in favor of the declared alternative**: this test provides no evidence that the final model recognizes low-popularity tracks less reliably. **This does not establish equal performance or show that the model is fair.**

Shared artists, nonrandom source collection, excluded crossover labels, and the previously evaluated test sample limit interpretation. These results concern the five selected genres in this dataset.
