# Acoustic Anatomy of a Voice

**Spoken Language Processing · Birzeit University · Fall 2026/2027**

[Read the report](Doc/Final/Acoustic%20Anatomy%20of%20a%20Voice.pdf) · [Open the Python notebook](Acoustic_Anatomy_of_a_Voice.ipynb) · [Listen to the sentence](Audios/Recordings/sentence.wav) · [Assignment brief](Doc/Assignment/SLP_Assignment_F2026.pdf) · [Reflection](Doc/Final/Reflection.pdf)

How does a speaker turn a statement into a question without changing a single word? In our recording, the pitch more than doubles on *she* and rises again on *car*.

![Pitch and waveform for “She bought the red car.” and “She bought the red car?” The statement peaks at 147 Hz and the question at 343 Hz.](Doc/intonation.svg)

*The upper curves show pitch estimated by pYIN. Gaps indicate frames it marked unvoiced. The waveforms below show the same intervals in the original recording.*

## Explore the analysis

The [notebook](Acoustic_Anatomy_of_a_Voice.ipynb) takes five **16 kHz mono recordings** through six experiments. The [full report](Doc/Final/Acoustic%20Anatomy%20of%20a%20Voice.pdf) includes an abstract and separate pages for the contents, figures and tables. The [four-page report](Doc/Final/Acoustic%20Anatomy%20of%20a%20Voice%20-%204%20pages.pdf) puts all three lists on the cover and includes the same analysis.

To edit the [LaTeX project](Doc/Editable/VoiceReport-Overleaf.zip) in Overleaf, choose `main.tex` for the full report, `compact.tex` for the four-page version or `reflection.tex` for the [reflection](Doc/Final/Reflection.pdf).

| Part | What to look for | Page in four-page report |
| :-- | :-- | :--: |
| 1 · Phonetic annotation | In [*bat* and *pat*](Audios/Recordings/words.wav), listen for the delay between the release of /p/ and the vowel. It lasts **85 ms** in *pat*. | 2 |
| 2 · Short-time analysis | Energy and zero crossings separate voiced speech, unvoiced speech and silence across **596 frames**. | 2 |
| 3 · Spectrograms | A 5 ms window reveals a stop burst. A 40 ms window separates pitch harmonics. | 3 |
| 4 · Pitch tracking | Two pitch estimators respond differently as white noise masks the voice. | 3 |
| 5 · Vowel synthesis | Changing the excitation of a fixed vocal tract model produces [voiced and whispered vowels](#voiced-and-whispered-vowels). | 4 |
| 6 · Speech perception | Three listeners transcribed the same sentence at [three bandwidths](#how-much-speech-survives-filtering). | 4 |

## What happens to pitch in noise?

We compared autocorrelation (ACF) and the average magnitude difference function (AMDF) against pYIN on the clean recording. Both trackers used 40 ms frames with a 10 ms hop. Of 594 frames, pYIN marked **220** as voiced.

| Signal-to-noise ratio | ACF voiced matches | AMDF voiced matches | ACF pitch error | AMDF pitch error |
| :-- | --: | --: | --: | --: |
| Clean | 202 | 178 | 0.56 Hz | 0.85 Hz |
| 20 dB | 197 | 162 | 0.79 Hz | 0.73 Hz |
| 10 dB | 176 | 124 | 0.84 Hz | 0.68 Hz |
| 0 dB | **142** | **38** | 1.04 Hz | 1.35 Hz |

At 10 dB, AMDF appears more accurate, but it finds pitch in 52 fewer reference-voiced frames than ACF. Mean absolute pitch error only covers frames that both the tracker and pYIN call voiced. The match counts show how much speech each estimate represents.

## Listen to the experiments

### Voiced and whispered vowels

Compare each original vowel with two synthetic versions. Both use the same order-16 linear predictive coding (LPC) filter. A pulse train produces a regular pitch, while white noise creates a breathier sound.

| File label | Original | Pulse train | White noise |
| :--: | :-- | :-- | :-- |
| /a/ | [Recorded /a/](Audios/Recordings/vowel_a.wav) | [Voiced /a/](Audios/Synthesized/voiced_a.wav) | [Whispered /a/](Audios/Synthesized/whispered_a.wav) |
| /i/ | [Recorded /i/](Audios/Recordings/vowel_i.wav) | [Voiced /i/](Audios/Synthesized/voiced_i.wav) | [Whispered /i/](Audios/Synthesized/whispered_i.wav) |
| /u/ | [Recorded /u/](Audios/Recordings/vowel_u.wav) | [Voiced /u/](Audios/Synthesized/voiced_u.wav) | [Whispered /u/](Audios/Synthesized/whispered_u.wav) |

### How much speech survives filtering?

Start at 1 kHz and listen for the *sh* in *she* as the cutoff rises. Each listener heard five words as a statement and the same five as a question.

| Low-pass recording | Correct words across three listeners | Accuracy |
| :-- | --: | --: |
| [1 kHz](Audios/Filtered/sentence_LP_1000.wav) | 25 / 30 | 83.3% |
| [2 kHz](Audios/Filtered/sentence_LP_2000.wav) | 26 / 30 | 86.7% |
| [4 kHz](Audios/Filtered/sentence_LP_4000.wav) | 30 / 30 | 100% |

The scores come from one speaker and three listeners. Hearing the same sentence repeatedly may have helped listeners recognize words on later trials.

## Run locally

Tested with **Python 3.13**. Clone the project and create a virtual environment.

```bash
git clone https://github.com/Anasbarghouthi/Acoustic-Anatomy-of-a-Voice.git
cd Acoustic-Anatomy-of-a-Voice
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab Acoustic_Anatomy_of_a_Voice.ipynb
```

Choose **Run → Run All Cells**. The notebook reads [the original WAVs](Audios/Recordings/) and recreates the [synthesized vowels](Audios/Synthesized/) and [filtered sentences](Audios/Filtered/). Figures and audio players appear inline. Set `EXPORT_PNG = True` in the first code cell to save high-resolution plots in `Exports/Figures/`.

## Contributors

| Contributor | Work |
| :-- | :-- |
| Anas Dawoud | Parts 1–2 · Phonetic annotation and short-time analysis |
| Abdulrahman Atyani | Parts 3–6 · Spectrograms, pitch, synthesis and perception |
