# Installation

## Update — 28 May 2026

Changes since the `948d5b0` update:

- After building, the launcher has **4 steps**: Step 1 — UR Driver, Step 2 — MoveIt, Step 3 — Planning Scene, Step 4 — Main GUI.  The Fix Controller and Safety Node steps have been removed.
- Two new entry points are available after rebuild: `home_screen` and `robot_camera_viewer`.
- Grid is now **6 × 4 (A–F)**; no installation change required — the calibration is loaded from `~/.fruitninja/` at runtime.

```bash
cd ~/ros2_ws
colcon build --packages-select fruitninja
source install/setup.bash
```

## Update — 13 May 2026

Added from the `948d5b0` update:

- Install `mediapipe` as part of the Python setup because both `real_gui_points.py` and `safety_node.py` use MediaPipe Hands for the cutting-zone interlock.
- The safety node talks to the UR Dashboard Server on port `29999`; make sure the laptop can reach the robot IP before relying on dashboard pause/resume.
- Rebuild and source the workspace after pulling the update so the new `safety_node` launch entry and updated GUI executables are available.

```bash
cd ~/ros2_ws
colcon build --packages-select fruitninja
source install/setup.bash
pip install mediapipe
```

---

This page walks through both the hardware build and the software install from a clean Ubuntu 22.04 machine.

---

## Hardware Setup

The assembled cell looks like this — UR3e on the trolley, cutting board with tile inserts, dividers underneath for offcuts, and acrylic guards on either side:

![FruitNinja workcell — front view](images/setup_workcell_front.jpg)

### 1. Mount the End-Effector

Bolt the 3D-printed cutter mount onto the UR3e tool flange and snug the M-screw on the wrist 3 collar. Make sure the blade is locked into the mount and the arm is powered off while you do this.

![UR3e end-effector with cutter mount](images/setup_end_effector.jpg)

### 2. Position the Cutting Board

Slide the cutting board into the trolley frame, centred in front of the arm base, so the working surface is roughly 73 cm wide by 22 cm deep. The tile inserts should sit flush — if they're proud, the wrist 3 won't sweep cleanly across the board.

### 3. Mount the RealSense Camera

Put the Intel RealSense D435i on a tripod next to the trolley, framed so it sees all four corners of the cutting board. Plug it into the laptop using a USB 3.0 cable (USB 2 cables work, but the SDK will refuse the 30 FPS stream).

![Intel RealSense D435i mounted on tripod, aimed at the cutting cell](images/setup_realsense_mount.jpg)

### 4. Network

Connect the laptop to the UR3e robot controller via Ethernet. Configure the laptop's Ethernet interface:

```bash
sudo ip addr add 192.168.0.101/24 dev enp4s0
sudo ip link set enp4s0 up
```

Verify connectivity:

```bash
ping 192.168.0.194
```

---

## Software Installation

### Step 1: Install ROS 2 Humble

Follow the official ROS 2 Humble installation guide for Ubuntu 22.04:

```bash
# Set locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Add ROS 2 apt repository
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Install ROS 2 Humble
sudo apt update
sudo apt install ros-humble-desktop
```

### Step 2: Install MoveIt 2 and UR Driver

```bash
sudo apt install ros-humble-moveit ros-humble-ur
```

### Step 3: Install Python Dependencies

```bash
sudo apt install python3-pyqt5 python3-opencv python3-numpy
pip install pyrealsense2
pip install mediapipe
```

For reference, the full set of system + pip commands used in this project:

![Python library install reference](images/install_python_libs.png)

### Step 4: Create a ROS 2 Workspace and Clone the Repository

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/GohanUTS/FruitNinja.git
```

### Step 5: Install ROS Dependencies

```bash
cd ~/ros2_ws
rosdep init   # Only needed once per machine
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

### Step 6: Build the Package

```bash
cd ~/ros2_ws
colcon build --packages-select fruitninja
source install/setup.bash
```

Add the source command to your shell profile so it applies to all new terminals:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

### Step 7: Verify the Build

```bash
ros2 pkg list | grep fruitninja
# Expected output: fruitninja
```

Once built, each `ros2 run fruitninja <name>` target is wired up in `setup.py`:

![setup.py entry points](images/setup_entrypoints.png)

Repository layout — handy for orienting yourself after the first build:

![FruitNinja package file map](images/package_filemap.png)

---

## URSim Installation (Simulator Only)

If you do not have access to the physical UR3e, install the URSim Docker container:

```bash
# Install Docker
sudo apt install docker.io
sudo systemctl start docker
sudo usermod -aG docker $USER
# Log out and back in for group change to take effect

# Pull the URSim image (handled automatically by ur_client_library)
ros2 run ur_client_library start_ursim.sh -m ur3e
```

The virtual teach pendant is then accessible at:

```
http://192.168.56.101:6080/vnc.html
```

---

## Post-Installation Check

Run the following to confirm all key components are available:

```bash
# ROS 2 environment
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash

# Check FruitNinja nodes are available
ros2 run fruitninja --help 2>&1 | head -5

# Check RealSense camera is detected (if connected)
python3 -c "import pyrealsense2 as rs; print('RealSense SDK OK')"

# Check PyQt5
python3 -c "from PyQt5 import QtWidgets; print('PyQt5 OK')"

# Check OpenCV
python3 -c "import cv2; print('OpenCV', cv2.__version__)"
```
