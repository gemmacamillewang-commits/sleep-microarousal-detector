# Microarousal detector for human sleep EEG

Python code that detects microarousals (brief, 3–15 second shifts to faster brain activity during sleep) and checks the detections against chin muscle activity.

Built in the Buzsáki Lab at NYU Grossman School of Medicine, under Danielle Beam, MD/PhD candidate. Summer 2026 – present.

## How it works

1. Takes the C3–M2 EEG channel and resamples it to 100 Hz.
2. Filters three bands (6–8, 10–12 and 16–30 Hz, leaving out the spindle range), sums their amplitude envelopes and smooths over 1 second.
3. Sets a threshold of median + 2.5 × 1.4826 × MAD, calculated separately for NREM (N2 and N3) and REM sleep.
4. Merges crossings less than 1 second apart, then keeps events lasting 3–15 seconds where less than 15% of the preceding 10 seconds was above threshold.

The frequency ranges and minimum duration follow the American Sleep Disorders Association definition of an EEG arousal.

## Checking the detections

- **Chin EMG:** averages muscle activity around each detected onset. The detector never uses this signal, so it works as an independent check.
- **Time-frequency view:** plots EEG power around each onset. This uses the same signal as the detector, so it is a sanity check rather than independent evidence.

## Running it

Requires Python 3.11 with `numpy`, `pandas`, `scipy`, `matplotlib`, `mne` and `yasa`.

Set `root_dir` and `subjects` in the first cell. Each recording needs an `.edf` file with C3, M2, EMG1 and EMG2 channels, and a Profusion-format `.xml` file with the sleep stages.

No recordings, participant information or results are included in this repository.

## Limitations

- Work in progress. The threshold multiplier, merge gap and 15% baseline tolerance are judgment calls.
- The check on the preceding 10 seconds looks only at threshold crossings. It does not confirm that the person was asleep for that whole window.

## References

- American Sleep Disorders Association (1992). EEG arousals: scoring rules and examples. *Sleep*, 15(2), 173–184.
- Vallat, R., & Walker, M. P. (2021). An open-source, high-performance tool for automated sleep staging. *eLife*, 10, e70092. (YASA)
