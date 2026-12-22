# Zihao Dong

**Mechanical Engineering and Mechatronics** · Beijing University of Chemical Technology

I’m a B.Eng. student in Mechanical Design, Manufacturing and Automation, expecting to graduate in 2027. I design mechanisms, integrate sensors and write the software that controls how robots move.

I’m interested in what happens when a robot makes contact. A gripper closes around a box and the arm needs more clearance. A person pulls on a handle and a quadruped needs to change direction. These problems draw me to **robotic manipulation, robot learning and human–robot interaction**. I work on motion planning, feedback control and embedded mechatronics to connect those decisions to physical systems.

[![A JACO2 carries a box over a wall in MuJoCo. A synchronized plot shows the height of the lower face of the box.](https://raw.githubusercontent.com/dzh-idea/RoboCup-JACO2-RGBD/main/docs/transfer.gif)](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/simulation.md)

*Will the box clear the wall?* In this [MuJoCo simulation](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/simulation.md), the planner raises the box an extra **45 mm** to clear a 170 mm wall. It checks the loaded arm at 215 positions along the transfer.

## Selected projects

The hardware results come from the original projects. Each repository also includes a way to run the software without a robot. The animations show simulations or offline replays.

| Project | My contribution | Results |
| --- | --- | --- |
| [**RGB-D grasping**](https://github.com/dzh-idea/RoboCup-JACO2-RGBD) · [Transfer](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/transfer.gif) | I integrated a wrist-mounted D435 with a seven-axis JACO2, checked hand–eye calibration over 25 poses and used GraspNet, OctoMap and MoveIt to plan grasps. | **Hardware** · 24/25 AprilTag-assisted grasps across ten shapes. A separate single-object GraspNet test succeeded in 18/20 trials. |
| [**Learning a two-drawer task**](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer) · [Joint commands](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer/blob/main/docs/assets/replay.gif) | I co-led the project, synchronized images with joint states and trained an ACT policy on 120 demonstrations with a pair of SO-101 arms. | **Hardware** · The follower sorted two objects and closed both drawers in 9/10 trials. The animation shows simulated joint commands. |
| [**Force-guided walking**](https://github.com/dzh-idea/Go2-SO101-Force-Guidance) · [Controller replay](https://github.com/dzh-idea/Go2-SO101-Force-Guidance/blob/main/assets/guidance.gif) | I led a three-person team, mounted an SO-101 on a Unitree Go2 and mapped a person’s pull to walking speed and turning rate. | **Hardware** · 16/20 indoor trials completed. **Offline** · The 50 Hz controller stops on stale input or loss of contact. |
| [**Vehicle control and parking**](https://github.com/dzh-idea/simone-adas) · [Parking maneuver](https://github.com/dzh-idea/simone-adas/blob/main/assets/parking.gif) | I led lane-keeping control for the SimOne team. In the C++ reconstruction, I added a corrective maneuver for tight parallel parking. | **Offline simulation** · In a 5.8 m bay, the final center error fell from 0.6033 m to 0.0030 m. The maneuver took 20.8 s longer. |
| [**LiDAR navigation and racing**](https://github.com/dzh-idea/RAICOM-ROS-Racing) · [Opening lap](https://github.com/dzh-idea/RAICOM-ROS-Racing/blob/main/assets/gazebo.gif) | I configured Cartographer and TEB in simulation and deployed 20 Hz gap following with fuzzy PID steering on a Jetson Nano. | **Hardware** · 95% success over 40 runs. **Gazebo** · Two cars each completed ten laps and passed 80 gates. |
| [**Two-axis camera stabilization**](https://github.com/dzh-idea/DualAxis-Vision-Gimbal) · [Target tracking](https://github.com/dzh-idea/DualAxis-Vision-Gimbal/blob/main/docs/images/tracking.gif) | I designed the slip-ring mechanism and integrated Raspberry Pi vision with a 100 Hz STM32 attitude loop. Two F32C drives run the motor control loops. | **Hardware** · Stabilization reduced line-of-sight error from 15° to at most 3° in a base disturbance test. **Simulation** · The tracker reacquired the marker in 0.28 s. |

## Engineering practice

- **Mechanical design.** I use SOLIDWORKS and AutoCAD to work through transmission design, shaft and bearing loads, fits and tolerances. On a robot, these choices affect joint limits, payload balance and sensor placement.
- **Perception and learning.** I use OpenCV, Open3D and PyTorch to turn images, depth measurements and joint states into grasp candidates or learned actions.
- **Control and integration.** I write C and C++ for embedded and vehicle control, use Python for experiments and test motion in ROS, Gazebo and MuJoCo.

## Selected team awards

- **National First Prize** · 2025 China Robot Competition & RoboCup China Open, RoboCup@Home
- **National Second Prize** · 2025 RAICOM Robot Developer Competition, ROS Sim-to-Real Challenge
- **Champion** · 2026 AI Geek Championship, force-guided quadruped prototype
- **First Prize** · 2024 Beijing Undergraduate Engineering Practice & Innovation Competition, Intelligent Connected Vehicle Design
