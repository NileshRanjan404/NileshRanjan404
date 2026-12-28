<a href="https://nileshranjan404.github.io/"><img src="assets/banner-cursor.svg" width="100%" alt="Nilesh Ranjan Bharti. I build robots at IIT Bombay, focusing on planning and control, state estimation, sensor fusion, perception, and deep RL with sim-to-real transfer. Click to open the interactive version."></a>

<h3 align="center"><a href="https://nileshranjan404.github.io/">See my interactive 3D page</a></h3>

I'm a second-year B.Tech. student at IIT Bombay, in Metallurgical Engineering and Materials Science with a minor in Electrical Engineering. The robot above is my ball follower, redrawn in dots from a photo.

<p align="center">
<a href="https://github.com/NileshRanjan404/obstacle-avoidance-target-following"><img src="assets/card-robot.gif" width="49%" alt="Ball-following robot: follows a moving ball, stops 30 cm behind it and steers around what its LiDAR sees. ROS 2 on a Raspberry Pi 5."></a>
<a href="https://github.com/NileshRanjan404/terrarover-ros2"><img src="assets/card-terrarover.gif" width="49%" alt="TerraROVER: a six-wheel rover in Gazebo. A Kalman filter fuses odometry and IMU data, and Nav2 drives it to goals."></a>
</p>
<p align="center">
<a href="https://github.com/NileshRanjan404/SLAM-and-Manipulation"><img src="assets/card-arm.svg" width="49%" alt="Navigation and arm control: a Nav2 waypoint patrol, and an inverse kinematics solver I derived by hand for a 4-joint arm."></a>
<a href="https://github.com/NileshRanjan404/Eureka-lite-WiDS"><img src="assets/card-hopper.svg" width="49%" alt="Eureka-lite: a project I mentor, where students train MuJoCo robots with reward functions written by an LLM."></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/ROS_2-151D2B?style=for-the-badge&logo=ros&logoColor=FFD23F" alt="ROS 2">
<img src="https://img.shields.io/badge/C%2B%2B-151D2B?style=for-the-badge&logo=cplusplus&logoColor=FFD23F" alt="C++">
<img src="https://img.shields.io/badge/Python-151D2B?style=for-the-badge&logo=python&logoColor=FFD23F" alt="Python">
<img src="https://img.shields.io/badge/OpenCV-151D2B?style=for-the-badge&logo=opencv&logoColor=FFD23F" alt="OpenCV">
<img src="https://img.shields.io/badge/PyTorch-151D2B?style=for-the-badge&logo=pytorch&logoColor=FFD23F" alt="PyTorch">
<img src="https://img.shields.io/badge/Raspberry_Pi-151D2B?style=for-the-badge&logo=raspberrypi&logoColor=FFD23F" alt="Raspberry Pi">
<img src="https://img.shields.io/badge/Arduino-151D2B?style=for-the-badge&logo=arduino&logoColor=FFD23F" alt="Arduino">
<img src="https://img.shields.io/badge/Nav2-151D2B?style=for-the-badge" alt="Nav2">
<img src="https://img.shields.io/badge/Gazebo-151D2B?style=for-the-badge" alt="Gazebo">
<img src="https://img.shields.io/badge/MuJoCo-151D2B?style=for-the-badge" alt="MuJoCo">
<img src="https://img.shields.io/badge/Fusion_360-151D2B?style=for-the-badge" alt="Fusion 360">
</p>

### Turn my robot around

Drag the model to rotate it, and scroll to zoom.

