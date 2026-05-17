# Subsystem: GUI and Integration

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Startup GUI order changed so controller switching is `Step 2`, MoveIt is `Step 3`, Planning Scene is `Step 4`, Main GUI is `Step 5`, and Safety Node is `Step 6`.
- Startup processes now launch in their own process groups via `setsid`, so Stop/Stop All can terminate ROS launch children instead of only stopping the wrapper shell.
- The Main GUI now bridges safety topics: it publishes `/camera/image_raw/compressed`, publishes or clears `/safety/zone`, and listens to `/safety/hand_detected`.
- Camera frames are published to `/camera/image_raw/compressed` from all camera sources as soon as the camera starts (no longer gated on the grid being defined), so `safety_node` warms up immediately and activates the moment the zone is published.
- When the safety interlock fires, the GUI cancels the active trajectory, pauses the UR Dashboard, blocks new motion, and can resume the interrupted sequence after the zone has been clear for two frames.
- `Cut Detected Fruit` now uses the fruit centroid target and runs a two-pass cut: normal cut plus a wrist-rotated cross-cut.

---

## Purpose

The GUI layer is what stitches the movement and camera halves of FruitNinja together for the operator. It's two PyQt5 apps: **Startup GUI** (`startup_gui.py`) handles the ROS 2 process lifecycle, and the **Main Operator GUI** (`real_gui_points.py`) is where the operator actually picks cells, watches the camera, and triggers cuts.

Here's the Main GUI running against MoveIt + RViz on the real robot — live joint states on the left, the 14 × 4 grid in the middle, and the camera feed with a detected tomato on the right:

![Main Operator GUI running on the real UR3e, mid-cut](images/main_gui_running.jpg)

---

## Key Files

| File | Role |
|------|------|
| `fruitninja/startup_gui.py` | Step-by-step launcher — starts each ROS process as an embedded `QProcess` with live log output |
| `fruitninja/real_gui_points.py` | Main operator GUI — grid selection, camera feed, joint state display, cut execution |

## Python Libraries Used

