# Zihao Dong

I’m studying **Mechanical Design, Manufacturing and Automation** at Beijing University of Chemical Technology. I expect to complete my B.Eng. in June 2027.

I work on **mechanical design and feedback control** for robots. I build mechatronic systems and use bench tests and simulations to study how geometry and payload affect robot dynamics. I’m particularly interested in robotic manipulation, human–robot interaction and intelligent manufacturing.

[![A JACO2 carries a box over a wall in MuJoCo. A synchronized plot shows the height of the lower face of the box.](https://raw.githubusercontent.com/dzh-idea/RoboCup-JACO2-RGBD/main/docs/transfer.gif)](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/simulation.md)

*Will the box clear the wall?* In this [MuJoCo simulation](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/simulation.md), the planner raises the box an extra **45 mm** to clear a 170 mm wall. It checks the arm and its payload at 215 positions along the transfer.

## Selected projects

Hardware results come from the original experiments. The linked animations show simulations or offline replays. Each repository includes a software-only example.

**[RoboCup · RGB-D grasping and motion planning](https://github.com/dzh-idea/RoboCup-JACO2-RGBD)** · [Transfer replay](https://github.com/dzh-idea/RoboCup-JACO2-RGBD/blob/main/docs/transfer.gif)

As manipulator control lead, I integrated a seven-axis Kinova JACO2, a three-finger gripper and a wrist-mounted D435. I checked hand–eye calibration over 25 poses and combined GraspNet with OctoMap and MoveIt for grasp planning.<br>
**Hardware** · We succeeded in 24 of 25 AprilTag-assisted trials across ten shapes and in 18 of 20 single-object trials with GraspNet.

**[Two-axis gimbal · Camera stabilization](https://github.com/dzh-idea/DualAxis-Vision-Gimbal)** · [Tracking replay](https://github.com/dzh-idea/DualAxis-Vision-Gimbal/blob/main/docs/images/tracking.gif)

I designed and assembled the gimbal with slip rings for continuous rotation. I integrated Raspberry Pi vision and BMI088 feedback into a 100 Hz attitude loop on the STM32G474RE. Each F32C drive runs its motor’s field-oriented control (FOC) loop.<br>
**Hardware** · Stabilization reduced line-of-sight error from 15° to at most 3° during a base disturbance. **Simulation** · The tracker reacquired the marker in 0.28 s.

**[Go2 · Force-guided walking](https://github.com/dzh-idea/Go2-SO101-Force-Guidance)** · [Controller replay](https://github.com/dzh-idea/Go2-SO101-Force-Guidance/blob/main/assets/guidance.gif)

I led a three-person team, mounted an SO-101 on a Unitree Go2, balanced the payload and integrated a force sensor. We mapped handle force to speed and turn rate.<br>
**Hardware** · Our prototype completed 16/20 indoor trials. **Offline replay** · The 50 Hz controller commands a stop on release or stale sensor data.

**[SO-101 · Learning a two-drawer task](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer)** · [Joint command replay](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer/blob/main/docs/assets/replay.gif)

I co-led this project, synchronized camera frames with joint states and trained an ACT policy on 120 demonstrations collected with a pair of SO-101 arms.<br>
**Hardware** · The follower arm sorted two objects and closed both drawers in 9/10 trials. The replay shows simulated joint commands.

**[SimOne · Vehicle control and parking](https://github.com/dzh-idea/simone-adas)** · [Parking replay](https://github.com/dzh-idea/simone-adas/blob/main/assets/parking.gif)

I led lane-keeping control on a four-person team. In the later C++ reconstruction, I added a corrective maneuver for tight parallel parking.<br>
**Offline simulation** · In a 5.8 m bay, the maneuver reduced the center error from 603.3 mm to 3.0 mm at the cost of two extra shifts and 20.8 s.

**[RAICOM · LiDAR navigation and racing](https://github.com/dzh-idea/RAICOM-ROS-Racing)** · [Opening lap replay](https://github.com/dzh-idea/RAICOM-ROS-Racing/blob/main/assets/gazebo.gif)

I configured Cartographer and the TEB local planner in simulation, then deployed 20 Hz gap following and fuzzy PID steering on a Jetson Nano.<br>
**Hardware** · Our team achieved 95% success over 40 field runs. **Gazebo** · Two cars each completed ten laps and passed 80 gates.

## Engineering practice

- **Mechanical design.** I use SOLIDWORKS and AutoCAD to design transmissions, check shaft and bearing loads, and specify fits and tolerances.
- **Modeling and control.** I use robot kinematics to check reach and clearance, model vehicle motion, and compare commanded and measured responses. I integrate sensors and actuators with embedded controllers in C and C++ and test motion in ROS, Gazebo and MuJoCo.
- **Vision and robot learning.** I use Python, OpenCV, Open3D and PyTorch to estimate grasp poses from RGB-D data and learn joint commands from demonstrations.

## Selected team awards

- **National First Prize** · 2025 China Robot Competition & RoboCup China Open, RoboCup@Home
- **National Second Prize** · 2025 RAICOM Robot Developer Competition, ROS Sim-to-Real Challenge
- **Champion** · 2026 AI Geek Championship, force-guided quadruped prototype
- **First Prize** · 2024 Beijing Undergraduate Engineering Practice & Innovation Competition, Intelligent Connected Vehicle Design
