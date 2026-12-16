# First run on Windows

This guide gets the `quantitative-analysis` branch running locally before attempting a real match.

## 1. Install prerequisites

Install:
- Git for Windows: https://git-scm.com/downloads
- Python 3.12: https://www.python.org/downloads/

During Python setup, enable the option to add Python to PATH.

Open PowerShell and install uv:

```powershell
py -3.12 -m pip install --user uv
```

Close and reopen PowerShell after installation. Check:

```powershell
git --version
py -3.12 --version
uv --version
```

## 2. Clone the project branch

```powershell
git clone --branch quantitative-analysis https://github.com/overdadeirojotac/pitch-replay.git
cd pitch-replay
```

## 3. Create the environment and install dependencies

```powershell
uv venv --python 3.12
uv pip install -e ".[dev,extract]"
```

The `extract` extra installs the optional computer-vision stack. First installation can be large because it includes PyTorch and detection dependencies.

## 4. Run the offline demo first

```powershell
uv run --no-editable --extra extract pitch-replay demo --offline --no-view -o build/demo
uv run --no-editable pitch-replay view build/demo
uv run --no-editable pitch-replay stats build/demo
```

This tests the viewer and statistics with a synthetic sample. It does not analyze a real match.

## 5. Process a short local video

Use a short, continuous wide-camera MP4 clip saved on your computer. A YouTube URL is not accepted by these commands.

Replace the example path with the actual path to your video:

```powershell
uv run --no-editable --extra extract pitch-replay calibrate "C:\Videos\sample.mp4" -o build/calibration.json
uv run --no-editable --extra extract pitch-replay extract "C:\Videos\sample.mp4" -o build/tracking --calibration build/calibration.json
uv run --no-editable pitch-replay view build/tracking
uv run --no-editable pitch-replay stats build/tracking
```

Calibration is assisted: the operator confirms corresponding pitch landmarks in the video and pitch diagram. Check the overlay carefully before trusting measurements.

## Important limitations

- The current Pitch Replay output is tracking data, not a validated event log.
- Player track IDs are not automatically reliable player names; identity mapping and correction will be needed.
- Passes, shots, final-third entries, turnovers, recoveries, key passes, passes de ruptura, crosses and 1v1 duels require our additional event-detection and review layer.
- Start with a short clip. Do not treat automated candidate events as official statistics until manually checked.
- Processing speed depends on the computer, video resolution/frame rate, and available GPU support.

## What to send back after the demo

Send the exact error message or a screenshot if a command fails. If the demo succeeds, report that it opened and that the `stats` command printed its summary. Do not upload large video files to GitHub; keep match footage local unless you have the rights and a reason to share it.