The integration layer is almost entirely PyQt5 + the Python `subprocess` /
`QProcess` machinery. Imports in
[`fruitninja/startup_gui.py`](https://github.com/GohanUTS/FruitNinja/blob/main/fruitninja/startup_gui.py):

![startup_gui.py imports](images/imports_startup_gui.png)

The Main Operator GUI brings in ROS 2 action clients, MoveIt-adjacent message
types, OpenCV, MediaPipe, and PyQt5 — full imports in
[`fruitninja/real_gui_points.py`](https://github.com/GohanUTS/FruitNinja/blob/main/fruitninja/real_gui_points.py):

![real_gui_points.py imports](images/imports_real_gui_points.png)

---

## Startup GUI (`startup_gui.py`)

### Purpose

Manages the lifecycle of all ROS 2 processes in a single window. Each step runs in a `QProcess` embedded in the GUI, and its stdout/stderr is streamed into a dedicated log tab.

### Key Features

- **Ordered step buttons** (Step 0-5): each button is enabled only after the previous step is confirmed ready.
- **Live log tabs**: output from each process is displayed in a tab named after the step.
- **IP configuration**: editable robot IP field with an **Apply** button.
- **Sim/Real toggle**: **Switch to Sim** button changes the robot IP to `192.168.56.101` and prepends a URSim Docker step.
- **Emergency stop**: passes a kill signal to `MoverNode` via a shared flag.

### How to Run Independently

```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja startup_gui
```

### Important Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Robot IP | `192.168.0.194` | UR3e controller address. Edit in the GUI before starting Step 1. |
| Sim IP (locked) | `192.168.56.101` | Applied automatically when **Switch to Sim** is toggled. |

---

## Main Operator GUI (`real_gui_points.py`)

### Purpose

The primary interface for the operator. Displays the 14 x 4 cutting grid, the live camera feed, live joint state readout, and controls for queuing and executing cuts.

### Internal Architecture

`real_gui_points.py` contains four classes that run concurrently:

| Class | Type | Role |
|-------|------|------|
| `JointStateNode` | ROS 2 node (thread) | Subscribes to `/joint_states` and updates the joint angle display |
| `MoverNode` | ROS 2 node (thread) | Sends timed joint trajectories to `/scaled_joint_trajectory_controller/follow_joint_trajectory`; stores active goal handle for immediate cancellation |
| `CameraBridgeNode` | ROS 2 node (thread) | Publishes `/camera/image_raw/compressed` and `/safety/zone`; subscribes to `/safety/hand_detected` from `safety_node` |
| `CameraWorker` | Background thread | Captures frames from webcam/RealSense; emits raw BGR frames to the main thread |
| `MainWindow` | QMainWindow | Renders the grid, camera panel, safety banner, and all operator controls; runs MediaPipe hand detection locally as a second safety layer |

Class skeleton (source view):

![Main GUI class skeleton](images/classes_real_gui_points.png)

### GUI Layout

```
┌─────────────────────────────────────────────────────────┐
│  FruitNinja Operator Interface                          │
├──────────────────────────┬──────────────────────────────┤
│                          │  [Start Camera ▼] [Source]   │
│   14 x 4 Cutting Grid    │  [Define Grid] [Clear Grid]  │
│   (clickable cells)      │  [Cut Detected Fruit]        │
│                          │                              │
│  Joint States:           │   Live Camera Feed           │
│  [pan][lift][elbow]      │   (with grid overlay)        │
│  [w1] [w2]  [w3]         │                              │
│                          │  Detection info panel        │
├──────────────────────────┴──────────────────────────────┤
│  [▶ Move to Selected] [⬡ Trace Grid] [✕ Clear]          │
│  [⚠ E-STOP (SPACE)]   [↺ Reset (Home)]                  │
├─────────────────────────────────────────────────────────┤
│  🛡 Safety banner (standby / active / HAND IN ZONE)     │
├─────────────────────────────────────────────────────────┤
│  Status bar                                             │
│  Log output                                             │
└─────────────────────────────────────────────────────────┘
```

### Operator Workflow

**Manual (Operator-Guided) Mode:**
1. Click individual grid cells on the 14 x 4 grid to queue them (cells highlight when selected).
2. Press **▶ Move to Selected** to begin the cut sequence. The robot visits each queued cell left-to-right.

**Autonomous (Camera-Driven) Mode:**
1. Press **▶ Start Camera** and select a source.
2. Press **✛ Define Grid** and click four corners on the camera image.
3. Position fruit on the cutting board. Detected red fruit appears annotated on the camera feed.
4. Press **✂ Cut Detected Fruit** to execute cuts at all detected fruit centroids (first cut + 90° cross-cut per fruit).

**Emergency Stop:**
- Press the red **⚠ E-STOP** button in the GUI, or press **Spacebar** at any time.
- The active trajectory goal is cancelled immediately via `cancel_goal_async()`, a `stop` command is sent to the UR Dashboard Server, and new movement is blocked for a 2-second cooldown.
- After the cooldown, press **↺ Reset (Home)** to return to the safe upright pose before resuming.

---

## Topics, Services, and Actions

The GUI subsystem coordinates the following interfaces:

| Interface | Used By | Purpose |
|-----------|---------|---------|
| `/joint_states` (subscribe) | `JointStateNode` | Display live joint angles |
| `/scaled_joint_trajectory_controller/follow_joint_trajectory` (action client) | `MoverNode` | Send cut trajectories |
| `/camera/image_raw/compressed` (publish) | `CameraBridgeNode` | Forward camera frames to `safety_node` |
| `/safety/zone` (publish) | `CameraBridgeNode` | Publish locked grid polygon `[x0,y0,x1,y1,x2,y2,x3,y3]` to `safety_node` |
| `/safety/hand_detected` (subscribe) | `CameraBridgeNode` | Receive hand-in-zone events from `safety_node` |
| `/controller_manager/switch_controller` (service, Step 2) | Startup GUI | Activate scaled controller |
| `/planning_scene` (published by `planning_scene.py`) | MoveIt | Collision avoidance in RViz |

---

## Running the GUI Independently

The Main Operator GUI can be started independently (outside the Startup GUI) once Steps 1–4 are running:

```bash
ros2 run fruitninja real_gui_points --robot-ip 192.168.0.194
```

The Startup GUI can also be run without a robot to inspect the log output of each step:

```bash
ros2 run fruitninja startup_gui
```

---

## Known Limitations and Assumptions

- Both GUIs require a **live ROS 2 environment** with the UR driver and MoveIt already running. Launching the Main GUI before the driver is connected will result in a `/joint_states` topic with no messages and trajectory actions that time out.
- The GUI uses **QProcess** to launch ROS processes. On some Ubuntu configurations, environment variables (e.g. `ROS_DOMAIN_ID`) may not propagate correctly. If processes fail to find ROS topics, check that the environment is sourced correctly in the terminal before launching `startup_gui`.
- Only one camera source can be active at a time. Switching sources requires stopping and restarting the camera.
- The grid definition (four corner points) is stored in memory and is **lost when the GUI is closed**. It must be redefined each session.
- If the robot is disconnected mid-sequence (e.g. E-STOP on the physical pendant), the action client in `MoverNode` will time out and log an error. The queue is preserved; the operator can re-home the robot and press **Execute Cut** to resume from the next cell.
