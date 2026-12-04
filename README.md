---
layout: default
permalink: /
---

# What Does a Genre Sound Like?

<div class="report-lede" markdown="1">
Acousticness, rhythm, and intensity carry a recognizable genre signature, but the boundaries overlap. Across five selected genres, an audio-descriptor classifier reached **0.8182 macro-F1**, compared with **0.5498** for a two-feature baseline on the same 936 test tracks. The analysis below explains those patterns, the data cleaning behind them, and the limits of that comparison.
</div>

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

**Which audio characteristics distinguish classical, hip-hop, jazz, metal, and pop, and how accurately can those characteristics classify an unseen track?** Understanding both separation and overlap can help organize music catalogs and show what genre labels capture about a recording.

These five genres meet the assignment's at-least-five-genres requirement and offer contrasts in instrumentation, rhythm, vocal content, and production. Those associations motivate investigation rather than define every song. We keep the exact five labels separate: combining hip-hop with pop would erase a distinction of interest, while the acoustic instrumentation shared by classical and jazz does not make them the same musical tradition. We do not split genres because the selected data lack consistent subgenre labels. Excluding individual tracks with ambiguous selected labels is a separate cleaning decision, not a merger of genres.

The [course-adapted Spotify dataset](https://dsc80.com/proj04/project4-music/) derives from Spotify Web API data and a Kaggle collection, with assignment modifications. The file downloaded on November 19, 2026 contains **114,000 records, 22 columns, and 89,741 distinct track IDs**, spanning 114 genre labels. Our five labels contain **5,000 records representing 4,795 IDs**. Cleaning yields **4,676 unique tracks**: 916 classical, 889 hip-hop, 989 jazz, 992 metal, and 890 pop. Exploration and statistical tests use **3,740 train tracks**; the other **936 tracks** form the fixed test partition.

A source row is a genre-labeled record, not necessarily a distinct recording. The source has exactly 1,000 records per genre and is not documented as a random Spotify sample. Our conclusions concern tracks with an unambiguous label among the selected five in this dataset; a retained track can still have labels outside that selection. Excluding crossover tracks can make classification easier. Unique tracks may share artists, so unseen-track performance is not unseen-artist performance.

The main audio variables are algorithmic estimates, not direct listener judgments. Definitions follow the [dataset's column descriptions](https://dsc80.com/proj04/project4-music/).

| Column | Units or range | What it describes |
| --- | --- | --- |
| `energy` | 0–1 | Intensity and activity |
| `acousticness` | 0–1 | Confidence in an acoustic sound |
| `danceability` | 0–1 | Rhythmic suitability for dancing |
| `instrumentalness` | 0–1 | Estimated absence of vocals |
| `speechiness` | 0–1 | Spoken-word content |
| `loudness` | dB, typically −60 to 0 | Average track loudness |
| `tempo` | Beats per minute (BPM) | Estimated beat rate |
| `liveness` | 0–1 | Evidence of an audience in the recording |
| `valence` | 0–1 | Estimated musical positivity |

`track_genre` is the response. `track_id` supports duplicate detection and split membership; `popularity` (0–100) is retained only for the subgroup audit. Neither is a predictor.

## Data Cleaning and Exploratory Data Analysis

### One track, one selected label

We first filter to the five exact genre labels and inspect every source column, including unused metadata. We remove all **238 records belonging to 119 IDs with multiple selected labels**: 102 hip-hop/pop pairs, 10 classical/jazz, 6 classical/metal, and 1 classical/pop. We do not choose a label according to model performance.

The remaining 4,762 rows represent 4,676 tracks. All observed audio values and labels agree within repeated IDs, so we reconcile **86 repeated records**. Metadata comes from the first source row deterministically; 72 IDs have conflicting release dates, which remain unused. A sole observed tempo can be recovered from another record for the same track. This recovers **12 measurements**, reducing first-record tempo nulls from 1,032 to 1,020 before sentinel handling.

| Stage | Records / tracks | Effect |
| --- | ---: | --- |
| Full source | 114,000 records | 114 genre labels |
| Five selected genres | 5,000 records | 4,795 distinct track IDs |
| Remove ambiguous selected labels | 4,762 records | Exclude 119 IDs / 238 rows |
| Reconcile duplicates | 4,676 tracks | Collapse 86 repeated records |
| Fixed train partition | 3,740 tracks | Used for exploration and model development |
| Fixed test partition | 936 tracks | Same IDs for both model evaluations |

Zero beats per minute and zero beats per measure are not usable tempo or meter measurements. Both occur on one jazz track; we convert them to missing. There are no `key == -1` sentinels in this cohort. Legitimate zeros in the bounded descriptors remain unchanged, including zero instrumentalness. The resulting cohort has **1,021 missing tempos and one missing time signature**. We retain the raw data and metadata audit view and do not impute values for EDA.

### Formats and the no-join decision

IDs and genres are text, with exact matching; the nine audio descriptors already import as numeric floating-point values, so additional numeric parsing is unnecessary. Popularity is an integer score. Key and mode are nominal category codes, not continuous measurements. Time signature becomes floating-point after its zero sentinel is replaced by a null. No rescaling or date conversion is needed for the analysis.

We leave unused release-date strings in their varying original precision and unused semicolon-separated artist strings unparsed. We do **not join `artists.csv`**: the audio-only question needs neither identity nor artist genre tags, names need not be unique matching keys, and no join is needed to measure the predictors. Thus no unmatched-join policy or join-induced row multiplication enters this cohort. This also avoids using artist genres to reveal the target label.

After deterministic cleaning, we reserve 20% of unique track IDs with stratification and **seed 80**, recording their membership and order. Full-cohort counts describe cleaning; all feature summaries and EDA plots below use only the train partition.

### A view of the cleaned data

These are the first five train records, with a readable subset of the cleaned columns. Missing tempo remains missing at this stage.

|   Row | Genre   |   Energy |   Acousticness |   Danceability | Tempo (BPM)   |
|------:|:--------|---------:|---------------:|---------------:|:--------------|
|     0 | metal   |    0.946 |          0.000 |          0.468 | 81.961        |
|     1 | jazz    |    0.210 |          0.920 |          0.320 | —             |
|     2 | jazz    |    0.332 |          0.787 |          0.484 | —             |
|     3 | jazz    |    0.429 |          0.457 |          0.632 | 143.174       |
|     4 | hip-hop |    0.636 |          0.467 |          0.348 | 73.416        |

### Distributions and genre contrasts

Hover over plots for values and use the Plotly controls to zoom. On narrow screens, wide figures and tables can be scrolled horizontally; each figure also has a full-page link.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/energy-distribution.html' | relative_url }}" title="Energy distribution" width="100%" height="460" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/energy-distribution.html' | relative_url }}">Open interactive figure</a></p>

