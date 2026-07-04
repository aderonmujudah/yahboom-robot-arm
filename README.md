# Yahboom DOFBOT ROS 2 (Humble)

This repository is configured for ROS 2 Humble and provides two ways to control the Yahboom DOFBOT arm:

1. Direct USB serial control (no ROS nodes required)
2. ROS control (topics, launch files, MoveIt, ros2_control)

The workspace and commands below are written for Ubuntu 22.04 + ROS 2 Humble.

## Repository Layout

- dofbot_ros2_ws/: ROS 2 workspace (all packages are under dofbot_ros2_ws/src)
- scripts/: helper scripts (sync to Pi, MoveIt Setup Assistant launcher)
- experiments/: direct serial experiments and bring-up scripts
- tools/: calibration and data preparation utilities
- docs/: project status and notes

## Packages

- dofbot_description: URDF/xacro, meshes, RViz config
- dofbot_driver: ROS 2 node that bridges target joint commands to DOFBOT serial protocol
- dofbot_ros2_control: ros2_control hardware interface plugin
- dofbot_moveit_config: MoveIt config and controller setup
- dofbot_bringup: system launch entrypoints
- dofbot_vision: camera + detection + pick pipeline utilities

## 1. System Requirements

Minimum:

- Ubuntu 22.04 (recommended for ROS 2 Humble)
- Python 3.10+
- USB access to the arm controller (/dev/ttyUSB0 by default)

For MoveIt + planning:

- PC with ROS 2 Humble desktop + MoveIt 2
- Optional Raspberry Pi or onboard computer for hardware-side driver/control nodes

## 2. Install ROS 2 Humble and Dependencies

If ROS 2 Humble is not installed yet, install it first (Desktop).

Then install project dependencies:

```bash
sudo apt update
sudo apt install -y \
	python3-colcon-common-extensions \
	python3-rosdep \
	python3-serial \
	ros-humble-xacro \
	ros-humble-rviz2 \
	ros-humble-joint-state-publisher \
	ros-humble-joint-state-publisher-gui \
	ros-humble-ros2-control \
	ros-humble-ros2-controllers \
	ros-humble-controller-manager \
	ros-humble-moveit \
	ros-humble-moveit-ros-visualization \
	ros-humble-moveit-setup-assistant \
	ros-humble-warehouse-ros-mongo \
	ros-humble-v4l2-camera
```

Initialize rosdep once per machine:

```bash
sudo rosdep init
rosdep update
```

## 3. Build the Workspace (Humble)

From repository root:

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

If you switch branches or change package structure:

```bash
cd dofbot_ros2_ws
rm -rf build install log
colcon build --symlink-install
source install/setup.bash
```

## 4. Serial Port Permissions

If you get permission denied for /dev/ttyUSB0:

```bash
sudo usermod -aG dialout $USER
newgrp dialout
```

Optional stable udev rule:

```bash
echo 'KERNEL=="ttyUSB*", MODE:="0666"' | sudo tee /etc/udev/rules.d/99-dofbot.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 5. Control Path A: Direct USB Serial (No ROS)

Use this when you want quick hardware checks without launching ROS nodes.

Install Python dependency:

```bash
python3 -m pip install --user pyserial
```

Interactive key-based control (continuous motion style):

```bash
python3 experiments/usb_serial.py
```

Protocol and connection test utility:

```bash
python3 experiments/tam.py /dev/ttyUSB0
```

Notes:

- These scripts assume Linux serial device names (for example /dev/ttyUSB0).
- experiments/usb_serial.py uses terminal raw input and is intended for Linux terminals.

## 6. Control Path B: ROS Commands (Driver + Topics)

This path uses dofbot_driver as the serial bridge and standard ROS topics.

Terminal 1 (bring up robot model + driver):

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
source install/setup.bash
ros2 launch dofbot_bringup robot.launch.py port:=/dev/ttyUSB0 use_rviz:=false
```

Terminal 2 (send a target pose once):

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
source install/setup.bash
ros2 topic pub --once /target_joints sensor_msgs/msg/JointState "{name: [arm_joint1, arm_joint2, arm_joint3, arm_joint4, arm_joint5, grip_joint], position: [0.0, 0.3, -0.3, 0.0, 0.0, -0.5]}"
```

Monitor joint feedback:

```bash
ros2 topic echo /joint_states
```

Run automation demo publisher:

```bash
ros2 run dofbot_driver automation_demo
```

## 7. MoveIt + ros2_control Workflow (PC + Pi)

Typical split:

- Pi: hardware-side driver and ros2_control stack
- PC: MoveIt planning and RViz

On Pi:

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
source install/setup.bash
ros2 launch dofbot_bringup pi_control.launch.py port:=/dev/ttyUSB0
```

On PC:

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
source install/setup.bash
ros2 launch dofbot_bringup moveit_pc.launch.py
```

Simulation only (no hardware):

```bash
source /opt/ros/humble/setup.bash
cd dofbot_ros2_ws
source install/setup.bash
ros2 launch dofbot_moveit_config demo.launch.py
```

## 8. Vision and YOLO (Optional)

Create a venv that can still import ROS Python packages:

```bash
source /opt/ros/humble/setup.bash
python3 -m venv --system-site-packages ~/venvs/ros2_yolo
source ~/venvs/ros2_yolo/bin/activate
pip install -U pip
pip install ultralytics
```

Build and run detector launch:

```bash
cd dofbot_ros2_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
colcon build --symlink-install --packages-select dofbot_vision
source install/setup.bash
ros2 launch dofbot_vision yolo.launch.py image_topic:=/image_raw model:=yolov8n.pt device:=cpu
```

## 9. Helper Scripts

Sync packages to a Raspberry Pi:

```bash
scripts/sync_to_pi.sh
```

Run MoveIt Setup Assistant using current ROS_DISTRO (defaults to humble):

```bash
scripts/run_moveit_setup.sh
```

## 10. Troubleshooting

No serial device found:

- Check cable/power and run ls /dev/ttyUSB\*
- Verify user is in dialout group

No motion when publishing target_joints:

- Verify driver launch is running
- Confirm topic names: /target_joints and /joint_states
- Try larger joint deltas (very small deltas are filtered by driver)

MoveIt plans but arm does not execute:

- Ensure pi_control.launch.py is active on hardware side
- Verify controllers are running:

```bash
ros2 control list_controllers
```

## 11. Notes on Distro Compatibility

- This repo is now configured for ROS 2 Humble command usage.
- scripts/run_moveit_setup.sh uses ROS_DISTRO from your environment and falls back to humble.
- For another distro in the future:

```bash
export ROS_DISTRO=<your_distro>
scripts/run_moveit_setup.sh
```
