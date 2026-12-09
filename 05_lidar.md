# Part 5. Cleaning up what the lidar sees

![The stack so far: the lidar is next](media/strip_lidar.png)

The robot's torch is its lidar. It doesn't only light things up, it measures how far away they are. It spins round ten times a second, and on every turn it takes a few hundred measurements, each one the
distance to the first thing in that direction. One turn's worth is called a **scan**.

![A lidar's beam sweeping a room with two objects in it, and the dots it produces](media/lidar_sweep.gif)

*A lidar's beam sweeping a room from above, and the scan that comes out. Animation by Mike1024, public domain, via
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LIDAR-scanned-SICK-LMS-animation.gif).*

A 2D lidar measures distances in one flat slice, at the height where it's mounted. On a flat floor that slice runs
level, and it only hits the walls. But our robot climbs over a ridge, and when the body tips up or down, so does the
slice. Now some of its beams hit the floor, or the slope just ahead, and to the lidar that looks exactly like a wall.
Left alone, the map would fill up with walls that aren't there, and the robot would plan its way around them.

![A level beam hits the wall; a tilted beam hits the floor well before it](media/lidar_slice.png)

*A level slice, and a tilted one.*

This layer is a small node that we call the **scan leveller**. For every scan, it uses the IMU's reading of how the body
is tilted to work out where each beam actually landed. A beam that came down to the floor or an obstacle is removed;
a beam that hit something at about the lidar's own height is kept, as a wall. If the robot has fallen over, it doesn't
pass on any scans at all until it's back on its feet.

It takes the simulator's scan, `/scan_raw`, and publishes the cleaned-up one as `/scan`. Everything that uses the lidar
from here on listens to `/scan`.

<details>
<summary>The robot is standing in the start area, with walls around it. What do you think its scan looks like from above?</summary>

An outline of the walls around it, in dots. The ridge just ahead doesn't show up, because it's lower than the lidar
and the slice passes over the top of it.

</details>

## Starting the leveller

In a new terminal:

```bash
ros2 launch mini_pupper_4_bringup perception.launch.py
```

Every ten seconds or so, it prints what it's done:

```
[scan_tilt_filter]: scans 111, beams removed as floor or obstacle hits 0 of 49950; scans dropped while tilted over 40 deg: 0; kept from the costmaps (tilted over 5 deg): 0
```

The robot is standing on flat floor, so nothing's been removed yet.

## Did it work?

```bash
ros2 run mini_pupper_4_bringup check perception
```

```
PASS  /scan at 10 Hz (needs 8)
perception: PASS
```

## The scan in RViz

In RViz, the scan has appeared as orange dots. Roll the mouse wheel back until you can see all of them round the robot.
<!-- the wheel was turned by a script through the browser desktop -->

![The robot with the scan's dots outlining the walls around it](media/lidar_rviz_scan.png)

*What the lidar sees from the start. The squares of the grid are 25 cm across.*

Keep an eye on the leveller's terminal later on, when the robot walks the course. While it's standing on the flat floor at the
start, nothing is removed; once it climbs onto the ridge, the number of beams removed starts to go up.

> [!TIP]
> **Try this (2 minutes).** The simulator can put the robot on its side:
>
> ```bash
> ros2 topic pub --once /mujoco/reset_pose std_msgs/msg/String "{data: left}"
> ```
>
> Watch the leveller's terminal. It prints a Python warning once, which is harmless, and from then on its count of
> `scans dropped while tilted over 40 deg` goes up by about a hundred every ten seconds: the robot is tilted far more than 40
> degrees, so nothing is passed on. Then stand the robot up again:
>
> ```bash
> ros2 topic pub --once /mujoco/reset std_msgs/msg/Empty
> ```
>
> and `ros2 run mini_pupper_4_bringup check perception` passes as before.
<!-- run from scripts, three times -->

## Further reading

- Articulated Robotics' [Adding Lidar](https://articulatedrobotics.xyz/tutorials/mobile-robot/hardware/lidar/) puts a 2D lidar on a wheeled robot, and shows its scans in RViz.
