<a href="https://nileshranjan404.github.io/"><img src="assets/banner-robots.svg" width="100%" alt="Nilesh Ranjan Bharti. I build robots at IIT Bombay: planning and control, state estimation, perception. 20 Hz obstacle planner and 30 cm target gap on the ball follower, 35 Hz Kalman filter on TerraROVER. Opens my interactive page."></a>

I'm a second-year B.Tech. student at IIT Bombay, in Metallurgical Engineering and Materials Science with a minor in Electrical Engineering. I build robots and the software that drives them. At the moment I'm also mentoring a project on reinforcement learning for simulated robots.

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/NileshRanjan404/obstacle-avoidance-target-following"><img src="assets/demo-ball-follower.gif" width="100%" alt="Real footage of the robot following a yellow ball carried by an RC car"></a>
<h3>Ball-following robot</h3>
<p>A car-like robot that follows a moving ball and steers around obstacles. It scores 18 possible paths, 20 times a second, against live LiDAR data.</p>
<p><sub>ROS 2, Python, C++, OpenCV, Raspberry Pi</sub></p>
<p><a href="https://github.com/NileshRanjan404/obstacle-avoidance-target-following"><b>Code and demo</b></a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/NileshRanjan404/terrarover-ros2"><img src="assets/demo-terrarover.gif" width="100%" alt="Simulation footage of TerraROVER driving to a goal, with its map and front camera"></a>
<h3>TerraROVER</h3>
<p>A six-wheel Mars rover in simulation that maps the terrain and drives itself to a goal. A 35 Hz Kalman filter combines odometry and IMU data.</p>
<p><sub>ROS 2, Nav2, Gazebo, RViz</sub></p>
<p><a href="https://github.com/NileshRanjan404/terrarover-ros2"><b>Code and demo</b></a></p>
</td>
</tr>
</table>

<sub>Both clips are sped up. TerraROVER's simulator ran at about 10% of real time.</sub>

## More work

- **[Rover navigation and arm control](https://github.com/NileshRanjan404/SLAM-and-Manipulation):** a Nav2 waypoint patrol, and an inverse kinematics solver I derived by hand for a 4-joint arm.
- **[Eureka-lite](https://github.com/NileshRanjan404/Eureka-lite-WiDS):** a four-week project I designed and mentor, where students train MuJoCo robots with rewards written by an LLM.
- **[Object-seeking robot](https://github.com/NileshRanjan404/yolov8-object-seeking-robot):** a simulated robot that searches for an object you name, measures its distance with a depth camera, drives to it and stops. It builds on a course YOLOv8 detector.
- **[Learning to play Space Invaders](https://github.com/NileshRanjan404/deep-rl-space-invaders):** a DQN agent trained for 1,000,000 steps. It averages 684 points a game in testing, against 152 for random play. The repo also has my earlier reinforcement learning notebooks.

## Technologies

| Area | Tools I use |
| --- | --- |
| **Robotics** | ROS 2, Nav2, Gazebo, MoveIt 2, Kalman filters |
| **Vision and learning** | OpenCV, PyTorch, MuJoCo, Gymnasium |
| **Languages** | Python, C++, Verilog |
| **Hardware and CAD** | Raspberry Pi, Arduino, LiDAR, Fusion 360, SolidWorks |

## Research interests

Planning and control, state estimation and sensor fusion, robot perception, and deep reinforcement learning that transfers from simulation to real robots.
