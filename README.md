**By Yash and Subhan**

---

## Introduction

Spotify knows a lot about every song on its platform. For each track, its
algorithms compute audio features such as how **danceable**, energetic or
acoustic it sounds. For each artist, Spotify tracks how many **followers**
they have.

This project uses the **Spotify Music Tracks** dataset, which has two files:

* `music_tracks.csv`: **114,000 tracks** across 114 genres, with metadata and
  audio features.
* `artists.csv`: about **1.16 million artists**, with follower counts.

We focus on five musically distinct genres: **hip-hop, pop, classical,
house and country**. After cleaning, that leaves **4,916 tracks**.

**Our central question: are tracks by artists with more Spotify followers
more danceable than tracks by artists with fewer followers?**

Why care? If the biggest artists' music is systematically more danceable,
that says something about what kind of music reaches a mass audience. It
matters to artists deciding how to produce a song, to labels deciding whom
to sign, and to listeners wondering why the charts "all sound the same." As
we'll see, the answer depends heavily on **genre**.

The columns relevant to our question and our model:

| Column | Description |
|---|---|
| `track_genre` | Genre label Spotify assigned to the track |
| `artists` | Artist name(s), separated by `;` for collaborations |
| `danceability` | How suitable the track is for dancing, 0 to 1 (tempo, rhythm stability, beat strength) |
| `energy` | Perceived intensity and activity, 0 to 1 |
| `acousticness` | Confidence the track is acoustic, 0 to 1 |
| `speechiness` | Presence of spoken words, 0 to 1 |
| `instrumentalness` | Probability the track has no vocals, 0 to 1 |
| `loudness` | Overall loudness in decibels |
| `valence` | Musical positiveness, 0 (sad/angry) to 1 (happy) |
| `liveness` | Probability the track was recorded live |
| `duration_ms` | Track length in milliseconds |
| `tempo` | Estimated beats per minute (has missing values) |
| `explicit` | Whether the track has explicit content |
| `mode` | Major (1) or minor (0) |
| `release_date` | Release date as `YYYY`, `YYYY-MM` or `YYYY-MM-DD` |
| `followers` (artists file) | Number of Spotify followers the artist has |

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

1. **Kept five genres.** Hip-hop, pop, classical, house and country differ
   in instrumentation, rhythm and audience, so they cover a wide range of
   danceability and artist sizes. Each genre has exactly 1,000 tracks in
   the raw data. Genre labels are Spotify's own. For example, Spotify's
   "classical" list includes Indian film and Carnatic music, and we keep the
   labels as given.
2. **Removed 84 duplicate rows** where the same track appeared twice in the
   same genre, so no song is counted twice. We kept the 113 tracks that
   Spotify lists under two *different* genres, since each is a real
   labeling.
3. **Converted impossible values to missing.** A `key` of -1 means "no key
   detected," and a tempo of 0 BPM or a time signature of 0 is a failed
   measurement. These become `NaN`. (None of these occur in our five
   genres, but the rule protects the analysis.)
4. **Parsed `release_date` into `release_year`.** Dates come at mixed
   precision (`2008`, `2008-05`, `2008-05-12`), but all start with the
   year. We noticed the dates are noisy: tracks from the same album often
   carry different dates (284 of 388 multi-track albums). The data was
   modified for the course, so we treat release year as a rough signal
   only.
5. **Parsed the `artists` string.** Collaborations look like
   `"Ingrid Michaelson;ZAYN"`. We created `main_artist` (the first credited
   artist) and `n_artists` (how many artists are credited).
6. **Joined in artist followers.** The tracks file only has artist *names*,
   so we joined on name with a left join. Many unrelated Spotify artists
   share a name with a famous one, so for each name we kept the
   **most-followed** artist. This choice is safe: for 84% of shared names,
   the kept artist has at least 10 times the followers of the runner-up.
   57 of 4,916 tracks had no matching artist and keep a missing follower
   count.
