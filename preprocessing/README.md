# preprocessing

Turn raw recordings into clean, analysis-ready data, one subfolder per modality.
Examples: gap filling and filtering for MoCap, orientation estimation for IMUs,
filtering and envelopes for EMG, artefact removal for EEG, filtering and
centre-of-pressure for force plates.

Read from the raw data location in `configs/`, write to `data/processed/`
(or the lab storage). Never overwrite raw data.
