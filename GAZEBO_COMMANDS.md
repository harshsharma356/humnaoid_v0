# Humanoid Gazebo commands

Run these from the indicated directories and in separate terminals as needed.

1. From `humanoid_ws/src/humanoid_description/urdf`, start `robot_state_publisher` with the expanded Xacro:

```bash
ros2 run robot_state_publisher robot_state_publisher --ros-args -p "robot_description:=$(xacro humanoid.urdf.xacro)"
```

Keep this process running while spawning the model.

2. From the `humanoid_ws` root, start Gazebo with the empty world:

```bash
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:="empty.sdf -r"
```

3. From the `humanoid_ws` root, spawn the model from the `robot_description` topic:

```bash
ros2 run ros_gz_sim create -topic robot_description
```

4. From the `humanoid_ws` root, open RViz with the saved configuration:

```bash
ros2 run rviz2 rviz2 -d src/humanoid_description/rviz/urdf_config.rviz
```
