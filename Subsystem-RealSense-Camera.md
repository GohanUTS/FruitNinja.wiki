# Subsystem: RealSense Camera

## Update — 28 May 2026

Changes since the `948d5b0` update:

- Grid is now **6 × 4 (A–F)**; camera overlay, cell detection, and all grid references updated accordingly.
- Startup sequence reduced to 4 steps — no separate Fix Controller or Safety Node step.  The safety node auto-starts with the Main GUI.
- `grid_mover` `grid_uv_to_rotvec_rad` added as a new export used by the camera cut path.

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Fruit detection is now masked to the locked 4-corner grid, so faces, hands, walls, and anything outside the cutting board are ignored before contour detection.
- Red HSV thresholds were tightened to high saturation (`S >= 170`) to reject skin-coloured false positives. Small or wispy blobs are filtered with `MIN_AREA_PX = 400` and `MIN_SOLIDITY = 0.70`.
- Detected fruit now stores fractional grid coordinates (`grid_xy`), frame centroid, covered cells, contour area, and shape angle. The cut target can therefore use the fruit centroid, not just the origin cell.
- The GUI publishes JPEG camera frames at quality `60` every second frame to `safety_node` from **all camera sources** as soon as the camera starts — the safety node no longer waits for the grid to be defined before receiving frames. The locked zone is published immediately on grid lock and refreshed every 15 frames.
- Hand detection now trips only when the palm centre is inside the grid or enough palm/hand landmarks are inside the zone, reducing fingertip-only false triggers.

---

## Purpose

The camera subsystem grabs frames from the RealSense D435i (or any USB camera), warps a 6 × 4 grid onto the image so it matches the cutting board, finds red fruit inside that grid, and converts the pixel positions into the grid cell names the robot already knows how to move to.

---

## Key Files

| File | Role |
|------|------|
| `fruitninja/real_gui_points.py` | Contains `CameraWorker` — frame capture, grid overlay, colour detection |
| `OpenCV/colour_detection.py` | Standalone OpenCV HSV colour detection utility and grid overlay |

## Python Libraries Used

