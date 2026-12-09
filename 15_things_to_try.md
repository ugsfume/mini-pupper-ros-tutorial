# Part 15. Things to try

You've built the whole stack, layer by layer, and taken it onto a real robot. Every layer is an
ordinary ROS program, so you can add your own beside it, change how a layer behaves, or swap one for another. Here are
a few places to start, all in the simulator.

Start the whole stack first, as in Part 10:

```bash
ros2 launch mini_pupper_4_bringup stack.launch.py gait:=rl
```

and wait for `[lifecycle_manager_navigation]: Managed nodes are active`.

## A node of your own

Let's write a small node that listens to the lidar and tells us how close the nearest thing is. In a new terminal in
the container, make a file called `closest.py` in your home folder (`nano ~/closest.py`) with this in it:
<!-- nano not run; the file was written with a script -->

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan


class Closest(Node):
    def __init__(self):
        super().__init__("closest")
        self.create_subscription(LaserScan, "/scan", self.on_scan, 10)

    def on_scan(self, scan):
        closest = min(r for r in scan.ranges if scan.range_min < r < scan.range_max)
        self.get_logger().info(f"closest: {closest:.2f} m", throttle_duration_sec=1.0)


rclpy.init()
rclpy.spin(Closest())
```

Every time a scan arrives on `/scan`, `on_scan` runs and picks the shortest valid distance out of it. Run it:

```bash
python3 ~/closest.py
```

```
[INFO] [1796626874.242548702] [closest]: closest: 0.14 m
[INFO] [1796626875.325090995] [closest]: closest: 0.14 m
```

At the start, the nearest wall is 14 cm away. Send the robot a goal and watch the number change as it walks.

**Try this:** print the direction of the nearest thing too. The angle of reading `i` is
`scan.angle_min + i * scan.angle_increment`, measured in the lidar's own frame, `lidar_link`. Remember Part 4: the lidar
is turned 90 degrees to the right, so its zero points to the robot's right. Can you turn it into an angle from the robot's
nose?

## Changing a setting while it runs

Most of a layer's behaviour is set by its parameters, and many of them can be changed while it's running. Let's slow the
learned walker down. If you sent a goal in the last section, the robot is already on the platform, so first stop the
stack with Ctrl+C and start it again. Then, in a new terminal:

```bash
ros2 param get /controller_server FollowPath.desired_linear_vel
```

```
Double value is: 0.12
```

That's the speed, in metres per second, that Nav2's controller aims for. Make it 0.08:

```bash
ros2 param set /controller_server FollowPath.desired_linear_vel 0.08
```

```
Set parameter successful
```

Now send the goal from Part 9. In our runs it took about 24 seconds at 0.08, against about 20 at 0.12. A change made this way lasts until the stack stops; to keep it, it
belongs in the layer's settings file. Going below 0.08 isn't a good idea on this course: the learned walker needs some
speed to get over the slopes.

## Swapping a layer

You've already done this once: `gait:=classic` in Part 10 swaps the learned walker for the hand-written gait, and the rest
of the stack carries on as before, because both gaits listen to the same `/cmd_vel`. That's the idea behind the whole
stack: as long as a layer reads and writes the same topics, you can replace it with your own.

## Where to go from here

To turn your own node into something that can grow, put it in a package of its own:

- The ROS 2 documentation's [Creating a package](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)
  and [Writing a simple publisher and subscriber (Python)](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)
  take you from a single file to a proper package.
- [Understanding parameters](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)
  goes further into the settings we changed above.

To take the ideas further:

- The [TurtleBot 4 user manual](https://turtlebot.github.io/turtlebot4-user-manual/) takes another ROS 2 robot through
  [mapping](https://turtlebot.github.io/turtlebot4-user-manual/tutorials/generate_map.html) and
  [navigation](https://turtlebot.github.io/turtlebot4-user-manual/tutorials/navigation.html), with the same SLAM and Nav2.
- [CHAMP](https://github.com/chvmp/champ/tree/ros2) is an open-source walking controller for four-legged robots, with
  demos of SLAM and Nav2 in simulation (its ROS 2 version is for ROS 2 Humble).
- Nav2's [tutorials](https://docs.nav2.org/jazzy/tutorials/) and its [First-Time Robot Setup Guide](https://docs.nav2.org/jazzy/configuration_and_development/first_time_robot_setup_guide/)
  show how to put navigation on a robot of your own.

For something more advanced, these projects use other sensors, mostly a camera or a 3D lidar:

- [apriltag_ros](https://github.com/christianrauch/apriltag_ros) finds AprilTags, printed square markers, in a camera's
  images, and publishes where each one is as a frame on `/tf`.
- [RTAB-Map](https://github.com/introlab/rtabmap_ros) is SLAM that builds 3D maps from cameras or lidars.
- [Isaac ROS Visual SLAM](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam) does SLAM from stereo cameras,
  using an NVIDIA graphics card to keep up.
- [KISS-ICP](https://github.com/PRBonn/kiss-icp) works out how a 3D lidar has moved from its scans alone, odometry
  without the legs, and comes with a ROS 2 node.

And for this robot:

- All of the stack is in the [mini-pupper-4-ros](https://github.com/mangdangroboticsclub/mini-pupper-4-ros) repository.
- [Teaching a small robot dog to walk](https://mini-pupper-rl-tutorial.readthedocs.io) tells how the learned walker
  learned, and shows you how to train one of your own.

Thanks for following along!
