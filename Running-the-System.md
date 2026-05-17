# Running the System

## Update — 13 May 2026

Added from today's `948d5b0` update:

- Current Startup GUI order is:
  `Step 1 — UR Driver`, `Step 2 — Fix Controller`, `Step 3 — MoveIt`, `Step 4 — Planning Scene`, `Step 5 — Main GUI`, `Step 6 — Safety Node`.
- Run `Step 2 — Fix Controller` after the UR driver is fully connected. The GUI movement code now expects `/scaled_joint_trajectory_controller/follow_joint_trajectory` to be available before sending cuts.
- Start `Step 6 — Safety Node` after the Main GUI. The safety interlock becomes active only after the operator locks the 4-point camera grid.
- The Main GUI republishes the safety zone while the grid is locked and clears the zone when the grid is cleared or redefined. `safety_node` expires stale zones after `1.0 s`.
- E-STOP and hand detection now cancel active trajectory goals, block new movement, and use the UR Dashboard for pause/stop behaviour.

Manual safety-node launch:

```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja safety_node --robot-ip 192.168.0.194
```

---

This page covers how to launch FruitNinja on the real robot and on URSim.

---

## Recommended: Startup GUI

The Startup GUI is the easiest way to launch the system — every ROS 2 process runs as a `QProcess` inside one window, with a live log tab per step. Below is what it looks like running alongside RViz on the lab laptop:

![FruitNinja Startup Launcher running alongside RViz on the lab laptop](images/running_startup_gui.jpg)

```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja startup_gui
```

Run each step **in order**, and wait for the current step to be ready before pressing the next.

### Real Robot Launch Sequence

| Step | Internal Command | Ready When |
|------|-----------------|------------|
| Step 1 — UR Driver | `ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.194 launch_rviz:=false` | Log shows `"Robot connected to reverse interface. Ready to receive control commands."` |
| Step 2 — Fix Controller | `ros2 service call /controller_manager/switch_controller controller_manager_msgs/srv/SwitchController "{activate_controllers: ['scaled_joint_trajectory_controller'], deactivate_controllers: ['joint_trajectory_controller'], strictness: 1, activate_asap: true, timeout: {sec: 5, nanosec: 0}}"` | One-shot; completes automatically. Run after Step 1 is fully connected. |
| Step 3 — MoveIt | `ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3e description_package:=fruitninja description_file:=ur3e_workcell.urdf.xacro launch_servo:=false launch_rviz:=true` | RViz opens and robot model appears |
| Step 4 — Planning Scene | `ros2 run fruitninja planning_scene` | Runs and publishes collision objects |
| Step 5 — Main GUI | `ros2 run fruitninja real_gui_points --robot-ip 192.168.0.194` | GUI window opens |
| Step 6 — Safety Node | `ros2 run fruitninja safety_node --robot-ip 192.168.0.194` | Logs `"Safety node ready — waiting for zone definition and camera frames"`. Interlock activates after grid is locked in the GUI. |

Each ROS executable above is registered as an `entry_point` in `setup.py`:

![setup.py entry points](images/setup_entrypoints.png)

The Step-4 `planning_scene` node uses the MoveIt + COLLADA mesh pipeline:

![planning_scene.py imports](images/imports_planning_scene.png)

> **Tip:** The robot IP defaults to `192.168.0.194`. To change it, edit the IP field in the Startup GUI and press **Apply** before starting Step 1.

---

## Simulator Launch Sequence (URSim)

1. Toggle **Switch to Sim** in the Startup GUI title bar. This locks the IP to `192.168.56.101` and adds **Step 0** to start the URSim Docker container.
2. Press **Start** on Step 0 and wait for the container to start.
3. Open the Polyscope virtual teach pendant in a browser:

   ```
   http://192.168.56.101:6080/vnc.html
   ```

4. In Polyscope, press **Play** on the **External Control** program.
5. Continue with Steps 1-5 as normal.

---

## Manual Launch (No Startup GUI)

If you prefer to run each component in a separate terminal:

**Terminal 1 — UR Driver**
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur3e robot_ip:=192.168.0.194 launch_rviz:=false
```

**Terminal 2 — Fix Controller** (run once after Terminal 1 shows "Ready to receive control commands")
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 service call /controller_manager/switch_controller \
  controller_manager_msgs/srv/SwitchController \
  "{activate_controllers: ['scaled_joint_trajectory_controller'], \
    deactivate_controllers: ['joint_trajectory_controller'], \
    strictness: 1, activate_asap: true, timeout: {sec: 5, nanosec: 0}}"
```

**Terminal 3 — MoveIt + RViz**
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 launch ur_moveit_config ur_moveit.launch.py \
  ur_type:=ur3e \
  description_package:=fruitninja \
  description_file:=ur3e_workcell.urdf.xacro \
  launch_servo:=false \
  launch_rviz:=true
```

**Terminal 4 — Planning Scene**
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja planning_scene
```

**Terminal 5 — Main GUI**
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja real_gui_points --robot-ip 192.168.0.194
```

**Terminal 6 — Safety Node** (start after Main GUI; interlock activates once grid is locked)
```bash
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 run fruitninja safety_node --robot-ip 192.168.0.194
```

---

## Expected Outcome

Once all steps are running:

- **RViz** displays the UR3e model in the workcell with collision objects (trolley, walls) visible.
- **Main GUI** opens with a 14 x 4 grid of clickable cells and a camera panel on the right.
- Clicking a grid cell highlights it and queues it for cutting.
- Pressing **Execute Cut** moves the robot through the approach, cut, and recover sequence for each queued cell.
- The **Joint States** panel in the GUI displays live joint angles from `/joint_states`.

---

## Emergency Stop

At any time, press the red **E-STOP** button in the GUI, or press **Spacebar**.

This cancels the active trajectory goal on `MoverNode`, sends a `stop` command to the UR Dashboard Server, and blocks any new movement for 2 seconds (cooldown). The status bar shows "⚠ EMERGENCY STOP — wait 2 s before moving".

To resume after an E-STOP, wait for the cooldown, then press **Reset (Home)** to return to the safe home position before re-selecting cells and pressing **Move to Selected**.
