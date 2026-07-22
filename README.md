# mediapipe-tekken-controller

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue.svg" alt="Python 3.12">
  <img src="https://img.shields.io/badge/OpenCV-4.11-green.svg" alt="OpenCV 4.11">
  <img src="https://img.shields.io/badge/MediaPipe-0.10-orange.svg" alt="MediaPipe 0.10">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License">
</p>

Play Tekken through body gestures — a hands-free, controller-free gaming experience powered entirely by computer vision.

## Overview

TEKKEN MOTION lets you control a fighting game using nothing but a webcam and your own body movement. It offers two independent control systems, so you can pick whichever tracking style works best for your setup:

1. **Pose Detection System** — full-body skeletal tracking via MediaPipe, mapping shoulder lean to movement and hand/knee position to attacks.
2. **Motion Tracking System** — OpenCV CSRT-based face tracking combined with per-region motion detection to trigger movement and actions.

Both systems translate real-time computer-vision output into simulated keyboard input, so any game (not just Tekken) that accepts keyboard controls can be played this way.

## Key Features

- No extra hardware required — just a standard webcam
- Two independent control systems: full-body pose tracking or face/motion tracking
- Trigger zones that move dynamically with your face position
- Configurable key mappings (`key_config.json`) to adapt to different games
- Cooldown-based action gating to prevent input spamming
- Interactive first-run setup that walks you through calibrating trigger zones
- Modular architecture cleanly separating input simulation, pose logic, and motion-tracking logic

## Technologies Used

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Computer Vision | OpenCV (core + contrib), MediaPipe |
| Input Simulation | pynput |
| Image Utilities | imutils |
| Dependency Management | uv (`pyproject.toml` / `uv.lock`) |
| Config Storage | JSON |

## Project Architecture

```
Webcam Feed
     │
     ▼
┌─────────────────────────────┬─────────────────────────────┐
│   Pose Module (pose/)       │   Track Module (track/)     │
│   MediaPipe pose landmarks  │   OpenCV CSRT face tracker  │
│   → shoulder lean = move    │   + motion-detection regions│
│   → hand/knee in zone = hit │   → face pos = move         │
│                              │   → region motion = hit     │
└─────────────┬────────────────┴──────────────┬──────────────┘
              │                                │
              ▼                                ▼
                    Core Module (core/)
              Key mapping (settings.py) +
              Keyboard input simulation (input.py)
                              │
                              ▼
                     Game receives keypresses
```

Both control systems run an interactive setup on first launch (or if no configuration file is found) to calibrate trigger zones/tracking regions to your camera and position, then persist that calibration to a JSON config file for subsequent runs.

## Installation

This project uses [uv](https://docs.astral.sh/uv/) for dependency management.

```bash
# Clone the repository
git clone https://github.com/<your-username>/TEKKEN-MOTION.git
cd TEKKEN-MOTION

# Install dependencies with uv
uv sync
```

Alternatively, with plain `pip`:
```bash
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install -e .
```

### Prerequisites
- Python 3.12+
- A webcam
- Tekken (or any other keyboard-controlled game) installed

## Usage

### Pose-Based Control System
```bash
python -m pose.pose
```
- **Movement**: Lean left/right with your shoulders to move your character
- **Actions**: Move your hands or knees into the trigger zone to punch/kick/block

### Motion Tracking System
```bash
python -m track.tracking
```
- **Movement**: Move your face left/right/up/down to control your character
- **Actions**: Trigger predefined motion-detection regions to perform actions

Both systems run an interactive calibration step the first time they're launched — follow the on-screen prompts to define your trigger zones.

## Configuration

Key mappings can be customized in `key_config.json`:
```json
{
  "up": "__special_key__up",
  "down": "__special_key__down",
  "left": "__special_key__left",
  "right": "__special_key__right",
  "punch": "a",
  "kick": "x",
  "kick2": "z",
  "block": "s",
  "grab": "d"
}
```

> **Note:** `pose_config.json` and `gesture_config.json` store your personal, webcam-specific calibration data (trigger zone offsets, tracking regions). These are generated automatically the first time you run either system and are intentionally excluded from version control — delete them any time to re-run the calibration step.

## Folder Structure

```
TEKKEN-MOTION/
├── core/
│   ├── input.py           # Keyboard input simulation
│   └── settings.py        # Key-mapping load/save
├── pose/
│   ├── pose.py             # Pose-based control loop
│   ├── setup.py             # Interactive pose calibration
│   └── utils.py             # Pose helper functions
├── track/
│   ├── tracking.py          # Face/motion-tracking control loop
│   ├── motion_detector.py   # Motion detection & gesture regions
│   ├── setup.py              # Interactive tracking calibration
│   └── utils.py              # Tracking helper functions
├── key_config.json          # Default key mappings
├── pyproject.toml            # Project metadata & dependencies
├── uv.lock                    # Locked dependency versions
├── LICENSE
└── README.md
```

## Performance Considerations

- Frame-rate-aware movement updates to reduce input lag
- Movement thresholds to filter out unintentional motion
- Cooldown timers to prevent action spamming
- Reference-position tracking so controls adapt as you shift position over time

## Future Improvements

- [ ] Add a demo GIF/video and screenshots to this README
- [ ] Package trigger-zone calibration as a guided GUI instead of terminal prompts
- [ ] Add unit tests around the trigger-zone and motion-detection math
- [ ] Support gamepad emulation (virtual controller) as an alternative to keyboard simulation
- [ ] Add a config validation step so a corrupted JSON config fails gracefully with a clear message

## Credits & Contributions

This project was originally developed as a team project. **Hamza Sajjad** implemented the core computer-vision and control modules — the pose-tracking system (`pose/`), the motion-tracking system (`track/`), and the shared input/settings layer (`core/`).

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

- [OpenCV](https://opencv.org/) for computer vision capabilities
- [MediaPipe](https://mediapipe.dev/) for pose detection
- [pynput](https://github.com/moses-palmer/pynput) for input simulation
- [imutils](https://github.com/PyImageSearch/imutils) for image processing utilities
