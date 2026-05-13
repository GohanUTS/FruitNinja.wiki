# Subsystem: UR3e Movement

## Update — 13 May 2026

Added from today's `948d5b0` update:

- `MoverNode` now stores the active trajectory goal handle and calls `cancel_goal_async()` when E-STOP or the safety interlock fires.
- The controller goal includes per-joint tolerances: path tolerance is `8 degrees`, goal tolerance is `2 degrees`, and overall goal-time tolerance is `5 s`. This prevents small real-hardware overshoot from failing otherwise good moves.
- `grid_mover.py` now has `grid_uv_to_pose(u, v)` and `grid_uv_to_joints_deg(u, v)` so detected fruit centroids can target fractional grid positions instead of only whole cells.
- Detected fruit cutting now performs a first cut, recovers, rotates wrist 3 by `90 degrees`, then performs a cross-cut and recovers again.
- `movement.py` was simplified into a real-robot-safe MoveIt test sequence with conservative `0.1` velocity and acceleration scaling.

---

## Purpose

The movement subsystem is responsible for all physical motion of the UR3e robot arm. It maps grid cell names to calibrated joint-space poses and executes a three-phase cut trajectory (approach, cut, recover) for each cell in the queue.

---

## Key Files

| File | Role |
|------|------|
| `fruitninja/grid_mover.py` | Maps cell names (A1-N4) to calibrated tool positions and interpolated joint angles |
| `fruitninja/real_gui_points.py` | Contains `MoverNode` — sends timed joint trajectories to the robot controller |
| `fruitninja/movement.py` | Low-level MoveIt motion helpers (used by legacy scripts) |
| `fruitninja/planning_scene.py` | Publishes workcell collision objects to MoveIt |
| `launch/` | ROS 2 launch files |
| `urdf/ur3e_workcell.urdf.xacro` | Robot + workcell URDF description |

---

## Topics, Services, and Actions

| Interface | Type | Direction | Description |
|-----------|------|-----------|-------------|
| `/joint_states` | `sensor_msgs/JointState` | Subscribe | Live joint angles from the UR driver |
| `/scaled_joint_trajectory_controller/follow_joint_trajectory` | `control_msgs/FollowJointTrajectory` (Action) | Client | Sends timed joint-space trajectories |
| `/planning_scene` | `moveit_msgs/PlanningScene` | Publish | Collision objects for the workcell |
| `/controller_manager/switch_controller` | `controller_manager_msgs/SwitchController` (Service) | Call | Activates the scaled trajectory controller |

---

## Cut Motion Sequence

Each cell in the cut queue triggers a three-step joint-space trajectory executed by `MoverNode`:

```
1. Approach   →  move_to(approach_degrees)
               Shoulder lift is 11° above the grid pose.
               The arm descends from the home position to above the target cell.

2. Cut        →  move_to(grid_degrees)
               Arm moves to the fixed calibrated pose for that cell.
               The knife contacts the fruit.

3. Recover    →  move_to(approach_degrees)
               Arm lifts back to the approach height above the cell.
```

The next cell in the queue starts after recover completes. The GUI sends **timed joint trajectories** directly to the scaled controller. It does not use Cartesian position goals or inverse kinematics.

---

## Grid Mapping (grid_mover.py)

The cutting board is divided into a **14-column x 4-row** grid:

```
Columns:  A  B  C  D  E  F  G  H  I  J  K  L  M  N   (left to right, ~73 cm)
Rows:     1  2  3  4                                    (far to near,  ~22 cm)
```

`grid_mover.py` contains a lookup table of calibrated joint angles for each of the 56 cells (14 x 4). Intermediate cells are computed by **bilinear interpolation** between the four corner poses.

Each entry specifies:
- `tool_pose`: Cartesian reference position of the cell (for camera-to-robot mapping)
- `joint_angles_deg`: Six joint angles in degrees for the cut pose
- `approach_offset_deg`: Shoulder lift offset (default +11°) for the approach phase

---

## Configurable Parameters

| Parameter | Default | Location | Description |
|-----------|---------|----------|-------------|
| Robot IP | `192.168.0.194` | Startup GUI IP field | UR3e controller IP address |
| Approach offset | `11°` (shoulder lift) | `grid_mover.py` | Height above grid pose for approach/recover |
| Trajectory timing | Per-waypoint duration | `MoverNode` | Time allocated to each motion phase |
| Controller name | `scaled_joint_trajectory_controller` | Step 5 service call | Active joint trajectory controller |

---

## Running the Movement Subsystem Independently

You can test the movement subsystem without the camera or full GUI by launching only the robot driver, MoveIt, planning scene, and main GUI (Steps 1-4 from the Startup GUI), then manually clicking cells in the grid.

To verify joint state feedback only:

```bash
# In a separate terminal after Step 1 is running
ros2 topic echo /joint_states
```

Expected output includes the six joint names and their current positions in radians:

```
header:
  stamp: ...
name: ['shoulder_pan_joint', 'shoulder_lift_joint', 'elbow_joint',
       'wrist_1_joint', 'wrist_2_joint', 'wrist_3_joint']
position: [-0.123, -1.571, 1.234, -1.234, -1.571, 0.0]
```

To verify the trajectory controller is active:

```bash
ros2 control list_controllers
# scaled_joint_trajectory_controller should show as [active]
```

---

## Known Limitations and Assumptions

- Joint poses are **pre-calibrated** for the specific workcell setup. If the cutting board or robot base is moved, recalibration is required by updating the lookup table in `grid_mover.py`.
- Motion is in **joint space only**. Cartesian path planning is not used, so the tool follows the shortest joint-space path between waypoints rather than a straight Cartesian line.
- The approach offset is a fixed scalar on the shoulder lift joint. For cells near the edges of the grid, this may result in a slightly different vertical clearance.
- The system assumes the `scaled_joint_trajectory_controller` is activated via the Step 5 service call. If the controller is not switched, trajectory commands will be silently ignored.
- No force/torque sensing. The robot has no feedback on whether the cut was successful.
