# Part 14. Watching and driving from your laptop

In this part we'll cover:
- connecting your laptop to the robot and watching it in RViz;
- sending it goals from RViz;
- driving it with the keyboard;
- stopping it safely.

## Watching it from your laptop

Leave the robot's terminal as it is, waiting for goals. Open a new terminal on your laptop, go inside the container
(`docker exec -it pupper /entrypoint.sh`, as in Part 2), and connect to the robot:

```bash
robot_link <IP>
```
<!-- run through a script in the container (docker exec), not typed in an interactive terminal -->

```
PASS: linked to group 2's robot (ROS domain 22) at <IP> (laptops connected to it: 1).
RViz shows it here: http://localhost:6082/vnc.html?autoconnect=true&resize=scale
Send a goal with "2D Goal Pose". robot_link --stop disconnects.
```

It names the robot by its ROS domain, the number that keeps robots sharing a Wi-Fi network from talking over each other
(Part 12), so you can check that you've reached the right one. Open that address in your browser. RViz shows the robot's
map as it grows, the lidar's scan, and the costmaps Nav2 plans with. Wave a hand near the robot: you'll see the scan
follow it.

![RViz showing a map of an office in white, with coloured margins round its furniture and walls](media/robot_rviz_office.png)

*A robot crossing our office, as RViz shows it on a laptop: the map so far in white, and the costmaps' margins round
everything the lidar has seen.*
<!-- redrawn from a recorded robot run, in the published workstation image's RViz with the laptop's layout -->

The link carries ROS topics between the robot and your laptop, and nothing else. That's enough to watch everything, and
to send goals and driving commands, but Nav2's actions don't cross it. So on the real robot, goals go from RViz's
**2D Goal Pose** tool, as in the simulator, and not from the `ros2 action send_goal` command of Part 9.

> **If it fails:** `can't reach a robot` means your laptop can't see the robot on the network: check the address, that
> you're on the robot's Wi-Fi with any VPN off, and that the robot's start is running. `a simulation ... is running in
> this container` means just that: your simulation would also talk to the robot, so stop it first. If the picture stops
> updating, run `robot_link --stop` and then `robot_link` again.

## Sending a goal

Click **2D Goal Pose** in RViz's toolbar, then click on the map where you'd like the robot to go, and drag in the
direction it should face when it gets there. The planned path appears, and off it goes. Try a goal around an obstacle.

Goals clicked in RViz don't show up at the robot's prompt: watch them in RViz. A new goal replaces the one the robot is
working on.

![On the left, a map drawn by the robot with its track; on the right, the real course from above with the robot in it](media/robot_map_course.gif)

*The whole stack on a real course: on the left, the map the robot drew as it walked; on the right, the course from
above.*

## Driving it with the keyboard

In another new terminal inside the container:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r cmd_vel:=cmd_vel_smoothed
```
<!-- run through a pseudo-terminal from a script, one key (j): the robot turned about 12 degrees in half a second, then stood while the command went on; driven by hand from a laptop on another day (two runs) -->

It prints which keys do what. Your commands go into the robot's stack just before the collision monitor, the same way
Nav2's do.

## Stopping it

Press Enter at the robot's prompt without typing a goal:

```
[05:35:09] graceful stop: the robot stands, holds about 5 s, then lies down; then hold it
   [driver-1] [INFO] [1796621719.796877059] [mp4_driver]: driver stopped: stop: stop (longest STATE interval while streaming 30.4 ms; hottest servo 58.2 degC (servo 9), largest current 800 mA since the link opened)
goal 1 (0.9, 0, heading 0.0): Goal finished with status: SUCCEEDED; map pose at the end (0.831, -0.050)
[05:35:23] e-stop confirmed by the driver
[05:35:23] The robot is limp (for up to 10 min). Hold it or lift it onto the stand, hands clear of the legs, then Enter: it will stand itself up
[05:35:33] PASS. Logs: /home/ubuntu/mp4_runs/start_...
```

The robot lies down and goes limp. Hold it, keep your hands clear of the legs, and press Enter: about 2 seconds later
it stands itself up. That start is over: to walk again, run the start command again, as in Part 13. `Ctrl+C` is the emergency stop: the robot goes limp at once, wherever it is, and you get the same prompt. The start then
ends with `FAIL`, which is just its way of saying it was interrupted.

The servos warm up as the robot walks. The start shows the hottest one before it arms; if it's 60 °C or more, let the
robot rest for ten minutes, limp or switched off.

When you're done, `sudo poweroff`, wait for the robot's computer to stop blinking, and switch the robot off.
