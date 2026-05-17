# FruitNinja Technical Documentation

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Safety is now an active hand-detection interlock: the GUI publishes compressed camera frames and the locked grid zone to `safety_node`, which can cancel active trajectory goals and pause/resume the UR Dashboard.
- Startup flow now includes `Step 2 — Fix Controller` before MoveIt and `Step 6 — Safety Node` after the Main GUI.
- The Main GUI can cut detected fruit from camera centroids, uses stricter red HSV filtering inside the locked grid, and performs a second cross-cut by rotating wrist 3 by 90 degrees.
- Movement now uses action goal cancellation, per-joint trajectory tolerances, and continuous grid interpolation helpers for detected fruit targets.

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
│                      startup_gui.py                          │
│  Step-by-step launcher — starts each process in order        │
└──────────┬───────────────────────────────────────────────────┘
           │ launches (via QProcess)
           ▼
┌──────────────────────┐    ┌──────────────────────────────────┐
│   ur_robot_driver    │    │  switch_controller (one-shot)    │
│   (Step 1)           │    │  (Step 2 — Fix Controller)       │
│                      │    │                                  │
│  Connects to UR3e    │    │  Activates                       │
│  via RTDE protocol   │    │  scaled_joint_trajectory_        │
│  Publishes:          │    │  controller                      │
│  /joint_states       │    │                                  │
└──────────────────────┘    └──────────────────────────────────┘
           │                           │
           │    ┌──────────────────────┘
           ▼    ▼
┌─────────────────────────────────────────────────────────────┐
│              ur_moveit_config (Step 3 — MoveIt)              │
│  MoveIt motion planner + RViz  (ur_moveit.launch.py)         │
└─────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────┐
│  planning_scene.py   │
│  (Step 4)            │
│  Publishes workcell  │
│  collision objects   │
│  to MoveIt           │
└──────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────┐
│                   real_gui_points.py                         │
│               Main Operator GUI (Step 5)                     │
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
│  (Step 6)            │    │  (imported by real_gui_points)   │
│                      │    │                                  │
│  Subscribes camera   │    │  Fixed grid: cell name (A1-N4)   │
│  + zone topics       │    │  → tool pose + joint angles      │
│  MediaPipe hand det. │    │  + fractional UV interpolation   │
│  Dashboard pause/    │    │                                  │
│  resume on TCP 29999 │    │                                  │
└──────────────────────┘    └──────────────────────────────────┘
```

---

## Key Features

- **14 x 4 grid** cutting board (columns A-N, rows 1-4)
- **Operator-guided mode**: click cells in the GUI to queue cutting targets
- **Autonomous mode**: camera detects red fruit and builds the cut queue automatically
- **Safety interlock**: E-STOP button and Spacebar halt motion immediately
- **Simulator support**: full URSim Docker workflow for testing without the physical arm
- **Startup GUI**: manages all ROS processes in a single tabbed window with live log output

---

## Package Modules

| File | Purpose |
|------|---------|
| `startup_gui.py` | Launcher GUI — runs each ROS process as an embedded QProcess |
| `real_gui_points.py` | Main operator GUI — grid selection, camera feed, cut execution |
| `planning_scene.py` | Publishes workcell collision objects (trolley, walls) to MoveIt |
| `grid_mover.py` | Maps cell names (A1-N4) to calibrated tool positions and joint angles |
| `safety_node.py` | Standalone hand-detection safety interlock — subscribes to camera + zone topics, pauses robot via Dashboard TCP |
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
Columns:  A  B  C  D  E  F  G  H  I  J  K  L  M  N   (left to right, ~73 cm)
Rows:     1  2  3  4                                    (far to near,  ~22 cm)
```

`A1` is far-left. `N4` is near-right. When multiple cells are selected, the robot sweeps left-to-right.
