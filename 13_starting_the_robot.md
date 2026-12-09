# Part 13. Starting the robot

In this part we'll cover:
- how to stop the robot, before we start it;
- starting the stack on the robot with one command;
- sending it a first goal from its own terminal.

## How to stop it

It's worth knowing this before the legs are switched on. Once the robot is running, there are two ways to stop it,
both in the terminal where you started it:

- **Enter**, at its goal prompt with nothing typed, is the ordinary stop. The robot stands, then lies down.
- **Ctrl+C** is the emergency stop. The robot goes limp at once, wherever it is.

Either way, that's the end of that start: the stack has stopped, and to walk again you run the start command again.
If you've been driving the robot from your laptop, come back to this terminal to stop it.

There's more on both at the end of [Part 14](14_from_your_laptop.md#stopping-it).

## Starting the robot

Open a terminal on your laptop (on Windows, PowerShell; on a Mac, Terminal) and log in to the robot. Here and below,
put the robot's address, the one on its screen, in place of `<IP>`:

```bash
ssh ubuntu@<IP>
```
<!-- run through a jump host with the password supplied by a script, not typed by hand -->

The first time, ssh asks whether you trust this computer: type `yes`. Then it asks for the robot's password.

Then start a `tmux` session. If your connection drops, the robot keeps going, and `tmux attach` after logging in again
brings you back to it:

```bash
tmux
```
<!-- run through ssh, not typed by hand -->

And start the stack:

```bash
bash ~/mp4-workshop/src/mini_pupper_4_bringup/scripts/start_robot.sh
```
<!-- run through ssh via a jump host and tmux send-keys, not typed by hand -->

It checks the robot and brings the layers up one after another, with the legs not yet armed:

```
[05:28:40] settings from ~/.mp4_env (ROS domain 22)
[05:28:40] start on minipupper; logs in /home/ubuntu/mp4_runs/start_...
[05:28:40] this robot's calibration (calibrate_robot.sh, its checks: FAIL): /home/ubuntu/.config/mini_pupper_4/policies
[05:28:40] WARN a joint lost some of its trained range: see /home/ubuntu/.config/mini_pupper_4/policies/report.md
[05:28:40] policies: /home/ubuntu/.config/mini_pupper_4/policies
[05:28:40] ok    nothing holds /dev/ttyAMA0
[05:28:40] ok    nothing holds /dev/ttyAMA2
[05:28:43] started stack (pid 3796)
[05:28:51] hottest servo: 40.5 degC
[05:28:51] started bag (pid 4282)
[05:28:51] started load (pid 4284)
[05:28:51] started link (pid 4287)
[05:28:52] laptops connect with: robot_link <IP>
[05:29:00] ok    sensors, SLAM and Nav2 are up, 20 s after the start; the legs are not armed
[05:29:00] real-time priority: driver yes, walker yes
Hands off the robot, people clear: it stands firm and then walks on goals. Ctrl-C stops it. (Enter)
```

A few of these lines are worth a closer look. `/dev/ttyAMA0` and `/dev/ttyAMA2` are the serial ports to the servo board
and the lidar: the start makes sure nothing else is using them. "Started stack" is everything you built in Parts 4 to 9,
launched together on the robot. "Started link" is a small bridge that lets laptops on the same network watch the robot,
and the line after it tells you how to connect. The calibration's `FAIL` and the warning under it are about the get-up
policy, which is switched off on the real robot: they don't stop the robot from walking.

Make sure nobody is near the robot, and press Enter. The robot stands up firmly, and after about ten seconds:

```
[05:29:15] ok    armed and streaming 9 s after Enter: ready for goals
Goal x y [heading deg] from the start (x ahead, y left, metres), or click one in RViz; Enter to finish:
```

> **If the start fails**, it says why on its `FAIL:` line. `Nav2 did not come up` can mean the lidar sends no data:
> if it spins but the map stays empty, switch the robot off and reseat the lidar's cable. If the lines just above it say
> `the servo board does not answer`, the robot's computer can't reach the board that drives the legs: check that the
> robot's battery is charged. `a locomotion node is already running` means another stack is already running, on this robot
> or on another robot on your network that uses the same ROS domain: each robot needs its own.

## A first goal, from the robot's terminal

You can also type a goal at the robot's prompt, in metres from where the robot started: `x` ahead, `y` to the left.
This works even without a laptop:

```
Goal x y [heading deg] from the start (x ahead, y left, metres), or click one in RViz; Enter to finish: 0.9 0
[05:34:07] goal 1: (0.9, 0), heading 0.0 deg
[05:34:33] goal 1: Goal finished with status: SUCCEEDED
```
