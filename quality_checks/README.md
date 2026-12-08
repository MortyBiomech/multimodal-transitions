# quality_checks

Quick checks to run right after each recording session, before the participant
leaves if possible, so problems can be fixed by re-recording.

Typical checks:
- every expected file exists and has the expected duration and sampling rate
- MoCap: marker gaps and swaps, labelling completeness
- IMU: dropped packets, saturation, clock drift
- EMG: noise floor, line noise, flat or saturated channels
- EEG: bad channels, impedance log, large artefacts
- Force plates: zero offset, saturation, missing contacts
- sync: triggers present on every device and aligned

Each run should write a short report (for example `qc_sub-01_ses-01.html` or
`.pdf`) to `results/qc/`, which git ignores.
