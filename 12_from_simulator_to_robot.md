# Part 12. From the simulator to the robot

In the simulator, every layer ran on your laptop, and the robot was a model in a physics engine. On the real robot the
same layers run on the robot's own computer, a Raspberry Pi: the driver and the lidar's own node take the simulator's
place, talking to the servo board and the lidar, and odometry, SLAM and Nav2 run beside it, just as you put them together. Your laptop becomes a
window onto the robot: RViz shows what it sees and thinks, and you send it goals from there.

![The Mini Pupper 4+: a yellow and black four-legged robot with a lidar on its back and a small screen at the front](media/robot_photo.jpg)

*The real robot. The lidar is the black drum near the front, and the Raspberry Pi is the green board behind it.*

![The stack runs on the robot; the laptop shows RViz; topics cross the Wi-Fi between them](media/laptop_link.png)

*Where everything runs, and what crosses the link.*

A few things are new, and none of them are in the stack itself:

- **Heat and battery.** Real servos warm up as they work, and a real battery runs down. The robot tells you how hot its
  hottest servo is every time it starts.
- **People.** The lidar can't tell a leg from a wall, so it treats anyone standing close to it as an obstacle.
- **Distance.** The stack runs on the robot, and you're watching from a laptop. The two are joined by a link that
  carries ROS topics across the Wi-Fi: enough to see everything in RViz and to send goals and driving commands.
- **Other robots.** Several robots can share a Wi-Fi network. Each one has its own number, called its **ROS domain**, so
  that their topics don't get mixed up.

## Before you start

The robot needs to be running the Mini Pupper 4+ ROS 2 image, set up as its
[README](https://github.com/mangdangroboticsclub/mini-pupper-4-pi-image) explains: on your Wi-Fi, with its own ROS domain, and
calibrated. At a workshop, this has been done for you, and you'll be given the robot's password.

You'll also need:
- the robot's address, shown on its screen;
- your laptop on the same Wi-Fi as the robot, with any VPN switched off;
- the container from [Part 0](00_getting_ready.md), with no simulation running in it. If one is, stop it with
  `Ctrl+C` in its terminal, or start afresh with `docker restart pupper`.

Put the robot on the floor with some free space in front of it, about a metre or more.

## Further reading

- The ROS 2 documentation's [The ROS_DOMAIN_ID](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Domain-ID.html) explains how domains keep robots apart.
- [zenoh-plugin-ros2dds](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds) is the bridge behind the link between your laptop and the robot.