Energy spans almost the full scale: 866 train tracks exceed 0.8, compared with 666 at or below 0.2. This pooled distribution mixes quiet and intense recordings, so genre-specific comparisons help explain its spread.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/acousticness-distribution.html' | relative_url }}" title="Acousticness distribution" width="100%" height="460" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/acousticness-distribution.html' | relative_url }}">Open interactive figure</a></p>

Acousticness is concentrated near the low and high ends, with fewer tracks in the middle. A single pooled mean would hide this shape; near-zero and near-one scores are valid acoustic-confidence measurements.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/acousticness-by-genre.html' | relative_url }}" title="Acousticness by genre" width="100%" height="490" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/acousticness-by-genre.html' | relative_url }}">Open interactive figure</a></p>

Classical has median acousticness 0.975, versus 0.00275 for metal; jazz is also relatively acoustic at 0.785. Hip-hop and pop overlap, and genre tails show why acousticness alone cannot classify every track correctly.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/energy-by-genre.html' | relative_url }}" title="Energy by genre" width="100%" height="490" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/energy-by-genre.html' | relative_url }}">Open interactive figure</a></p>

Metal has the highest median energy (0.898) and classical the lowest (0.144), while jazz, hip-hop, and pop overlap. Three classical train tracks exceed 0.8 energy; unusual observations remain in the analysis rather than being removed for contradicting a typical genre profile.

