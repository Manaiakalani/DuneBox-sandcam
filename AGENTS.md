# AGENTS.md

## What this is

DuneBox sandcam: the Python/pygame sibling of the C++ `DuneBox` AR sandbox. A flat collection of scripts (entry point: `python main.py`), not an importable package. Default sensor is Kinect v2 via the Windows Kinect SDK (`kinect_v2_sdk`); falls back to a built-in `mouse_simulator` for hardware-free development. Python >= 3.11.

## Commands

CI uses `uv`; locally the same flow works:

```bash
uv venv --python 3.12
uv pip install -e .            # base deps only (no sensor extras; they need native SDKs)
uv pip install ruff
uv run --no-sync ruff check .
uv run --no-sync python smoke_headless.py 30
uv run --no-sync python -m unittest test_ai_guide test_vision test_bridge test_creatures test_volcano test_sensor_api test_game_modes test_renderer test_depth_server test_ui test_terrain_io test_health test_kiosk test_buttons test_classroom test_depth_relay -v
node --test web/voice.test.js
```

Run the app: `python main.py` (or double-click `run.bat` on Windows, which installs Python if needed, syncs deps, launches). Sensor extras are optional: `sandcam[kinect-v2]`, `[orbbec]`, `[realsense]`, `[azure]`, `[all-sensors]` (see `pyproject.toml`).

## CI / Deploy

`.github/workflows/ci.yml` (Windows, Python 3.11/3.12, headless SDL drivers): ruff, import smoke over all modules, `smoke_headless.py 30`, dashboard voice tests (`node --test web/voice.test.js`), the unittest modules listed above, plus a PowerShell parse check of all `*.ps1`. No deploy target; releases are distributed via `DuneBox-docs` setup scripts and `run.bat`.

## Pitfalls

- **`DESIGN.md` and `PRODUCT.md` must stay ≤ 40 lines** — they are pointers; edit the canonical copies in `Manaiakalani/DuneBox-docs`. CI fails if either grows.
- Flat-script layout: `[tool.setuptools] py-modules = []` on purpose; don't turn modules into a package or change how `main.py` runs.
- Ruff config is pinned (`target-version = py311`, rules `E4,E7,E9,F,I,UP`); asset-generation scripts have narrow per-file ignores.
- Bundled Windows DLLs (`freenect.dll`, `libusb-1.0.dll`) are third-party — see `THIRD_PARTY_LICENSES.md`; don't replace or delete casually.
- Only one process can open a Kinect v2: if the C++ DuneBox is running, use the "Share this sensor with DuneBox" bridge (`bridge.py` / `depth_relay.py`), not a second direct open.
- `assets/`, `calibration/`, `lessons/` contain generated or binary media — prefer generator scripts (`generate_icon.py`, `generate_placeholder_sounds.py`, `generate_terrains.py`) over hand edits where they exist.
- Sensor settings live in `sandcam-settings.json` (template: `sandcam-settings.example.json`); don't commit local hardware settings.
