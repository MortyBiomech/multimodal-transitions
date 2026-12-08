# Naming conventions (proposal)

Files and folders follow a BIDS-like pattern so every recording can be traced:

    sub-<ID>/ses-<NN>/<modality>/sub-<ID>_ses-<NN>_task-<task>_run-<NN>_<modality>.<ext>

Examples:

    sub-01/ses-01/emg/sub-01_ses-01_task-transitions_run-03_emg.csv
    sub-01/ses-01/eeg/sub-01_ses-01_task-transitions_run-03_eeg.xdf

Modality labels: `mocap`, `imu`, `emg`, `eeg`, `forceplate`.
Transition labels: `sit2stand`, `stand2walk`, `walk2turn`, `walk`, `stand`, `stand2sit`.

Change this file if the team agrees on something different.
