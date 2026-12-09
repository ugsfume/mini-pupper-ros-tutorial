# Part 6. Walking

![The stack so far: walking is next](media/strip_walking.png)

Asking a robot dog to walk forward sounds simple, but there are twelve motors to move, in the right order, many times a
second, without falling over. The layers above this one don't want to think about legs at all. They just want to say
"go forward at 10 cm per second and turn a little to the left".

In ROS that request is a message on the `/cmd_vel` topic, with three numbers that matter to us: how fast to go
forward, how fast to go sideways, and how fast to turn. The **locomotion** layer listens to it and turns it into joint
positions for every leg, which it sends to the simulator. We've got two of these to choose from:

- **The learned walker** (`gait:=rl`) is a neural network trained in simulation with reinforcement learning. If the
  robot falls over, a second network, trained for the job, gets it back up again. (There's a whole tutorial on how it learned:
  [Teaching a small robot dog to walk](https://mini-pupper-rl-tutorial.readthedocs.io).)
- **The classic gait** (`gait:=classic`) is a hand-written trot. It's allowed to go faster, and it can turn on the
  spot, but it can't climb the steps at the end of the course, so with it, the goal is the foot of the steps.

![The classic gait and the learned walker, walking side by side](media/two_gaits.gif)

*The classic gait and the learned walker, both asked to walk forward.*

Both listen to the same `/cmd_vel`. You choose one now, and a couple of the layers that follow will need to be told
which.

## Starting the gait

In a new terminal, start one of the two.

<details>
<summary><b>The learned walker</b></summary>

```bash
ros2 launch mini_pupper_4_bringup locomotion.launch.py gait:=rl
```

```
[rl_walker]: turn on the spot at 1 rad/s or faster
[rl_walker]: RL walker ready: .../policies/walker; send geometry_msgs/Twist to cmd_vel (limits 0.12 m/s, 0.08 m/s sideways, 0.6 rad/s; 1.2 rad/s on the spot)
[rl_walker]: locomotion state: standing
```

</details>

<details>
<summary><b>The classic gait</b></summary>

```bash
ros2 launch mini_pupper_4_bringup locomotion.launch.py gait:=classic
```

```
[stanford_locomotion]: Stanford trot ready. Send geometry_msgs/Twist to cmd_vel; limits are +/-0.2 m/s and +/-2 rad/s.
```

</details>

Each one says how fast it's willing to go. Anything faster that we ask for gets cut down to those limits.

## Did it work?

```bash
ros2 run mini_pupper_4_bringup check locomotion
```

```
PASS  /joint_trajectory_controller/joint_trajectory at 60 Hz (needs 20)
locomotion: PASS
```

Even standing still, the gait keeps sending joint positions, because standing still on four legs takes work too.

## Taking it for a walk

First, where is the robot now? The simulator knows:

```bash
ros2 topic echo /ground_truth/odom --once --field pose.pose.position
```

```
x: -0.5498300379903074
y: 0.19277343044641504
z: 0.06907220519346607
```

<details>
<summary>We're about to ask it to walk forward at 10 cm per second for three seconds. Where do you think it'll end up?</summary>

About 30 cm further on, standing on the course's ridge.

</details>

Thirty messages at ten a second make three seconds:

```bash
ros2 topic pub --times 30 --rate 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1}}"
```

Run the `echo` command again, and `x` should have gone up by about 30 cm.

In RViz the legs move, but the robot stays
in the middle of the grid, and it's the scan's dots that slide backwards past it. RViz is still looking from the body's
frame, and from there, it's the walls that move.

 With the learned walker,
`ros2 topic echo /locomotion/state --once` shows what it's up to: `standing`, `walking`, and if it ever falls, `fallen` and
`getting_up`.

**Before you go on**, put the robot back where it started:

```bash
ros2 topic pub --once /mujoco/reset std_msgs/msg/Empty
```

The next layer assumes that the robot is still at the start when it begins counting.

> [!TIP]
> **Try this (2 minutes).** The simulator can give the robot a shove. This one pushes it to its right:
>
> ```bash
> ros2 topic pub --once /mujoco/push geometry_msgs/msg/Vector3 "{x: 0.0, y: -1.0}"
> ```
>
> The learned walker shifts a few centimetres and stays up. The classic gait can't take even that: it goes over and
> stays there, so with the classic gait, go straight to the reset below. With the learned walker, now try `y: -1.5`, and
> keep an eye on the locomotion terminal. This time it goes over, and it's back on its feet in under two seconds: the
> terminal shows `getting_up`, `fallen`, `getting_up` again, and then `standing`. Either way, finish with the reset
> command above.
<!-- run from scripts: the learned walker -1.0 twice and -1.5 four times; the classic gait -1.0 three times (over each time) and -1.5 twice -->
