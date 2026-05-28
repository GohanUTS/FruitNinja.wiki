# Troubleshooting

## Update — 28 May 2026

Changes since the `948d5b0` update:

- If motion fails with `No action server at /scaled_joint_trajectory_controller/follow_joint_trajectory`, confirm the UR Driver (Step 1) is fully connected and the UR pendant External Control program is running.  There is no longer a separate Fix Controller step — if needed, activate the controller manually (see below).
- Grid is now **6 × 4 (A–F)**; cell names in error messages and logs will reflect A–F columns.

## Update — 13 May 2026

Added from the `948d5b0` update:

- If motion fails with `No action server at /scaled_joint_trajectory_controller/follow_joint_trajectory`, the UR driver may not be fully connected yet.  Check Step 1 and ensure the pendant is in Remote Control mode with External Control running.
- If the safety interlock does nothing, confirm `Step 5 — Main GUI` and `Step 6 — Safety Node` are both running, then lock the camera grid. Check:
  ```bash
  ros2 topic echo /safety/zone --once
  ros2 topic hz /camera/image_raw/compressed
  ros2 topic echo /safety/hand_detected
  ```
- If the robot pauses repeatedly after the grid changes, clear and redefine the grid. The GUI now publishes an empty `/safety/zone` when the grid is cleared, and `safety_node` ignores stale zones after `1.0 s`.
- If fruit detection sees skin or background red patches, use the current high-saturation HSV gates in `real_gui_points.py`: red ranges start at `S = 170`, with minimum area `400 px` and solidity `0.70`.
- If Stop in the Startup GUI leaves child ROS processes running, make sure the updated launcher is being used. New steps run under `setsid` so process-group termination can stop launch children.

---

This page covers common problems and how to fix them.

---

## Robot Connection

### Robot not connecting (Step 1 hangs)

**Symptom:** The UR driver log does not show `"Robot connected to reverse interface. Ready to receive control commands."` and instead times out.

**Checklist:**
1. Verify the Ethernet cable is plugged in to both the laptop and the UR controller.
2. Confirm the laptop IP is set correctly:
   ```bash
   ip addr show enp4s0
   # Should show 192.168.0.101/24
   ```
3. Ping the robot:
   ```bash
   ping 192.168.0.194
   ```
4. On the UR teach pendant, ensure the **External Control** URCap program is loaded and in the **Remote Control** mode.
5. Check that the robot IP in the Startup GUI matches the actual controller IP.

---

### "Controller not found" / trajectories silently ignored

**Symptom:** The arm does not move when Execute Cut is pressed; no error appears.

**Fix:** Confirm the UR Driver (Step 1) is connected and the UR pendant External Control program is running.  If the controller is still not active, activate it manually:

```bash
ros2 service call /controller_manager/switch_controller \
  controller_manager_msgs/srv/SwitchController \
  "{activate_controllers: ['scaled_joint_trajectory_controller'], \
    deactivate_controllers: ['joint_trajectory_controller'], strictness: 2}"
```

Verify the controller is active:
```bash
ros2 control list_controllers
# scaled_joint_trajectory_controller  [active]
```

---

### `/joint_states` topic not publishing

**Symptom:** The Joint States panel in the GUI shows zeros or does not update.

**Fix:** Confirm Step 1 (UR Driver) is fully connected. Then check:
```bash
ros2 topic hz /joint_states
# Should show ~500 Hz
```

If the topic is not publishing, restart Step 1.

---

## MoveIt / Planning Scene

### RViz opens but robot model is grey or missing

**Symptom:** RViz shows an empty scene or a grey robot model after Step 2.

**Fix:**
1. Ensure the URDF description is built correctly:
   ```bash
   colcon build --packages-select fruitninja
   source install/setup.bash
   ```
2. Restart Step 2.

---

### Collision objects not visible in RViz

**Symptom:** The workcell walls and trolley do not appear as collision objects in RViz.

**Fix:** Re-run Step 3 (Planning Scene):
```bash
ros2 run fruitninja planning_scene
```

The node publishes once on startup. If MoveIt was not fully ready when it ran, the scene will be empty.

