# Zihao Dong

**Mechanical Engineering & Mechatronics** · Beijing University of Chemical Technology

I build robotic systems that grasp objects, navigate tight spaces and respond to human input. In graduate study, I want to investigate how **motion planning and feedback control** can adapt to changes in payload and contact forces.

## [01 · RoboCup | RGB-D grasping with a Kinova JACO2](https://github.com/dzh-idea/RoboCup-JACO2-RGBD)

A gap wide enough for an empty gripper can be too narrow for its payload. I integrated a wrist-mounted RealSense D435 with a seven-axis JACO2, then used OctoMap and MoveIt to check clearance before and after grasping. Across 25 poses, my hand–eye calibration achieved a translation RMSE of **2 mm or less**.

Our team won a **National First Prize at the RoboCup China Open**. In [physical trials](https://github.com/dzh-idea/RoboCup-JACO2-RGBD#competition-results), we completed **24 of 25** AprilTag-assisted grasps across ten shapes. A separate single-object GraspNet experiment succeeded in **18 of 20** trials.

[![Two simulation studies. Rotating a box by 45 degrees changes the selected gripper axis. A new obstacle shifts the planned route by 80 millimetres.](https://raw.githubusercontent.com/dzh-idea/RoboCup-JACO2-RGBD/537afd96a1bcedaef0dbcd598b99d043c8642b56/docs/results/comparison.svg)](https://github.com/dzh-idea/RoboCup-JACO2-RGBD#what-was-tested)

*Separate simulations of grasp orientation in MuJoCo and path replanning with OctoMap. [Explore the results](https://github.com/dzh-idea/RoboCup-JACO2-RGBD#what-was-tested).*

### [02 · RAICOM | Autonomous racing](https://github.com/dzh-idea/RAICOM-ROS-Racing)

I checked each steering arc against LiDAR returns, accounting for the car’s width and turning radius. In a [two-car Gazebo run](https://github.com/dzh-idea/RAICOM-ROS-Racing/blob/main/reports/gazebo-duel.json), both Ackermann vehicles completed **10 laps** and passed all **80 checkpoints** in order.

### [03 · SO-101 | Learning to sort objects into drawers](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer)

I used **120 demonstrations** to train an ACT (Action Chunking with Transformers) policy from RGB images and joint positions. In [hardware trials](https://github.com/dzh-idea/SO101-ACT-Dual-Drawer#results), the arm completed the full sorting and drawer-closing sequence in **9 of 10 trials**, each with a different starting layout.

### [04 · Dual-axis gimbal | Disturbance rejection](https://github.com/dzh-idea/DualAxis-Vision-Gimbal)

I paired Raspberry Pi vision tracking with an STM32 controller that combines inertial and encoder feedback. Under the [same eight-second simulated base disturbance](https://github.com/dzh-idea/DualAxis-Vision-Gimbal/blob/main/docs/results/yaw.svg), attitude feedback reduced peak yaw error from **13.50° to 1.04°**.

### [05 · Go2 with SO-101 | Force-guided walking](https://github.com/dzh-idea/Go2-SO101-Force-Guidance)

I modeled [payload balance](https://github.com/dzh-idea/Go2-SO101-Force-Guidance/blob/main/src/go2_guidance/mechanics.py) with the arm secured to the quadruped. Tether forces guide the base, while the front camera can veto a turn. In [synthetic replay](https://github.com/dzh-idea/Go2-SO101-Force-Guidance/blob/main/docs/demo/response.png), the controller commanded zero velocity on **all 92 steps** outside guidance mode.