7. **Defined artist size.** `big_artist` is `True` when the main artist has
   at least the **median** follower count (about 1.4 million), giving two
   equal-sized groups. We also added `log_followers` for plotting, because
   follower counts are extremely skewed.

The first few rows of the cleaned data (selected columns):

| track_name             | main_artist     | track_genre   |   danceability |   energy |   tempo |   release_year |   followers | big_artist   |
|:-----------------------|:----------------|:--------------|---------------:|---------:|--------:|---------------:|------------:|:-------------|
| Zara Zara              | Bombay Jayashri | classical     |          0.643 |    0.268 | nan     |           2001 |      124188 | False        |
| Kajra Re               | Shankar         | classical     |          0.484 |    0.898 | nan     |           2005 |       11604 | False        |
| Zara Zara - Lofi       | Bombay Jayashri | classical     |          0.608 |    0.638 | 140.109 |           1984 |      124188 | False        |
| Vaseegara              | Bombay Jayashri | classical     |          0.695 |    0.293 | nan     |           1972 |      124188 | False        |
| Zara Zara - LoFi Chill | Bombay Jayashri | classical     |          0.583 |    0.308 | 118.226 |           1987 |      124188 | False        |

### Univariate analysis

<iframe
  src="assets/danceability-hist.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Danceability is **left-skewed**. Most tracks fall between 0.5 and 0.8
(median 0.62), with a long tail of low-danceability tracks, which turn out
to be mostly classical.

<iframe
  src="assets/followers-hist.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Even on a log scale, most tracks come from well-established artists: the
median track's artist has about **1.4 million followers**, and 14% of
tracks come from artists with over 10 million. A "small" artist in this
data means "less famous," not "unknown."

### Bivariate analysis

<iframe
  src="assets/danceability-by-genre.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Genre matters a lot. Hip-hop has the highest median danceability (0.75),
followed by house (0.67), pop (0.64) and country (0.56). Classical sits far
below (0.38).

<iframe
  src="assets/followers-vs-dance.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

Overall, followers and danceability are only weakly related (correlation
about 0.12 with log-followers). Hip-hop and pop cluster at the upper right
(big artists, high danceability). Within any single genre, the cloud looks
roughly flat.

### Interesting aggregates

