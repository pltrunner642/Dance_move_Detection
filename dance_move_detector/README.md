# Dance Move Detector (ROS 2)

A ROS 2 (Python) publisher-subscriber demo. A publisher node emits a random dance move every 2 seconds on the `dance_moves` topic, and a subscriber node makes a virtual robot "imitate" each move.

This is a simulation: moves are chosen randomly, with no camera or real detection.

## Nodes
- `dance_publisher`: publishes one of `step left`, `step right`, `spin`, `jump`, `clap` to `dance_moves` (std_msgs/String).
- `dance_subscriber`: subscribes to `dance_moves` and logs the robot's imitation.

## Build
```bash
cd ~/ros2_ws/src
# place the dance_move_detector folder here
cd ~/ros2_ws
colcon build --packages-select dance_move_detector
source install/setup.bash
```

## Run (two terminals, source the workspace in each)
```bash
ros2 run dance_move_detector dance_publisher
ros2 run dance_move_detector dance_subscriber
```