Boxes show medians and the middle 50%; whiskers extend to observations within 1.5 interquartile ranges, and points beyond them are not automatically data errors. The grouped table provides complementary centers for additional descriptors; values below are rounded to three decimals.

| Genre     |   Train tracks |   Energy median |   Acousticness median |   Danceability median |   Instrumentalness median |
|:----------|---------------:|----------------:|----------------------:|----------------------:|--------------------------:|
| classical |            733 |           0.144 |                 0.975 |                 0.383 |                     0.862 |
| hip-hop   |            711 |           0.703 |                 0.126 |                 0.756 |                     0.000 |
| jazz      |            791 |           0.332 |                 0.785 |                 0.499 |                     0.000 |
| metal     |            793 |           0.898 |                 0.003 |                 0.467 |                     0.000 |
| pop       |            712 |           0.616 |                 0.300 |                 0.628 |                     0.000 |

Hip-hop has the highest median danceability (0.756), while classical has much higher median instrumentalness (0.862). The notebook's broader grouped summary also shows hip-hop's highest median speechiness (0.0948) and classical's lowest median loudness (−20.513 dB). These contrasts suggest that rhythm, vocals, and production could complement acousticness and energy. Observed-tempo summaries exclude 809 missing train values, and these descriptive patterns do not establish causal effects.

## Assessment of Missingness

### What is missing, and at which stage?

The full source has 22,114 null tempo records; filtering to the five genres leaves 1,116, and ambiguous-label exclusion leaves 1,066. Selecting one record per track leaves 1,032; coalescing duplicate measurements leaves 1,020; masking one zero tempo gives **1,021 / 4,676 (21.835%)** missing tempos. The train partition contains **809 / 3,740 (21.631%)** missing tempos and **1 / 3,740 (0.027%)** missing time signatures. Every other selected-cohort source column is complete.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/tempo-missingness.html' | relative_url }}" title="Unavailable tempo by genre" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/tempo-missingness.html' | relative_url }}">Open interactive figure</a></p>

Missing tempo is more common in classical (32.7%) and jazz (30.7%) than metal (9.5%), hip-hop (18.0%), or pop (17.3%). These are within-genre missingness rates; the test below compares genre distributions between missing- and observed-tempo groups.

### Dependency tests

For each comparison, **H0** states that the missingness indicator is independent of the named observed variable; **H1** states that it is dependent. We shuffle the indicator across the unchanged train tracks, preserving the number missing, with **10,000 permutations per comparison and alpha 0.05**. Larger statistics support dependence. For categorical genre, mode, and key, total variation distance (TVD) compares normalized category counts without treating codes as quantities. For numeric features, absolute mean differences test separation in means and can miss other forms of dependence.

We count ties as extreme and use **p = (extreme count + 1) / 10,001**, then apply Holm adjustment over all eight reported comparisons. Seeds 8030–8035 correspond to the initial six rows below; 8036 and 8037 correspond to liveness and key. The original six-comparison set was specified before results. Liveness was a disclosed November 19 exploratory extension; nominal key was a separately declared November 26 follow-up motivated by pitch class being distinct from beat rate. Each extension had a one-comparison stopping rule. Their adaptive selection remains exploratory even after correction.

| Missing column   | Compared with   | Statistic                |   Observed |    Raw p |   Holm p |
|:-----------------|:----------------|:-------------------------|-----------:|---------:|---------:|
| tempo            | track_genre     | TVD                      |   0.241864 | 0.000100 | 0.000800 |
| tempo            | energy          | Absolute mean difference |   0.182063 | 0.000100 | 0.000800 |
| tempo            | acousticness    | Absolute mean difference |   0.210618 | 0.000100 | 0.000800 |
| tempo            | popularity      | Absolute mean difference |   6.452310 | 0.000100 | 0.000800 |
| tempo            | mode            | TVD                      |   0.072931 | 0.000300 | 0.001200 |
| time_signature   | track_genre     | TVD                      |   0.788714 | 0.787321 | 0.787321 |
| tempo            | liveness        | Absolute mean difference |   0.019129 | 0.000600 | 0.001800 |
| tempo            | key             | TVD                      |   0.081963 | 0.009799 | 0.019598 |

