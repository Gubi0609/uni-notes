---
tags: [ros2, jazzy, localization, particle-filter, robotics]
---

# particle_filter

Monte Carlo localization for [[simple_sim]]. The robot starts at an unknown place in a map with four look-alike sections, and must work out which one it is in by finding the feature that differs.

## How it relates to simple_sim

```mermaid
flowchart LR
    M[map publisher] -->|/map| S[robot_sim]
    M -->|/map| P[particle_filter]
    T[teleop] -->|/cmd_vel| S
    S -->|/odom, /scan| P
    S -.->|/ground_truth/odom, error measurement only| P
    P -->|map to odom, /pf/...| R[RViz]
```

The sim provides the world and the sensors. The filter only estimates, it never moves the robot.

## One-time setup

In `simple_sim/config/robot.yaml`:

```yaml
publish_map_to_odom: false   # the filter publishes this now
```

Set it back to `true` when running the sim without the filter. Then build:

```bash
cd ~/ros2_ws
colcon build --packages-select my_map_pkg simple_sim particle_filter
source install/setup.bash
```

## Running

Each in its own terminal, with the workspace sourced:

```bash
ros2 launch simple_sim sim.launch.py rviz:=false
ros2 launch particle_filter pf.launch.py
ros2 run rviz2 rviz2
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

In RViz, add `/pf/particles` (PoseArray) and `/pf/pose` (PoseWithCovariance) next to your map, scan and ground truth.

**What to expect**
1. The first scan triggers a search of the whole map, which takes a few seconds.
2. Particle clusters appear at every place that matches.
3. Driving toward a distinguishing feature removes the wrong clusters.
4. The log says `LOCALIZED` when one place holds enough weight and matches ground truth.

> [!important]
> While several clusters remain, `/pf/pose` and the scan in RViz may jump between them. That is expected.

## Starting over

```bash
ros2 service call /reset std_srvs/srv/Trigger                   # robot to start pose
ros2 service call /pf/global_localization std_srvs/srv/Trigger  # filter forgets everything
```

The filter searches again once the robot moves. To start in another section, change `robot.start_pose` in `robot.yaml`, rebuild and restart both.

## Interface

| Name | Type | Content |
|---|---|---|
| `/pf/particles` | `PoseArray` | Up to about 1000-2000 of the particles |
| `/pf/pose` | `PoseWithCovarianceStamped` | Pose of the heaviest cluster |
| `/pf/hypotheses` | `Int32` | Clusters holding over 5 % of the weight |
| `/pf/error/position` | `Float32` | Distance to ground truth (m) |
| `/pf/error/yaw` | `Float32` | Heading error (rad) |
| `/pf/global_localization` | `Trigger` service | Restart the search |

## How it works

1. **Search:** score poses all over the map against the first scan, and keep the distinct places that fit.
2. **Predict:** move the particles by the change in odometry, plus noise.
3. **Correct:** place each particle's scan end points on the map. The closer they are to walls, the higher the weight.
4. **Resample:** done inside each cluster, so a candidate is not lost by chance.
5. **Estimate:** average the particles in the heaviest cluster.

Updates only happen after the robot has moved or turned enough.

## Settings (`config/pf.yaml`)

Restart the filter after changes. To try a file without rebuilding:

```bash
ros2 launch particle_filter pf.launch.py config:=/full/path/to/test.yaml
```

| Setting | Effect | Try changing when |
|---|---|---|
| `num_particles` | Resolution of the clusters vs. CPU | Tracking is poor or updates lag |
| `sensor.num_beams` | Scan beams used | Features are small and get missed |
| `sensor.sigma_hit` | Smaller is pickier | Similar features are not told apart (lower) |
| `sensor.squash` | Strength of each scan | It decides too early (lower) or too slowly (raise) |
| `motion.*` | Spread added when moving | Particles lose the robot (raise) |
| `init.keep_ratio` | How good a place must be to become a candidate | Sections are missing (lower) |
| `init.xy_step`, `yaw_step_deg` | Fineness of the first search | Search is slow (raise) or misses places (lower) |
| `hypotheses.preserve` | Keep candidates alive | Set `false` to compare with plain resampling |
| `hypotheses.min_particles` | Particles per candidate | A candidate tracks poorly |
| `hypotheses.prune_weight` | When a candidate is dropped | The right one gets dropped (lower) |
| `eval.confident_weight` | Weight needed for `LOCALIZED` | You want stricter or looser success |
| `use_gnss` | Adds GNSS to the weighting | Comparison only, it makes the problem easy |
| `map_edge_is_wall` | Must match the sim's LiDAR | Leave `true` with the current sim |
| `seed` | `-1` random, otherwise repeatable noise | Comparing settings |

## Comparing settings

Record one drive, with the sim running:

```bash
ros2 bag record -o run1 /odom /scan /gnss/pose /ground_truth/odom
```

Then stop the sim, set `eval.csv_path` (for example `/tmp/pf_a.csv`), and run:

```bash
ros2 run my_map_pkg map_publisher
ros2 launch particle_filter pf.launch.py config:=/full/path/to/test.yaml
ros2 bag play run1
```

Restart the filter before each replay and use a new CSV name, or the file is overwritten. The columns are `time, pos_error, yaw_error, n_eff, p_random, cluster_weight`.

Change one setting at a time, run several seeds, and compare:
- How often it ends in the right section
- Time until `LOCALIZED`
- Position error afterwards

## Optional: real kidnapping

Not needed for the four-section problem. To experiment, set `recovery.min_random: 0.01` and `recovery.max_random: 0.5`, then:

```bash
ros2 service call /kidnap_random std_srvs/srv/Trigger
```

## Troubleshooting

| Problem | Check |
|---|---|
| No particles | Are the map and `/scan` being published? |
| Scan or robot flickers between places | Is `publish_map_to_odom` still `true` in the sim? |
| Nothing updates | The robot has to move |
| Only one cluster from the start | Is the feature already visible? Otherwise lower `init.keep_ratio` |
| Two clusters never merge into one | Those sections may look identical along your route |
