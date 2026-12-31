# Troubleshooting (Pitfalls Encountered on Real Hardware)

> Recommended troubleshooting order: first run `a1_host.sh status` to check the board-side logs, then check the connection errors reported by `teleop.ps1`, and only then suspect the hardware.

## 1. Board-side Host

| Symptom | Cause / Solution |
| --- | --- |
| `EOFError: EOF when reading a line` | When started in the background, stdin is missing, and the upstream `connect()` calls `input()` to ask whether to reuse the calibration file. This repository's `a1_host.py` handles this automatically (feeds an empty Enter line when not a tty); if you bypass it and run `python -m ...lekiwi_host` directly, you need to feed it a line yourself with `echo \|` |
| `未找到 follower 校准文件` (follower calibration file not found) | First run `sh scripts/a1_calibrate.sh`. Calibration data is unique to each machine and is not distributed with the repository |
| `Failed to open OpenCVCamera(...)` | The capture node is not `video0`. Run `sh scripts/a1_detect.sh` and use the `/dev/v4l/by-id/` alias to fill in `CAMERA_WRIST`; if you only want to run the chassis for now, leave `CAMERA_WRIST` empty |
| Camera "opens but cannot read frames" | The onboard ISP / management nodes (`cam-req-mgr`, `cam_sync`, etc.) occupy `video0/video1`; switch to the node corresponding to the USB camera |
| `Address already in use` | Port 5555/5556 is occupied: run `sh scripts/a1_host.sh stop` and start again |
| Host exits by itself 30 seconds after starting | `CONNECTION_TIME_S` was not increased (upstream exits after 30 seconds with no client); make sure it is 3600 in `config/env` |
| SSH connection drops after running `pkill -f lekiwi_host` | The pattern matched the ssh command line itself. Use the regex `pkill -f 'lekiwi_hos[t]'` (already built into this repository's scripts) |
| Robotic arm cannot be moved after `pkill` | A forced kill does not go through `disconnect()`, so torque is not released. Run `sh scripts/a1_host.sh stop` and then `release-torque` |
| `uv sync` fails on ARM | Usually caused by missing OpenCV wheels. First check which package the error refers to; try `uv sync --locked --extra lekiwi --no-build-isolation`, or use the distribution's `python3-opencv` instead |
| `uv sync` downloads 3 GB of nvidia/cudnn | lerobot's pyproject points Linux torch to the CUDA index. Run `sh scripts/a1_slim_venv.sh` (already executed by default in bootstrap); the venv shrinks from 4.7 GB to 848 MB |
| After deleting nvidia packages, `import torch` reports `libcudart.so.13: cannot open shared object file` | The CUDA torch libraries were deleted. **Do not just delete them** — you must switch to the CPU build: `sh scripts/a1_slim_venv.sh` |
| `a1_host.sh start` reports "未就绪" (not ready) but the log already contains `No command available` | Older versions used `Waiting for commands` as the only criterion, but it is logged via `logging.info` and is not output by default. This has been changed to "port 5555 listening takes priority", and the log level has been set to INFO |
| `uv: command not found` | `~/.local/bin` is not in PATH: `export PATH="$HOME/.local/bin:$PATH"` |
| `No module named 'lerobot'` | Python was run outside the repository directory. Use `.venv/bin/python` or `cd` into the lerobot directory first (already handled by this repository's scripts) |

## 2. PC-side Connection

| Symptom | Cause / Solution |
| --- | --- |
| `Timeout waiting for LeKiwi Host to connect expired.` | Host is not running / IP changed / devices are on different subnets / AP isolation is enabled on the router. First run `Test-NetConnection <IP> -Port 5555` |
| `could not open port 'COM11'` | The COM port number changed or is occupied by a serial terminal. Re-check with `win_bootstrap.ps1 -DetectOnly` |
| `uv run lerobot-calibrate` reports `Failed to spawn` | Use the module form: `uv run python -m lerobot.scripts.lerobot_calibrate ...` (this repository's scripts already use the module form) |
| `uv run python` falls back to conda's python | Command was run outside the repository directory. Use `uv run --project <lerobot directory>` or `cd` first |
| Keyboard keys have no effect | Click the terminal window running the script to give it focus |
| Robotic arm keeps jittering in keyboard-only mode | When writing back observation values, corrupted bus packets (measured: `shoulder_pan` jumped 3.78° in a single frame) were treated as new targets and sent repeatedly. Three-layer filtering — bad-packet rejection + EMA + deadband — is now built in; if it still jitters, tune `ARM_HOLD_MAX_JUMP` / `ARM_HOLD_ALPHA=0.3` / `ARM_HOLD_DEADBAND=1.0`. If the rerun view is also shaking, that is mechanical vibration of the chassis and cannot be suppressed by software |
| No visualization window in keyboard-only mode | Disabled by default. Add `-Rerun` (PowerShell) or `--rerun` / `SHOW_RERUN=1` |
| Exit code 1 after quitting with Ctrl+C | rerun takes over SIGINT, causing `uv run` to return non-zero; this is not a fault (handled gracefully by `teleop.ps1`) |
| `Exceeded gRPC proxy server memory limit (1.0 GiB)` | rerun image logging is too dense. This repository has already reduced image logging to 5 FPS; the warning can be ignored |
| Connection drops after a while | Wi-Fi is unstable. Keep both devices close to the same router, or switch to a wired connection |

## 3. Calibration and Zero Alignment

| Symptom | Cause / Solution |
| --- | --- |
| `Some motors have the same min and max values` | The recording phase was interrupted immediately: most likely the Enter key was pressed by the script (leftover newline). Press Enter manually and start over |
| Travel range is obviously wrong after calibration | A joint was only pushed in one direction. Every joint must be pushed to its hard stop in both directions |
| Zero point off by tens of degrees overall | The middle pose was not recorded after "pushing to both ends first, then returning to center", so the recording is asymmetric |
| When dragging the leader, the follower is off by a constant angle overall | The reference poses on the two sides are inconsistent → run `zero_align.ps1`. In DEGREES mode `angle = (raw - mid) * 360 / 4095`; if `mid` is inconsistent, the offset is constant |
| Residual error still > 1° after alignment | The two arms are not posed identically (especially `wrist_flex`). Release torque, re-pose, and run again |
| Some servos on the leader do not respond (`missing ids: [1, 6]`) | The two 3-pin cables for the base / gripper are not fully seated. Feetech buses have two parallel ports, so a single non-communicating servo does not cut off downstream servos; this appears as "middle ones work, both ends fail" |
| Constant deviation appears after recalibrating either side | You must re-run `zero_align.ps1` |

## 4. Notes When Maintaining This Repository

| Symptom | Cause / Solution |
| --- | --- |
| After editing a `.ps1` file, PowerShell reports "string missing terminator" / Chinese garbled text | PowerShell 5.1 reads **UTF-8 without BOM** scripts as ANSI. `.ps1` files must be saved as **UTF-8 with BOM** |
| `. config/env` errors in the shell or the first key name is corrupted | `config/env` must be saved as **UTF-8 without BOM** (with a BOM, the first line carries an invisible character) |
| The two ends behave differently after starting | Check that `LEROBOT_COMMIT` has the same value on both ends; update both ends together when upgrading |
| Camera / serial port numbers differ on other machines | This is expected by design: all machine-specific values belong in `config/env` and must not be hard-coded in scripts |