All seven tempo comparisons show evidence of association after adjustment. Missing-tempo tracks have lower mean energy and popularity and higher mean acousticness. The liveness difference is only 0.019129 on a 0–1 scale, illustrating why a small p-value should not be confused with a large difference. The nonsignificant time-signature comparison is based on one missing track: its discrete null makes a large TVD unsurprising, with very low power.

**Unresolved course criterion:** None of the reported tempo comparisons supplies the required same-column example without evidence of dependency. The nonsignificant time-signature result cannot replace it. No staff exception has been received; we stopped under the declared rules rather than searching until a preferred p-value appeared. This limitation is disclosed, not counted as satisfying the criterion.

### Missingness mechanisms

| Column and scope | Provisional explanation | Evidence and uncertainty |
| --- | --- | --- |
| `tempo`: 809 missing train values (21.631%) | **MAR-compatible** dependence on recorded features; **NMAR** remains plausible | All seven observed-variable comparisons are significant. If those observed variables capture the availability process, MAR is a working explanation. If tempo extraction fails because of an unusually slow, fast, unstable, or ambiguous *unobserved true tempo*, residual dependence on that missing value would be NMAR. Tests do not establish either mechanism. |
| `time_signature`: one missing train value (0.027%) | **Undetermined: MCAR, MAR, and NMAR cannot be distinguished** | The same track has unavailable tempo and meter, suggesting shared beat-structure extraction failure. An observed cause could support MAR; unobserved rhythmic irregularity could support NMAR. Genre TVD p = 0.787321 is uninformative with one event and does not establish MCAR. |
| `artists`: one source-only null | Mechanism undetermined | The null belongs to one excluded k-pop record, leaving no missingness variation to test in the selected cohort. Shared metadata retrieval or serialization failure is plausible, but its cause is unknown. |
| `album_name`: one source-only null | Mechanism undetermined | The same excluded record is missing this field; no selected-cohort permutation comparison is estimable. No MCAR/MAR/NMAR finding follows. |
| `track_name`: one source-only null | Mechanism undetermined | The same excluded record is missing this field; no selected-cohort permutation comparison is estimable. No MCAR/MAR/NMAR finding follows. |

Each source-only metadata null is 1 / 114,000 rows (about 0.000877%). We audited these columns before excluding unused predictors. Source-processing or course modifications may also explain missingness; the CSV alone does not identify the mechanism. Extraction confidence, API error logs, collection batches, original metadata, course modification records, and independent repeated tempo/meter estimates could expose observed causes and make a MAR account more credible.

The tests assume exchangeability across tracks under their nulls. Shared artists can violate this assumption; numerical mean tests also do not detect every distributional difference. No nonsignificant result proves independence, and no permutation test proves MCAR, MAR, or NMAR.

## Hypothesis Testing

**Does acousticness have the same distribution across the five genres?** The null states equal acousticness distributions across classical, hip-hop, jazz, metal, and pop; the alternative is that at least one differs. This is separate from the missingness tests.

We use the **ANOVA F statistic**, the ratio of between-genre to within-genre mean squares. It compares mean separation with within-genre variation and is especially sensitive to mean differences, rather than every possible distributional change. We permute genre labels among the 3,740 unique train tracks, preserving genre sizes and acousticness values. The reference is this permutation distribution, not a parametric F distribution.

The design specifies **10,000 permutations, seed 804, and alpha 0.05**. This conventional threshold balances sensitivity and false positives under the null assumptions and was fixed before computing the result. The question was proposed in the plan and its pattern was already seen in train EDA, so the test is an exploratory train-cohort investigation rather than independent confirmation.

