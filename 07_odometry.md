# Part 7. Knowing how far we went

![The stack so far: odometry is next](media/strip_odometry.png)

Back in the dark room, switch the torch off and walk ten steps forward. You've still got a fair idea of where you are,
because you know roughly how long your steps are. That's **odometry**: working out where you've got to from your own
movements. It isn't perfect, and the further you go, the further off it gets, but it's a start.

A wheeled robot counts its wheels' turns. Our robot has no wheels, and its gaits don't measure how far each step
actually went: they step at the speed they're told. So this layer does the next best thing. It takes the speed that the
gait was asked for and multiplies it by a factor that we measured for each gait, by walking a metre on flat floor and
comparing (0.95 for the learned walker, 0.93 for the classic gait). For turning it uses the IMU's gyro, which measures
the actual rate of turn.

So the distance is a guess, and the turning is a measurement. The two go into an **EKF** (an extended Kalman filter),
a standard way of combining sources that each tell part of the story. Its answer comes out on the `/odom` topic, and as
one more frame, `odom`. Where the body is in that frame is where the robot thinks it is.

<details>
<summary>Suppose the robot walks backwards into the wall behind it, and keeps trying for five seconds. What will the odometry say?</summary>

That it walked backwards for five seconds. It only knows what the legs were asked to do, so it counts every step,
whether or not the step got anywhere. You can try this at the end of the page.

</details>

## Starting the odometry

In a new terminal, with the same gait as the locomotion layer:

```bash
ros2 launch mini_pupper_4_bringup odometry.launch.py gait:=rl
```

(or `gait:=classic`). It starts two nodes, `odometry` and `ekf_filter_node`. While it starts, the EKF may print a red
`Failed to meet update rate!` once or twice; the check below is what tells you whether the layer works.

## Did it work?

```bash
ros2 run mini_pupper_4_bringup check odometry
```

```
PASS  /odom at 114 Hz (needs 30)
PASS  frame odom -> base_link
odometry: PASS
```

The rate varies quite a bit from one run to the next, so don't worry if yours is lower.

## Where does it think it is?

```bash
ros2 topic echo /odom --once --field pose.pose.position
```

```
x: -0.55
y: 0.19
z: 0.0
```

That's the start point. In the simulator, the odometry starts counting from where the robot was placed, so that its
numbers line up with the course. On a real robot it would start from zero.

This is also why we put the robot back at the start at the end of the last part. If you ever need to restart this
layer after the robot has walked somewhere, it'll think the robot is back at the start. The simplest fix is to start
the whole stack again, from the simulator up.

## Walking through a wall

This one is optional, and takes about three minutes. If you do it, do the last step too, or the next parts won't line
up.

There's a wall close behind the robot. Let's ask it to walk backwards for five seconds, which would take it 40 cm:

```bash
ros2 topic pub --times 50 --rate 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: -0.08}}"
```

Now ask the odometry where the robot is, and then ask the simulator where it really is:

```bash
ros2 topic echo /odom --once --field pose.pose.position
ros2 topic echo /ground_truth/odom --once --field pose.pose.position
```

When we did this, the odometry said `x` was somewhere between about -0.8 and -0.95 (it varies from run to run), and the
simulator said -0.60. The robot had backed up 6 cm, met the wall and marched on the spot, while the odometry carried on
counting until it was past the wall.

Nothing in this layer can notice that. It would take something that can see the wall, and that's what the next part
adds.

> [!WARNING]
> **Put things back before you go on.** Stop the odometry with Ctrl+C in its terminal. Then, in the check terminal, put
> the robot back at the start:
>
> ```bash
> ros2 topic pub --once /mujoco/reset std_msgs/msg/Empty
> ```
>
> and in the odometry's terminal, start it again (with `gait:=classic`, if that's the gait you're running):
>
> ```bash
> ros2 launch mini_pupper_4_bringup odometry.launch.py gait:=rl
> ```
>
> Then `ros2 topic echo /odom --once --field pose.pose.position` should say `x: -0.55` and `y: 0.19` again.
<!-- run from scripts, the walk and its two answers: the learned walker's odometry -0.91, -0.96, -0.96, -0.96 and -0.78 (that run, the walker reported walking for only 3 of the 5 seconds), the classic gait's -0.95; the simulator -0.60 or -0.61 every time; the undo worked each time, and Part 9's goal succeeded after it -->

## Further reading

- Nav2's [Smoothing Odometry using Robot Localization](https://docs.nav2.org/jazzy/configuration_and_development/first_time_robot_setup_guide/odom/setup_robot_localization/) sets up the same kind of EKF for a robot of your own.
