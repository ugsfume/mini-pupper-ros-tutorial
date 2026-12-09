# Building an autonomous robot dog with ROS 2

In this tutorial we put together the software that lets a small four-legged robot find its own way through an obstacle
course: it sees with a lidar, keeps track of where it is, draws a map, plans a path and walks it. We build it one piece at
a time, first in a simulator, then on the real robot.

![The stack as a tower of seven blocks, with RViz beside it](media/stack.png)

**Get ready**

- [Part 0. Getting ready](00_getting_ready.md): Docker, the image, and a check that it all runs.

**Build the stack in simulation**

- [Part 1. The big picture](01_the_big_picture.md): what we're building, and how the pieces talk to each other.
- [Part 2. Your workspace](02_your_workspace.md): a terminal in the container, and RViz on the screen.
- [Part 3. The robot, or a simulated one](03_simulator.md): the simulator, standing in for the robot's hardware.
- [Part 4. Where the parts are](04_frames.md): the robot's description and its frames.
- [Part 5. Cleaning up what the lidar sees](05_lidar.md): a tilted lidar sees the floor as walls.
- [Part 6. Walking](06_walking.md): turning "go forward, turn left" into leg motion.
- [Part 7. Knowing how far we went](07_odometry.md): an estimate of the robot's motion, from its own movements.
- [Part 8. Drawing a map](08_map.md): a map, and our place on it.
- [Part 9. Finding the way](09_navigation.md): a path to the goal, and the commands to follow it.
- [Part 10. All in one file](10_one_launch_file.md): one command instead of seven.

**The real robot**

- [Part 11. A course with real stairs (optional)](11_real_stairs.md): a dress rehearsal in the simulator.
- [Part 12. From the simulator to the robot](12_from_simulator_to_robot.md): what's different on a real robot.
- [Part 13. Starting the robot](13_starting_the_robot.md): one command on the robot's own computer.
- [Part 14. Watching and driving from your laptop](14_from_your_laptop.md): the real robot in RViz, goals and the keyboard.

**Going further**

- [Part 15. Things to try](15_things_to_try.md): some ideas for changes of your own.
- [Words used in this tutorial](words.md): every term, in one line.

```{toctree}
:hidden:
:caption: Get ready

00_getting_ready
```

```{toctree}
:hidden:
:caption: Build the stack in simulation

01_the_big_picture
02_your_workspace
03_simulator
04_frames
05_lidar
06_walking
07_odometry
08_map
09_navigation
10_one_launch_file
```

```{toctree}
:hidden:
:caption: The real robot

11_real_stairs
12_from_simulator_to_robot
13_starting_the_robot
14_from_your_laptop
```

```{toctree}
:hidden:
:caption: Going further

15_things_to_try
words
```