| Quantity | Result |
| --- | ---: |
| Observed F | 2,584.068455 |
| Permutations as extreme | 0 / 10,000 |
| Corrected Monte Carlo p | 1 / 10,001 ≈ 0.000100 |
| Descriptive eta-squared | 0.734566 |

At alpha 0.05, we reject the equal-distribution null under exchangeability. There is evidence that acousticness differs across at least some genres. Mean acousticness is approximately 0.929 for classical, 0.713 for jazz, 0.355 for pop, 0.190 for hip-hop, and 0.037 for metal. About 73.5% of the train-sample acousticness variation lies between genre means; this is descriptive association, not a causal effect.

The test does not identify significant pairs; we performed no post-hoc pairwise tests. Shared artists, excluded crossover tracks, and nonrandom source sampling limit inference. The minimum attainable corrected p-value is 1 / 10,001, not zero, and the fixed test partition was not used for this analysis.

## Framing a Prediction Problem

We predict **`track_genre` in five-class, single-label classification**. Genre is the response because recognizing it from audio descriptors directly tests whether these characteristics distinguish the chosen categories. A prediction is made after extracting a track's audio descriptors and before knowing its selected genre; this is not a raw-waveform model.

The primary metric is **macro-F1**: compute precision/recall-based F1 separately for each of the five genres, then average them equally. This rewards both recognition and correct labeling for every genre. Accuracy can conceal a weak class, and weighted-F1 gives more influence to frequent genres. Even with fairly balanced classes, equal genre weighting matches our question. Accuracy and per-genre metrics provide additional context; comparison is against this project's own baseline on the same five genres, not classmates' different genre selections.

Both models use the same recorded 3,740 train / 936 test partition, with no track ID overlap. Model development uses **five shuffled stratified train folds, seed 80**. Imputation, scaling, feature engineering, and estimation are fitted within each fold's complete pipeline. After selection, each pipeline is refit on all train tracks only. No imputation uses the true genre. This tests unseen tracks, which can share artists with training tracks.

### Why these predictors are available and relevant

Every original predictor below is extracted from the audio without the genre label. Missing values use medians learned from the training fold. Energy and acousticness are standardized in the logistic baseline; the final tree model does not require scaling. Engineered predictors are computed after fold-training imputation from the listed available audio inputs. Neither original nor engineered inputs use metadata, labels, or test-fitted transformations.

| Predictor | Prediction-time source / transformation | Relevance to the task |
| --- | --- | --- |
| `energy` | Audio intensity estimate; fold median; baseline scaling | Contrasts quiet passages with intense metal and other energetic recordings. |
| `acousticness` | Audio acoustic-confidence estimate; fold median; baseline scaling | Contrasts acoustic classical/jazz profiles with amplified or electronic production. |
| `danceability` | Audio rhythmic estimate; fold median | May distinguish groove-oriented hip-hop/pop from less regular rhythms. |
| `instrumentalness` | Audio vocal-absence estimate; fold median | May distinguish instrumental recordings from vocal-centered songs. |
| `speechiness` | Audio spoken-word estimate; fold median | May capture rap-like delivery while allowing overlap with sung and spoken recordings. |
| `loudness` | Audio average dB; fold median | Adds production/intensity information, although it correlates with energy. |
| `tempo` | Audio estimated BPM; fold median | May capture rhythmic differences; measurement availability may also carry artifacts. |
| `liveness` | Audio audience-evidence estimate; fold median | May distinguish performance settings, without proving a recording is live. |
| `valence` | Audio positivity estimate; fold median | May distinguish mood profiles alongside rhythm and instrumentation. |
| `acoustic_energy` | `acousticness × energy` after imputation | Represents joint acoustic confidence and intensity, potentially separating energetic acoustic tracks from quiet acoustic or amplified tracks. |
| `vocal_danceability` | `(1 − instrumentalness) × danceability` after imputation | Weights danceability by a vocal-content heuristic, potentially separating vocal dance-oriented profiles from instrumental music. |

