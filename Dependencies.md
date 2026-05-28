# Dependencies

## Update — 28 May 2026

Changes since the `948d5b0` update:

- New ROS entry points: `home_screen` and `robot_camera_viewer` (no new pip dependencies).
- `grid_mover.py` now uses `control_msgs/FollowJointTrajectory` directly instead of `moveit_msgs/MoveGroup`; `moveit_msgs` is still needed by `real_gui_points.py` for optional IK/FK service calls.
- Startup reduced to **4 steps** — no new packages required.

## Update — 13 May 2026

Added from today's `948d5b0` update:

- New required Python package for the safety interlock: `mediapipe`.
- New ROS safety interfaces:
  - `/camera/image_raw/compressed` — GUI publishes JPEG frames for the safety node.
  - `/safety/zone` — GUI publishes the locked 4-corner cutting zone, or an empty message to clear it.
  - `/safety/hand_detected` — safety node reports whether a hand is inside the active zone.
  - `/scaled_joint_trajectory_controller/follow_joint_trajectory/_action/cancel_goal` — safety node cancels active trajectory goals.
- The UR Dashboard Server on port `29999` is used for pause/resume/stop commands. Trajectory cancellation still works even if dashboard TCP is unavailable.
- `OpenCV`, `NumPy`, `PyQt5`, and `MediaPipe` are now part of the normal operator workflow, not just optional camera tooling.

---

This page lists all hardware and software requirements needed to run FruitNinja.

---

## Hardware

### Bill of Materials

| Component | Model | Notes |
|-----------|-------|-------|
| Robot Arm | Universal Robots UR3e | 6-DOF collaborative arm |
| Depth Camera | Intel RealSense D435i | RGB-D, used for fruit detection |
| Cutting Board | Custom workcell surface | 73 cm x 22 cm working area |
| Laptop / PC | Ubuntu 22.04 workstation | Ethernet connection to robot |
| Ethernet Cable | Cat 5e or better | Connects laptop to robot controller |
| Knife End-Effector | Custom blade attachment | Mounted to UR3e tool flange |

### Network Configuration

| Device | IP Address | Interface |
|--------|-----------|-----------|
| UR3e Robot Controller | `192.168.0.194` | Ethernet |
| Laptop (robot network) | `192.168.0.101` | `enp4s0` |
| URSim (simulator) | `192.168.56.101` | VirtualBox host-only |

### Computing Specifications

- **OS**: Ubuntu 22.04 LTS (Jammy Jellyfish)
- **RAM**: 8 GB minimum, 16 GB recommended
- **CPU**: x86-64, 4+ cores recommended
- **GPU**: Optional — required only for YOLOv8 training; not needed for standard operation
- **USB**: USB 3.0 port required for RealSense D435i

---

## Software

### Core ROS Stack

| Package | Version | Install Method |
|---------|---------|---------------|
| ROS 2 | Humble Hawksbill | APT |
| MoveIt 2 | `ros-humble-moveit` | APT |
| UR ROS 2 Driver | `ros-humble-ur` | APT |

### Python Libraries   (ADD EXACT VERSION)

| Library | Purpose | Install |
|---------|---------|---------|
| PyQt5 | GUI framework | `apt install python3-pyqt5` |
| OpenCV | Camera and colour detection | `apt install python3-opencv` |
| NumPy | Numerical operations | `pip install numpy` |
| pyrealsense2 | RealSense D435i SDK | `pip install pyrealsense2` (optional) |
| MediaPipe | Hand detection (safety interlock) | `pip install mediapipe` |

**Install reference** — exact commands used to set up the Python side:

![Python library install reference](images/install_python_libs.png)

### Optional: AI Vision Pipeline

Only required if using the YOLOv8 fruit detection node (Step 6 in the Startup GUI).

```bash
pip install ultralytics torch torchvision opencv-python pyrealsense2 numpy
```

### Optional: RL Trajectory Planner

Only required if training or deploying the reinforcement learning motion planner.

```bash
pip install mujoco gymnasium stable-baselines3 torch numpy scipy tensorboard
```

### URSim (Simulator Only)

Docker is required to run the UR simulator:

```bash
# Install Docker
sudo apt install docker.io
sudo systemctl start docker
sudo usermod -aG docker $USER
```

---

## ROS Topics and Services Reference

| Topic / Service / Action | Type | Direction | Used By |
|--------------------------|------|-----------|---------|
| `/joint_states` | `sensor_msgs/JointState` | Subscribe | `JointStateNode` — live angle display |
| `/scaled_joint_trajectory_controller/follow_joint_trajectory` | Action | Client | `MoverNode` — sends timed joint trajectories |
| `/planning_scene` | `moveit_msgs/PlanningScene` | Publish | `planning_scene.py` — workcell collision objects |
| `/controller_manager/switch_controller` | Service | Call | Step 5 — activates scaled controller |
