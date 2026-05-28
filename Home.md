# FruitNinja Technical Documentation

## Update — 28 May 2026

Changes since the `948d5b0` update:

- Grid reduced from **14 × 4 (A–N)** to **6 × 4 (A–F)**.  All cell references, calibration corners, and the GUI grid now use columns A–F only.
- Startup flow simplified to **4 steps**: Step 1 — UR Driver, Step 2 — MoveIt, Step 3 — Planning Scene, Step 4 — Main GUI.  The separate Fix Controller and Safety Node steps have been removed.  The safety node now auto-starts with the Main GUI via `fruitninja.launch.py`.
- `grid_mover.py` now sends `FollowJointTrajectory` goals directly to the scaled controller instead of using MoveGroup.  Movement speed increased: minimum move duration 2 s (was 4 s), maximum joint speed 30 °/s (was 10 °/s).
- `grid_mover.py` adds per-robot calibration profiles (`robot1`–`robot4`) saved to `~/.fruitninja/calibrations/`.  A Coons-patch surface interpolation replaces pure bilinear when extra row/column anchors are captured during calibration, removing mid-cell curvature error.
- New entry points: `home_screen` (animated branded splash that launches `startup_gui`) and `robot_camera_viewer` (live joint visualiser with camera feed and FK skeleton).
- New shared UI theme module (`theme.py`) used by all operator GUIs.
- New `grid_calibrator.py` for capturing and managing per-robot calibration files.
- `trace_corners` now visits `A1 → F1 → F4 → A4` (was `A1 → N1 → N4 → A4`).

## Update — 13 May 2026

Added from the `948d5b0` update:

- Safety is now an active hand-detection interlock: the GUI publishes compressed camera frames and the locked grid zone to `safety_node`, which can cancel active trajectory goals and pause/resume the UR Dashboard.
- The Main GUI can cut detected fruit from camera centroids, uses stricter red HSV filtering inside the locked grid, and performs a second cross-cut by rotating wrist 3 by 90 degrees.
- Movement uses action goal cancellation, per-joint trajectory tolerances, and continuous grid interpolation helpers for detected fruit targets.

---

> **Autonomous and operator-guided fruit cutting system** using a Universal Robots UR3e arm, ROS 2 Humble, and MoveIt 2.

An operator selects grid cells on a cutting board via a GUI, and the robot moves through fixed calibrated joint poses for each cell. A RealSense D435i camera feed with a manual grid overlay detects red fruit in real time and can drive the arm automatically.

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| [Home](Home) | Project overview and system architecture |
| [Dependencies](Dependencies) | Hardware BOM and software requirements |
| [Installation](Installation) | Step-by-step setup instructions |
| [Running the System](Running-the-System) | Launch commands and expected behaviour |
| [Subsystem: UR3e Movement](Subsystem-UR3e-Movement) | Motion planning, joint trajectories, grid mapping |
| [Subsystem: RealSense Camera](Subsystem-RealSense-Camera) | Camera setup, colour detection, grid overlay |
| [Subsystem: GUI and Integration](Subsystem-GUI-and-Integration) | Startup GUI, operator GUI, system orchestration |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    home_screen.py (optional)                  │
│  Animated branded splash — click START to launch startup_gui  │
└──────────┬───────────────────────────────────────────────────┘
           │ launches
           ▼
┌──────────────────────────────────────────────────────────────┐
│                      startup_gui.py                          │
│  Step-by-step launcher — starts each process in order        │
└──────────┬───────────────────────────────────────────────────┘
           │ launches (via QProcess)
           ▼