The interaction names are heuristics, not calibrated probabilities of vocals or new direct measurements. Their usefulness is evaluated rather than assumed. Genre tags reveal the answer; names, identities, album/release metadata, popularity, and explicit status are excluded from the audio-only predictor matrix. Popularity is reserved for the predeclared audit below.

## Baseline Model

The baseline is **multinomial logistic regression** using `energy` and `acousticness`: **2 quantitative, 0 ordinal, and 0 nominal inputs**. No categorical predictor encoding is required. One sklearn pipeline selects the two columns, learns median imputation, standardizes using training means and standard deviations, and fits an L2-regularized model with **C = 1, lbfgs, and max_iter = 2,000**. Scaling makes regularization comparable across predictors. The five-class training loss is cross-entropy; macro-F1 evaluates the resulting predictions.

C is fixed rather than tuned, and similar class counts motivate no additional class weighting. Fits converged; the maximum iteration count across validation folds was 29. Mean held-out-fold macro-F1 was **0.573987** (fold SD about 0.0129), with mean accuracy **0.5960**. Pooled out-of-fold F1 was strongest for classical (0.7569) and weakest for pop (0.3273); pooled F1 is not identical to the mean of fold F1.

After both specifications were frozen, the baseline achieved **0.549779 macro-F1**, **0.5716 accuracy**, and **1.0048 log loss** on the same 936 test tracks used for the final model. This result was added after model selection. Two interpretable audio dimensions provide a useful reference, but overlapping genres and linear boundaries leave substantial errors, particularly for pop. The final comparison therefore adds descriptors and nonlinear rules.

## Final Model

The final estimator is **XGBoost**, a boosted tree classifier with all **nine original quantitative audio descriptors and the two engineered interactions** above. The complete pipeline performs named audio selection, training-fold median imputation, interaction construction, and classification. Trees do not need scaling. The interactions express joint acoustic intensity and vocal-oriented danceability; trees can already learn interactions, so these explicit terms are plausible representations whose contribution must be checked.

### Search and selection

We declared **30 sequential Optuna TPE trials**, with 10 startup trials, seed 80, no pruning, and no early stopping. Each trial evaluates the full pipeline on the same five train folds and maximizes mean macro-F1. TPE uses previous trial results to suggest parameters rather than enumerating every combination. The fixed trial budget ends the search.

| Hyperparameter | Declared search range | Selected value |
| --- | --- | ---: |
| `n_estimators` | Every integer 150–600 | 388 |
| `max_depth` | Integer 2–6 | 6 |
| `learning_rate` | 0.02–0.20, log scale | 0.06657730831512716 |
| `min_child_weight` | 1–12, log scale | 2.857244123560482 |
| `subsample` | 0.65–1.00 | 0.7065993415650419 |
| `colsample_bytree` | 0.65–1.00 | 0.6679736012090172 |
| `reg_alpha` | 0.0001–3, log scale | 0.04947802883991669 |
| `reg_lambda` | 0.1–20, log scale | 0.247009545495891 |

Depth and child weight control complexity, subsampling reduces reliance on particular tracks or descriptors, and L1/L2 penalties regularize leaves. Tree count and learning rate jointly determine boosting strength. Fixed settings are `multi:softprob`, `mlogloss`, histogram trees, five classes, seed 80, and two threads. The [XGBoost parameters](https://xgboost.readthedocs.io/en/stable/parameter.html) define the fitting objective; [Optuna TPE](https://optuna.readthedocs.io/en/stable/reference/samplers/generated/optuna.samplers.TPESampler.html) selects by validation macro-F1.

All 30 trials completed. The selected model's mean CV macro-F1 was **0.807256**, versus baseline **0.573987**, with improvement on all five shared folds. Two predeclared, train-only diagnostics reused the winning parameters without another search: omitting tempo yielded **0.803725**, and omitting the engineered terms yielded **0.805664**. The respective differences are small (+0.003531 and +0.001592); these are sensitivity comparisons, not independent significance tests or separately optimized competitors. Removing tempo removes both its measurements and its missingness signal, so that diagnostic cannot isolate missingness alone.

<details markdown="1">
<summary>Explore the search history and shared-fold comparison</summary>

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/search-history.html' | relative_url }}" title="Optuna search history" width="100%" height="470" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/search-history.html' | relative_url }}">Open interactive figure</a></p>

