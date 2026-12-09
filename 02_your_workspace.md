# Part 2. Your workspace

Everything in this tutorial happens inside the container that you made in Part 0, which has ROS, the simulator and the
robot's software already installed. In this part we'll cover:

- Opening a terminal inside the container
- Starting the desktop, which we look at in a browser
- Opening RViz, the window where we'll watch the robot

## Getting into your container

In [Part 0](00_getting_ready.md) you made a container called `pupper`. If your laptop has been restarted since,
start it again from a terminal on your laptop:

```bash
docker start pupper
```

### A terminal inside the container

```bash
docker exec -it pupper /entrypoint.sh
```

The prompt changes to something like `ros_user@6caa748ca5e2:~$`. We're now inside the container, and ROS is ready to
use. Let's check:

```bash
printenv ROS_DISTRO MP4_MODE
```

```
jazzy
sim
```

`MP4_MODE` tells every part of our stack whether it's talking to the simulator or to a real robot. It matters more than
it looks: the simulator keeps its own clock, and in `sim` mode every program goes by that clock instead of the laptop's.

The robot's software comes as a set of ROS **packages**: folders of programs and their settings that belong together. We
can list them:

```bash
ros2 pkg list | grep mini_pupper
```

```
mini_pupper_4_bringup
mini_pupper_4_control
mini_pupper_4_description
mini_pupper_4_driver
mini_pupper_4_gazebo
mini_pupper_4_mujoco
mini_pupper_4_nav_plugins
mini_pupper_4_navigation
mini_pupper_4_policies
mini_pupper_4_rl_walker
```

We'll mostly use `mini_pupper_4_bringup`. It has one **launch file** for each layer of the stack (a file that starts the
layer's programs with one command), and a little tool that checks a layer once it's running.

We're going to need a lot of these terminals, one for each layer, so it's worth keeping them in order on your screen.
Each new one is opened with the same `docker exec` command.

![Ten terminal windows: one on the laptop, and nine inside the container, numbered in the order the parts open them](media/terminals.png)

*The terminals you'll have open by Part 9. Terminal 3 is for the checks and for trying things out; every layer gets one
of its own.*

### The desktop

RViz, the window where we'll watch the robot, runs inside the container too. We see it through a desktop in the browser.
Start the desktop from a terminal on your laptop (a new one, not the one that's inside the container):

```bash
docker exec pupper /entrypoint.sh start_vnc
```

It prints a dozen lines, and two web addresses. The one we want is the RViz desktop's, near the end:

```
rviz noVNC: http://localhost:6082/vnc.html?autoconnect=true&resize=scale
```

Open that address in your browser. For now the desktop is empty. (The other address is for a second desktop that we
won't need.)

<!-- opened in a browser on a virtual screen, driven by a script -->

## RViz

We'll start RViz first, so that we can watch the stack come together. In a terminal in the container:

```bash
ros2 launch mini_pupper_4_bringup rviz.launch.py
```

The RViz window opens on the desktop in your browser. It may open partly off the edge of the screen: double-click its
title bar to make it fill the desktop.
<!-- the double-click was made by a script, in a browser on a virtual screen -->

![RViz with an empty grid, and the Displays list on the left](media/rviz_empty.png)

*RViz, with nothing to show yet.*

For now it's an empty grid, with a list called Displays down the left-hand side. RViz doesn't do anything to the robot.
It only draws what the robot's software tells it, and so far nothing is running to tell it anything. That's why
`Global Status`, near the top of the list, shows a warning, and why the `Map` line is orange.

## Further reading

- Docker's own [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) explains what's going on underneath.
- The [RViz User Guide](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/RViz/RViz-User-Guide/RViz-User-Guide.html) shows what else RViz can display.
