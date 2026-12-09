# Part 3. The robot, or a simulated one

![The stack so far: the robot is the first block](media/strip_robot.png)

Our robot is a Mini Pupper 4+: a small four-legged robot with twelve motors, an IMU (which senses how the body is
tilted and how fast it's turning) and a 2D lidar on its back, which spins and measures the distance to whatever is
around it. Its job is to get from the start of an obstacle course to a raised platform at the far end, on its own. The
course is about 1.5 m long and 0.7 m wide, with walls to find a way between, a ridge to climb over, a low mound and a
few small steps up to the platform.

![The course from above: the start, the ridge, the mound, the steps and the platform](media/course_top.png)

*The course from above. The robot starts at the left, facing the ridge, and the goal is on the platform at the right.*

Before we put anything on a real robot, we'll build the whole stack against a simulated one. The simulator plays the part of the
robot's hardware. It publishes the joint angles, the IMU's readings and the lidar's scans, just as the real robot's
driver will, and it takes in the joint positions that we'd like the legs to move to. The layers we build on top get
the same topics either way.

![The stack sitting on the simulator, with the real robot ready to take its place](media/swap_robot.png)

*The simulator now, the real robot later.*

## Starting the simulator

Open a second terminal in the container and start the simulator:

```bash
ros2 launch mini_pupper_4_bringup sim.launch.py
```

After a moment it prints:

```
[mujoco_bridge]: MuJoCo maze ready: spawn (-0.55, 0.19, 0.0), delay 13 ms, real-time factor target 1.0, ground-truth tf False
```

The robot is now standing in the start area of the course, in MuJoCo, a physics simulator. Every ten seconds it prints how fast the simulation is running compared to real time. If that
number drops well below 1, your laptop is struggling to keep up.

## Did it work?

Leave that running, open a third terminal, and run the check for this layer:

```bash
ros2 run mini_pupper_4_bringup check sim
```

```
PASS  /clock at 203 Hz (needs 100)
PASS  /joint_states at 200 Hz (needs 150)
PASS  /imu/data at 100 Hz (needs 80)
PASS  /scan_raw at 10 Hz (needs 8)
sim: PASS
```

The check listens to the layer's topics for a few seconds and counts the messages. Here we've got the joint angles 200
times a second, the IMU 100 times a second, and a lidar scan 10 times a second. The fourth one, `/clock`, is the
simulator's clock. All the other layers go by it, so if the simulator slows down, they slow down with it.

We'll keep this terminal for the checks and for trying things out. Every layer from here on gets a terminal of its own.

## What's it publishing?

Have a look at all of the topics there are now:

```bash
ros2 topic list
```

The list may be longer than this: once ROS has noticed RViz, it shows the topics that RViz is waiting on too. (If you only
see two topics, ROS hasn't found the others yet: run it again.) These are the simulator's:

```
/clock
/ground_truth/odom
/imu/data
/joint_states
/joint_trajectory_controller/joint_trajectory
/mujoco/push
/mujoco/reset
/mujoco/reset_pose
/parameter_events
/rosout
/scan_raw
/tf
```

Most of them are the robot's. `/ground_truth/odom` is where the robot really is, which only a simulator can tell us.
None of our layers use it, but we'll peek at it now and then to see how they're doing.

<details>
<summary>The IMU measures acceleration along three directions: forward, sideways and up. The robot is standing still. What do you think it reads?</summary>

Nearly nothing forward and sideways, and about 9.8 upwards. Standing still, the only thing an IMU feels is gravity,
and that's how the robot knows which way is up.

</details>

Let's ask it:

```bash
ros2 topic echo /imu/data --once --field linear_acceleration
```

```
x: 0.023275109189266976
y: 0.0025324507684797997
z: 9.809972061937078
```

If `ros2 topic echo` first says `A message was lost!!!`, don't worry: it only means that it joined in the middle of
the topic. You'll see it now and then.

> [!TIP]
> **Try this (2 minutes).** What does a check look like when its layer isn't there? Stop the simulator with Ctrl+C in
> its terminal, and run `ros2 run mini_pupper_4_bringup check sim` again. It takes longer this time, about 25 seconds,
> and then every line says `FAIL`, each with a hint underneath:
>
> ```
> FAIL  /clock at 0 Hz (needs 100)
>       hint: the simulator isn't running: start sim.launch.py
> ```
>
> Start the simulator again with the same command as before, and the check passes.
<!-- run from scripts, three times -->

## Further reading

- The [MuJoCo overview](https://mujoco.readthedocs.io/en/stable/overview.html) introduces the physics simulator that plays the robot here.
