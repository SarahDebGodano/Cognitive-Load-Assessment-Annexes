# Cognitive-Load-Assessment-Annexes

Annexes of the report "Cognitive Load Assessment Using a Low-Cost Frontal EEG System" (Universidad CEU San Pablo).

The study records frontal EEG with a low-cost BITalino system while participants solve mental arithmetic operations. It compares three conditions: BASELINE (rest), MEDIUM and HARD.

## Contents

| Annex | File | Description |
|---|---|---|
| Annex 1 | [Participant Characteristics.xlsx](Participant%20Characteristics.xlsx) | Characteristics and response times of the 15 participants |
| Annex 2 | [PLANTILLA TIEMPOS.pdf](PLANTILLA%20TIEMPOS.pdf) | Template used to write down the times of each phase of the recording |
| Annex 3 | [Python Libraries Annex.pdf](Python%20Libraries%20Annex.pdf) | Main Python libraries used in the analysis |

### Annex 1: Participant characteristics

Participants are identified only by a code (S01 to S15). The file has two sheets:

- **PARTICIPANTS**: sex, age, background, familiarity with mental arithmetic, and response time (mean ± SD, in seconds) for the MEDIUM and HARD operations.
- **Times**: response time, in seconds, for each operation (M1 to M3 are MEDIUM, H1 to H3 are HARD), with the mean and standard deviation per participant.

### Annex 2: Timing template

Blank sheet (in Spanish) filled in by hand during each recording. It has spaces for the start time (T0) and end time (TF) of each phase, and for any incidents:

1. Artifact test (*Artefactos*)
2. White screen without blinking (*Pantalla blanca, no pestañeo*)
3. Three blocks of two operations (*Bloque 1, 2, 3*), separated by rest periods (*Reposo*)
4. White screen without blinking

### Annex 3: Python libraries

Table of the libraries used and the purpose of each one: NumPy, SciPy, PyWavelets, pandas, Pingouin, statsmodels and Matplotlib.

