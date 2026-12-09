# Part 8. Drawing a map

![The stack so far: the map is next](media/strip_map.png)

Odometry on its own drifts, and nothing in it can notice. What we need is something to check it against, and the walls
of the course are perfect for that: they don't move. If the robot thinks it's walked 50 cm, but the wall ahead is only
10 cm closer than it was, something's not right.

In the dark room you'd do the same. As you go, you'd sketch what the torch shows you, and you'd keep looking at the
sketch to work out where you must be standing. The more of the room you see, the better both get.

That's the idea behind **SLAM**, simultaneous localisation and mapping. As the robot moves, it draws a map from the
lidar's scans, and at the same time it works out where the robot must be on that map for the latest scan to fit. We use
a well-known ROS package for it, slam_toolbox.

![The map, the odometry's starting point and the body, joined by two arrows](media/frames_chain.png)

*Two arrows, added together, say where the robot is on the map.*

Its answer comes out as one more frame, `map`, placed above `odom`. The odometry carries on counting as before, and
SLAM says how far that count has drifted. That's `map -> odom`, the correction. The map, the odometry and the body
then chain together into where the robot really is on the map.

<details>
<summary>The robot hasn't moved yet. What do you think its first map will show?</summary>

Only what the lidar can see from where the robot is standing: the walls around the start area, and a few glimpses
through the gaps between them. Everything else is still unknown, and the map shows it in grey-green.

</details>

## Starting SLAM

In a new terminal:

```bash
ros2 launch mini_pupper_4_bringup slam.launch.py
```

It prints quite a lot while it starts up. When it's ready, you'll see:

```
[lifecycle_manager_slam]: Managed nodes are active
```

SLAM's main node starts in steps (you'll see `Configuring` and then `Activating` go by), and a small node called a
lifecycle manager takes it through them. This line is the manager saying it's all the way up: SLAM is running. Nav2's
own lifecycle manager prints the same words in the next part, once all of its nodes are up.

A few more lines may follow it, sometimes a `Message Filter dropping message` warning. That's just the first scans
arriving before everything else is ready, and it's harmless.

## Did it work?

```bash
ros2 run mini_pupper_4_bringup check slam
```

```
PASS  frame map -> odom
PASS  a map on /map (60 x 30 cells)
slam: PASS
```

Each cell of the map is 2.5 cm across, so that's 1.5 by 0.75 metres. The numbers can be off by one or two as the
map grows.

## The first map

Now that there's a map, RViz has something to draw on, and it's time to have it look from the `map` frame. Click on `base_link`, next to Fixed Frame, and then on the small arrow, as in Part 4. This time the name we
want is further down the list: roll the mouse wheel over the list until `map` appears, just after `lidar_link`, and
click it. (If `map` isn't in the list, press Esc twice and open the list again.)
<!-- the clicks were made by a script through the browser desktop: from base_link as written (once), and earlier from the odom frame -->

Then drag downwards in the view with the left button, until you're looking straight down at the course.

![The first map from above: the start area in white with black walls, and the rest unknown](media/map_first.png)

*The first map. Walls are black, free floor is white, and the grey-green is what the robot hasn't seen yet.*

## Further reading

- Articulated Robotics' [SLAM with slam_toolbox](https://articulatedrobotics.xyz/tutorials/mobile-robot/applications/slam) explains SLAM step by step, with the same package we use.
- [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) itself, with all of its settings.
- Nav2's [Mapping and Localization](https://docs.nav2.org/jazzy/configuration_and_development/first_time_robot_setup_guide/sensors/mapping_localization/) shows where a map fits into navigation.