┌──────────────────────┐
│   ur_robot_driver    │
│   (Step 1)           │
│                      │
│  Connects to UR3e    │
│  via RTDE protocol   │
│  Publishes:          │
│  /joint_states       │
└──────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────┐
│              ur_moveit_config (Step 2 — MoveIt)              │
│  MoveIt motion planner + RViz  (ur_moveit.launch.py)         │
└─────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────┐
│  planning_scene.py   │
│  (Step 3)            │
│  Publishes workcell  │
│  collision objects   │
│  to MoveIt           │
└──────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────┐
│                   real_gui_points.py                         │
│               Main Operator GUI (Step 4)                     │
│                                                             │
│  JointStateNode    → subscribes /joint_states                │
│  MoverNode         → sends timed joint trajectories          │
│  CameraBridgeNode  → publishes /camera/image_raw/compressed  │
│                      and /safety/zone; subscribes            │
│                      /safety/hand_detected                   │
│  CameraWorker      → captures frames (webcam / RealSense)    │
│  MainWindow        → PyQt5 UI, grid selection, cut control   │
└─────────────────────────────────────────────────────────────┘
           │                           │
           │ (publishes topics)        │ (imports)
           ▼                           ▼
┌──────────────────────┐    ┌──────────────────────────────────┐
│  safety_node.py      │    │  grid_mover.py                   │
│  (auto-started by    │    │  (imported by real_gui_points)   │
│  fruitninja.launch)  │    │                                  │
│                      │    │  6×4 grid: cell name (A1-F4)     │
│  Subscribes camera   │    │  → tool pose + joint angles      │
│  + zone topics       │    │  + Coons-patch UV interpolation  │
│  MediaPipe hand det. │    │  + per-robot calibration profiles│
│  Dashboard pause/    │    │                                  │
│  resume on TCP 29999 │    │                                  │
└──────────────────────┘    └──────────────────────────────────┘
```

---

## Key Features

- **6 x 4 grid** cutting board (columns A-F, rows 1-4)
- **Operator-guided mode**: click cells in the GUI to queue cutting targets
- **Autonomous mode**: camera detects red fruit and builds the cut queue automatically
- **Safety interlock**: E-STOP button and Spacebar halt motion immediately; hand-detection safety node auto-starts with the Main GUI
- **Simulator support**: full URSim Docker workflow for testing without the physical arm
- **Startup GUI**: manages all ROS processes in a single tabbed window with live log output
- **Per-robot calibration profiles**: four named profiles (`robot1`–`robot4`) stored in `~/.fruitninja/calibrations/`
- **Home screen**: branded animated splash (`home_screen`) that launches `startup_gui`

---

## Package Modules

| File | Purpose |
|------|---------|
| `home_screen.py` | Animated branded splash — click START to launch `startup_gui` |
| `startup_gui.py` | Launcher GUI — runs each ROS process as an embedded QProcess |
| `real_gui_points.py` | Main operator GUI — grid selection, camera feed, cut execution |
| `planning_scene.py` | Publishes workcell collision objects (trolley, walls) to MoveIt |
| `grid_mover.py` | Maps cell names (A1-F4) to calibrated tool positions and joint angles; per-robot profiles; Coons-patch interpolation |
| `grid_calibrator.py` | Captures and manages per-robot calibration files saved to `~/.fruitninja/calibrations/` |
| `safety_node.py` | Standalone hand-detection safety interlock — subscribes to camera + zone topics, pauses robot via Dashboard TCP |
| `robot_camera_viewer.py` | Live joint visualiser with camera feed overlay and FK skeleton diagram |
| `theme.py` | Shared Qt stylesheet constants used by all operator GUIs |
| `colour_detection.py` | OpenCV HSV colour detection + blue-marker grid overlay (standalone) |
| `movement.py` | Low-level MoveIt motion helpers used by older GUI scripts |
| `gui.py` | Legacy simulation GUI |

### Repository Layout

The full on-disk layout of where each subsystem's code lives:

![FruitNinja package file map](images/package_filemap.png)

### `ros2 run` Entry Points

Each `ros2 run fruitninja <name>` resolves through `setup.py`:

![setup.py entry points](images/setup_entrypoints.png)

---

## Grid Layout

```
Columns:  A  B  C  D  E  F   (left to right)
Rows:     1  2  3  4          (far to near robot)
```

`A1` is far-left. `F4` is near-right. When multiple cells are selected, the robot sweeps left-to-right.