Mean danceability by genre and artist size (`share big` = fraction of the
genre's tracks that are by big artists):

| track_genre   |   small artists |   big artists |   difference |   share big |
|:--------------|----------------:|--------------:|-------------:|------------:|
| classical     |           0.382 |         0.382 |        0.001 |       0.448 |
| country       |           0.551 |         0.57  |        0.019 |       0.313 |
| hip-hop       |           0.743 |         0.731 |       -0.012 |       0.61  |
| house         |           0.671 |         0.666 |       -0.005 |       0.489 |
| pop           |           0.655 |         0.618 |       -0.037 |       0.64  |

This table is the key to the project. Pooled over all genres, big-artist
tracks are slightly more danceable (0.61 vs. 0.59). **Within each genre**,
though, the difference is tiny and usually *negative*. The `share big`
column explains why: hip-hop and pop, two of the most danceable genres,
also have the most big artists. Genre is a **confounder**, related to both
artist size and danceability, so a pooled comparison can be misleading.

---

## Assessment of Missingness

About **21%** of tracks are missing `tempo`.

### NMAR analysis

We believe `tempo` is plausibly **NMAR** (not missing at random). Tempo is
estimated by an algorithm that looks for a steady beat. Music *without* a
clear pulse, such as free-flowing classical pieces or ambient passages,
makes the estimator fail. So whether tempo is missing likely depends on the
track's **true rhythm and tempo**, which is the very value that is missing.

If we also had a measure of **beat regularity** (for example, Spotify's
tempo-confidence score from its Audio Analysis data), the missingness could
be explained by that *observed* column instead. That would make `tempo`
**MAR**.

### Missingness dependency

We ran permutation tests, shuffling the "tempo is missing" labels 1,000
times, at a significance level of 0.05.

**Does tempo missingness depend on genre?** Yes. Genre is categorical, so
we used the **total variation distance (TVD)** as the test statistic. The
observed TVD was **0.154**, and no shuffled dataset came close
(**p-value < 0.001**), so we reject the null that genre distributions
are the same. Classical makes up 31% of tempo-missing tracks but only 16%
of the rest:

| genre     |   tempo present |   tempo missing |
|:----------|----------------:|----------------:|
| classical |           0.159 |           0.305 |
| country   |           0.202 |           0.21  |
| hip-hop   |           0.21  |           0.168 |
| house     |           0.219 |           0.142 |
| pop       |           0.209 |           0.174 |

<iframe
  src="assets/missing-genre-tvd.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

**Does tempo missingness depend on track duration?** No evidence of it.
Using the **absolute difference in mean duration** as the statistic, the
observed difference was about 3.3 seconds, and 39% of shuffles produced a
difference at least that large (**p-value = 0.39**). We fail to reject the
null.

<iframe
  src="assets/missing-duration.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

---

## Hypothesis Testing

We tested our central question on the 4,859 tracks whose artist was matched.

* **Null hypothesis:** Tracks by big artists (followers at or above the
  median) and by small artists have the same distribution of danceability.
  Any observed difference is due to chance.
* **Alternative hypothesis:** Tracks by big artists are, on average, more
  danceable.
* **Test statistic:** mean danceability of big-artist tracks minus that of
  small-artist tracks. It is a signed difference because the alternative
  has a direction, and danceability is numeric.
* **Significance level:** 0.05.
* **Method:** permutation test with 10,000 shuffles of the big/small labels.

<iframe
  src="assets/hypothesis-test.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

**Result:** the observed difference was **+0.023**, and no shuffle produced
a difference that large (**p-value < 0.001**). We **reject the null
hypothesis**. Pooled across the five genres, big-artist tracks appear more
danceable on average.

**But is it about artist size, or about genre?** We repeated the test,
shuffling labels only **within each genre**, so that genre can no longer
create a difference. The test statistic was the average within-genre
difference. The observed value was **-0.007**, with a **p-value of 0.96**,
so we **fail to reject** the null that artist size and danceability are
unrelated within genres.

**Conclusion:** tracks by more-followed artists are slightly more danceable
overall, but this appears to be driven by **which genres** big artists
work in, not by artist size itself. These tests can't prove either
hypothesis; they tell us what the data are consistent with.

---

## Framing a Prediction Problem

Since genre turned out to be the key driver, we built a model to **predict
a track's genre** (hip-hop, pop, classical, house or country). This is
**multiclass classification** with 5 classes. Streaming services need to tag
new uploads with genres for playlists and recommendations, often before any
human has labeled them.

* **Response variable:** `track_genre`. It is the variable that best
  explains the audio patterns we saw.
* **Evaluation metric: macro-averaged F1-score.** F1 balances precision and
  recall for each genre, and the macro average weights every genre equally.
  The classes are nearly balanced, so accuracy would also be reasonable
  (we report it too). But macro-F1 won't let strong performance on easy
  genres like classical hide weak performance on hard ones like pop.
* **Information known at prediction time:** we imagine labeling a track
  when it is released. Audio features are computed from the audio file
  itself. The explicit flag, release date and credited artists come with
  the upload. The artist's follower count exists before the new track
  does. (Our follower counts are a snapshot from when the data was
  collected, which we accept as an approximation.)
* **Deliberately excluded:** track `popularity`, which builds up *after*
  release (using it would be leakage); the artist's genre tags, which
  nearly restate the answer; and IDs or names, which would let the model
  memorize songs.

---

## Baseline Model

The baseline is a **random forest classifier** with default settings,
inside a single scikit-learn `Pipeline`. The data was split 75% / 25% into
training and test sets, stratified by genre.

**Features (11):**

* **9 quantitative:** danceability, energy, acousticness, speechiness,
  instrumentalness, loudness, valence, liveness, duration. These are passed
  through unchanged, since a random forest splits on thresholds and scaling
  would not change its predictions.
* **2 nominal:** `explicit` and `mode`, **one-hot encoded** (one 0/1 column
  each).
* **0 ordinal.**

**Performance:** test **macro-F1 = 0.757** (accuracy 0.756), versus about
0.20 for random guessing. Per genre, F1 ranged from 0.93 (classical) down
to 0.60 (pop).

**Is it good?** It's a reasonable start, but not good yet. About one in
four test tracks is mislabeled, and pop is often confused with hip-hop.
The model also **overfits**: it scores 0.981 on training data versus 0.757
on test data. It only "hears" the audio and knows nothing about *who* made
a track or *when*.

---

## Final Model

We kept every baseline feature and added four engineered features, each
chosen because of how the music and data are produced:

1. **`release_year`.** Genres peaked in different eras. In this data the
   median release year ranges from 1976 (classical) and 1996 (country) to
   2011-2013 (hip-hop, house, pop). The dates are noisy, so this helps on
   average rather than for every track.
2. **`n_artists`.** Genres credit artists differently. Classical tracks
   credit composers *and* performers, house tracks often credit remixers or
   featured vocalists, and country tracks are usually a single artist.
3. **Artist `followers`.** Pop and hip-hop artists have much larger
   audiences than classical or country artists. The 57 tracks whose artist
   wasn't matched keep a missing follower count in the cleaned data. For
   the model, we fill those missing values with 0, since an artist we can't
   find is most likely very small.
4. **`tempo_missing` indicator.** Our missingness analysis showed tempo is
   missing far more often for classical music. So the *fact that tempo
   couldn't be measured* is itself a clue about genre.

**Hyperparameter tuning.** Because the baseline overfit, we tuned
`max_depth` (None, 10, 15, 20), `min_samples_leaf` (1, 2, 5) and
`n_estimators` (100, 300) with `GridSearchCV`. This used 5-fold
cross-validation on the training set only, scored by macro-F1. The best
combination was `max_depth=None`, `min_samples_leaf=1`,
`n_estimators=300`. Limiting tree depth didn't help, and more trees gave
slightly more stable predictions.

**Results on the same test set:**

| Model | Test macro-F1 | Test accuracy |
|---|---|---|
| Baseline | 0.757 | 0.756 |
| **Final** | **0.824** | **0.823** |

Every genre improved, with the biggest gains on pop (0.60 to 0.71),
country (0.82 to 0.88) and house (0.78 to 0.84). Since the best
hyperparameters are close to the defaults, the improvement comes mainly
from the **new features**: they tell the model *when* a track came out,
*how* it was credited and *who* made it, which the audio alone can't.

<iframe
  src="assets/confusion-matrix.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

The remaining mistakes are mostly **pop vs. hip-hop**, genres that share
artists, collaborations and production styles.

---

## Fairness Analysis

Does the final model work equally well for tracks by **small artists**
(Group X: below the median follower count) and **big artists** (Group Y:
at or above it)? Poor genre tags would hurt less-established artists most,
since tags drive playlist placement.

* **Evaluation metric:** macro-averaged **precision**: when the model labels
  a track with a genre, how often it is right.
* **Null hypothesis:** The model is fair. Its precision is the same for
  small- and big-artist tracks, and any difference is due to chance.
* **Alternative hypothesis:** The model is unfair. Its precision differs
  between the two groups.
* **Test statistic:** the absolute difference in macro-precision between
  the two groups.
* **Significance level:** 0.05.
* **Method:** permutation test with 1,000 shuffles of the group labels on
  the test set.

<iframe
  src="assets/fairness.html"
  width="650"
  height="450"
  frameborder="0"
></iframe>

**Result:** precision was **0.781** for small-artist tracks and **0.859**
for big-artist tracks, a difference of **0.078**. No shuffle produced a gap
that large (**p-value < 0.001**), so we **reject the null
hypothesis**. The model appears to be **less precise for smaller
artists**. Likely reasons are that follower count is one of the model's
features, and that the two groups have different genre mixes. A fairer
version might drop `followers` or be evaluated genre by genre.