Each point shows mean macro-F1 on the same five train folds; the line tracks the best score so far. These are validation scores from the bounded 30-trial search, not test results.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/paired-folds.html' | relative_url }}" title="Baseline and final model on identical validation folds" width="100%" height="450" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/paired-folds.html' | relative_url }}">Open interactive figure</a></p>

The paired comparison shows higher XGBoost macro-F1 in every shared fold. Variation across five folds is descriptive and does not make them five independent experiments.

</details>

### Same-track evaluation and remaining errors

Both frozen pipelines were refit on all 3,740 train tracks and scored on the identical 936 test IDs.

| Model | Mean train-CV macro-F1 | Test macro-F1 | Test accuracy |
| --- | ---: | ---: | ---: |
| Logistic baseline | 0.573987 | 0.549779 | 0.5716 |
| Tuned XGBoost | 0.807256 | 0.818151 | 0.8194 |
| Final minus baseline | +0.233269 | **+0.268372** | +0.2479 |

The final model improves macro-F1 by **26.84 percentage points** on this sample. This observed gain satisfies the improvement criterion; it is not a statistical significance test or a guarantee for future music. Richer features and the classifier both changed, so the full gain cannot be credited to the two engineered terms alone.

**Evaluation history matters:** The original test partition had already been evaluated before a November 26 user-requested Optuna-code revision. That revision made trial suggestions explicit and expanded tree count from coarse steps to every integer in the same bounds. All revised choices and selection still used train folds only, with no test-driven choice between winners. Nevertheless, the current same-ID test scores are descriptive reuse of a known partition, **not a fresh independent confirmation**. No additional tuning followed them.

Final-model results by genre (support is the number of true test tracks):

| Genre     |   Precision |   Recall |     F1 |   Tracks |
|:----------|------------:|---------:|-------:|---------:|
| classical |      0.9458 |   0.8579 | 0.8997 |      183 |
| hip-hop   |      0.7877 |   0.7921 | 0.7899 |      178 |
| jazz      |      0.7860 |   0.8535 | 0.8184 |      198 |
| metal     |      0.9179 |   0.8995 | 0.9086 |      199 |
| pop       |      0.6685 |   0.6798 | 0.6741 |      178 |

<div class="figure-scroll wide-figure">
<iframe src="{{ '/assets/genre-confusions.html' | relative_url }}" title="Baseline and final model confusion matrices" width="100%" height="550" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/genre-confusions.html' | relative_url }}">Open interactive figure</a></p>

The final model has stronger diagonals, but the largest directed confusion is **pop → hip-hop (30 tracks)**, followed by hip-hop → pop (26). Row-normalized colors compare recall across class sizes, while hover shows counts. Pop's remaining errors fit the acoustic and rhythmic overlap seen in EDA.

### Which characteristics distinguish the genres?

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/feature-importance.html' | relative_url }}" title="Audio-feature reliance on validation tracks" width="100%" height="520" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/feature-importance.html' | relative_url }}">Open interactive figure</a></p>

Acousticness, danceability, and energy produce the largest validation macro-F1 decreases when shuffled. We shuffle each original input eight times in each of five held-out folds (40 decreases), recomputing downstream interactions through the full pipeline. Error bars describe fold/shuffle variation, not confidence intervals; this post-selection diagnostic can be optimistic.

The model's reliance complements the EDA: classical has high acousticness and instrumentalness, metal low acousticness and high energy, and hip-hop high danceability and speechiness. Hip-hop and pop still overlap. Importance measures predictive reliance, not causal influence or whether a feature raises or lowers a genre probability. Correlated inputs can substitute for one another, and imputed tempo may expose measurement availability. Excluded crossover tracks and shared artists further limit generalization.

