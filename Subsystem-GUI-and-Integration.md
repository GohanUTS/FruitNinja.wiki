# Subsystem: GUI and Integration

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Startup GUI order changed so controller switching is `Step 2`, MoveIt is `Step 3`, Planning Scene is `Step 4`, Main GUI is `Step 5`, and Safety Node is `Step 6`.
- Startup processes now launch in their own process groups via `setsid`, so Stop/Stop All can terminate ROS launch children instead of only stopping the wrapper shell.
- The Main GUI now bridges safety topics: it publishes `/camera/image_raw/compressed`, publishes or clears `/safety/zone`, and listens to `/safety/hand_detected`.
- When the safety interlock fires, the GUI cancels the active trajectory, pauses the UR Dashboard, blocks new motion, and can resume the interrupted sequence after the zone has been clear for two frames.
- `Cut Detected Fruit` now uses the fruit centroid target and runs a two-pass cut: normal cut plus a wrist-rotated cross-cut.

---

## Purpose

The GUI and integration subsystem ties together the robot movement and camera subsystems into a cohesive operator interface. It consists of two PyQt5 applications: the **Startup GUI** (`startup_gui.py`), which manages the ROS 2 process lifecycle, and the **Main Operator GUI** (`real_gui_points.py`), which provides grid cell selection, camera display, and cut execution controls.

---

## Key Files

| File | Role |
|------|------|
| `fruitninja/startup_gui.py` | Step-by-step launcher — starts each ROS process as an embedded `QProcess` with live log output |
| `fruitninja/real_gui_points.py` | Main operator GUI — grid selection, camera feed, joint state display, cut execution |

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
| `MoverNode` | ROS 2 node (thread) | Sends timed joint trajectories to `/scaled_joint_trajectory_controller/follow_joint_trajectory` |
| `CameraWorker` | QThread | Captures camera frames, runs colour detection, emits annotated frames to the GUI |
| `MainWindow` | QMainWindow | Renders the grid, camera panel, and all operator controls |

### GUI Layout

```
┌─────────────────────────────────────────────────────────┐
│  FruitNinja Operator Interface                          │
├──────────────────────────┬──────────────────────────────┤
│                          │                              │
│   14 x 4 Cutting Grid    │   Live Camera Feed           │
│   (clickable cells)      │   (with grid overlay)        │
│                          │                              │
├──────────────────────────┴──────────────────────────────┤
│  Joint States: [pan] [lift] [elbow] [w1] [w2] [w3]      │
├─────────────────────────────────────────────────────────┤
│  [Start Camera] [Define Grid] [Cut Detected Fruit]      │
│  [Execute Cut]  [Clear Queue]  [E-STOP]                 │
└─────────────────────────────────────────────────────────┘
```

### Operator Workflow

**Manual (Operator-Guided) Mode:**
1. Click individual grid cells on the 14 x 4 grid to queue them (cells highlight when selected).
2. Press **Execute Cut** to begin the cut sequence. The robot visits each queued cell in order.

**Autonomous (Camera-Driven) Mode:**
1. Press **Start Camera** and select a source.
2. Press **Define Grid** and click four corners on the camera image.
3. Position fruit on the cutting board. Detected red fruit appears highlighted on the camera feed.
4. Press **Cut Detected Fruit** to send all detected cells to the cut queue and execute immediately.

**Emergency Stop:**
- Press the **E-STOP** button in the GUI, or press **Spacebar** at any time.
- The robot completes its current waypoint and then stops.
- No further queued cells are executed until the queue is cleared and execution is restarted.

---

## Topics, Services, and Actions

The GUI subsystem coordinates the following interfaces:

| Interface | Used By | Purpose |
|-----------|---------|---------|
| `/joint_states` (subscribe) | `JointStateNode` | Display live joint angles |
| `/scaled_joint_trajectory_controller/follow_joint_trajectory` (action client) | `MoverNode` | Send cut trajectories |
| `/controller_manager/switch_controller` (service, Step 5) | Startup GUI | Activate scaled controller |
| `/planning_scene` (published by `planning_scene.py`) | MoveIt | Collision avoidance in RViz |

---

## Running the GUI Independently

The Main Operator GUI can be started independently (outside the Startup GUI) once Steps 1-3 are running:

```bash
ros2 run fruitninja real_gui_points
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
