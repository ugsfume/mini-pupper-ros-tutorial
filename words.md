# Words used in this tutorial

This page is for looking a word up again. Each one points to the part that explains it.

| Word | What it means here | Where |
|---|---|---|
| action | a ROS request that takes a while and reports back when it's done, such as a navigation goal | [Part 9](09_navigation.md) |
| behaviour tree | Nav2's list of what to try next when something goes wrong | [Part 9](09_navigation.md) |
| check | our tool that listens to a layer for a few seconds and prints `PASS` or `FAIL` | [Part 1](01_the_big_picture.md) |
| classic gait | the hand-written trot | [Part 6](06_walking.md) |
| `/cmd_vel` | the topic that carries "go this fast, turn this fast" to the legs | [Part 6](06_walking.md) |
| collision monitor | the part of Nav2 that stops the robot before it walks into something | [Part 9](09_navigation.md) |
| container | a ready-made Linux system that runs on your laptop, with everything installed | [Part 0](00_getting_ready.md) |
| controller | the part of Nav2 that follows the path, a few steps at a time | [Part 9](09_navigation.md) |
| costmap | the map with a margin drawn round every wall, which the planner works on | [Part 9](09_navigation.md) |
| description | the file that lists the robot's parts and how they're joined | [Part 4](04_frames.md) |
| driver | the program on the real robot that talks to its servo board (the motors and the IMU) | [Part 12](12_from_simulator_to_robot.md) |
| EKF | the filter that combines the odometry's guess with the gyro's measurement | [Part 7](07_odometry.md) |
| Fixed Frame | the frame that RViz draws everything from | [Part 4](04_frames.md) |
| frame | a part's own point of view: its own "ahead", "left" and "up" | [Part 4](04_frames.md) |
| IMU | the sensor that feels how the body is tilted and how fast it's turning | [Part 3](03_simulator.md) |
| launch file | a file that starts one or more nodes with one command | [Part 2](02_your_workspace.md) |
| layer | one piece of the stack, started with one launch file | [Part 1](01_the_big_picture.md) |
| learned walker | the neural network that walks, trained with reinforcement learning | [Part 6](06_walking.md) |
| lifecycle manager | a node that starts other nodes in steps and says `Managed nodes are active` when they're all up | [Part 8](08_map.md) |
| lidar | the sensor that measures the distance to whatever is around it | [Part 5](05_lidar.md) |
| map | what SLAM draws: walls, free floor, and what it hasn't seen yet | [Part 8](08_map.md) |
| Nav2 | the ROS navigation stack | [Part 9](09_navigation.md) |
| node | one running program of the robot's software | [Part 1](01_the_big_picture.md) |
| odometry | the robot's own reckoning of how far it has gone | [Part 7](07_odometry.md) |
| package | a folder of ROS programs and their settings that belong together | [Part 2](02_your_workspace.md) |
| parameter | a setting of a node, some of which can be changed while it runs | [Part 15](15_things_to_try.md) |
| planner | the part of Nav2 that finds a path on the map | [Part 9](09_navigation.md) |
| ROS domain | a robot's own number, which keeps its topics apart from other robots' | [Part 12](12_from_simulator_to_robot.md) |
| RViz | the window where we watch what the robot sees and works out | [Part 2](02_your_workspace.md) |
| scan | one turn's worth of the lidar's measurements | [Part 5](05_lidar.md) |
| scan leveller | our node that removes the beams of a tilted scan that hit the floor | [Part 5](05_lidar.md) |
| SLAM | drawing a map and finding yourself on it, both at once | [Part 8](08_map.md) |
| tf | the part of ROS that keeps track of frames | [Part 4](04_frames.md) |
| topic | a named channel that nodes publish messages on and subscribe to | [Part 1](01_the_big_picture.md) |
