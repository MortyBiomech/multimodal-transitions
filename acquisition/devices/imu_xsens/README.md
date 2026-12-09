# imu_xsens

Streams Xsens MTw Awinda IMUs to Lab Streaming Layer (LSL) through a small
Tkinter GUI, and sends event markers, so LabRecorder can record them together
with the other modalities.

This modality has its own Python environment (Python 3.10), separate from the others.

## What is in this folder

| Path | In git? | What it is |
|---|---|---|
| `xsens_imu_lsl_gui.py` | yes | The recording GUI (was `imu_7sensors_LSL_GUI_v3.py` in X1Dnsys_EEG, copied unchanged). |
| `requirements.txt` | yes | Pinned Python packages from PyPI. |
| `vendor/xsensdeviceapi-2022.2.0-cp310-none-win_amd64.whl` | **no** | Xsens Device API for Python. Licensed by Movella, not redistributable. |
| `.venv/` | **no** | The Python environment you create below. |
| `mtb_backup/` | **no** | Native `.mtb` backup of every broadcast, written by the script. |

There are no keys or passwords for this device, so there is no file in `configs/`.

## One-time setup on the recording computer

1. **Install Python 3.10 (64-bit)** from python.org (3.10.11 is the last
   Windows installer). Keep "tcl/tk and IDLE" ticked, the GUI needs it.
   Python 3.10 must be used, the Xsens wheel does not install on other versions.
   Other Python versions (for example 3.12 for EMG) can stay installed side by side.
2. **Close MT Manager.** Only one program can hold the Awinda station.
   (The Xsens USB driver comes with MT Manager / MT Software Suite; if the
   station is not found, install that first.)
3. **Clone the repo and switch to `dev`:**
   ```
   git clone https://github.com/MortyBiomech/multimodal-transitions.git
   cd multimodal-transitions
   git checkout dev
   ```
4. **Copy the Xsens wheel** by USB into
   `acquisition\devices\imu_xsens\vendor\` (create the `vendor` folder).
   The file is `xsensdeviceapi-2022.2.0-cp310-none-win_amd64.whl`. A copy is on
   the lab PC in `X1Dnsys_EEG\Code\acquisition\Stream_IMU\IMU_GUI_WEN\`. It also
   comes with the Xsens MT Software Suite (in the MT SDK's Python folder).
5. **Create the venv and install packages** (from the repo root):
   ```
   cd acquisition\devices\imu_xsens
   py -3.10 -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   pip install vendor\xsensdeviceapi-2022.2.0-cp310-none-win_amd64.whl
   ```
6. **Check it:** `python -c "import xsensdeviceapi, pylsl; print('ok')"` should print `ok`.

## Settings

All settings are at the top of `xsens_imu_lsl_gui.py`, in the `USER SETTINGS` block:

- `MTW_IDS_ALLOWLIST`: the 7 MTw used (feet, shanks, thighs, pelvis). Leave empty to accept every MTw that connects.
- `PREFERRED_CHANNEL` (default 20) and `TARGET_RATE_HZ` (default 40 Hz). Keep the rate below the Awinda maximum for the number of sensors, or retransmission is off.
- `EVENTS`: the event names in the marker drop-down. **They are still the knee exoskeleton study's list** and need to be replaced with this study's events.
- `SENSOR_ALIASES`: MTw ID to body position, shown in the sensor table.

## Running a recording

1. Plug in the Awinda station, keep the MTw sensors docked.
2. Start the GUI from this folder (the `.mtb` backups are written to `mtb_backup\` under the current folder):
   ```
   cd acquisition\devices\imu_xsens
   .venv\Scripts\activate
   python xsens_imu_lsl_gui.py
   ```
3. When the log says "Undock the sensors now", undock them and move them a little.
   You have 15 s (`ACCEPT_WINDOW_S`). Check that all 7 rows appear in the sensor table.
4. Press **START BROADCAST**. The status should turn green: "REC→LSL retransmission ON".
   Orange "LIVE→LSL" means the fallback without retransmission.
5. Start recording in LabRecorder.
6. For each event, pick it in the drop-down and press **START event** / **END event**.
7. End of session, in this order: **STOP BROADCAST**, wait for "streams OFF"
   (the sensors flush their retransmission buffers), **then** stop LabRecorder.

### LSL streams it creates

- `Xsens_MTw2_<MTw ID>` (type `IMU`), one per sensor, 15 channels:
  quaternion `qw qx qy qz`, acceleration `ax ay az` (m/s²), gyroscope `gx gy gz` (rad/s),
  magnetometer `mx my mz` (a.u.), `packet_counter`, `sample_time_fine`.
- `IMU_Markers` (type `Markers`), strings `<event>_Start` / `<event>_End`.

Timestamps are the live arrival times of each packet; packets recovered by
retransmission are placed on the same counter-to-time line (details in the
script's header).

## Troubleshooting

- `No Awinda station found`: MT Manager is still open, or the station is not plugged in.
- `ModuleNotFoundError: xsensdeviceapi`: the wheel step was skipped, or the venv is not Python 3.10.
- A row turns red: that sensor's battery is below 20 %.
- RSSI shows `LOST`: no packet from that sensor in the last 2 s (out of range or badly placed).
