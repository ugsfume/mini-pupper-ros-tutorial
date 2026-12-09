# Part 11. A course with real stairs (optional)

The course we've been using has a ridge, a mound and a few low steps. A course built for a real robot is more likely to
have a proper staircase up to its platform, and before we take the stack onto a real robot, we can have a dress
rehearsal on one of those. The simulator has a second course for it: the same walls, without the ridge and the mound, and with four
stairs up to the platform.

![The staircase course from above: the same walls, four stairs and the platform](media/course_stairs_top.png)

*The second course. The goal is at the far end of the platform.*

This course stands in a bigger room, so this time the map also grows past the course's walls.

Nothing after this part depends on it.

<details>
<summary>The stack was put together on the first course. Do you think it'll need changing for this one?</summary>

It doesn't. The map is drawn afresh as the robot goes, so the stack never knew the first course either. The only layer
that has to be told is the simulator, because it's the one pretending to be the world.

</details>

## Starting the stack on the new course

Stop anything that's still running from the earlier parts, with Ctrl+C in its terminal. Then start your own launch
file from Part 10, with one more argument:

```bash
ros2 launch ~/my_stack.launch.py gait:=rl layout:=maze_stairs
```

Among everything it prints, the simulator now says:

```
[mujoco_bridge]: MuJoCo maze_stairs ready: spawn (-0.55, 0.19, 0.0), ...
```

(If you haven't got a file of your own, `ros2 launch mini_pupper_4_bringup stack.launch.py gait:=rl layout:=maze_stairs`
does the same.) Wait for `[lifecycle_manager_navigation]: Managed nodes are active`, and check every layer as before:

```bash
for layer in sim description perception locomotion odometry slam navigation; do ros2 run mini_pupper_4_bringup check $layer | tail -1; done
```

## Up the stairs

The goal is the far end of the platform. There's a small program that sends it for you, and tells you how it went:

```bash
ros2 run mini_pupper_4_mujoco course_run --ros-args -p layout:=maze_stairs -p target:=platform_north
```

```
{"target": "platform_north", "layout": "maze_stairs", "result": "pass", "goal": [0.55, 0.15, 1.5708], "radius": 0.15, "start": [-0.55, 0.192, -0.024], "dist": 0.091, "sim_s": 15.7, "wall_s": 15.5, "final": [0.525, 0.062, 0.127, 5.224], "tilt_max": 22.2, "held_s": 0.28, "held_from": 60.66}
```

`"result": "pass"` means that Nav2 reported success and the robot really ended up within 15 cm of the goal, here after
16 seconds. On the way up, its nose was 22 degrees in the air.

> [!WARNING]
> **If it doesn't get there.** In our ten runs, nine passed. In the other one the robot climbed the stairs, was held at
> the turn at the top, and Nav2 gave up after about two minutes with `ABORTED`. If that happens to you, stop the stack
> and start it again.

The classic gait can't climb these stairs either: it gets its front feet onto them and stays there.
<!-- run from scripts in the published image: ten runs with the reader's own file and course_run; one with the packaged file; one with the classic gait -->
