# cs_441_hush_hunt

# HushHunt: Classifying Study Environments from 10-Second Audio Clips

CS 441 Applied Machine Learning, Fall 2026, University of Illinois Urbana-Champaign
Maansi Singh (masingh2) and Kavya Peela (kpeela2)

HushHunt takes a 10-second audio clip recorded at a study spot and predicts which kind of
sound dominates it, so a student can tell whether a place suits focused work. This repository
contains the code, the data processing, and the results for our final project.

- **Report:** `https://docs.google.com/document/d/1j2CqDp6wg8k9pwfO1qScroaxizskXH-QRWmOn1OELAU/edit?usp=sharing`
- **Video:** `[FILL: link to video]`
- **Data (labels and extracted features):** `https://drive.google.com/file/d/1yH9Nm4VXh18qWts13BqLQa92Np8fLwg3/view?usp=sharing`

## The task

- **Input:** one 10-second, 16 kHz mono audio clip recorded in a study space.
- **Output:** one of five labels, with a probability for each class:
  `quiet_ambient`, `typing_rustling`, `quiet_conversation`, `loud_conversation`, `media`.
- **Problem type:** supervised 5-class classification.

Loudness alone cannot separate these classes (typing, quiet talking and background music can be
equally loud), so the patterns have to be learned from labeled examples.

## Data

**Test and validation data (our own recordings).** We recorded 311 ten-second clips on phones on
December 11 and 12, 2026, at 31 study locations in 16 campus buildings (about 10 clips per
location). We each labeled every clip independently, then reconciled disagreements. We agreed on
92.6% of labels (Cohen's kappa = 0.905), and we used a written precedence rule for mixed sounds
(media > loud conversation > quiet conversation > typing > quiet ambient).

| Class | Clips |
|---|---|
| loud_conversation | 91 |
| typing_rustling | 75 |
| quiet_conversation | 72 |
| quiet_ambient | 38 |
| media | 35 |

We split by building, because clips from one place sound very similar:

- **Validation:** 80 clips from the Civil Engineering Building and the Illini Union.
- **Test:** 231 clips from the other 14 buildings. Used once for the final comparison.

**Training data (public audio only).** No public dataset has our five classes, so we built the
training set by mixing real sounds from public datasets over room backgrounds, with levels set
from loudness measured on our own recordings.

| Source | Used for |
|---|---|
| ESC-50 | keyboard typing and mouse clicks (`typing_rustling`) |
| FSD50K | typing, fans, speech and music (all classes except pure room noise) |
| DEMAND | room noise, used for `quiet_ambient` and as the background of every mix |
| Generated | synthetic HVAC-like hum for some `quiet_ambient` clips |

The training set has 2,010 clips: 310 `quiet_ambient`, 500 `typing_rustling`, and 400 each of
`quiet_conversation`, `loud_conversation` and `media`. Backgrounds span -55 to -42 dB in every
class. Quiet conversation is one speaker at -2 to +10 dB speech-to-background; loud conversation
is 2 to 3 overlapping speakers at +13 to +25 dB; media is music at +3 to +18 dB. No public clip is
used for evaluation.

**Privacy.** Raw audio containing speech is not included in this repository. We share only the
labels and the extracted features.

## Features and models

| Model | Features | Chosen configuration |
|---|---|---|
| kNN (baseline) | 40 MFCC statistics (mean and std of 20 MFCCs), standardized | k = 3, distance weighted, absolute features, 400 clips per class |
| MLP (proposed) | 296 numbers: MFCC statistics plus mean, std, 10th and 90th percentile of each of 64 log-mel bands | 128 hidden units, Adam (lr 0.001), L2 weight decay, normalized features, 400 clips per class |
| Random forest | same 296 features | 300 trees, max depth 20, 1 sample per leaf, absolute features, 400 clips per class |
| CNN | full log-mel spectrogram (64 bands, 501 frames), four conv blocks | AdamW, 18 epochs, normalized features, 100 clips per class |

Every model was trained at three training-set sizes (100, 200, 400 clips per class) and on two
feature versions: absolute level and level-normalized (volume removed). For each model we chose
the size, feature version and hyperparameters with the best macro-F1 on the validation buildings,
then scored that configuration once on the test buildings.

## Results (231 test clips from 14 unseen buildings)

| Model | Accuracy | Macro-F1 |
|---|---|---|
| CNN (best) | 52.4% | 0.441 |
| kNN (baseline) | 42.9% | 0.305 |
| MLP | 32.0% | 0.227 |
| Random forest | 29.4% | 0.226 |
| Majority-class guess | 22.5% | 0.073 |

`[FILL: add the confusion matrix figure, per-class results, and bootstrap confidence intervals]`

The same models score 84 to 89% on held-out public clips, so the main limit is the gap between
our synthetic training audio and real phone recordings. Removing absolute level from the features
raised the CNN's validation macro-F1 from 0.38 to 0.50, because our two phones recorded about
10 to 15 dB apart.

## Limitations

- Our results do not reach the 80% accuracy and 0.75 macro-F1 targets from our proposal.
- Training is entirely synthetic, and the domain gap to real rooms and phones is large.
- `media` and `quiet_ambient` are the smallest classes (35 and 38 clips), and several spots
  contain only one class.
- Each of the 14 test buildings contributes a different number of clips, so a few buildings
  have a large influence on the scores.

## Repository layout

`[FILL: adjust to match the repository]`

```
.
├── README.md
├── notebooks/
│   ├── 01_prepare_clips.ipynb        # recordings -> 10 s, 16 kHz mono clips + labels
│   ├── 02_build_training_data.ipynb  # public audio -> mixed training clips
│   └── 03_features_models.ipynb      # features, training, validation, test, plots
├── data/
│   ├── labels.csv                    # filename, building, spot, date, recorder, label
│   └── features/                     # extracted features for real clips (no raw speech audio)
└── results/                          # tables and figures
```

## How to reproduce

1. **Dependencies.** Python 3 with `numpy`, `pandas`, `scikit-learn`, `librosa`, `soundfile`,
   `datasets` and `torch` (the notebooks were run on Google Colab).
2. **Real clips.** Run `01_prepare_clips.ipynb` on your own recordings, or use the labels and
   features in `data/`. The notebook cuts recordings into 10-second, 16 kHz mono clips.
3. **Training data.** Run `02_build_training_data.ipynb`. It downloads ESC-50 (GitHub), DEMAND
   (Zenodo) and a 16 kHz copy of FSD50K (Hugging Face), mixes the clips at the levels above, and
   writes the training clips and an index file.
4. **Models.** Run `03_features_models.ipynb` to extract features, tune on the validation
   buildings, and score the test buildings once.

## Data sources and licenses

- **ESC-50** (Piczak, 2015), Creative Commons BY-NC 3.0. https://github.com/karolpiczak/ESC-50
- **FSD50K** (Fonseca et al., 2022), per-clip Creative Commons licenses. https://zenodo.org/records/4060432
- **DEMAND** (Thiemann, Ito and Vincent, 2013), Creative Commons. https://zenodo.org/records/1227121

Our own recordings and labels are shared for course purposes only.
