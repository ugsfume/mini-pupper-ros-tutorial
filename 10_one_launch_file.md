# Part 10. All in one file

![The stack, complete](media/strip_all.png)

A terminal for each layer is a good way to see what each one does, and a bad way to start a robot every morning. ROS launch
files can include other launch files, so we can write one file that starts the whole stack with a single command.

We've made a start on it for you. It already has RViz and the simulator; your job is to add the rest.

## Before you start

Stop everything from the earlier parts: press Ctrl+C in every terminal where something is running, RViz's included.
Otherwise you'd end up with two of everything, two simulators included.

## The starter file

Copy it somewhere of your own and open it:

```bash
cp ~/ros2_ws/src/mini_pupper_4_bringup/launch/starter.launch.py ~/my_stack.launch.py
nano ~/my_stack.launch.py
```
<!-- nano not run; the edit below was made with a script, as the diff shows -->

Near the bottom you'll find this:

```python
        layer("rviz"),
        layer("sim", spawn=spawn),
        # Add the other layers here, one line each, for example:
        #   layer("locomotion", gait=gait),
        # Which layers does the robot need, and in which order? Which ones need to know the gait?
```

`layer("name", ...)` includes `name.launch.py` from the bringup package, the same file that we started by hand, and
whatever comes after the name is passed on as its arguments, just like `gait:=rl` on the command line. `gait` and
`spawn` are the file's own arguments, so that `ros2 launch ... gait:=classic` can be passed on to the layers.

Add one line for each of the layers from Parts 4 to 9. Think back to which ones we had to tell the gait. (In the
simulator, the odometry also needs to know where the robot started: that's its `spawn` argument.) When you're done, save with Ctrl+O and Enter, and
leave with Ctrl+X.

<details>
<summary>Does the order of the lines matter?</summary>

Hardly. All the layers in a launch file start at about the same time, and each one waits for what it needs, as Nav2
waits for the map. Putting them in the order of the stack just makes the file easier to read.

</details>

## Running it

```bash
ros2 launch ~/my_stack.launch.py gait:=rl
```

`ros2 launch` takes a path to a file as well as a package name. Everything now prints into this one terminal, which is a
lot. Wait until you see `[lifecycle_manager_navigation]: Managed nodes are active`, about 10 seconds for us. (SLAM
prints the same words a little earlier, from `[lifecycle_manager_slam]`: that one doesn't count.) Then, in another
terminal, check every layer in one go:

```bash
for layer in sim description perception locomotion odometry slam navigation; do ros2 run mini_pupper_4_bringup check $layer | tail -1; done
```

Each check listens for a few seconds, so the whole loop takes about 40 seconds:

```
sim: PASS
description: PASS
perception: PASS
locomotion: PASS
odometry: PASS
slam: PASS
navigation: PASS
```

If a line says `FAIL`, or `Process exited with failure 1` takes the place of a layer's line, run that layer's check on
its own (`ros2 run mini_pupper_4_bringup check perception`, say) to see what it's missing. It may just need a few more
seconds.

From here it's the same as before: a goal from RViz, or the `ros2 action send_goal` command from Part 9. Our run with
this file reached the platform in about 20 seconds.

> With everything running at once, your laptop is busy, and a `ros2 topic echo` may sometimes answer
> `topic [...] does not appear to be published yet`. Run it again.

> [!TIP]
> **Try this (3 minutes).** What happens if a layer is missing? Stop your stack with Ctrl+C, put a `#` in front of the
> `slam` line in your file, and launch it again. This time `Managed nodes are active` never comes for navigation, and
> the terminal keeps repeating `Timed out waiting for transform from base_link to map`. In the loop of checks, the last
> two lines are replaced by `Process exited with failure 1`: without SLAM there's no map, and Nav2 is waiting for one.
> Take the `#` out again when you've seen it.
<!-- run from scripts, three times: the file without the slam line, the loop of checks, the navigation log, and the line put back -->

## The answer

If you get stuck, or want to compare, our version is in the same package:

```bash
ros2 launch mini_pupper_4_bringup stack.launch.py gait:=classic
```

That's the classic gait; `gait:=rl` gives you the learned walker. With the classic gait, send its route with
`course_run` as in Part 9. Have a look inside the file too
(`~/ros2_ws/src/mini_pupper_4_bringup/launch/stack.launch.py`). It's longer than yours, because it has more settings,
and because it also works on the real robot: when the variable `MP4_MODE` is `robot`, it starts the robot's driver
instead of the simulator. That's where we're going next.

## Further reading

- The ROS 2 documentation's [Creating a launch file](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) goes further into what a launch file can do.
