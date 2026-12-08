# integration

Bring the modalities together.

- `sync/`: align all devices to one time base using the triggers from `acquisition/sync/`, and resample where needed.
- `events/`: detect transition onsets and offsets (for example seat-off from force plates, gait initiation, turn start) and cut each trial into labelled segments.

The output is one time-aligned, segmented dataset per session that every
analysis in `analysis/` can read.
