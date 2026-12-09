# Part 4. Where the parts are

![The stack so far: the robot is done, and frames are next](media/strip_frames.png)

Back in the dark room for a moment. You're facing the door, but the torch in your hand is pointing off to your right,
and it's lighting up a wall just in front of it. Is there a wall in front of you?

There isn't. It's beside you. To work that out, you had to know where your hand was and which way it was pointing.
You'd do that without thinking, but the robot has to be told.

Its lidar is in the same position as that torch. It doesn't sit in the middle of the body. It's a little way forward,
and it's even mounted sideways. When it reports a wall 20 cm ahead, that's 20 cm from the lidar, in the direction that
the lidar calls ahead. For the body, the same wall is off to one side.

![A wall that is 20 cm ahead for the lidar is 20 cm to the right for the body](media/frames_wall.png)

*The same wall, as the lidar sees it and as the body sees it.*

ROS handles this by giving every part that matters its own point of view, called a **frame**. The body has one, named
`base_link`. The lidar has `lidar_link`, and the IMU, which senses how the body is tilted, has `imu_link`. ROS keeps
track of how each frame sits on its neighbour, so when a node asks "where's that wall, as the body sees it?", it can do
the sums. (The part of ROS that does this is called tf, which is why two of the commands below have `tf2` in them.)

To keep track, ROS has to know how the robot is put together. That's written down in the robot's **description**, a
file that lists every part, which part it's joined to, and where. A node called `robot_state_publisher` reads the
description, takes the joint angles that the simulator is publishing, and works out where every part is.

<details>
<summary>How much does this matter? Suppose we ignored the lidar's frame, and treated its readings as if the body had made them. Where would the wall in the picture end up?</summary>

Straight ahead, 20 cm from the middle of the body. The robot would believe that its way forward was blocked by a wall
that is really beside it, and it would do the same with every other wall it saw.

</details>

## Starting the description

In a new terminal:

```bash
ros2 launch mini_pupper_4_bringup description.launch.py
```

It should say:

```
[robot_state_publisher]: Robot initialized
```

It also prints a warning about the inertia of `base_link`, which we can ignore. Like the simulator, this layer keeps
running in its terminal, so leave it be.

## Did it work?

In your check terminal:

```bash
ros2 run mini_pupper_4_bringup check description
```

```
PASS  frame base_link -> lidar_link
PASS  frame base_link -> imu_link
description: PASS
```

The check asks whether ROS can now work out where the lidar and the IMU are, relative to the body.

## Finding the robot in RViz

Have a look at RViz. Something has turned up in the middle of the grid, but it's a white jumble with names piled on top
of each other. In the list on the left, `Global Status` has gone red, and so has the robot's own line,
`Mini Pupper 4+`.

![RViz with a white jumble in the middle and Global Status: Error](media/frames_rviz_before.png)

*RViz has heard about the robot's parts, but it can't put them anywhere yet.*

RViz has the lidar's problem too. It has to draw everything from some point of view, and it's been told to use a frame
called `map`. That's the **Fixed Frame**, the first line under Global Options. We haven't got a map yet (that's
Part 8), so for now let's have RViz look from the body instead.

Click on `map`, next to Fixed Frame. A small arrow appears at the right-hand end of the box. Click the arrow, and
choose `base_link` from the list. (If `base_link` isn't in the list, the description isn't running.)
<!-- the clicks were made by a script through the browser desktop, not by hand -->

![RViz showing the robot on the grid, Global Status: Ok](media/frames_rviz_after.png)

*The robot, seen from the body's own frame.*

`Global Status` is back to `Ok`. The `Map` line stays orange for now, since there's still no map.

Scroll with the mouse wheel to zoom in, and drag with the left button to look at the robot from another side. The
lidar is the black drum on top of the body, near the nose. The three coloured sticks on it are its frame: red points
the way that the frame calls ahead, green points to its left, and blue points up. (The short blue stick in the
middle of the body belongs to the body's own frame.)

![A close view of the robot with the lidar's red, green and blue axes](media/frames_lidar_axes.png)

*The lidar's frame. Its "ahead" points out of the robot's right-hand side.*

## Where exactly is the lidar?

We can ask ROS for the numbers. In the check terminal again:

```bash
ros2 run tf2_ros tf2_echo base_link lidar_link
```

It may first say `Invalid frame ID "base_link"`, while it catches up with the frames being published. Then:

```
At time 0.0
- Translation: [0.043, 0.000, 0.045]
- Rotation: in Quaternion (xyzw) [0.000, 0.000, -0.707, 0.707]
- Rotation: in RPY (radian) [0.000, 0.000, -1.571]
- Rotation: in RPY (degree) [0.000, 0.000, -90.000]
...
```

It keeps printing that once a second, so press Ctrl+C when you've seen enough. The `Translation` line is where the
lidar is, in metres, and its three numbers go with the three sticks: 4.3 cm ahead of the middle of the body (red),
nothing to the left (green), and 4.5 cm up (blue). The `RPY (degree)` line is how it's turned, in degrees, and -90 is a
quarter turn to the right. The other `Rotation` lines, and the `Matrix` that follows, say the same things in other ways.

> [!TIP]
> **Try this (2 minutes).** Nobody ever wrote down where the front-left lower leg is compared with the lidar. Ask
> anyway:
>
> ```bash
> ros2 run tf2_ros tf2_echo lidar_link front_left_leg_lower_link
> ```
>
> ```
> - Translation: [-0.048, -0.017, -0.075]
> ```
>
> It may grumble about `lidar_link` first, as before. ROS gets there by going from frame to frame: from the lidar to the body, then down the leg, joint by joint. This time
> the numbers are in the lidar's frame, so the first one is along the lidar's ahead, which is the robot's right. It's
> negative, and that puts the leg 4.8 cm to the robot's left of the lidar. Your numbers may differ from ours by a few
> millimetres, since they depend on how the leg is bent at that moment. Press Ctrl+C to stop it. (The names of all the
> frames are in RViz's Fixed Frame list.)

## Further reading

- Articulated Robotics' [The Transform System (tf2)](https://articulatedrobotics.xyz/tutorials/ready-for-ros/tf/) and [Describing robots with URDF](https://articulatedrobotics.xyz/tutorials/ready-for-ros/urdf/) cover frames and robot descriptions in more depth.
- The ROS 2 documentation's [Introducing tf2](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Introduction-To-Tf2.html) is a hands-on start with the tools behind `tf2_echo`.
