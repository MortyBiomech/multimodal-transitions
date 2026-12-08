# emg_delsys

Streams Delsys Trigno EMG (and IMU, if enabled) to Lab Streaming Layer (LSL),
so LabRecorder can record it together with the other modalities.

This modality has its own Python environment, separate from the others.

## What is in this folder

| Path | In git? | What it is |
|---|---|---|
| `delsys_emg_lsl.py` | yes | The recording script (was `EMG_LSL_v6.py`). Interactive console menu. |
| `AeroPy/TrignoBase.py` | yes | Delsys wrapper around the AeroPy API. Reads the key and license from the local config. |
| `Export/CsvWriter.py` | yes | Helper the wrapper imports. |
| `requirements.txt` | yes | Pinned Python packages. |
| `resources/` | **no** | Delsys API DLLs (`DelsysAPI.dll` and companions). Licensed by Delsys, not redistributable. |
| `.venv/` | **no** | The Python environment you create below. |
| `../../../configs/delsys.local.json` | **no** | Your Delsys key and license. |

## One-time setup on the recording computer

1. **Install Python 3.12 (64-bit)** from python.org. Tick "Add python.exe to PATH" or use the `py` launcher.
2. **Install the .NET 8 Runtime (x64)** from https://dotnet.microsoft.com/download/dotnet/8.0.
   The Delsys API is a .NET 8 library and is loaded through `pythonnet`.
3. **Clone the repo and switch to `dev`:**
   ```
   git clone https://github.com/MortyBiomech/multimodal-transitions.git
   cd multimodal-transitions
   git checkout dev
   ```
4. **Create the venv and install packages** (from the repo root):
   ```
   cd acquisition\devices\emg_delsys
   py -3.12 -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
5. **Copy the Delsys DLLs.** Copy the whole `resources\` folder from the Delsys
   SDK (Delsys `Example-Applications\Python\resources`) into
   `acquisition\devices\emg_delsys\resources\`. Git ignores this folder.
6. **Add the Delsys key and license** (see next section).

## Delsys key and license (kept out of git)

The key and license are tied to our institution's Delsys purchase, so they must
never be committed.

1. In the repo root, copy `configs\delsys.example.json` to `configs\delsys.local.json`.
2. Open `delsys.local.json` and replace the two placeholders with the real
   `key` and `license` strings Delsys provided. Keep them on one line each, inside the quotes.
3. Bring this file to every recording computer by hand: USB stick, the lab's
   shared drive, or a password manager. Do not email it or put it in the repo.

Git ignores every `configs/*.local.*` file. To double-check before a commit:
```
git check-ignore -v configs/delsys.local.json
```
It should print the matching `.gitignore` rule. If it prints nothing, stop and fix `.gitignore`.

To keep the file somewhere else, set the environment variable
`DELSYS_CONFIG` to its full path before running the script.

## Running a recording

1. Turn on the Trigno base station and sensors, and connect the base by USB.
2. Open a terminal in this folder and activate the venv:
   ```
   cd acquisition\devices\emg_delsys
   .venv\Scripts\activate
   python delsys_emg_lsl.py
   ```
3. Use the menu in order:
   - `1` Validate base station (uses the key and license)
   - `2` Scan sensors. This also sets each sensor to the mode set at the top of
     the script (default: pure EMG, 2148 Hz, 10-850 Hz). Edit `APPLY_SENSOR_MODES`,
     `MODE_MUST_CONTAIN` and `MODE_MUST_NOT_CONTAIN` there to change it.
   - `3` Configure pipeline and create the LSL streams
   - `4` Start streaming, then start recording in LabRecorder
   - `5` Stop and reset
   - `0` Exit (also stops a running stream). `Ctrl+C` does a safe shutdown too.

### LSL streams it creates

- `Delsys_EMG_<rate>`: one EMG stream per sampling rate (sensors with equal
  rates are combined, row-aligned). Channel labels are `Delsys_P<pair>_ID<serial>_EMG`,
  with `_ch1`/`_ch2` for Duo sensors. Units: microvolts.
- `Delsys_P<pair>_ID<serial>_IMU`: one stream per sensor, only when the sensor
  mode includes IMU channels.

While streaming, the console prints a clock check every 10 s per EMG stream.
A steady `spread` is healthy. A spread that keeps growing means the channels
in that stream are not on one clock.

## Troubleshooting

- `Delsys config not found` or `Fill in 'key' and 'license'`: see the key section above.
- `Could not load file or assembly ... DelsysAPI`: the `resources\` folder is missing or in the wrong place.
- Error mentioning `coreclr` or `hostfxr`: the .NET 8 runtime is not installed.
