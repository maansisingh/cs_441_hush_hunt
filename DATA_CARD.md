# HushHunt data card

## Summary

| | |
| --- | --- |
| Recorded clips | 311 ten-second clips, used only for validation and testing |
| Training clips | 2,010 clips mixed from public datasets |
| Format | 16 kHz, mono, 16-bit WAV, exactly 10 s |
| Classes | `quiet_ambient`, `typing_rustling`, `quiet_conversation`, `loud_conversation`, `media` |
| Availability | Recorded audio is private; training data can be rebuilt from public sources with the code |

## Recorded data

**Collection.** Two team members recorded on their phones on December 11–12, 2026, at 31 study spots in 16 buildings on the University of Illinois Urbana-Champaign campus, about 10 clips per spot. Spots range from quiet corners and library floors to lobbies, cafés, lounges and busy atriums. Recordings were converted to 10 s, 16 kHz mono clips. Recording timestamps were reset when the files were copied off the phones, so time of day is not reliable.

**Buildings.** Beckman, Cafe Bene, CIF, Civil Engineering (incl. Newmark), CSL, DCL, ECEB, Everitt, Grainger, Gregory Hall, Illini Union, Illini Union Bookstore, Lincoln Hall, Siebel, BrewLab, Walgreens (Yummy Future).

**Labeling.** Each clip has exactly one label: the sound that dominates it. Mixed clips follow a fixed precedence: media > loud conversation > quiet conversation > typing/rustling > quiet ambient.

Each recorder labeled their own clips, and the other team member labeled the same clips independently without seeing the first labels. Agreement was 92.6% (288 of 311), Cohen's κ = 0.905. Most of the 23 disagreements were quiet vs. loud conversation (9) and quiet conversation vs. typing (8). Disagreements were reconciled together after reviewing each clip.

**Class counts.**

| Class | Validation | Test | Total |
| --- | --- | --- | --- |
| quiet_ambient | 19 | 19 | 38 |
| typing_rustling | 17 | 58 | 75 |
| quiet_conversation | 20 | 52 | 72 |
| loud_conversation | 12 | 79 | 91 |
| media | 12 | 23 | 35 |
| **Total** | **80** | **231** | **311** |

**Split.** By building, so no building appears in both sets: validation = Civil Engineering and Illini Union (both phones); test = the other 14 buildings. The test set was used once.

## Training data

No public dataset has these five classes, so the training clips were mixed from public sounds.

| Class | Clips | How it was made |
| --- | --- | --- |
| quiet_ambient | 310 | DEMAND room recordings (living room, kitchen, office, hallway), FSD50K fan recordings, and 100 generated hum clips |
| typing_rustling | 500 | ESC-50 keyboard typing and mouse clicks, and FSD50K typing, over room tone at −5 to +5 dB |
| quiet_conversation | 400 | One FSD50K talker at a speech-to-background ratio of −2 to +10 dB |
| loud_conversation | 400 | Two or three overlapping FSD50K talkers at +13 to +25 dB |
| media | 400 | FSD50K music clips without speech labels at +3 to +18 dB |

Backgrounds (DEMAND rooms or FSD50K fans) are set to −55 to −42 dB in every class, so background level does not reveal the class. Both conversation classes draw on the same 175 FSD50K speech clips from 67 uploaders, so they differ in talker count and level, not in voices.

Sources: ESC-50 (Piczak, 2015; CC BY-NC), FSD50K (Fonseca et al., 2022; per-clip Creative Commons licenses), DEMAND (Thiemann et al., 2013; CC BY-SA 3.0).

## Privacy

The recordings capture bystanders in public study spaces, including conversations. To protect them:

- Raw audio is not published.
- Clips labeled as conversation are deleted after feature extraction, and the original phone recordings containing speech are deleted.
- Extracted features are not published either.

## Known limitations

- The two phones record about 10–15 dB apart for the same kind of space, likely from automatic gain control.
- Public and real clips differ systematically in frequency content (a classifier separates them with 97–98% accuracy), mainly at the highest (~7–8 kHz) and lowest (~100–200 Hz) bands.
- Media has only 35 clips, mostly in cafés and lounges with conversation underneath.
- Validation is small (80 clips from 2 buildings), so differences under about 0.05 macro-F1 are within noise.
- Mixed training clips have no reverberation and cleaner backgrounds than real rooms.