Camera capture (`pyrealsense2`, OpenCV `VideoCapture`), HSV detection
(`cv2.inRange`), and the safety bridge (`std_msgs.Float32MultiArray`,
`sensor_msgs.CompressedImage`) all live inside
[`fruitninja/real_gui_points.py`](https://github.com/GohanUTS/FruitNinja/blob/main/fruitninja/real_gui_points.py).
Imports — the camera-side bits highlighted near the bottom:

![real_gui_points.py imports](images/imports_real_gui_points.png)

The standalone OpenCV utility uses just OpenCV + NumPy:

![colour_detection.py imports](images/imports_colour_detection.png)

---

## Inputs and Outputs

| I/O | Description |
|-----|-------------|
| **Input** | Live video frames from RealSense D435i, webcam, fisheye camera, or Osmo DJI Pocket 3 |
| **Output** | Annotated camera image displayed in the GUI |
| **Output** | List of detected grid cells (`origin_cell` and `covered_cells`) passed to the cut queue |

---

## ROS Topic Flow and Main GUI Connection

The RealSense camera feed is not opened by a standalone ROS camera driver. The **Main Operator GUI** (`fruitninja/real_gui_points.py`) owns the selected camera source, reads frames, displays them, and then bridges the safety-relevant data onto ROS topics.

### Where the camera frames come from

| Stage | Code location | What happens |
|-------|---------------|--------------|
| Camera selection | `MainWindow._toggle_camera()` | The operator presses **Start Camera** and the GUI reads the selected dropdown value. |
| Frame capture | `CameraWorker.start()` -> `CameraWorker._run()` | A background thread starts so frame capture does not freeze the PyQt GUI. |
| RealSense source | `CameraWorker._run_realsense()` | Opens `pyrealsense2`, starts the colour stream at `640 x 480 @ 30 FPS`, and emits each colour frame. |
| USB camera sources | `CameraWorker._run_v4l2()` | Opens OpenCV `VideoCapture` using `/dev/video0`, `/dev/video2`, or `/dev/video3` depending on the source. |
| GUI update | `MainWindow._update_camera_frame()` | Receives the raw BGR frame, runs grid/fruit/safety checks, draws overlays, and updates the camera panel. |

Internally, frames move through PyQt signals first:

```text
CameraWorker.frame_ready
  -> MainWindow._cam_sig
  -> MainWindow._update_camera_frame(frame)
  -> QImage/QPixmap on the camera label
```

### Topics published by the Main GUI

These topics are created by `CameraBridgeNode` inside `real_gui_points.py`.

| Topic | Type | Published by | Pulled by | Purpose |
|-------|------|--------------|-----------|---------|
| `/camera/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | Main GUI `CameraBridgeNode.publish_frame()` | `safety_node.py` | JPEG-compressed copy of the current GUI camera frame for out-of-process hand detection. |
| `/safety/zone` | `std_msgs/msg/Float32MultiArray` | Main GUI `CameraBridgeNode.publish_zone()` / `clear_zone()` | `safety_node.py` | Cutting-zone polygon from the four locked grid corners. Data order is `[TL.x, TL.y, TR.x, TR.y, BR.x, BR.y, BL.x, BL.y]`. An empty array clears the zone. |

The GUI sends camera frames at JPEG quality `60` to reduce bandwidth. The locked grid zone is published immediately when the fourth grid point is clicked, and is refreshed while the grid remains active so the safety node does not keep using stale coordinates.

### Camera compression

The Main GUI publishes the camera stream as `sensor_msgs/msg/CompressedImage`, not as a raw `Image`. In `CameraBridgeNode.publish_frame()`, the current OpenCV BGR frame is converted to JPEG bytes with `cv2.imencode('.jpg', frame, [cv2.IMWRITE_JPEG_QUALITY, 60])`. The message is stamped, marked as `format = 'jpeg'`, filled with `buf.tobytes()`, and published on `/camera/image_raw/compressed`.

`safety_node.py` subscribes to that compressed topic. In `SafetyNode._on_image()`, it converts `msg.data` back into a NumPy byte array with `np.frombuffer(...)`, then reconstructs the OpenCV frame using `cv2.imdecode(..., cv2.IMREAD_COLOR)`. This keeps the ROS topic lighter while still giving MediaPipe a normal BGR image to process.

### Current compression update

The latest compression path also normalises the frame size before publishing. The camera starts as a raw OpenCV BGR image from RealSense or USB camera capture. Before it is published to ROS, `CameraBridgeNode.publish_frame()` checks the frame size and resizes it to `640 x 480` using `cv2.resize(..., interpolation=cv2.INTER_AREA)` if needed. This keeps the safety image size consistent no matter which camera source is selected.

After resizing, the GUI compresses the frame with `SAFETY_JPEG_QUALITY = 60` and publishes it as `/camera/image_raw/compressed`. This topic is only the safety-node copy of the camera frame; the GUI still displays the normal live frame locally with its grid and detection overlays.

In the current GUI code, compressed frames are sent every second frame after the 4-corner grid has been locked. This is because the safety interlock needs both the image and the `/safety/zone` polygon before hand-in-zone detection is meaningful.

On the safety side, the default mode is topic mode (`--camera-index -1`). In that mode, `SafetyNode._on_compressed_image()` subscribes to `/camera/image_raw/compressed`, rebuilds the image with `cv2.imdecode(...)`, then passes it through the same `640 x 480` resize helper before MediaPipe runs. If the safety node is started with `--camera-index 0`, `1`, `2`, or `3`, it opens the camera directly instead of subscribing to the compressed topic, but it still resizes frames to the same safety size before detection.

Note: older notes may refer to this decode callback as `_on_image()`. In the current code, the compressed-topic callback is named `_on_compressed_image()`.

```text
Raw camera frame
  -> GUI receives BGR numpy frame
  -> resize to 640 x 480 for safety publishing
  -> JPEG encode at quality 60
  -> publish /camera/image_raw/compressed
  -> safety_node decodes JPEG back to BGR
  -> MediaPipe hand detection runs on the safety-sized frame
```

### Topics pulled by the safety node

The standalone safety node (`fruitninja/safety_node.py`) subscribes to the GUI-published camera and zone topics. Its Python imports show the full set of libraries it depends on:

![safety_node.py imports](images/imports_safety_node.png)

Class skeleton and ROS parameters:

![SafetyNode class skeleton](images/classes_safety_node.png)


| Topic | Type | Callback | What the safety node does |
|-------|------|----------|---------------------------|
| `/camera/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `SafetyNode._on_image()` | Decodes the JPEG frame with OpenCV and runs MediaPipe Hands. |
| `/safety/zone` | `std_msgs/msg/Float32MultiArray` | `SafetyNode._on_zone()` | Stores the latest 4-corner cutting-zone polygon. If the array is empty, the zone is cleared. |

The safety node only treats a hand as dangerous when the hand is inside the current cutting-zone polygon. If the GUI stops publishing a fresh zone for longer than `zone_timeout_s`, the safety node clears its local zone and waits for another locked grid update.

### How the safety result reconnects to the Main GUI

The safety node publishes its final hand-in-zone state back to the Main GUI:

| Topic | Type | Published by | Pulled by | Purpose |
|-------|------|--------------|-----------|---------|
| `/safety/hand_detected` | `std_msgs/msg/Bool` | `safety_node.py` | Main GUI `CameraBridgeNode` | `true` means a hand is inside the cutting zone; `false` means the zone is clear again. |

The callback path back into the GUI is:

```text
safety_node publishes /safety/hand_detected
  -> CameraBridgeNode subscription in real_gui_points.py
  -> MainWindow._on_safety_node_detection(msg)
  -> Qt signal MainWindow._safety_sig
  -> MainWindow._handle_safety_node_detection(hand_detected)
  -> MainWindow._on_hand_detected(source='safety node')
```

When `hand_detected == true`, the Main GUI:

1. Cancels the active `MoverNode` trajectory.
2. Sends `pause` to the UR Dashboard Server if connected.
3. Sets `_safety_paused = True` so new motion commands are blocked.
4. Updates the safety banner in the Main GUI to show that the robot is paused.
5. Logs `SAFETY INTERLOCK: hand detected by safety node`.

When the safety node sends `false`, the Main GUI waits for the configured clear-frame count before calling `_on_zone_clear()`. That clears the pause flag, resumes the UR Dashboard with `play`, and resumes an interrupted cut sequence if one was saved.

### Local GUI safety path

The Main GUI also runs MediaPipe locally on the displayed camera feed. This local path does not need ROS topics:

```text
MainWindow._update_camera_frame(frame)
  -> MainWindow._check_hand_in_zone(frame)
  -> MainWindow._on_hand_detected(source='local camera')
```

This means the operator gets immediate visual feedback in the camera panel, while `safety_node` provides a redundant ROS-based backup path using the same camera stream and grid polygon.

### Quick topic checks

Use these commands after the Main GUI camera is running:

```bash
ros2 topic list | grep -E 'camera|safety'
ros2 topic info /camera/image_raw/compressed
ros2 topic info /safety/zone
ros2 topic info /safety/hand_detected
ros2 topic echo /safety/zone --once
ros2 topic echo /safety/hand_detected
```

Expected result:

- `/camera/image_raw/compressed` has the Main GUI as publisher and `safety_node` as subscriber.
- `/safety/zone` has the Main GUI as publisher and `safety_node` as subscriber.
- `/safety/hand_detected` has `safety_node` as publisher and the Main GUI as subscriber.

---

## Running and Full Assembly Workflow

The camera subsystem is normally run as part of the full FruitNinja stack from `startup_gui.py`. The Startup GUI assembles the robot, planner, camera GUI, and safety node in the correct order.

### Recommended full-system startup

From a sourced ROS 2 workspace:

```bash
cd ~/ros2_ws
colcon build --packages-select fruitninja --symlink-install
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run fruitninja startup_gui
```

If you are using URSim instead of the physical UR3e, press **Switch to Sim** in the Startup GUI first. This adds Step 0 for the simulator and locks the robot IP to `192.168.56.101`.

Then run the Startup GUI rows in order:

| Step | Process | Command run by `startup_gui.py` | Why it is needed |
|------|---------|----------------------------------|------------------|
| Step 1 | UR Driver | `ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=ROBOT_IP launch_rviz:=false` | Connects ROS 2 to the physical/sim UR3e and starts `/joint_states`. |
| Step 2 | MoveIt | `ros2 launch ur_moveit_config ur_moveit.launch.py ...` | Starts planning and RViz using the FruitNinja URDF/workcell. |
| Step 3 | Planning Scene | `ros2 run fruitninja planning_scene` | Publishes the table/workcell collision objects. |
| Step 4 | Main GUI | `ros2 run fruitninja real_gui_points --robot-ip ROBOT_IP` | Opens the operator GUI, owns the camera feed, detects fruit, publishes the camera/safety topics. The safety node auto-starts alongside via `fruitninja.launch.py`. |

After Step 5 opens:

1. Select the camera source from the dropdown.
2. Press **Start Camera**.
3. Press **Define Grid**.
4. Click the four cutting-board corners on the camera view.
5. Confirm that the grid is locked and the safety banner changes to active.
6. Press **Cut Detected Fruit** once red fruit is detected in the grid.

### Camera and safety only

For testing the RealSense/GUI/safety path without running the full robot stack, use two terminals:

Terminal 1:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run fruitninja real_gui_points --robot-ip 192.168.0.194
```

Terminal 2:

```bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run fruitninja safety_node --robot-ip 192.168.0.194
```

The camera panel, grid overlay, fruit detection, and ROS topic publishing will still work. Robot motion will only work if the UR driver, controller, and MoveIt stack are also running.

### How the assembled camera path works

```text
RealSense / USB camera
  -> CameraWorker captures raw BGR frames
  -> MainWindow displays the annotated frame in the GUI
  -> MainWindow detects fruit inside the locked 14 x 4 grid
  -> CameraBridgeNode publishes camera frames and the locked zone
  -> safety_node subscribes and runs MediaPipe Hands
  -> safety_node publishes /safety/hand_detected
  -> MainWindow receives safety status and pauses/resumes motion
```

### Where publishing happens in code

| Code location | Topic | Message type | What is being published |
|---------------|-------|--------------|-------------------------|
| `CameraBridgeNode.__init__()` in `fruitninja/real_gui_points.py` | `/camera/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | Creates the camera-frame publisher. |
| `CameraBridgeNode.publish_frame()` in `fruitninja/real_gui_points.py` | `/camera/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | JPEG-compressed GUI camera frame. |
| `CameraBridgeNode.__init__()` in `fruitninja/real_gui_points.py` | `/safety/zone` | `std_msgs/msg/Float32MultiArray` | Creates the grid-zone publisher. |
| `CameraBridgeNode.publish_zone()` in `fruitninja/real_gui_points.py` | `/safety/zone` | `std_msgs/msg/Float32MultiArray` | Locked four-corner grid polygon in image pixel coordinates. |
| `CameraBridgeNode.clear_zone()` in `fruitninja/real_gui_points.py` | `/safety/zone` | `std_msgs/msg/Float32MultiArray` | Empty array `[]` to tell `safety_node` the grid is no longer valid. |
| `SafetyNode.__init__()` in `fruitninja/safety_node.py` | `/safety/hand_detected` | `std_msgs/msg/Bool` | Creates the hand-detection publisher. |
| `SafetyNode._on_image()` / `SafetyNode._clear_zone()` in `fruitninja/safety_node.py` | `/safety/hand_detected` | `std_msgs/msg/Bool` | Publishes `true` when a hand is inside the zone and `false` when clear. |

The thing to remember is: the Main GUI owns the camera, not a dedicated ROS camera driver. The RealSense doesn't publish ROS images on its own here — `real_gui_points.py` reads each frame, displays it, then republishes a JPEG copy plus the grid zone so `safety_node` can do its thing.

---

## Camera Sources

The GUI supports four camera sources selectable from a dropdown:

| Source | Notes |
|--------|-------|
| Webcam | Default USB webcam (index 0) |
| RealSense D435i | Intel depth camera via `pyrealsense2` SDK |
| Fisheye | Wide-angle USB camera |
| Osmo DJI Pocket 3 | Action camera over USB |

---

## Grid Definition Workflow

1. Press **Start Camera** in the GUI and select the desired source.
2. Press **Define Grid** and click four corner points on the live image in the following order:
   - Top-Left (TL)
   - Top-Right (TR)
   - Bottom-Right (BR)
   - Bottom-Left (BL)

   > The system auto-sorts the corners, so exact click order is not critical.

3. A **14 x 4 bilinear perspective grid** is drawn on the live feed, warping the grid to match the camera angle.
4. Cell boundaries are computed by bilinear (or Coons-patch) interpolation across the four defined corners.

---

## Colour Detection

Fruit detection uses **OpenCV HSV masking** to isolate red objects.

### HSV Thresholds

Because red wraps around the HSV hue wheel, two ranges are combined:

| Channel | Range 1 | Range 2 |
|---------|---------|---------|
| Hue (H) | 0 – 8 | 172 – 180 |
| Saturation (S) | 170 – 255 | 170 – 255 |
| Value (V) | 90 – 255 | 90 – 255 |

The high saturation floor (≥ 170) is on purpose. Skin, wood, and the lab walls all sit somewhere around S 30–130, so anything that low gets thrown out before contours even run — only properly saturated reds (ripe fruit) make it through.

```python
mask1 = cv2.inRange(hsv, (0,   170, 90), (8,   255, 255))
mask2 = cv2.inRange(hsv, (172, 170, 90), (180, 255, 255))
mask  = cv2.bitwise_or(mask1, mask2)
```

### Detection Logic

For each contour found in the mask:
1. Compute the **centroid** of the contour.
2. Check whether the centroid falls inside any grid cell polygon.
3. If yes, record the cell as the **origin cell**.
4. Compute the bounding box of the contour and find all grid cells it overlaps to determine **covered cells**.
5. Pass the full set of covered cells to the cut queue when **Cut Detected Fruit** is pressed.

---

## Running the Camera Subsystem Independently

The standalone colour detection utility can be run without the robot or ROS:

```bash
cd ~/ros2_ws/src/FruitNinja
python3 OpenCV/colour_detection.py
```

Controls (in the OpenCV window):

| Key | Action |
|-----|--------|
| `S` | Save current frame to disk |
| `Q` | Quit |

To test RealSense connectivity outside of ROS:

```bash
python3 - <<'EOF'
import pyrealsense2 as rs
pipeline = rs.pipeline()
config = rs.config()
config.enable_stream(rs.stream.color, 640, 480, rs.format.bgr8, 30)
pipeline.start(config)
print("RealSense pipeline started successfully")
pipeline.stop()
EOF
```

---

## Configurable Settings

| Parameter | Default | Description |
|-----------|---------|-------------|
| HSV lower red (range 1) | `(0, 170, 90)` | Lower bound for first red hue range |
| HSV upper red (range 1) | `(8, 255, 255)` | Upper bound for first red hue range |
| HSV lower red (range 2) | `(172, 170, 90)` | Lower bound for second red hue range |
| HSV upper red (range 2) | `(180, 255, 255)` | Upper bound for second red hue range |
| Grid columns | 6 | Number of columns (A-F) |
| Grid rows | 4 | Number of rows (1-4) |
| Camera index (webcam) | 0 | OpenCV device index |
| Frame rate | 30 FPS | RealSense pipeline frame rate |

---

## Known Limitations and Assumptions

- Detection is **colour-based only** (HSV masking). Non-red fruit (e.g. green apples, bananas) will not be detected by default. Adjusting the HSV thresholds is required for other fruit colours.
- The grid overlay is a **planar perspective warp**. It assumes the cutting board is flat and the camera does not move after grid definition. If the camera is bumped, the grid must be redefined.
- The `pyrealsense2` library is **optional**. If it is not installed, the RealSense source option is hidden and falls back to webcam.
- Fruit smaller than the minimum contour area threshold will be ignored. Very small pieces of fruit may not be detected.
- Lighting conditions significantly affect HSV detection accuracy. The system was calibrated under lab fluorescent lighting. Direct sunlight or coloured ambient light may require threshold adjustment.
