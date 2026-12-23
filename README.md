# Acoustic Anatomy of a Voice

**Spoken Language Processing · Birzeit University · Fall 2026/2027**

[Open the notebook](Acoustic_Anatomy_of_a_Voice.ipynb) · [Listen to the recording](Audios/sentence.wav) · [Run locally](#run-locally) · [Assignment brief](Doc/SLP_Assignment_F2026.pdf)

What changes when *“She bought the red car.”* becomes *“She bought the red car?”* The words stay the same. In this recording, the statement stays near **110–147 Hz**, while the question reaches **343 Hz** on *she* and rises again on *car*.

![Pitch contours for the same sentence spoken as a statement and a question. The question has two prominent peaks.](part4_intonation.png)

The curves show fundamental frequency (F₀) estimated by pYIN. Gaps mark frames where the tracker found no reliable pitch. Each panel uses its own time origin.

## Explore the notebook

The analysis starts with [five 16 kHz mono recordings](Audios/) and follows one speaker from individual sounds to a three-listener transcription test.

| Part | Question | Explore |
| --- | --- | --- |
| 1 · Phonetics | How do *sip* and *ship*, or *bat* and *pat*, differ in the waveform? | [Word boundaries](Doc/LaTeX/figures/words.png) |
| 2 · Short-time analysis | Can energy and zero crossings separate silence, voiced speech and unvoiced speech? | [Frame decisions](Doc/LaTeX/figures/frames.png) · [Window comparison](Doc/LaTeX/figures/spectra.png) |
| 3 · Spectrograms | Why does a 5 ms window reveal bursts while a 40 ms window separates harmonics? | [Annotated spectrograms](part3_spectrograms.png) |
| 4 · Pitch | Which pitch tracker handles white noise better? | [pYIN comparison](part4_pitch_comparison.png) · [Noise test](part4_noise_test.png) |
| 5 · Vowel synthesis | What happens when noise replaces the pulses driving a vocal tract model? | [LPC envelopes](part5_lpc_envelopes.png) · [Vowel chart](part5_vowel_chart.png) |
| 6 · Perception | How much speech can listeners recognize as bandwidth narrows? | [Listening scores](part6_intelligibility.png) · [Linear and mel scales](part6_linear_vs_mel.png) |

## What the recordings reveal

### 1. The delay in *pat* lasts 85 milliseconds

In [the six-word recording](Audios/words.wav), the lips release the /p/ in *pat* at 100 ms. Regular vowel pulses begin at 185 ms. The gap between those events is the **voice onset time**.

![Six word waveforms and an enlarged view of pat showing closure, release, aspiration and vowel onset.](Doc/LaTeX/figures/words.png)

### 2. A small pitch error can hide missed speech

Two pitch trackers analyze 40 ms frames every 10 ms. We compare autocorrelation (ACF) and the average magnitude difference function (AMDF) with a clean pYIN reference, then add white noise at three signal-to-noise ratios (SNRs).

| Input | ACF pitch MAE | AMDF pitch MAE | ACF voicing errors | AMDF voicing errors |
| --- | ---: | ---: | ---: | ---: |
| Clean | 0.56 Hz | 0.85 Hz | 52 | 46 |
| 20 dB SNR | 0.79 Hz | 0.73 Hz | 49 | 62 |
| 10 dB SNR | 0.84 Hz | 0.68 Hz | 60 | 98 |
| 0 dB SNR | 1.04 Hz | 1.35 Hz | 86 | 182 |

At 10 dB, AMDF's mean absolute pitch error fell to 0.68 Hz, yet its voicing errors more than doubled from 46 to 98. Mean absolute error (MAE) includes only frames that both the tracker and pYIN marked voiced. The voicing count covers **all 594 frames**.

### 3. Listeners recognized five more words at 4 kHz than at 1 kHz

Try the filtered recordings in order. Listen for the initial *sh* in *she* and the consonants at the ends of words.

| Recording | Words correct across three listeners | Accuracy |
| --- | ---: | ---: |
| [1 kHz cutoff](sentence_LP_1000.wav) | 25 / 30 | 83.3% |
| [2 kHz cutoff](sentence_LP_2000.wav) | 26 / 30 | 86.7% |
| [4 kHz cutoff](sentence_LP_4000.wav) | 30 / 30 | 100% |

Each listener transcribed ten words per version. With only three listeners and the same sentence repeated, familiarity may have helped later scores.

## Listen to the source–filter model

Each row uses the same vocal tract filter for both synthesized sounds. A pulse train gives the voiced sound a regular pitch. White noise produces a breathier sound while preserving the filter's resonances.

| Vowel label | Original recording | Pulse train | White noise |
| :---: | --- | --- | --- |
| /a/ | [Recorded /a/](Audios/vowel_a.wav) | [Voiced /a/](voiced_a.wav) | [Whispered /a/](whispered_a.wav) |
| /i/ | [Recorded /i/](Audios/vowel_i.wav) | [Voiced /i/](voiced_i.wav) | [Whispered /i/](whispered_i.wav) |
| /u/ | [Recorded /u/](Audios/vowel_u.wav) | [Voiced /u/](voiced_u.wav) | [Whispered /u/](whispered_u.wav) |

## Run locally

Clone the repository and create a Python virtual environment.

```bash
git clone https://github.com/Anasbarghouthi/Acoustic-Anatomy-of-a-Voice.git
cd Acoustic-Anatomy-of-a-Voice
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux. Then install the notebook dependencies and start JupyterLab.

```bash
python -m pip install jupyterlab ipykernel numpy scipy librosa matplotlib soundfile pandas
python -m jupyterlab Acoustic_Anatomy_of_a_Voice.ipynb
```

Choose **Run → Run All Cells**. Keep the original WAV files in `Audios/`. The notebook displays the figures and audio players inline. Running it again rewrites the generated plots and WAV files in the project folder.

## Project credits

| Contributor | Work |
| --- | --- |
| Anas Barghouthi | Parts 1–2 · Phonetic annotation and short-time analysis |
| Abdulrahman Atyani | Parts 3–6 · Spectrograms, pitch tracking, synthesis and perception |

The [LaTeX source](Doc/LaTeX/main.tex) covers Parts 1 and 2. The [notebook](Acoustic_Anatomy_of_a_Voice.ipynb) contains all six parts.