## Fairness Analysis

**Does the final classifier recognize less-popular tracks less reliably?** This is a catalog-coverage subgroup audit, not a demographic fairness assessment or a causal claim about popularity. The rule was declared before inspecting group errors: low popularity is **below the train median of 11**, and high popularity is **at least 11**. Popularity is not a model input.

The train set has **1,869 low / 1,871 high** tracks; the fixed test set has **485 low / 451 high**. All five genres occur in each group. We use **macro recall**, the equal-weighted mean of five genre-specific recognition rates, because the question is whether true genres are recognized. Overall accuracy would weight genres by their different group frequencies; macro-F1 remains the model-selection metric.

| Genre     |   Low n |   High n |   Low recall |   High recall |
|:----------|--------:|---------:|-------------:|--------------:|
| classical |     124 |       59 |       0.9435 |        0.6780 |
| hip-hop   |      80 |       98 |       0.9375 |        0.6735 |
| jazz      |     153 |       45 |       0.9346 |        0.5778 |
| metal     |      63 |      136 |       1.0000 |        0.8529 |
| pop       |      65 |      113 |       0.8615 |        0.5752 |

The smallest test genre/group contains 45 tracks (high-popularity jazz), so individual recalls can be sensitive to a few predictions. Different genre mixtures motivate equal genre weights and the stratified test.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/popularity-recall.html' | relative_url }}" title="Recall by popularity group" width="100%" height="490" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/popularity-recall.html' | relative_url }}">Open interactive figure</a></p>

Low-popularity macro recall is **0.935445**, compared with **0.671475** for high popularity. The high-minus-low difference is **−0.263970**, or **−26.40 percentage points**. Low-popularity recall is higher in every genre; jazz has the largest descriptive gap (143/153 versus 26/45 correct). These are descriptive subgroup comparisons, not separate per-genre significance tests.

### Fixed-prediction permutation test

**H0:** Within each true genre, correctness is unrelated to popularity group, with equal recognition probability. **H1:** Average per-genre recall is lower for low-popularity tracks. The one-sided statistic is **high-group macro recall minus low-group macro recall**, so large positive values favor H1.

We keep the final model, predictions, true labels, and correctness fixed. We shuffle only popularity-group assignments **within each true genre**, preserving every genre/group count and each genre's correct-prediction count. We neither refit nor call prediction during this test. The predeclared design uses **10,000 permutations, seed 808, alpha 0.05**, inclusive ties, and **p = (1 + number of permuted gaps ≥ observed gap) / 10,001**.

<div class="figure-scroll standard-figure">
<iframe src="{{ '/assets/fairness-null.html' | relative_url }}" title="Fairness permutation null distribution" width="100%" height="480" frameborder="0" loading="lazy"></iframe>
</div>
<p class="figure-link"><a href="{{ '/assets/fairness-null.html' | relative_url }}">Open interactive figure</a></p>

The observed gap is **−0.263970**, while the null distribution is centered near zero. All 10,000 simulated gaps are at least as large as observed, giving **upper-tail p = 1.000000**. At alpha 0.05 we do not reject in favor of the declared low-popularity disadvantage.

This p-value does **not** show equal recognition rates or establish fairness: the observed disparity is substantial and points in the opposite direction. High-popularity tracks are descriptively harder for this model. We retain the declared direction rather than reverse the test after seeing the results; a confirmatory test of that opposite disadvantage would require a separately declared design and independent data.

Within-genre permutation assumes exchangeability under the null, but artist, recording style, and measurement availability can differ within a genre. Unique track IDs do not remove artist dependence. Small subgroup denominators, the previously evaluated test sample, nonrandom source collection, and excluded crossover labels limit interpretation. The audit changes no model, predictor, threshold, or test membership, and establishes neither causal popularity effects nor performance on all Spotify genres.

---

*Project by Shenghao Xue for DSC 80 at UC San Diego. Analysis uses the course-adapted Spotify dataset; all reported tests, diagnostics, and model comparisons follow the fixed five-genre cohort described above.*
