# Zihao Dong

I study **Mechanical Design, Manufacturing and Automation** at Beijing University of Chemical Technology and expect to graduate in 2027. I design mechanisms, integrate sensors and write the control software that moves them.

I am interested in how robots can adapt when a grasp changes the load, a camera loses its target or a person redirects the robot by pulling on a handle. My work spans robot manipulation, imitation learning and feedback control.

[![MuJoCo simulation of a JACO2 carrying a box over an obstacle, with the payload height plotted alongside the arm](https://raw.githubusercontent.com/dzh-idea/RoboCup-JACO2-RGBD/main/docs/transfer.gif)](https://github.com/dzh-idea/RoboCup-JACO2-RGBD)

*Can the arm still clear the wall after closing the gripper?* In this [MuJoCo simulation](https://github.com/dzh-idea/RoboCup-JACO2-RGBD), the planner raises the box an extra 45 mm to clear a 170 mm wall. The plot tracks the lower face of the box.

## Selected projects

The hardware results below come from the original projects. Each linked replay uses a simulation or an offline model so you can inspect the control decisions without a robot.

| Project and replay | My contribution | Evidence |
| --- | --- | --- |
| [**RGB-D grasping with JACO2**](https://github.com/dzh-idea/RoboCup-JACO2-RGBD) · [Replay](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/transfer.gif) | I integrated a wrist-mounted D435 with a seven-axis Kinova arm, calibrated the camera and planned grasps with ROS, GraspNet and MoveIt. | **Hardware** · 24/25 AprilTag-assisted grasps across ten shapes and 18/20 in a separate single-object GraspNet test. |
| [**Learning a two-drawer task**](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer) · [Replay](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer/blob/main/docs/assets/replay.gif) | I co-led an SO-101 project, collected synchronized demonstrations and trained a LeRobot ACT policy to sort two objects and close both drawers. | **Hardware** · 9/10 complete sequences across ten starting layouts after training on 120 demonstrations. |
| [**Force-guided walking**](https://github.com/dzh-idea/Go2-SO101-Force-Guidance) · [Replay](https://github.com/dzh-idea/Go2-SO101-Force-Guidance/blob/main/assets/guidance.gif) | I mounted an SO-101 on a Unitree Go2 and used pulling force to regulate speed and steering. A front camera can veto a turn or stop the robot. | **Hardware** · 16/20 indoor routes completed. The reconstruction replays the controller at 50 Hz. |
| [**Vehicle control with SimOne**](https://github.com/dzh-idea/simone-adas) · [Replay](https://github.com/dzh-idea/simone-adas/blob/main/assets/parking.gif) | I led lane-keeping control, tuned the steering PID and helped integrate braking, cruise control and parking. | **Offline simulation** · The C++ controller passed 41 scenario groups in 86 trials using a kinematic model. |
| [**LiDAR racing and navigation**](https://github.com/dzh-idea/RAICOM-ROS-Racing) · [Replay](https://github.com/dzh-idea/RAICOM-ROS-Racing/blob/main/assets/gazebo.gif) | I deployed a 20 Hz gap-following controller with fuzzy PID steering on a Jetson Nano. The ROS stack also supports Cartographer and TEB. | **Hardware** · 95% success in 40 runs. **Gazebo** · Two cars each completed ten laps. |
| [**Two-axis camera stabilization**](https://github.com/dzh-idea/DualAxis-Vision-Gimbal) · [Replay](https://github.com/dzh-idea/DualAxis-Vision-Gimbal/blob/main/docs/images/tracking.gif) | I designed the slip-ring mechanism and integrated Raspberry Pi vision with BMI088 sensing and a 100 Hz STM32 attitude loop. | **Hardware** · In a base disturbance test, stabilization reduced line-of-sight error from 15° to at most 3°. |

## Engineering practice

- **Mechanical design.** I use SOLIDWORKS and AutoCAD to work through transmission design, shaft and bearing loads, fits and tolerances. On robots, those decisions affect joint limits, payload balance and where sensors can be mounted.
- **Perception and learning.** I work with OpenCV, Open3D and PyTorch to turn images, depth and joint states into grasp candidates or learned actions.
- **Control and integration.** I use C and C++ for embedded and vehicle control, Python for experiments, and ROS, Gazebo and MuJoCo to test motion before moving hardware.

## Selected team awards

- **National First Prize** · 2025 China Robot Competition & RoboCup China Open, RoboCup@Home
- **National Second Prize** · 2025 RAICOM Robot Developer Competition, ROS Sim-to-Real Challenge
- **Champion** · 2026 AI Geek Championship, force-guided quadruped prototype
- **First Prize** · 2024 Beijing Undergraduate Engineering Practice & Innovation Competition, Intelligent Connected Vehicle Design
