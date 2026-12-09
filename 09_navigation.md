# Part 9. Finding the way

![The stack so far: navigation is the last block](media/strip_navigation.png)

We've got a map, and we know where the robot is on it. Now we want to say "go there" and have it work out the rest.

Think about what you'd do with your sketch of the dark room. You'd draw a route on it from where you are to the door.
You'd keep that route well away from the walls, because you're wider than a pencil line. Then you'd walk it, a few
steps at a time, checking with the torch that you're still on course. And if a chair turned up in front of you, you'd
stop, or back up and try another way.

That's the job of **Nav2**, the ROS navigation stack. It's a team of nodes, and the ones that matter most to us are:

- the **planner**, which finds a path on the map from the robot to the goal, keeping clear of the walls;
- the **controller**, which follows that path, sending speeds on `/cmd_vel` to the locomotion layer;
- the **collision monitor**, which watches the lidar and stops the robot if it's about to walk into something;
- the **behaviour tree**, which decides what to do when things go wrong, like backing up a little and trying again.

The planner works on a copy of the map called a **costmap**, where every wall has been given a margin. That way it can
plan for a single point, and the margin keeps the rest of the robot off the walls.

![The map with coloured margins drawn round every wall](media/nav_costmap.png)

*The costmaps, in colour over the map. The walls have turned magenta, and the cyan bands beside them are the margin.*

Each gait gets its own settings, to suit the way it walks: how fast it goes, how close to a wall it may pass, and how it
turns. When the path ahead bends sharply, the learned walker stops and turns on the spot before walking on; the classic
gait turns in arcs as it goes.

## Starting Nav2

In a new terminal, with the same gait as before:

```bash
ros2 launch mini_pupper_4_bringup navigation.launch.py gait:=rl
```

Nav2 prints a lot as it starts. When it's ready, you'll see:

```
[lifecycle_manager_navigation]: Managed nodes are active
```

Give it up to 20 seconds.

## Did it work?

```bash
ros2 run mini_pupper_4_bringup check navigation
```

```
PASS  controller_server active
PASS  planner_server active
PASS  bt_navigator active
PASS  velocity_smoother active
PASS  collision_monitor active
navigation: PASS
```

> **If the check fails** with `unconfigured`, `inactive`, `not running` or `no answer`, have a look at the navigation terminal. If it keeps printing
> `Timed out waiting for transform from base_link to map to become available`, Nav2 is waiting for a map: is the SLAM
> layer running? Nav2 can be started before SLAM, but it won't finish starting until SLAM is up. Otherwise, it may just
> need a few more seconds.

## Sending a goal

### The learned walker: to the platform

<details>
<summary>Before you send a goal, look at the map in RViz. Where are the tight places between the robot and the far end of the course?</summary>

It has to get past the two wall sections that stick out into the course, and the gaps beside them are the tightest
places on the way. When the path appears in a moment, see whether Nav2 agrees with you.

</details>

First roll the mouse wheel back in RViz until the whole course is in view. Then click the **2D Goal Pose** button at
the top. The platform is at the far end of the course from the start, about 20 cm in from the end wall, and that end
may still be grey-green, not yet on the map. Press the mouse button there, drag a short way towards the end wall to say which
way the robot should face, and let go. The planned path appears, and off it goes. When it gets there, the navigation
terminal prints `Goal succeeded`.
<!-- the click and drag were made by a script through the browser desktop, three times (the last time after zooming out as written); each reached the platform -->

![The planned path from the robot to the far end of the course](media/nav_goal_path.png)

*The path, two seconds after the goal. The far end isn't mapped yet: the map fills in as the robot gets there.*

Or, instead of clicking, you can send the same goal from a terminal. It goes as a ROS **action**: a request that takes
a while, and reports back when it's done. The map's origin is the middle of the course, and the platform is about 55 cm
from it, along the course:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: map}, pose: {position: {x: 0.55, y: -0.10}, orientation: {w: 1.0}}}}"
```

It first prints the goal it's sending. (If it says `Goal was rejected.` straight away, Nav2 hasn't finished starting:
wait a few seconds and send it again.) Then, once the robot has stopped:

```
Goal accepted with ID: 03431358acd44a1699b0c9eda9170334

Result:
    error_code: 0
error_msg: ''

Goal finished with status: SUCCEEDED
```

It took about 20 seconds. Let's ask the simulator where the robot really is:

```bash
ros2 topic echo /ground_truth/odom --once --field pose.pose.position
```

```
x: 0.5088650954911016
y: -0.11751018446335687
z: 0.12903641497635646
```

The body is now 6 cm higher than at the start: it's standing on the platform. The robot has crossed a course it had
never seen, which is what we set out to do in Part 1.

> **If the goal comes back `ABORTED`**, Nav2 gave up, often because the laptop was too busy to answer in time just after
> everything started. Have a look at where the robot is, and send the goal again.

### The classic gait: to the foot of the steps

The classic gait can't climb the steps, so its goal is the foot of them. It also needs a bit of help to get there: in
our tests, given a single goal, it made it only once in ten tries. What works is to give it a **route**: a
list of points along the middle of the passages, which Nav2 goes through one after the other.

There's a small program that sends that route for you, and tells you whether the robot got there:

```bash
ros2 run mini_pupper_4_mujoco course_run --ros-args -p target:=steps_route
```

```
{"target": "steps_route", "layout": "maze", "result": "pass", "sim_s": 14.1, "wall_s": 14.1, "final": [-0.052, -0.124, 0.081, 7.296], "tilt_max": 26.5, "held_s": 0.22, "held_from": 27.18}
```

`"result": "pass"` means the robot ended up within 12 cm of the foot of the steps, here after 14 seconds.

## How far off was the odometry?

At the end of a run, compare three answers to "where is the robot?". From the odometry:

```bash
ros2 topic echo /odom --once --field pose.pose.position
```

From the map, which is odometry plus SLAM's correction. It may print a warning or two first; press Ctrl+C once it has
given its first answer:

```bash
ros2 run tf2_ros tf2_echo map base_link
```

And the simulator's own answer, with the `/ground_truth/odom` command above. After our learned walker's run to the
platform, they said:

| Where is the robot? | x | y |
|---|---|---|
| Odometry | 0.73 | -0.07 |
| Map | 0.46 | -0.11 |
| Simulator (the truth) | 0.51 | -0.12 |

The odometry was more than 20 cm out: going by the legs alone, the robot thinks it walked further than it did. With
SLAM's correction, the map was within a few centimetres.

## Relaunching one layer

You can stop a layer with Ctrl+C in its terminal and start it again with the same command. We did that with the
navigation layer, and it came back up and passed its check. The odometry layer is the exception: it starts counting
from the start point, so after the robot has moved, restart everything from the simulator up.

## Further reading

- Nav2's [Navigation Concepts](https://docs.nav2.org/jazzy/getting_started/navigation_concepts/) covers planners, controllers, costmaps and behaviour trees properly.
- Articulated Robotics' [Navigation with Nav2](https://articulatedrobotics.xyz/tutorials/mobile-robot/applications/nav2) sets Nav2 up on a robot of its own.
- Red Blob Games' [Introduction to the A* Algorithm](https://www.redblobgames.com/pathfinding/a-star/introduction.html) shows, with pictures you can play with, how a planner can find a path on a grid.
- The ROS 2 documentation's [Understanding actions](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) goes into how an action works.
