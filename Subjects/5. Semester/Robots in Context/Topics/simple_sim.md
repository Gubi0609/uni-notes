---
tags: [ros2, jazzy, simulation, robotics]
---

# simple_sim

A small 2D differential-drive robot simulator for ROS2 Jazzy, made for particle filter and SLAM exercises.

## Quick start

```bash
cd ~/ros2_ws
colcon build --packages-select my_map_pkg simple_sim
source install/setup.bash
ros2 launch simple_sim sim.launch.py rviz:=false
```

In other terminals (source the workspace first):

```bash
ros2 run rviz2 rviz2
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Reset to the start pose:

```bash
ros2 service call /reset std_srvs/srv/Trigger
```

| Launch argument | Default | Use |
|---|---|---|
| `rviz` | `true` | Start RViz with the package layout |
| `config` | installed `robot.yaml` | Path to another config file |
| `map_executable` | `map_publisher` | Executable name in `my_map_pkg` |

> [!tip] RViz setup
> Fixed Frame `map`. On the Map display, set Durability Policy to `Transient Local`.

## How it fits together

```mermaid
flowchart LR
    M[map publisher] -->|/map| S[robot_sim]
    T[teleop or your controller] -->|/cmd_vel| S
    S -->|/odom, /scan, /gnss/pose| E[your filter or SLAM]
    S -->|/ground_truth/odom| C[evaluation only]
```

## Topics

| Topic | Type | Frame | Content |
|---|---|---|---|
| `/cmd_vel` (in) | `Twist` | | `linear.x` and `angular.z` |
| `/map` (in) | `OccupancyGrid` | `map` | Used for collisions and LiDAR |
| `/odom` | `Odometry` | `odom` | Drifting estimate |
| `/scan` | `LaserScan` | `laser` | Noisy ranges, `inf` if nothing is hit |
| `/gnss/pose` | `PoseWithCovarianceStamped` | `map` | Noisy x and y, no heading |
| `/ground_truth/odom` | `Odometry` | `map` | True pose and velocity |

## TF frames

```mermaid
flowchart TD
    map --> odom --> base_link --> laser
    map --> base_link_truth
```

- `base_link` is where odometry **thinks** the robot is.
- `base_link_truth` is where it **actually** is.
- `map -> odom` is fixed at the start pose while `publish_map_to_odom: true`.

> [!important] The scan drifting off the walls is expected
> Ranges are measured from the true pose, but RViz draws them from `laser`, which follows the drifting odometry. Correcting this is the job of your filter or SLAM.

When your node publishes `map -> odom`, set `publish_map_to_odom: false`.

## Configuration (`config/robot.yaml`)

Rebuild after editing (not needed if built with `--symlink-install`), then restart the sim. Keep the decimal point on float values.

| Parameter | Meaning |
|---|---|
| `seed` | Noise seed, `-1` for random |
| `unknown_is_obstacle` | Unknown cells block the robot and LiDAR |
| `cmd_timeout` | Stop after this many seconds without `/cmd_vel` |
| `robot.radius`, `robot.start_pose` | Size and start `[x, y, yaw]` |
| `robot.max_v`, `max_w`, `max_acc_v`, `max_acc_w` | Speed and acceleration limits |
| `odom.rate` | Odometry and simulation step rate |
| `odom.noise_trans` | Distance noise (m) after 1 m driven |
| `odom.noise_rot` | Heading noise (rad) after 1 rad turned |
| `odom.noise_drift` | Heading noise (rad) after 1 m driven |
| `odom.scale_trans`, `scale_rot` | Systematic error, `1.0` is none |
| `lidar.num_rays`, `fov_deg` | Rays are spread evenly over the field of view |
| `lidar.range_min`, `range_max`, `noise_std`, `rate` | Range limits, noise and rate |
| `gnss.noise_std`, `rate`, `dropout_prob` | Noise per axis, rate and chance of a lost fix |

For perfect odometry while debugging, set the three `odom.noise_*` values to `0.0` and both scales to `1.0`.

## Using it for exercises

**Particle filter**
1. *Predict:* use the change between two `/odom` poses, expressed in the robot's previous frame.
2. *Correct:* compare `/scan` with ranges ray-cast from each particle in `/map`, and/or use `/gnss/pose`.
3. *Evaluate:* compare your estimate with `/ground_truth/odom`.

**SLAM:** use only `/odom` and `/scan` as input, and compare your map with `/map`.

> [!warning] No cheating
> Don't feed `/ground_truth/odom` or `base_link_truth` into your algorithm.

## Limitations

- No wheel slip or dynamics beyond acceleration limits.
- The LiDAR sits at the robot centre and all rays are taken at the same instant.
- Walls stop forward and backward motion, but turning is always possible.
- To compare algorithms on identical data, record a run with `ros2 bag record`. A seed alone won't repeat a teleop drive.

## Troubleshooting

| Problem | Check |
|---|---|
| Nothing is published | The sim waits for `/map`. Is the map node running? |
| Robot won't move | Is the start pose in free space? Is `/cmd_vel` arriving? |
| Map missing in RViz | Durability Policy must be `Transient Local` |
| Executable not found | `ros2 pkg executables my_map_pkg` |
