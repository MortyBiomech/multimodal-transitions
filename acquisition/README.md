# acquisition

Everything that runs during a recording session.

- `protocol/`: trial sequence, instructions to participants, checklists for the experimenter.
- `devices/`: scripts to start, configure and stop each system (MoCap, IMU, EMG, EEG, force plates).
- `sync/`: trigger generation and logging used to align devices in time (TTL, LSL, sync pulses).

Keep code here stable once a study starts. If a script changes between
sessions, note the date and reason in `docs/changelog.md`.