---

## Camera

### Camera feed does not start

**Symptom:** Pressing **Start Camera** shows a black screen or the GUI freezes.

**Checklist:**
1. For webcam: confirm no other application is using the camera.
2. For RealSense: confirm the cable is USB 3.0 and the device is visible:
   ```bash
   lsusb | grep Intel
   # Should show: Bus ... Device ...: ID 8086:0b3a Intel Corp. ...
   ```
3. Test the RealSense SDK independently:
   ```bash
   python3 -c "import pyrealsense2 as rs; p = rs.pipeline(); p.start(); print('OK'); p.stop()"
   ```
4. If `pyrealsense2` is not installed, the RealSense option will not appear. Install it:
   ```bash
   pip install pyrealsense2
   ```

---

### Fruit not detected (no highlights on camera feed)

**Symptom:** Red fruit is visible on the camera but no cells are highlighted.

**Fix:**
1. Ensure the grid has been defined (press **Define Grid** and click four corners).
2. Check the lighting. HSV detection is sensitive to colour temperature. If the environment has strong coloured lighting, the thresholds may need adjustment in `colour_detection.py`:
   ```python
   # Adjust these values for your lighting conditions
   H_LOW_1, H_HIGH_1 = 0, 10
   H_LOW_2, H_HIGH_2 = 170, 180
   S_MIN = 100
   V_MIN = 80
   ```
3. Ensure the fruit is fully within the defined grid area. Objects outside the grid boundary are ignored.

---

### Grid overlay is misaligned with the cutting board

**Symptom:** The camera grid does not line up with the physical cutting board.

**Fix:** Re-define the grid:
1. Press **Define Grid**.
2. Click the four corners of the physical cutting board as seen in the camera image.
3. The grid will be redrawn to fit the new corner positions.

---

## Build Issues

### `colcon build` fails with missing dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-select fruitninja
```

If `rosdep` cannot find a package, check that the ROS 2 Humble apt repository is correctly configured and run `rosdep update`.

---

### `ros2 run fruitninja startup_gui` — "No executable found"

**Fix:** The package has not been built or sourced:
```bash
cd ~/ros2_ws
colcon build --packages-select fruitninja
source install/setup.bash
```

---

## Simulator (URSim)

### URSim Docker container does not start

**Fix:**
1. Confirm Docker is running:
   ```bash
   sudo systemctl status docker
   ```
2. Confirm your user is in the Docker group (requires logout/login after adding):
   ```bash
   groups | grep docker
   ```
3. Pull the image manually:
   ```bash
   docker pull universalrobots/ursim_e-series
   ```

---

### Polyscope shows "STOPPED" and will not connect

**Fix:**
1. In the Polyscope browser interface, navigate to **Program** and load the **External Control** program.
2. Press **Play**. The program must be running for the UR driver to establish the reverse interface.
3. Confirm the External Control URCap is configured with host IP `192.168.56.1` (the VirtualBox host) and port `50002`.

---

## Frequently Asked Questions

**Q: Can I use a colour other than red for fruit detection?**
A: Yes. Modify the HSV thresholds in `colour_detection.py` to match the target colour. Refer to an HSV colour chart to find appropriate hue, saturation, and value ranges for your fruit.

**Q: Can I add more rows or columns to the grid?**
A: The grid dimensions (6 columns, 4 rows) are hardcoded in `grid_mover.py` and the camera overlay. Changing the grid size requires updating both files and recalibrating all joint poses.

**Q: The robot moved to a wrong position. How do I recalibrate a cell?**
A: Manually jog the robot to the correct position using the teach pendant, record the joint angles (in degrees), and update the corresponding entry in `grid_mover.py`.

**Q: How do I reset the cut queue without executing?**
A: Press **Clear Queue** in the Main GUI. All highlighted cells will be deselected and the queue will be emptied without triggering any motion.

**Q: Can I run the GUI on a different machine from the robot?**
A: Yes, provided both machines share the same ROS 2 domain and network. Set `ROS_DOMAIN_ID` to the same value on both machines and ensure the laptop running the GUI can reach the robot controller IP.