```stl
solid robot
facet normal 1 0 0
outer loop
vertex 11.5 -5.7 3.3
vertex 11.5 -5.7 2.7
vertex 11.5 5.7 3.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11.5 -5.7 2.7
vertex 11.5 5.7 2.7
vertex 11.5 5.7 3.3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -11.5 5.7 3.3
vertex -11.5 5.7 2.7
vertex -11.5 -5.7 3.3
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -11.5 5.7 2.7
vertex -11.5 -5.7 2.7
vertex -11.5 -5.7 3.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.5 5.7 3.3
vertex -11.5 -5.7 3.3
vertex 11.5 5.7 3.3
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.5 -5.7 3.3
vertex 11.5 -5.7 3.3
vertex 11.5 5.7 3.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.5 -5.7 2.7
vertex -11.5 5.7 2.7
vertex 11.5 -5.7 2.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.5 5.7 2.7
vertex 11.5 5.7 2.7
vertex 11.5 -5.7 2.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11.5 -5.7 3.3
vertex -11.5 -5.7 2.7
vertex 11.5 -5.7 3.3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11.5 -5.7 2.7
vertex 11.5 -5.7 2.7
vertex 11.5 -5.7 3.3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11.5 5.7 3.3
vertex 11.5 5.7 2.7
vertex -11.5 5.7 3.3
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11.5 5.7 2.7
vertex -11.5 5.7 2.7
vertex -11.5 5.7 3.3
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11.5 -5.7 7.5
vertex 11.5 -5.7 6.9
vertex 11.5 5.7 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 11.5 -5.7 6.9
vertex 11.5 5.7 6.9
vertex 11.5 5.7 7.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -11.5 5.7 7.5
vertex -11.5 5.7 6.9
vertex -11.5 -5.7 7.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -11.5 5.7 6.9
vertex -11.5 -5.7 6.9
vertex -11.5 -5.7 7.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.5 5.7 7.5
vertex -11.5 -5.7 7.5
vertex 11.5 5.7 7.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -11.5 -5.7 7.5
vertex 11.5 -5.7 7.5
vertex 11.5 5.7 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.5 -5.7 6.9
vertex -11.5 5.7 6.9
vertex 11.5 -5.7 6.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -11.5 5.7 6.9
vertex 11.5 5.7 6.9
vertex 11.5 -5.7 6.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11.5 -5.7 7.5
vertex -11.5 -5.7 6.9
vertex 11.5 -5.7 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -11.5 -5.7 6.9
vertex 11.5 -5.7 6.9
vertex 11.5 -5.7 7.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11.5 5.7 7.5
vertex 11.5 5.7 6.9
vertex -11.5 5.7 7.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 11.5 5.7 6.9
vertex -11.5 5.7 6.9
vertex -11.5 5.7 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10.5 5.5 6.9
vertex 10.5 5.5 3.3
vertex 10.5 5.7 6.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10.5 5.5 3.3
vertex 10.5 5.7 3.3
vertex 10.5 5.7 6.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -10.5 5.7 6.9
vertex -10.5 5.7 3.3
vertex -10.5 5.5 6.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -10.5 5.7 3.3
vertex -10.5 5.5 3.3
vertex -10.5 5.5 6.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -10.5 5.7 6.9
vertex -10.5 5.5 6.9
vertex 10.5 5.7 6.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -10.5 5.5 6.9
vertex 10.5 5.5 6.9
vertex 10.5 5.7 6.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.5 5.5 3.3
vertex -10.5 5.7 3.3
vertex 10.5 5.5 3.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.5 5.7 3.3
vertex 10.5 5.7 3.3
vertex 10.5 5.5 3.3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 5.5 6.9
vertex -10.5 5.5 3.3
vertex 10.5 5.5 6.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 5.5 3.3
vertex 10.5 5.5 3.3
vertex 10.5 5.5 6.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 5.7 6.9
vertex 10.5 5.7 3.3
vertex -10.5 5.7 6.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 5.7 3.3
vertex -10.5 5.7 3.3
vertex -10.5 5.7 6.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10.5 -5.7 6.9
vertex 10.5 -5.7 3.3
vertex 10.5 -5.5 6.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 10.5 -5.7 3.3
vertex 10.5 -5.5 3.3
vertex 10.5 -5.5 6.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -10.5 -5.5 6.9
vertex -10.5 -5.5 3.3
vertex -10.5 -5.7 6.9
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -10.5 -5.5 3.3
vertex -10.5 -5.7 3.3
vertex -10.5 -5.7 6.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -10.5 -5.5 6.9
vertex -10.5 -5.7 6.9
vertex 10.5 -5.5 6.9
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -10.5 -5.7 6.9
vertex 10.5 -5.7 6.9
vertex 10.5 -5.5 6.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.5 -5.7 3.3
vertex -10.5 -5.5 3.3
vertex 10.5 -5.7 3.3
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -10.5 -5.5 3.3
vertex 10.5 -5.5 3.3
vertex 10.5 -5.7 3.3
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 -5.7 6.9
vertex -10.5 -5.7 3.3
vertex 10.5 -5.7 6.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 -5.7 3.3
vertex 10.5 -5.7 3.3
vertex 10.5 -5.7 6.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 -5.5 6.9
vertex 10.5 -5.5 3.3
vertex -10.5 -5.5 6.9
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 -5.5 3.3
vertex -10.5 -5.5 3.3
vertex -10.5 -5.5 6.9
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.8 -4.3 8.2
vertex 3.8 -4.3 7.7
vertex 3.8 4.3 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 3.8 -4.3 7.7
vertex 3.8 4.3 7.7
vertex 3.8 4.3 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8.8 4.3 8.2
vertex -8.8 4.3 7.7
vertex -8.8 -4.3 8.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8.8 4.3 7.7
vertex -8.8 -4.3 7.7
vertex -8.8 -4.3 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8.8 4.3 8.2
vertex -8.8 -4.3 8.2
vertex 3.8 4.3 8.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8.8 -4.3 8.2
vertex 3.8 -4.3 8.2
vertex 3.8 4.3 8.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.8 -4.3 7.7
vertex -8.8 4.3 7.7
vertex 3.8 -4.3 7.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.8 4.3 7.7
vertex 3.8 4.3 7.7
vertex 3.8 -4.3 7.7
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.8 -4.3 8.2
vertex -8.8 -4.3 7.7
vertex 3.8 -4.3 8.2
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.8 -4.3 7.7
vertex 3.8 -4.3 7.7
vertex 3.8 -4.3 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 4.3 8.2
vertex 3.8 4.3 7.7
vertex -8.8 4.3 8.2
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 4.3 7.7
vertex -8.8 4.3 7.7
vertex -8.8 4.3 8.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.6 -2.8 9.5
vertex 2.6 -2.8 8.5
vertex 2.6 2.8 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 2.6 -2.8 8.5
vertex 2.6 2.8 8.5
vertex 2.6 2.8 9.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.6 2.8 9.5
vertex -4.6 2.8 8.5
vertex -4.6 -2.8 9.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.6 2.8 8.5
vertex -4.6 -2.8 8.5
vertex -4.6 -2.8 9.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.6 2.8 9.5
vertex -4.6 -2.8 9.5
vertex 2.6 2.8 9.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.6 -2.8 9.5
vertex 2.6 -2.8 9.5
vertex 2.6 2.8 9.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.6 -2.8 8.5
vertex -4.6 2.8 8.5
vertex 2.6 -2.8 8.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.6 2.8 8.5
vertex 2.6 2.8 8.5
vertex 2.6 -2.8 8.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.6 -2.8 9.5
vertex -4.6 -2.8 8.5
vertex 2.6 -2.8 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.6 -2.8 8.5
vertex 2.6 -2.8 8.5
vertex 2.6 -2.8 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.6 2.8 9.5
vertex 2.6 2.8 8.5
vertex -4.6 2.8 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 2.6 2.8 8.5
vertex -4.6 2.8 8.5
vertex -4.6 2.8 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.9 -3.7 9.5
vertex -6.9 -3.7 8.1
vertex -6.9 -0.7 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.9 -3.7 8.1
vertex -6.9 -0.7 8.1
vertex -6.9 -0.7 9.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8.1 -0.7 9.5
vertex -8.1 -0.7 8.1
vertex -8.1 -3.7 9.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -8.1 -0.7 8.1
vertex -8.1 -3.7 8.1
vertex -8.1 -3.7 9.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8.1 -0.7 9.5
vertex -8.1 -3.7 9.5
vertex -6.9 -0.7 9.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -8.1 -3.7 9.5
vertex -6.9 -3.7 9.5
vertex -6.9 -0.7 9.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.1 -3.7 8.1
vertex -8.1 -0.7 8.1
vertex -6.9 -3.7 8.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -8.1 -0.7 8.1
vertex -6.9 -0.7 8.1
vertex -6.9 -3.7 8.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.1 -3.7 9.5
vertex -8.1 -3.7 8.1
vertex -6.9 -3.7 9.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.1 -3.7 8.1
vertex -6.9 -3.7 8.1
vertex -6.9 -3.7 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.9 -0.7 9.5
vertex -6.9 -0.7 8.1
vertex -8.1 -0.7 9.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.9 -0.7 8.1
vertex -8.1 -0.7 8.1
vertex -8.1 -0.7 9.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.9 3.9 12.5
vertex -2.9 3.9 7.5
vertex -2.9 4.5 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.9 3.9 7.5
vertex -2.9 4.5 7.5
vertex -2.9 4.5 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.5 4.5 12.5
vertex -3.5 4.5 7.5
vertex -3.5 3.9 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.5 4.5 7.5
vertex -3.5 3.9 7.5
vertex -3.5 3.9 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 4.5 12.5
vertex -3.5 3.9 12.5
vertex -2.9 4.5 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 3.9 12.5
vertex -2.9 3.9 12.5
vertex -2.9 4.5 12.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.5 3.9 7.5
vertex -3.5 4.5 7.5
vertex -2.9 3.9 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.5 4.5 7.5
vertex -2.9 4.5 7.5
vertex -2.9 3.9 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 3.9 12.5
vertex -3.5 3.9 7.5
vertex -2.9 3.9 12.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 3.9 7.5
vertex -2.9 3.9 7.5
vertex -2.9 3.9 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.9 4.5 12.5
vertex -2.9 4.5 7.5
vertex -3.5 4.5 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.9 4.5 7.5
vertex -3.5 4.5 7.5
vertex -3.5 4.5 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.9 -4.5 12.5
vertex -2.9 -4.5 7.5
vertex -2.9 -3.9 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -2.9 -4.5 7.5
vertex -2.9 -3.9 7.5
vertex -2.9 -3.9 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.5 -3.9 12.5
vertex -3.5 -3.9 7.5
vertex -3.5 -4.5 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -3.5 -3.9 7.5
vertex -3.5 -4.5 7.5
vertex -3.5 -4.5 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 -3.9 12.5
vertex -3.5 -4.5 12.5
vertex -2.9 -3.9 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -3.5 -4.5 12.5
vertex -2.9 -4.5 12.5
vertex -2.9 -3.9 12.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.5 -4.5 7.5
vertex -3.5 -3.9 7.5
vertex -2.9 -4.5 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -3.5 -3.9 7.5
vertex -2.9 -3.9 7.5
vertex -2.9 -4.5 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -4.5 12.5
vertex -3.5 -4.5 7.5
vertex -2.9 -4.5 12.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -4.5 7.5
vertex -2.9 -4.5 7.5
vertex -2.9 -4.5 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.9 -3.9 12.5
vertex -2.9 -3.9 7.5
vertex -3.5 -3.9 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -2.9 -3.9 7.5
vertex -3.5 -3.9 7.5
vertex -3.5 -3.9 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.5 3.9 12.5
vertex 5.5 3.9 7.5
vertex 5.5 4.5 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.5 3.9 7.5
vertex 5.5 4.5 7.5
vertex 5.5 4.5 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.9 4.5 12.5
vertex 4.9 4.5 7.5
vertex 4.9 3.9 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.9 4.5 7.5
vertex 4.9 3.9 7.5
vertex 4.9 3.9 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.9 4.5 12.5
vertex 4.9 3.9 12.5
vertex 5.5 4.5 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.9 3.9 12.5
vertex 5.5 3.9 12.5
vertex 5.5 4.5 12.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.9 3.9 7.5
vertex 4.9 4.5 7.5
vertex 5.5 3.9 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.9 4.5 7.5
vertex 5.5 4.5 7.5
vertex 5.5 3.9 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.9 3.9 12.5
vertex 4.9 3.9 7.5
vertex 5.5 3.9 12.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.9 3.9 7.5
vertex 5.5 3.9 7.5
vertex 5.5 3.9 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.5 4.5 12.5
vertex 5.5 4.5 7.5
vertex 4.9 4.5 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.5 4.5 7.5
vertex 4.9 4.5 7.5
vertex 4.9 4.5 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.5 -4.5 12.5
vertex 5.5 -4.5 7.5
vertex 5.5 -3.9 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 5.5 -4.5 7.5
vertex 5.5 -3.9 7.5
vertex 5.5 -3.9 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.9 -3.9 12.5
vertex 4.9 -3.9 7.5
vertex 4.9 -4.5 12.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 4.9 -3.9 7.5
vertex 4.9 -4.5 7.5
vertex 4.9 -4.5 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.9 -3.9 12.5
vertex 4.9 -4.5 12.5
vertex 5.5 -3.9 12.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.9 -4.5 12.5
vertex 5.5 -4.5 12.5
vertex 5.5 -3.9 12.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.9 -4.5 7.5
vertex 4.9 -3.9 7.5
vertex 5.5 -4.5 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.9 -3.9 7.5
vertex 5.5 -3.9 7.5
vertex 5.5 -4.5 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.9 -4.5 12.5
vertex 4.9 -4.5 7.5
vertex 5.5 -4.5 12.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.9 -4.5 7.5
vertex 5.5 -4.5 7.5
vertex 5.5 -4.5 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.5 -3.9 12.5
vertex 5.5 -3.9 7.5
vertex 4.9 -3.9 12.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.5 -3.9 7.5
vertex 4.9 -3.9 7.5
vertex 4.9 -3.9 12.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.5 -5.2 12.8
vertex 6.5 -5.2 12.4
vertex 6.5 5.2 12.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 6.5 -5.2 12.4
vertex 6.5 5.2 12.4
vertex 6.5 5.2 12.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 5.2 12.8
vertex -4.5 5.2 12.4
vertex -4.5 -5.2 12.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -4.5 5.2 12.4
vertex -4.5 -5.2 12.4
vertex -4.5 -5.2 12.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 5.2 12.8
vertex -4.5 -5.2 12.8
vertex 6.5 5.2 12.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -4.5 -5.2 12.8
vertex 6.5 -5.2 12.8
vertex 6.5 5.2 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 -5.2 12.4
vertex -4.5 5.2 12.4
vertex 6.5 -5.2 12.4
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -4.5 5.2 12.4
vertex 6.5 5.2 12.4
vertex 6.5 -5.2 12.4
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -5.2 12.8
vertex -4.5 -5.2 12.4
vertex 6.5 -5.2 12.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -5.2 12.4
vertex 6.5 -5.2 12.4
vertex 6.5 -5.2 12.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.5 5.2 12.8
vertex 6.5 5.2 12.4
vertex -4.5 5.2 12.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 6.5 5.2 12.4
vertex -4.5 5.2 12.4
vertex -4.5 5.2 12.8
endloop
endfacet
facet normal 0.13 -0.99 0
outer loop
vertex 1 -3.8 16.8
vertex 1 -3.8 12.8
vertex 2 -3.7 16.8
endloop
endfacet
facet normal 0.13 -0.99 0
outer loop
vertex 1 -3.8 12.8
vertex 2 -3.7 12.8
vertex 2 -3.7 16.8
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 2 -3.7 16.8
vertex 2 -3.7 12.8
vertex 2.9 -3.3 16.8
endloop
endfacet
facet normal 0.38 -0.92 0
outer loop
vertex 2 -3.7 12.8
vertex 2.9 -3.3 12.8
vertex 2.9 -3.3 16.8
endloop
endfacet
facet normal 0.61 -0.79 0
outer loop
vertex 2.9 -3.3 16.8
vertex 2.9 -3.3 12.8
vertex 3.7 -2.7 16.8
endloop
endfacet
facet normal 0.61 -0.79 0
outer loop
vertex 2.9 -3.3 12.8
vertex 3.7 -2.7 12.8
vertex 3.7 -2.7 16.8
endloop
endfacet
facet normal 0.79 -0.61 0
outer loop
vertex 3.7 -2.7 16.8
vertex 3.7 -2.7 12.8
vertex 4.3 -1.9 16.8
endloop
endfacet
facet normal 0.79 -0.61 0
outer loop
vertex 3.7 -2.7 12.8
vertex 4.3 -1.9 12.8
vertex 4.3 -1.9 16.8
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex 4.3 -1.9 16.8
vertex 4.3 -1.9 12.8
vertex 4.7 -1 16.8
endloop
endfacet
facet normal 0.92 -0.38 0
outer loop
vertex 4.3 -1.9 12.8
vertex 4.7 -1 12.8
vertex 4.7 -1 16.8
endloop
endfacet
facet normal 0.99 -0.13 0
outer loop
vertex 4.7 -1 16.8
vertex 4.7 -1 12.8
vertex 4.8 0 16.8
endloop
endfacet
facet normal 0.99 -0.13 0
outer loop
vertex 4.7 -1 12.8
vertex 4.8 0 12.8
vertex 4.8 0 16.8
endloop
endfacet
facet normal 0.99 0.13 0
outer loop
vertex 4.8 0 16.8
vertex 4.8 0 12.8
vertex 4.7 1 16.8
endloop
endfacet
facet normal 0.99 0.13 0
outer loop
vertex 4.8 0 12.8
vertex 4.7 1 12.8
vertex 4.7 1 16.8
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 4.7 1 16.8
vertex 4.7 1 12.8
vertex 4.3 1.9 16.8
endloop
endfacet
facet normal 0.92 0.38 0
outer loop
vertex 4.7 1 12.8
vertex 4.3 1.9 12.8
vertex 4.3 1.9 16.8
endloop
endfacet
facet normal 0.79 0.61 0
outer loop
vertex 4.3 1.9 16.8
vertex 4.3 1.9 12.8
vertex 3.7 2.7 16.8
endloop
endfacet
facet normal 0.79 0.61 0
outer loop
vertex 4.3 1.9 12.8
vertex 3.7 2.7 12.8
vertex 3.7 2.7 16.8
endloop
endfacet
facet normal 0.61 0.79 0
outer loop
vertex 3.7 2.7 16.8
vertex 3.7 2.7 12.8
vertex 2.9 3.3 16.8
endloop
endfacet
facet normal 0.61 0.79 0
outer loop
vertex 3.7 2.7 12.8
vertex 2.9 3.3 12.8
vertex 2.9 3.3 16.8
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 2.9 3.3 16.8
vertex 2.9 3.3 12.8
vertex 2 3.7 16.8
endloop
endfacet
facet normal 0.38 0.92 0
outer loop
vertex 2.9 3.3 12.8
vertex 2 3.7 12.8
vertex 2 3.7 16.8
endloop
endfacet
facet normal 0.13 0.99 0
outer loop
vertex 2 3.7 16.8
vertex 2 3.7 12.8
vertex 1 3.8 16.8
endloop
endfacet
facet normal 0.13 0.99 0
outer loop
vertex 2 3.7 12.8
vertex 1 3.8 12.8
vertex 1 3.8 16.8
endloop
endfacet
facet normal -0.13 0.99 0
outer loop
vertex 1 3.8 16.8
vertex 1 3.8 12.8
vertex 0 3.7 16.8
endloop
endfacet
facet normal -0.13 0.99 0
outer loop
vertex 1 3.8 12.8
vertex 0 3.7 12.8
vertex 0 3.7 16.8
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 0 3.7 16.8
vertex 0 3.7 12.8
vertex -0.9 3.3 16.8
endloop
endfacet
facet normal -0.38 0.92 0
outer loop
vertex 0 3.7 12.8
vertex -0.9 3.3 12.8
vertex -0.9 3.3 16.8
endloop
endfacet
facet normal -0.61 0.79 0
outer loop
vertex -0.9 3.3 16.8
vertex -0.9 3.3 12.8
vertex -1.7 2.7 16.8
endloop
endfacet
facet normal -0.61 0.79 0
outer loop
vertex -0.9 3.3 12.8
vertex -1.7 2.7 12.8
vertex -1.7 2.7 16.8
endloop
endfacet
facet normal -0.79 0.61 0
outer loop
vertex -1.7 2.7 16.8
vertex -1.7 2.7 12.8
vertex -2.3 1.9 16.8
endloop
endfacet
facet normal -0.79 0.61 0
outer loop
vertex -1.7 2.7 12.8
vertex -2.3 1.9 12.8
vertex -2.3 1.9 16.8
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex -2.3 1.9 16.8
vertex -2.3 1.9 12.8
vertex -2.7 1 16.8
endloop
endfacet
facet normal -0.92 0.38 0
outer loop
vertex -2.3 1.9 12.8
vertex -2.7 1 12.8
vertex -2.7 1 16.8
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex -2.7 1 16.8
vertex -2.7 1 12.8
vertex -2.8 0 16.8
endloop
endfacet
facet normal -0.99 0.13 0
outer loop
vertex -2.7 1 12.8
vertex -2.8 0 12.8
vertex -2.8 0 16.8
endloop
endfacet
facet normal -0.99 -0.13 0
outer loop
vertex -2.8 0 16.8
vertex -2.8 0 12.8
vertex -2.7 -1 16.8
endloop
endfacet
facet normal -0.99 -0.13 0
outer loop
vertex -2.8 0 12.8
vertex -2.7 -1 12.8
vertex -2.7 -1 16.8
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -2.7 -1 16.8
vertex -2.7 -1 12.8
vertex -2.3 -1.9 16.8
endloop
endfacet
facet normal -0.92 -0.38 0
outer loop
vertex -2.7 -1 12.8
vertex -2.3 -1.9 12.8
vertex -2.3 -1.9 16.8
endloop
endfacet
facet normal -0.79 -0.61 0
outer loop
vertex -2.3 -1.9 16.8
vertex -2.3 -1.9 12.8
vertex -1.7 -2.7 16.8
endloop
endfacet
facet normal -0.79 -0.61 0
outer loop
vertex -2.3 -1.9 12.8
vertex -1.7 -2.7 12.8
vertex -1.7 -2.7 16.8
endloop
endfacet
facet normal -0.61 -0.79 0
outer loop
vertex -1.7 -2.7 16.8
vertex -1.7 -2.7 12.8
vertex -0.9 -3.3 16.8
endloop
endfacet
facet normal -0.61 -0.79 0
outer loop
vertex -1.7 -2.7 12.8
vertex -0.9 -3.3 12.8
vertex -0.9 -3.3 16.8
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex -0.9 -3.3 16.8
vertex -0.9 -3.3 12.8
vertex 0 -3.7 16.8
endloop
endfacet
facet normal -0.38 -0.92 0
outer loop
vertex -0.9 -3.3 12.8
vertex 0 -3.7 12.8
vertex 0 -3.7 16.8
endloop
endfacet
facet normal -0.13 -0.99 0
outer loop
vertex 0 -3.7 16.8
vertex 0 -3.7 12.8
vertex 1 -3.8 16.8
endloop
endfacet
facet normal -0.13 -0.99 0
outer loop
vertex 0 -3.7 12.8
vertex 1 -3.8 12.8
vertex 1 -3.8 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 -3.8 16.8
vertex 2 -3.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 -3.7 16.8
vertex 2.9 -3.3 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.9 -3.3 16.8
vertex 3.7 -2.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.7 -2.7 16.8
vertex 4.3 -1.9 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 -1.9 16.8
vertex 4.7 -1 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.7 -1 16.8
vertex 4.8 0 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.8 0 16.8
vertex 4.7 1 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.7 1 16.8
vertex 4.3 1.9 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 4.3 1.9 16.8
vertex 3.7 2.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 3.7 2.7 16.8
vertex 2.9 3.3 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.9 3.3 16.8
vertex 2 3.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2 3.7 16.8
vertex 1 3.8 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 3.8 16.8
vertex 0 3.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 3.7 16.8
vertex -0.9 3.3 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 3.3 16.8
vertex -1.7 2.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.7 2.7 16.8
vertex -2.3 1.9 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.3 1.9 16.8
vertex -2.7 1 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 1 16.8
vertex -2.8 0 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.8 0 16.8
vertex -2.7 -1 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.7 -1 16.8
vertex -2.3 -1.9 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -2.3 -1.9 16.8
vertex -1.7 -2.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -1.7 -2.7 16.8
vertex -0.9 -3.3 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.9 -3.3 16.8
vertex 0 -3.7 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0 -3.7 16.8
vertex 1 -3.8 16.8
vertex 1 0 16.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2 -3.7 12.8
vertex 1 -3.8 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.9 -3.3 12.8
vertex 2 -3.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.7 -2.7 12.8
vertex 2.9 -3.3 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 -1.9 12.8
vertex 3.7 -2.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.7 -1 12.8
vertex 4.3 -1.9 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.8 0 12.8
vertex 4.7 -1 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.7 1 12.8
vertex 4.8 0 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 4.3 1.9 12.8
vertex 4.7 1 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 3.7 2.7 12.8
vertex 4.3 1.9 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.9 3.3 12.8
vertex 3.7 2.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2 3.7 12.8
vertex 2.9 3.3 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 3.8 12.8
vertex 2 3.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 3.7 12.8
vertex 1 3.8 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 3.3 12.8
vertex 0 3.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.7 2.7 12.8
vertex -0.9 3.3 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.3 1.9 12.8
vertex -1.7 2.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 1 12.8
vertex -2.3 1.9 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.8 0 12.8
vertex -2.7 1 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.7 -1 12.8
vertex -2.8 0 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -2.3 -1.9 12.8
vertex -2.7 -1 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -1.7 -2.7 12.8
vertex -2.3 -1.9 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.9 -3.3 12.8
vertex -1.7 -2.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0 -3.7 12.8
vertex -0.9 -3.3 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 -3.8 12.8
vertex 0 -3.7 12.8
vertex 1 0 12.8
endloop
endfacet
facet normal 0.26 -0.97 0
outer loop
vertex 1 -1.4 17.1
vertex 1 -1.4 16.7
vertex 1.7 -1.2 17.1
endloop
endfacet
facet normal 0.26 -0.97 0
outer loop
vertex 1 -1.4 16.7
vertex 1.7 -1.2 16.7
vertex 1.7 -1.2 17.1
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 1.7 -1.2 17.1
vertex 1.7 -1.2 16.7
vertex 2.2 -0.7 17.1
endloop
endfacet
facet normal 0.71 -0.71 0
outer loop
vertex 1.7 -1.2 16.7
vertex 2.2 -0.7 16.7
vertex 2.2 -0.7 17.1
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 2.2 -0.7 17.1
vertex 2.2 -0.7 16.7
vertex 2.4 0 17.1
endloop
endfacet
facet normal 0.97 -0.26 0
outer loop
vertex 2.2 -0.7 16.7
vertex 2.4 0 16.7
vertex 2.4 0 17.1
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 2.4 0 17.1
vertex 2.4 0 16.7
vertex 2.2 0.7 17.1
endloop
endfacet
facet normal 0.97 0.26 0
outer loop
vertex 2.4 0 16.7
vertex 2.2 0.7 16.7
vertex 2.2 0.7 17.1
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 2.2 0.7 17.1
vertex 2.2 0.7 16.7
vertex 1.7 1.2 17.1
endloop
endfacet
facet normal 0.71 0.71 0
outer loop
vertex 2.2 0.7 16.7
vertex 1.7 1.2 16.7
vertex 1.7 1.2 17.1
endloop
endfacet
facet normal 0.26 0.97 0
outer loop
vertex 1.7 1.2 17.1
vertex 1.7 1.2 16.7
vertex 1 1.4 17.1
endloop
endfacet
facet normal 0.26 0.97 0
outer loop
vertex 1.7 1.2 16.7
vertex 1 1.4 16.7
vertex 1 1.4 17.1
endloop
endfacet
facet normal -0.26 0.97 0
outer loop
vertex 1 1.4 17.1
vertex 1 1.4 16.7
vertex 0.3 1.2 17.1
endloop
endfacet
facet normal -0.26 0.97 0
outer loop
vertex 1 1.4 16.7
vertex 0.3 1.2 16.7
vertex 0.3 1.2 17.1
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 0.3 1.2 17.1
vertex 0.3 1.2 16.7
vertex -0.2 0.7 17.1
endloop
endfacet
facet normal -0.71 0.71 0
outer loop
vertex 0.3 1.2 16.7
vertex -0.2 0.7 16.7
vertex -0.2 0.7 17.1
endloop
endfacet
facet normal -0.97 0.26 0
outer loop
vertex -0.2 0.7 17.1
vertex -0.2 0.7 16.7
vertex -0.4 0 17.1
endloop
endfacet
facet normal -0.97 0.26 0
outer loop
vertex -0.2 0.7 16.7
vertex -0.4 0 16.7
vertex -0.4 0 17.1
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -0.4 0 17.1
vertex -0.4 0 16.7
vertex -0.2 -0.7 17.1
endloop
endfacet
facet normal -0.97 -0.26 0
outer loop
vertex -0.4 0 16.7
vertex -0.2 -0.7 16.7
vertex -0.2 -0.7 17.1
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -0.2 -0.7 17.1
vertex -0.2 -0.7 16.7
vertex 0.3 -1.2 17.1
endloop
endfacet
facet normal -0.71 -0.71 0
outer loop
vertex -0.2 -0.7 16.7
vertex 0.3 -1.2 16.7
vertex 0.3 -1.2 17.1
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex 0.3 -1.2 17.1
vertex 0.3 -1.2 16.7
vertex 1 -1.4 17.1
endloop
endfacet
facet normal -0.26 -0.97 0
outer loop
vertex 0.3 -1.2 16.7
vertex 1 -1.4 16.7
vertex 1 -1.4 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 -1.4 17.1
vertex 1.7 -1.2 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.7 -1.2 17.1
vertex 2.2 -0.7 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.2 -0.7 17.1
vertex 2.4 0 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.4 0 17.1
vertex 2.2 0.7 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 2.2 0.7 17.1
vertex 1.7 1.2 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1.7 1.2 17.1
vertex 1 1.4 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 1 1.4 17.1
vertex 0.3 1.2 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.3 1.2 17.1
vertex -0.2 0.7 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.2 0.7 17.1
vertex -0.4 0 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.4 0 17.1
vertex -0.2 -0.7 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -0.2 -0.7 17.1
vertex 0.3 -1.2 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 0.3 -1.2 17.1
vertex 1 -1.4 17.1
vertex 1 0 17.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.7 -1.2 16.7
vertex 1 -1.4 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.2 -0.7 16.7
vertex 1.7 -1.2 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.4 0 16.7
vertex 2.2 -0.7 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 2.2 0.7 16.7
vertex 2.4 0 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1.7 1.2 16.7
vertex 2.2 0.7 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 1.4 16.7
vertex 1.7 1.2 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.3 1.2 16.7
vertex 1 1.4 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.2 0.7 16.7
vertex 0.3 1.2 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.4 0 16.7
vertex -0.2 0.7 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -0.2 -0.7 16.7
vertex -0.4 0 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 0.3 -1.2 16.7
vertex -0.2 -0.7 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 1 -1.4 16.7
vertex 0.3 -1.2 16.7
vertex 1 0 16.7
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12.3 -3.1 7.5
vertex 12.3 -3.1 4.9
vertex 12.3 3.1 7.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 12.3 -3.1 4.9
vertex 12.3 3.1 4.9
vertex 12.3 3.1 7.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10.9 3.1 7.5
vertex 10.9 3.1 4.9
vertex 10.9 -3.1 7.5
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 10.9 3.1 4.9
vertex 10.9 -3.1 4.9
vertex 10.9 -3.1 7.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10.9 3.1 7.5
vertex 10.9 -3.1 7.5
vertex 12.3 3.1 7.5
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 10.9 -3.1 7.5
vertex 12.3 -3.1 7.5
vertex 12.3 3.1 7.5
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.9 -3.1 4.9
vertex 10.9 3.1 4.9
vertex 12.3 -3.1 4.9
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 10.9 3.1 4.9
vertex 12.3 3.1 4.9
vertex 12.3 -3.1 4.9
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.9 -3.1 7.5
vertex 10.9 -3.1 4.9
vertex 12.3 -3.1 7.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.9 -3.1 4.9
vertex 12.3 -3.1 4.9
vertex 12.3 -3.1 7.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12.3 3.1 7.5
vertex 12.3 3.1 4.9
vertex 10.9 3.1 7.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 12.3 3.1 4.9
vertex 10.9 3.1 4.9
vertex 10.9 3.1 7.5
endloop
endfacet
facet normal 0 -0.95 0.31
outer loop
vertex 12.2 -1 6.2
vertex 13 -1 6.2
vertex 12.2 -0.8 6.8
endloop
endfacet
facet normal 0 -0.95 0.31
outer loop
vertex 13 -1 6.2
vertex 13 -0.8 6.8
vertex 12.2 -0.8 6.8
endloop
endfacet
facet normal 0 -0.59 0.81
outer loop
vertex 12.2 -0.8 6.8
vertex 13 -0.8 6.8
vertex 12.2 -0.3 7.2
endloop
endfacet
facet normal 0 -0.59 0.81
outer loop
vertex 13 -0.8 6.8
vertex 13 -0.3 7.2
vertex 12.2 -0.3 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 12.2 -0.3 7.2
vertex 13 -0.3 7.2
vertex 12.2 0.3 7.2
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 13 -0.3 7.2
vertex 13 0.3 7.2
vertex 12.2 0.3 7.2
endloop
endfacet
facet normal 0 0.59 0.81
outer loop
vertex 12.2 0.3 7.2
vertex 13 0.3 7.2
vertex 12.2 0.8 6.8
endloop
endfacet
facet normal 0 0.59 0.81
outer loop
vertex 13 0.3 7.2
vertex 13 0.8 6.8
vertex 12.2 0.8 6.8
endloop
endfacet
facet normal 0 0.95 0.31
outer loop
vertex 12.2 0.8 6.8
vertex 13 0.8 6.8
vertex 12.2 1 6.2
endloop
endfacet
facet normal 0 0.95 0.31
outer loop
vertex 13 0.8 6.8
vertex 13 1 6.2
vertex 12.2 1 6.2
endloop
endfacet
facet normal 0 0.95 -0.31
outer loop
vertex 12.2 1 6.2
vertex 13 1 6.2
vertex 12.2 0.8 5.6
endloop
endfacet
facet normal 0 0.95 -0.31
outer loop
vertex 13 1 6.2
vertex 13 0.8 5.6
vertex 12.2 0.8 5.6
endloop
endfacet
facet normal 0 0.59 -0.81
outer loop
vertex 12.2 0.8 5.6
vertex 13 0.8 5.6
vertex 12.2 0.3 5.2
endloop
endfacet
facet normal 0 0.59 -0.81
outer loop
vertex 13 0.8 5.6
vertex 13 0.3 5.2
vertex 12.2 0.3 5.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 12.2 0.3 5.2
vertex 13 0.3 5.2
vertex 12.2 -0.3 5.2
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 13 0.3 5.2
vertex 13 -0.3 5.2
vertex 12.2 -0.3 5.2
endloop
endfacet
facet normal 0 -0.59 -0.81
outer loop
vertex 12.2 -0.3 5.2
vertex 13 -0.3 5.2
vertex 12.2 -0.8 5.6
endloop
endfacet
facet normal 0 -0.59 -0.81
outer loop
vertex 13 -0.3 5.2
vertex 13 -0.8 5.6
vertex 12.2 -0.8 5.6
endloop
endfacet
facet normal 0 -0.95 -0.31
outer loop
vertex 12.2 -0.8 5.6
vertex 13 -0.8 5.6
vertex 12.2 -1 6.2
endloop
endfacet
facet normal 0 -0.95 -0.31
outer loop
vertex 13 -0.8 5.6
vertex 13 -1 6.2
vertex 12.2 -1 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 -1 6.2
vertex 12.2 -0.8 6.8
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 -0.8 6.8
vertex 12.2 -0.3 7.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 -0.3 7.2
vertex 12.2 0.3 7.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 0.3 7.2
vertex 12.2 0.8 6.8
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 0.8 6.8
vertex 12.2 1 6.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 1 6.2
vertex 12.2 0.8 5.6
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 0.8 5.6
vertex 12.2 0.3 5.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 0.3 5.2
vertex 12.2 -0.3 5.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 -0.3 5.2
vertex 12.2 -0.8 5.6
vertex 12.2 0 6.2
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 12.2 -0.8 5.6
vertex 12.2 -1 6.2
vertex 12.2 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 -0.8 6.8
vertex 13 -1 6.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 -0.3 7.2
vertex 13 -0.8 6.8
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 0.3 7.2
vertex 13 -0.3 7.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 0.8 6.8
vertex 13 0.3 7.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 1 6.2
vertex 13 0.8 6.8
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 0.8 5.6
vertex 13 1 6.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 0.3 5.2
vertex 13 0.8 5.6
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 -0.3 5.2
vertex 13 0.3 5.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 -0.8 5.6
vertex 13 -0.3 5.2
vertex 13 0 6.2
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 13 -1 6.2
vertex 13 -0.8 5.6
vertex 13 0 6.2
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex -7 6.6 0
vertex -7 10.6 0
vertex -5.7 6.6 0.3
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex -7 10.6 0
vertex -5.7 10.6 0.3
vertex -5.7 6.6 0.3
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex -5.7 6.6 0.3
vertex -5.7 10.6 0.3
vertex -4.5 6.6 1
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex -5.7 10.6 0.3
vertex -4.5 10.6 1
vertex -4.5 6.6 1
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex -4.5 6.6 1
vertex -4.5 10.6 1
vertex -3.8 6.6 2.2
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex -4.5 10.6 1
vertex -3.8 10.6 2.2
vertex -3.8 6.6 2.2
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex -3.8 6.6 2.2
vertex -3.8 10.6 2.2
vertex -3.5 6.6 3.5
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex -3.8 10.6 2.2
vertex -3.5 10.6 3.5
vertex -3.5 6.6 3.5
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex -3.5 6.6 3.5
vertex -3.5 10.6 3.5
vertex -3.8 6.6 4.8
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex -3.5 10.6 3.5
vertex -3.8 10.6 4.8
vertex -3.8 6.6 4.8
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex -3.8 6.6 4.8
vertex -3.8 10.6 4.8
vertex -4.5 6.6 6
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex -3.8 10.6 4.8
vertex -4.5 10.6 6
vertex -4.5 6.6 6
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex -4.5 6.6 6
vertex -4.5 10.6 6
vertex -5.7 6.6 6.7
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex -4.5 10.6 6
vertex -5.7 10.6 6.7
vertex -5.7 6.6 6.7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex -5.7 6.6 6.7
vertex -5.7 10.6 6.7
vertex -7 6.6 7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex -5.7 10.6 6.7
vertex -7 10.6 7
vertex -7 6.6 7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex -7 6.6 7
vertex -7 10.6 7
vertex -8.3 6.6 6.7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex -7 10.6 7
vertex -8.3 10.6 6.7
vertex -8.3 6.6 6.7
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex -8.3 6.6 6.7
vertex -8.3 10.6 6.7
vertex -9.5 6.6 6
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex -8.3 10.6 6.7
vertex -9.5 10.6 6
vertex -9.5 6.6 6
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex -9.5 6.6 6
vertex -9.5 10.6 6
vertex -10.2 6.6 4.8
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex -9.5 10.6 6
vertex -10.2 10.6 4.8
vertex -10.2 6.6 4.8
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex -10.2 6.6 4.8
vertex -10.2 10.6 4.8
vertex -10.5 6.6 3.5
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex -10.2 10.6 4.8
vertex -10.5 10.6 3.5
vertex -10.5 6.6 3.5
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex -10.5 6.6 3.5
vertex -10.5 10.6 3.5
vertex -10.2 6.6 2.2
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex -10.5 10.6 3.5
vertex -10.2 10.6 2.2
vertex -10.2 6.6 2.2
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex -10.2 6.6 2.2
vertex -10.2 10.6 2.2
vertex -9.5 6.6 1
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex -10.2 10.6 2.2
vertex -9.5 10.6 1
vertex -9.5 6.6 1
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex -9.5 6.6 1
vertex -9.5 10.6 1
vertex -8.3 6.6 0.3
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex -9.5 10.6 1
vertex -8.3 10.6 0.3
vertex -8.3 6.6 0.3
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex -8.3 6.6 0.3
vertex -8.3 10.6 0.3
vertex -7 6.6 0
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex -8.3 10.6 0.3
vertex -7 10.6 0
vertex -7 6.6 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 6.6 0
vertex -5.7 6.6 0.3
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.7 6.6 0.3
vertex -4.5 6.6 1
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 6.6 1
vertex -3.8 6.6 2.2
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 6.6 2.2
vertex -3.5 6.6 3.5
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 6.6 3.5
vertex -3.8 6.6 4.8
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 6.6 4.8
vertex -4.5 6.6 6
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 6.6 6
vertex -5.7 6.6 6.7
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.7 6.6 6.7
vertex -7 6.6 7
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 6.6 7
vertex -8.3 6.6 6.7
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.3 6.6 6.7
vertex -9.5 6.6 6
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.5 6.6 6
vertex -10.2 6.6 4.8
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.2 6.6 4.8
vertex -10.5 6.6 3.5
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 6.6 3.5
vertex -10.2 6.6 2.2
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.2 6.6 2.2
vertex -9.5 6.6 1
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.5 6.6 1
vertex -8.3 6.6 0.3
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.3 6.6 0.3
vertex -7 6.6 0
vertex -7 6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.7 10.6 0.3
vertex -7 10.6 0
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.5 10.6 1
vertex -5.7 10.6 0.3
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.8 10.6 2.2
vertex -4.5 10.6 1
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 10.6 3.5
vertex -3.8 10.6 2.2
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.8 10.6 4.8
vertex -3.5 10.6 3.5
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.5 10.6 6
vertex -3.8 10.6 4.8
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.7 10.6 6.7
vertex -4.5 10.6 6
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 10.6 7
vertex -5.7 10.6 6.7
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.3 10.6 6.7
vertex -7 10.6 7
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.5 10.6 6
vertex -8.3 10.6 6.7
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.2 10.6 4.8
vertex -9.5 10.6 6
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.5 10.6 3.5
vertex -10.2 10.6 4.8
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.2 10.6 2.2
vertex -10.5 10.6 3.5
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.5 10.6 1
vertex -10.2 10.6 2.2
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.3 10.6 0.3
vertex -9.5 10.6 1
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 10.6 0
vertex -8.3 10.6 0.3
vertex -7 10.6 3.5
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex -7 6.3 1.5
vertex -7 10.9 1.5
vertex -5.6 6.3 2.1
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex -7 10.9 1.5
vertex -5.6 10.9 2.1
vertex -5.6 6.3 2.1
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex -5.6 6.3 2.1
vertex -5.6 10.9 2.1
vertex -5 6.3 3.5
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex -5.6 10.9 2.1
vertex -5 10.9 3.5
vertex -5 6.3 3.5
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex -5 6.3 3.5
vertex -5 10.9 3.5
vertex -5.6 6.3 4.9
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex -5 10.9 3.5
vertex -5.6 10.9 4.9
vertex -5.6 6.3 4.9
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex -5.6 6.3 4.9
vertex -5.6 10.9 4.9
vertex -7 6.3 5.5
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex -5.6 10.9 4.9
vertex -7 10.9 5.5
vertex -7 6.3 5.5
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex -7 6.3 5.5
vertex -7 10.9 5.5
vertex -8.4 6.3 4.9
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex -7 10.9 5.5
vertex -8.4 10.9 4.9
vertex -8.4 6.3 4.9
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex -8.4 6.3 4.9
vertex -8.4 10.9 4.9
vertex -9 6.3 3.5
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex -8.4 10.9 4.9
vertex -9 10.9 3.5
vertex -9 6.3 3.5
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex -9 6.3 3.5
vertex -9 10.9 3.5
vertex -8.4 6.3 2.1
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex -9 10.9 3.5
vertex -8.4 10.9 2.1
vertex -8.4 6.3 2.1
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex -8.4 6.3 2.1
vertex -8.4 10.9 2.1
vertex -7 6.3 1.5
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex -8.4 10.9 2.1
vertex -7 10.9 1.5
vertex -7 6.3 1.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 6.3 1.5
vertex -5.6 6.3 2.1
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.6 6.3 2.1
vertex -5 6.3 3.5
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5 6.3 3.5
vertex -5.6 6.3 4.9
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.6 6.3 4.9
vertex -7 6.3 5.5
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 6.3 5.5
vertex -8.4 6.3 4.9
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.4 6.3 4.9
vertex -9 6.3 3.5
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9 6.3 3.5
vertex -8.4 6.3 2.1
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.4 6.3 2.1
vertex -7 6.3 1.5
vertex -7 6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.6 10.9 2.1
vertex -7 10.9 1.5
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5 10.9 3.5
vertex -5.6 10.9 2.1
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.6 10.9 4.9
vertex -5 10.9 3.5
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 10.9 5.5
vertex -5.6 10.9 4.9
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.4 10.9 4.9
vertex -7 10.9 5.5
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9 10.9 3.5
vertex -8.4 10.9 4.9
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.4 10.9 2.1
vertex -9 10.9 3.5
vertex -7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 10.9 1.5
vertex -8.4 10.9 2.1
vertex -7 10.9 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.7 3 3.8
vertex -6.7 3 3.1
vertex -6.7 7 3.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.7 3 3.1
vertex -6.7 7 3.1
vertex -6.7 7 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.4 7 3.8
vertex -7.4 7 3.1
vertex -7.4 3 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.4 7 3.1
vertex -7.4 3 3.1
vertex -7.4 3 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.4 7 3.8
vertex -7.4 3 3.8
vertex -6.7 7 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.4 3 3.8
vertex -6.7 3 3.8
vertex -6.7 7 3.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.4 3 3.1
vertex -7.4 7 3.1
vertex -6.7 3 3.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.4 7 3.1
vertex -6.7 7 3.1
vertex -6.7 3 3.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.4 3 3.8
vertex -7.4 3 3.1
vertex -6.7 3 3.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.4 3 3.1
vertex -6.7 3 3.1
vertex -6.7 3 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.7 7 3.8
vertex -6.7 7 3.1
vertex -7.4 7 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.7 7 3.1
vertex -7.4 7 3.1
vertex -7.4 7 3.8
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex -7 -10.6 0
vertex -7 -6.6 0
vertex -5.7 -10.6 0.3
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex -7 -6.6 0
vertex -5.7 -6.6 0.3
vertex -5.7 -10.6 0.3
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex -5.7 -10.6 0.3
vertex -5.7 -6.6 0.3
vertex -4.5 -10.6 1
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex -5.7 -6.6 0.3
vertex -4.5 -6.6 1
vertex -4.5 -10.6 1
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex -4.5 -10.6 1
vertex -4.5 -6.6 1
vertex -3.8 -10.6 2.2
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex -4.5 -6.6 1
vertex -3.8 -6.6 2.2
vertex -3.8 -10.6 2.2
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex -3.8 -10.6 2.2
vertex -3.8 -6.6 2.2
vertex -3.5 -10.6 3.5
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex -3.8 -6.6 2.2
vertex -3.5 -6.6 3.5
vertex -3.5 -10.6 3.5
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex -3.5 -10.6 3.5
vertex -3.5 -6.6 3.5
vertex -3.8 -10.6 4.8
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex -3.5 -6.6 3.5
vertex -3.8 -6.6 4.8
vertex -3.8 -10.6 4.8
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex -3.8 -10.6 4.8
vertex -3.8 -6.6 4.8
vertex -4.5 -10.6 6
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex -3.8 -6.6 4.8
vertex -4.5 -6.6 6
vertex -4.5 -10.6 6
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex -4.5 -10.6 6
vertex -4.5 -6.6 6
vertex -5.7 -10.6 6.7
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex -4.5 -6.6 6
vertex -5.7 -6.6 6.7
vertex -5.7 -10.6 6.7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex -5.7 -10.6 6.7
vertex -5.7 -6.6 6.7
vertex -7 -10.6 7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex -5.7 -6.6 6.7
vertex -7 -6.6 7
vertex -7 -10.6 7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex -7 -10.6 7
vertex -7 -6.6 7
vertex -8.3 -10.6 6.7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex -7 -6.6 7
vertex -8.3 -6.6 6.7
vertex -8.3 -10.6 6.7
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex -8.3 -10.6 6.7
vertex -8.3 -6.6 6.7
vertex -9.5 -10.6 6
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex -8.3 -6.6 6.7
vertex -9.5 -6.6 6
vertex -9.5 -10.6 6
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex -9.5 -10.6 6
vertex -9.5 -6.6 6
vertex -10.2 -10.6 4.8
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex -9.5 -6.6 6
vertex -10.2 -6.6 4.8
vertex -10.2 -10.6 4.8
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex -10.2 -10.6 4.8
vertex -10.2 -6.6 4.8
vertex -10.5 -10.6 3.5
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex -10.2 -6.6 4.8
vertex -10.5 -6.6 3.5
vertex -10.5 -10.6 3.5
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex -10.5 -10.6 3.5
vertex -10.5 -6.6 3.5
vertex -10.2 -10.6 2.2
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex -10.5 -6.6 3.5
vertex -10.2 -6.6 2.2
vertex -10.2 -10.6 2.2
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex -10.2 -10.6 2.2
vertex -10.2 -6.6 2.2
vertex -9.5 -10.6 1
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex -10.2 -6.6 2.2
vertex -9.5 -6.6 1
vertex -9.5 -10.6 1
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex -9.5 -10.6 1
vertex -9.5 -6.6 1
vertex -8.3 -10.6 0.3
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex -9.5 -6.6 1
vertex -8.3 -6.6 0.3
vertex -8.3 -10.6 0.3
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex -8.3 -10.6 0.3
vertex -8.3 -6.6 0.3
vertex -7 -10.6 0
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex -8.3 -6.6 0.3
vertex -7 -6.6 0
vertex -7 -10.6 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -10.6 0
vertex -5.7 -10.6 0.3
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.7 -10.6 0.3
vertex -4.5 -10.6 1
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -10.6 1
vertex -3.8 -10.6 2.2
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -10.6 2.2
vertex -3.5 -10.6 3.5
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.5 -10.6 3.5
vertex -3.8 -10.6 4.8
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -3.8 -10.6 4.8
vertex -4.5 -10.6 6
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -4.5 -10.6 6
vertex -5.7 -10.6 6.7
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.7 -10.6 6.7
vertex -7 -10.6 7
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -10.6 7
vertex -8.3 -10.6 6.7
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.3 -10.6 6.7
vertex -9.5 -10.6 6
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.5 -10.6 6
vertex -10.2 -10.6 4.8
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.2 -10.6 4.8
vertex -10.5 -10.6 3.5
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.5 -10.6 3.5
vertex -10.2 -10.6 2.2
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -10.2 -10.6 2.2
vertex -9.5 -10.6 1
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9.5 -10.6 1
vertex -8.3 -10.6 0.3
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.3 -10.6 0.3
vertex -7 -10.6 0
vertex -7 -10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.7 -6.6 0.3
vertex -7 -6.6 0
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.5 -6.6 1
vertex -5.7 -6.6 0.3
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.8 -6.6 2.2
vertex -4.5 -6.6 1
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.5 -6.6 3.5
vertex -3.8 -6.6 2.2
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -3.8 -6.6 4.8
vertex -3.5 -6.6 3.5
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -4.5 -6.6 6
vertex -3.8 -6.6 4.8
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.7 -6.6 6.7
vertex -4.5 -6.6 6
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 -6.6 7
vertex -5.7 -6.6 6.7
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.3 -6.6 6.7
vertex -7 -6.6 7
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.5 -6.6 6
vertex -8.3 -6.6 6.7
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.2 -6.6 4.8
vertex -9.5 -6.6 6
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.5 -6.6 3.5
vertex -10.2 -6.6 4.8
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -10.2 -6.6 2.2
vertex -10.5 -6.6 3.5
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9.5 -6.6 1
vertex -10.2 -6.6 2.2
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.3 -6.6 0.3
vertex -9.5 -6.6 1
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 -6.6 0
vertex -8.3 -6.6 0.3
vertex -7 -6.6 3.5
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex -7 -10.9 1.5
vertex -7 -6.3 1.5
vertex -5.6 -10.9 2.1
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex -7 -6.3 1.5
vertex -5.6 -6.3 2.1
vertex -5.6 -10.9 2.1
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex -5.6 -10.9 2.1
vertex -5.6 -6.3 2.1
vertex -5 -10.9 3.5
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex -5.6 -6.3 2.1
vertex -5 -6.3 3.5
vertex -5 -10.9 3.5
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex -5 -10.9 3.5
vertex -5 -6.3 3.5
vertex -5.6 -10.9 4.9
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex -5 -6.3 3.5
vertex -5.6 -6.3 4.9
vertex -5.6 -10.9 4.9
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex -5.6 -10.9 4.9
vertex -5.6 -6.3 4.9
vertex -7 -10.9 5.5
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex -5.6 -6.3 4.9
vertex -7 -6.3 5.5
vertex -7 -10.9 5.5
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex -7 -10.9 5.5
vertex -7 -6.3 5.5
vertex -8.4 -10.9 4.9
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex -7 -6.3 5.5
vertex -8.4 -6.3 4.9
vertex -8.4 -10.9 4.9
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex -8.4 -10.9 4.9
vertex -8.4 -6.3 4.9
vertex -9 -10.9 3.5
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex -8.4 -6.3 4.9
vertex -9 -6.3 3.5
vertex -9 -10.9 3.5
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex -9 -10.9 3.5
vertex -9 -6.3 3.5
vertex -8.4 -10.9 2.1
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex -9 -6.3 3.5
vertex -8.4 -6.3 2.1
vertex -8.4 -10.9 2.1
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex -8.4 -10.9 2.1
vertex -8.4 -6.3 2.1
vertex -7 -10.9 1.5
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex -8.4 -6.3 2.1
vertex -7 -6.3 1.5
vertex -7 -10.9 1.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -10.9 1.5
vertex -5.6 -10.9 2.1
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.6 -10.9 2.1
vertex -5 -10.9 3.5
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5 -10.9 3.5
vertex -5.6 -10.9 4.9
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -5.6 -10.9 4.9
vertex -7 -10.9 5.5
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7 -10.9 5.5
vertex -8.4 -10.9 4.9
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.4 -10.9 4.9
vertex -9 -10.9 3.5
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -9 -10.9 3.5
vertex -8.4 -10.9 2.1
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -8.4 -10.9 2.1
vertex -7 -10.9 1.5
vertex -7 -10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.6 -6.3 2.1
vertex -7 -6.3 1.5
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5 -6.3 3.5
vertex -5.6 -6.3 2.1
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -5.6 -6.3 4.9
vertex -5 -6.3 3.5
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 -6.3 5.5
vertex -5.6 -6.3 4.9
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.4 -6.3 4.9
vertex -7 -6.3 5.5
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -9 -6.3 3.5
vertex -8.4 -6.3 4.9
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -8.4 -6.3 2.1
vertex -9 -6.3 3.5
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -7 -6.3 1.5
vertex -8.4 -6.3 2.1
vertex -7 -6.3 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.7 -7 3.8
vertex -6.7 -7 3.1
vertex -6.7 -3 3.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex -6.7 -7 3.1
vertex -6.7 -3 3.1
vertex -6.7 -3 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.4 -3 3.8
vertex -7.4 -3 3.1
vertex -7.4 -7 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex -7.4 -3 3.1
vertex -7.4 -7 3.1
vertex -7.4 -7 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.4 -3 3.8
vertex -7.4 -7 3.8
vertex -6.7 -3 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex -7.4 -7 3.8
vertex -6.7 -7 3.8
vertex -6.7 -3 3.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.4 -7 3.1
vertex -7.4 -3 3.1
vertex -6.7 -7 3.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex -7.4 -3 3.1
vertex -6.7 -3 3.1
vertex -6.7 -7 3.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.4 -7 3.8
vertex -7.4 -7 3.1
vertex -6.7 -7 3.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex -7.4 -7 3.1
vertex -6.7 -7 3.1
vertex -6.7 -7 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.7 -3 3.8
vertex -6.7 -3 3.1
vertex -7.4 -3 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex -6.7 -3 3.1
vertex -7.4 -3 3.1
vertex -7.4 -3 3.8
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex 7 6.6 0
vertex 7 10.6 0
vertex 8.3 6.6 0.3
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex 7 10.6 0
vertex 8.3 10.6 0.3
vertex 8.3 6.6 0.3
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 8.3 6.6 0.3
vertex 8.3 10.6 0.3
vertex 9.5 6.6 1
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 8.3 10.6 0.3
vertex 9.5 10.6 1
vertex 9.5 6.6 1
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex 9.5 6.6 1
vertex 9.5 10.6 1
vertex 10.2 6.6 2.2
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex 9.5 10.6 1
vertex 10.2 10.6 2.2
vertex 10.2 6.6 2.2
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 10.2 6.6 2.2
vertex 10.2 10.6 2.2
vertex 10.5 6.6 3.5
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 10.2 10.6 2.2
vertex 10.5 10.6 3.5
vertex 10.5 6.6 3.5
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex 10.5 6.6 3.5
vertex 10.5 10.6 3.5
vertex 10.2 6.6 4.8
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex 10.5 10.6 3.5
vertex 10.2 10.6 4.8
vertex 10.2 6.6 4.8
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex 10.2 6.6 4.8
vertex 10.2 10.6 4.8
vertex 9.5 6.6 6
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex 10.2 10.6 4.8
vertex 9.5 10.6 6
vertex 9.5 6.6 6
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 9.5 6.6 6
vertex 9.5 10.6 6
vertex 8.3 6.6 6.7
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 9.5 10.6 6
vertex 8.3 10.6 6.7
vertex 8.3 6.6 6.7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex 8.3 6.6 6.7
vertex 8.3 10.6 6.7
vertex 7 6.6 7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex 8.3 10.6 6.7
vertex 7 10.6 7
vertex 7 6.6 7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex 7 6.6 7
vertex 7 10.6 7
vertex 5.7 6.6 6.7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex 7 10.6 7
vertex 5.7 10.6 6.7
vertex 5.7 6.6 6.7
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex 5.7 6.6 6.7
vertex 5.7 10.6 6.7
vertex 4.5 6.6 6
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex 5.7 10.6 6.7
vertex 4.5 10.6 6
vertex 4.5 6.6 6
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex 4.5 6.6 6
vertex 4.5 10.6 6
vertex 3.8 6.6 4.8
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex 4.5 10.6 6
vertex 3.8 10.6 4.8
vertex 3.8 6.6 4.8
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex 3.8 6.6 4.8
vertex 3.8 10.6 4.8
vertex 3.5 6.6 3.5
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex 3.8 10.6 4.8
vertex 3.5 10.6 3.5
vertex 3.5 6.6 3.5
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex 3.5 6.6 3.5
vertex 3.5 10.6 3.5
vertex 3.8 6.6 2.2
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex 3.5 10.6 3.5
vertex 3.8 10.6 2.2
vertex 3.8 6.6 2.2
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex 3.8 6.6 2.2
vertex 3.8 10.6 2.2
vertex 4.5 6.6 1
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex 3.8 10.6 2.2
vertex 4.5 10.6 1
vertex 4.5 6.6 1
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex 4.5 6.6 1
vertex 4.5 10.6 1
vertex 5.7 6.6 0.3
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex 4.5 10.6 1
vertex 5.7 10.6 0.3
vertex 5.7 6.6 0.3
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex 5.7 6.6 0.3
vertex 5.7 10.6 0.3
vertex 7 6.6 0
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex 5.7 10.6 0.3
vertex 7 10.6 0
vertex 7 6.6 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 6.6 0
vertex 8.3 6.6 0.3
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.3 6.6 0.3
vertex 9.5 6.6 1
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.5 6.6 1
vertex 10.2 6.6 2.2
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.2 6.6 2.2
vertex 10.5 6.6 3.5
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.5 6.6 3.5
vertex 10.2 6.6 4.8
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.2 6.6 4.8
vertex 9.5 6.6 6
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.5 6.6 6
vertex 8.3 6.6 6.7
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.3 6.6 6.7
vertex 7 6.6 7
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 6.6 7
vertex 5.7 6.6 6.7
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.7 6.6 6.7
vertex 4.5 6.6 6
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 6.6 6
vertex 3.8 6.6 4.8
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.8 6.6 4.8
vertex 3.5 6.6 3.5
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 6.6 3.5
vertex 3.8 6.6 2.2
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.8 6.6 2.2
vertex 4.5 6.6 1
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 6.6 1
vertex 5.7 6.6 0.3
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.7 6.6 0.3
vertex 7 6.6 0
vertex 7 6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.3 10.6 0.3
vertex 7 10.6 0
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.5 10.6 1
vertex 8.3 10.6 0.3
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.2 10.6 2.2
vertex 9.5 10.6 1
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 10.6 3.5
vertex 10.2 10.6 2.2
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.2 10.6 4.8
vertex 10.5 10.6 3.5
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.5 10.6 6
vertex 10.2 10.6 4.8
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.3 10.6 6.7
vertex 9.5 10.6 6
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 10.6 7
vertex 8.3 10.6 6.7
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 10.6 6.7
vertex 7 10.6 7
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.5 10.6 6
vertex 5.7 10.6 6.7
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 10.6 4.8
vertex 4.5 10.6 6
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.5 10.6 3.5
vertex 3.8 10.6 4.8
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 10.6 2.2
vertex 3.5 10.6 3.5
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.5 10.6 1
vertex 3.8 10.6 2.2
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 10.6 0.3
vertex 4.5 10.6 1
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 10.6 0
vertex 5.7 10.6 0.3
vertex 7 10.6 3.5
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex 7 6.3 1.5
vertex 7 10.9 1.5
vertex 8.4 6.3 2.1
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex 7 10.9 1.5
vertex 8.4 10.9 2.1
vertex 8.4 6.3 2.1
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex 8.4 6.3 2.1
vertex 8.4 10.9 2.1
vertex 9 6.3 3.5
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex 8.4 10.9 2.1
vertex 9 10.9 3.5
vertex 9 6.3 3.5
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex 9 6.3 3.5
vertex 9 10.9 3.5
vertex 8.4 6.3 4.9
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex 9 10.9 3.5
vertex 8.4 10.9 4.9
vertex 8.4 6.3 4.9
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex 8.4 6.3 4.9
vertex 8.4 10.9 4.9
vertex 7 6.3 5.5
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex 8.4 10.9 4.9
vertex 7 10.9 5.5
vertex 7 6.3 5.5
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex 7 6.3 5.5
vertex 7 10.9 5.5
vertex 5.6 6.3 4.9
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex 7 10.9 5.5
vertex 5.6 10.9 4.9
vertex 5.6 6.3 4.9
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex 5.6 6.3 4.9
vertex 5.6 10.9 4.9
vertex 5 6.3 3.5
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex 5.6 10.9 4.9
vertex 5 10.9 3.5
vertex 5 6.3 3.5
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex 5 6.3 3.5
vertex 5 10.9 3.5
vertex 5.6 6.3 2.1
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex 5 10.9 3.5
vertex 5.6 10.9 2.1
vertex 5.6 6.3 2.1
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex 5.6 6.3 2.1
vertex 5.6 10.9 2.1
vertex 7 6.3 1.5
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex 5.6 10.9 2.1
vertex 7 10.9 1.5
vertex 7 6.3 1.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 6.3 1.5
vertex 8.4 6.3 2.1
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.4 6.3 2.1
vertex 9 6.3 3.5
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 6.3 3.5
vertex 8.4 6.3 4.9
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.4 6.3 4.9
vertex 7 6.3 5.5
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 6.3 5.5
vertex 5.6 6.3 4.9
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.6 6.3 4.9
vertex 5 6.3 3.5
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 6.3 3.5
vertex 5.6 6.3 2.1
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.6 6.3 2.1
vertex 7 6.3 1.5
vertex 7 6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.4 10.9 2.1
vertex 7 10.9 1.5
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 10.9 3.5
vertex 8.4 10.9 2.1
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.4 10.9 4.9
vertex 9 10.9 3.5
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 10.9 5.5
vertex 8.4 10.9 4.9
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.6 10.9 4.9
vertex 7 10.9 5.5
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 10.9 3.5
vertex 5.6 10.9 4.9
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.6 10.9 2.1
vertex 5 10.9 3.5
vertex 7 10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 10.9 1.5
vertex 5.6 10.9 2.1
vertex 7 10.9 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.4 3 3.8
vertex 7.4 3 3.1
vertex 7.4 7 3.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.4 3 3.1
vertex 7.4 7 3.1
vertex 7.4 7 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.7 7 3.8
vertex 6.7 7 3.1
vertex 6.7 3 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.7 7 3.1
vertex 6.7 3 3.1
vertex 6.7 3 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 7 3.8
vertex 6.7 3 3.8
vertex 7.4 7 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 3 3.8
vertex 7.4 3 3.8
vertex 7.4 7 3.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.7 3 3.1
vertex 6.7 7 3.1
vertex 7.4 3 3.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.7 7 3.1
vertex 7.4 7 3.1
vertex 7.4 3 3.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.7 3 3.8
vertex 6.7 3 3.1
vertex 7.4 3 3.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.7 3 3.1
vertex 7.4 3 3.1
vertex 7.4 3 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.4 7 3.8
vertex 7.4 7 3.1
vertex 6.7 7 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.4 7 3.1
vertex 6.7 7 3.1
vertex 6.7 7 3.8
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex 7 -10.6 0
vertex 7 -6.6 0
vertex 8.3 -10.6 0.3
endloop
endfacet
facet normal 0.2 0 -0.98
outer loop
vertex 7 -6.6 0
vertex 8.3 -6.6 0.3
vertex 8.3 -10.6 0.3
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 8.3 -10.6 0.3
vertex 8.3 -6.6 0.3
vertex 9.5 -10.6 1
endloop
endfacet
facet normal 0.56 0 -0.83
outer loop
vertex 8.3 -6.6 0.3
vertex 9.5 -6.6 1
vertex 9.5 -10.6 1
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex 9.5 -10.6 1
vertex 9.5 -6.6 1
vertex 10.2 -10.6 2.2
endloop
endfacet
facet normal 0.83 0 -0.56
outer loop
vertex 9.5 -6.6 1
vertex 10.2 -6.6 2.2
vertex 10.2 -10.6 2.2
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 10.2 -10.6 2.2
vertex 10.2 -6.6 2.2
vertex 10.5 -10.6 3.5
endloop
endfacet
facet normal 0.98 0 -0.2
outer loop
vertex 10.2 -6.6 2.2
vertex 10.5 -6.6 3.5
vertex 10.5 -10.6 3.5
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex 10.5 -10.6 3.5
vertex 10.5 -6.6 3.5
vertex 10.2 -10.6 4.8
endloop
endfacet
facet normal 0.98 0 0.2
outer loop
vertex 10.5 -6.6 3.5
vertex 10.2 -6.6 4.8
vertex 10.2 -10.6 4.8
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex 10.2 -10.6 4.8
vertex 10.2 -6.6 4.8
vertex 9.5 -10.6 6
endloop
endfacet
facet normal 0.83 0 0.56
outer loop
vertex 10.2 -6.6 4.8
vertex 9.5 -6.6 6
vertex 9.5 -10.6 6
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 9.5 -10.6 6
vertex 9.5 -6.6 6
vertex 8.3 -10.6 6.7
endloop
endfacet
facet normal 0.56 0 0.83
outer loop
vertex 9.5 -6.6 6
vertex 8.3 -6.6 6.7
vertex 8.3 -10.6 6.7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex 8.3 -10.6 6.7
vertex 8.3 -6.6 6.7
vertex 7 -10.6 7
endloop
endfacet
facet normal 0.2 0 0.98
outer loop
vertex 8.3 -6.6 6.7
vertex 7 -6.6 7
vertex 7 -10.6 7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex 7 -10.6 7
vertex 7 -6.6 7
vertex 5.7 -10.6 6.7
endloop
endfacet
facet normal -0.2 0 0.98
outer loop
vertex 7 -6.6 7
vertex 5.7 -6.6 6.7
vertex 5.7 -10.6 6.7
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex 5.7 -10.6 6.7
vertex 5.7 -6.6 6.7
vertex 4.5 -10.6 6
endloop
endfacet
facet normal -0.56 0 0.83
outer loop
vertex 5.7 -6.6 6.7
vertex 4.5 -6.6 6
vertex 4.5 -10.6 6
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex 4.5 -10.6 6
vertex 4.5 -6.6 6
vertex 3.8 -10.6 4.8
endloop
endfacet
facet normal -0.83 0 0.56
outer loop
vertex 4.5 -6.6 6
vertex 3.8 -6.6 4.8
vertex 3.8 -10.6 4.8
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex 3.8 -10.6 4.8
vertex 3.8 -6.6 4.8
vertex 3.5 -10.6 3.5
endloop
endfacet
facet normal -0.98 0 0.2
outer loop
vertex 3.8 -6.6 4.8
vertex 3.5 -6.6 3.5
vertex 3.5 -10.6 3.5
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex 3.5 -10.6 3.5
vertex 3.5 -6.6 3.5
vertex 3.8 -10.6 2.2
endloop
endfacet
facet normal -0.98 0 -0.2
outer loop
vertex 3.5 -6.6 3.5
vertex 3.8 -6.6 2.2
vertex 3.8 -10.6 2.2
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex 3.8 -10.6 2.2
vertex 3.8 -6.6 2.2
vertex 4.5 -10.6 1
endloop
endfacet
facet normal -0.83 0 -0.56
outer loop
vertex 3.8 -6.6 2.2
vertex 4.5 -6.6 1
vertex 4.5 -10.6 1
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex 4.5 -10.6 1
vertex 4.5 -6.6 1
vertex 5.7 -10.6 0.3
endloop
endfacet
facet normal -0.56 0 -0.83
outer loop
vertex 4.5 -6.6 1
vertex 5.7 -6.6 0.3
vertex 5.7 -10.6 0.3
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex 5.7 -10.6 0.3
vertex 5.7 -6.6 0.3
vertex 7 -10.6 0
endloop
endfacet
facet normal -0.2 0 -0.98
outer loop
vertex 5.7 -6.6 0.3
vertex 7 -6.6 0
vertex 7 -10.6 0
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 -10.6 0
vertex 8.3 -10.6 0.3
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.3 -10.6 0.3
vertex 9.5 -10.6 1
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.5 -10.6 1
vertex 10.2 -10.6 2.2
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.2 -10.6 2.2
vertex 10.5 -10.6 3.5
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.5 -10.6 3.5
vertex 10.2 -10.6 4.8
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 10.2 -10.6 4.8
vertex 9.5 -10.6 6
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9.5 -10.6 6
vertex 8.3 -10.6 6.7
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.3 -10.6 6.7
vertex 7 -10.6 7
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 -10.6 7
vertex 5.7 -10.6 6.7
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.7 -10.6 6.7
vertex 4.5 -10.6 6
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 -10.6 6
vertex 3.8 -10.6 4.8
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.8 -10.6 4.8
vertex 3.5 -10.6 3.5
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.5 -10.6 3.5
vertex 3.8 -10.6 2.2
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 3.8 -10.6 2.2
vertex 4.5 -10.6 1
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 4.5 -10.6 1
vertex 5.7 -10.6 0.3
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.7 -10.6 0.3
vertex 7 -10.6 0
vertex 7 -10.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.3 -6.6 0.3
vertex 7 -6.6 0
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.5 -6.6 1
vertex 8.3 -6.6 0.3
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.2 -6.6 2.2
vertex 9.5 -6.6 1
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.5 -6.6 3.5
vertex 10.2 -6.6 2.2
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 10.2 -6.6 4.8
vertex 10.5 -6.6 3.5
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9.5 -6.6 6
vertex 10.2 -6.6 4.8
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.3 -6.6 6.7
vertex 9.5 -6.6 6
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 -6.6 7
vertex 8.3 -6.6 6.7
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 -6.6 6.7
vertex 7 -6.6 7
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.5 -6.6 6
vertex 5.7 -6.6 6.7
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 -6.6 4.8
vertex 4.5 -6.6 6
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.5 -6.6 3.5
vertex 3.8 -6.6 4.8
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 3.8 -6.6 2.2
vertex 3.5 -6.6 3.5
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 4.5 -6.6 1
vertex 3.8 -6.6 2.2
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.7 -6.6 0.3
vertex 4.5 -6.6 1
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 -6.6 0
vertex 5.7 -6.6 0.3
vertex 7 -6.6 3.5
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex 7 -10.9 1.5
vertex 7 -6.3 1.5
vertex 8.4 -10.9 2.1
endloop
endfacet
facet normal 0.38 0 -0.92
outer loop
vertex 7 -6.3 1.5
vertex 8.4 -6.3 2.1
vertex 8.4 -10.9 2.1
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex 8.4 -10.9 2.1
vertex 8.4 -6.3 2.1
vertex 9 -10.9 3.5
endloop
endfacet
facet normal 0.92 0 -0.38
outer loop
vertex 8.4 -6.3 2.1
vertex 9 -6.3 3.5
vertex 9 -10.9 3.5
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex 9 -10.9 3.5
vertex 9 -6.3 3.5
vertex 8.4 -10.9 4.9
endloop
endfacet
facet normal 0.92 0 0.38
outer loop
vertex 9 -6.3 3.5
vertex 8.4 -6.3 4.9
vertex 8.4 -10.9 4.9
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex 8.4 -10.9 4.9
vertex 8.4 -6.3 4.9
vertex 7 -10.9 5.5
endloop
endfacet
facet normal 0.38 0 0.92
outer loop
vertex 8.4 -6.3 4.9
vertex 7 -6.3 5.5
vertex 7 -10.9 5.5
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex 7 -10.9 5.5
vertex 7 -6.3 5.5
vertex 5.6 -10.9 4.9
endloop
endfacet
facet normal -0.38 0 0.92
outer loop
vertex 7 -6.3 5.5
vertex 5.6 -6.3 4.9
vertex 5.6 -10.9 4.9
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex 5.6 -10.9 4.9
vertex 5.6 -6.3 4.9
vertex 5 -10.9 3.5
endloop
endfacet
facet normal -0.92 0 0.38
outer loop
vertex 5.6 -6.3 4.9
vertex 5 -6.3 3.5
vertex 5 -10.9 3.5
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex 5 -10.9 3.5
vertex 5 -6.3 3.5
vertex 5.6 -10.9 2.1
endloop
endfacet
facet normal -0.92 0 -0.38
outer loop
vertex 5 -6.3 3.5
vertex 5.6 -6.3 2.1
vertex 5.6 -10.9 2.1
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex 5.6 -10.9 2.1
vertex 5.6 -6.3 2.1
vertex 7 -10.9 1.5
endloop
endfacet
facet normal -0.38 0 -0.92
outer loop
vertex 5.6 -6.3 2.1
vertex 7 -6.3 1.5
vertex 7 -10.9 1.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 -10.9 1.5
vertex 8.4 -10.9 2.1
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.4 -10.9 2.1
vertex 9 -10.9 3.5
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 9 -10.9 3.5
vertex 8.4 -10.9 4.9
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 8.4 -10.9 4.9
vertex 7 -10.9 5.5
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 7 -10.9 5.5
vertex 5.6 -10.9 4.9
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.6 -10.9 4.9
vertex 5 -10.9 3.5
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5 -10.9 3.5
vertex 5.6 -10.9 2.1
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 5.6 -10.9 2.1
vertex 7 -10.9 1.5
vertex 7 -10.9 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.4 -6.3 2.1
vertex 7 -6.3 1.5
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 9 -6.3 3.5
vertex 8.4 -6.3 2.1
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 8.4 -6.3 4.9
vertex 9 -6.3 3.5
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 -6.3 5.5
vertex 8.4 -6.3 4.9
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.6 -6.3 4.9
vertex 7 -6.3 5.5
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5 -6.3 3.5
vertex 5.6 -6.3 4.9
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 5.6 -6.3 2.1
vertex 5 -6.3 3.5
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7 -6.3 1.5
vertex 5.6 -6.3 2.1
vertex 7 -6.3 3.5
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.4 -7 3.8
vertex 7.4 -7 3.1
vertex 7.4 -3 3.8
endloop
endfacet
facet normal 1 0 0
outer loop
vertex 7.4 -7 3.1
vertex 7.4 -3 3.1
vertex 7.4 -3 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.7 -3 3.8
vertex 6.7 -3 3.1
vertex 6.7 -7 3.8
endloop
endfacet
facet normal -1 0 0
outer loop
vertex 6.7 -3 3.1
vertex 6.7 -7 3.1
vertex 6.7 -7 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 -3 3.8
vertex 6.7 -7 3.8
vertex 7.4 -3 3.8
endloop
endfacet
facet normal 0 0 1
outer loop
vertex 6.7 -7 3.8
vertex 7.4 -7 3.8
vertex 7.4 -3 3.8
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.7 -7 3.1
vertex 6.7 -3 3.1
vertex 7.4 -7 3.1
endloop
endfacet
facet normal 0 0 -1
outer loop
vertex 6.7 -3 3.1
vertex 7.4 -3 3.1
vertex 7.4 -7 3.1
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.7 -7 3.8
vertex 6.7 -7 3.1
vertex 7.4 -7 3.8
endloop
endfacet
facet normal 0 -1 0
outer loop
vertex 6.7 -7 3.1
vertex 7.4 -7 3.1
vertex 7.4 -7 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.4 -3 3.8
vertex 7.4 -3 3.1
vertex 6.7 -3 3.8
endloop
endfacet
facet normal 0 1 0
outer loop
vertex 7.4 -3 3.1
vertex 6.7 -3 3.1
vertex 6.7 -3 3.8
endloop
endfacet
endsolid robot
```
