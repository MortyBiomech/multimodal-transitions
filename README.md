# multimodal-transitions

Code for studying how human movement transitions are shaped and executed, using
motion capture (MoCap), IMUs, EMG, EEG and force plates.

Each trial records a repeated sequence of transitions:
sit-to-stand, stand-to-walk, walk-to-turn, walk, stand, sit.

## Layout

| Folder | What goes there |
|---|---|
| `acquisition/` | Code used during recording sessions: protocol, device control, triggers and sync |
| `quality_checks/` | Checks run right after each session to catch bad or missing data |
| `preprocessing/` | Per-modality cleaning, filtering and conversion to a common format |
| `integration/` | Time alignment across devices and segmentation into transitions |
| `analysis/` | Main analysis, one subfolder per modality plus `multimodal/` |
| `common/` | Shared utilities (file I/O, filters, plotting, paths) |
| `configs/` | Settings: paths, device parameters, channel maps, subject metadata templates |
| `docs/` | Protocol, data dictionary, naming conventions, lab notes |
| `notebooks/` | Exploratory notebooks and scratch scripts |
| `tests/` | Tests for shared code |
| `data/` | Local data only, never committed (see `data/README.md`) |
| `results/` | Generated figures and tables, not committed |

Each folder has its own README with more detail. New folders are welcome as the
project grows; add a short README when you create one.

## Branches

- `main` holds tested, final code.
- All day-to-day work happens on `dev`. Commit and push to `dev`.
- When a piece of work is finished and checked, merge `dev` into `main`.
- Keep commits small, with clear messages.
- Pull before you start working (`git pull`).

## Data

Raw and processed data do not live in this repository. Keep them on the lab
storage and point to them from `configs/paths.local.*` (ignored by git), or put
a local copy under `data/`, which git ignores.
