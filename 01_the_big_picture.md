# Part 1. The big picture

Imagine waking up in a room you've never seen, in the dark. All you have is a small torch, and you'd like to get to
the door.

You'd manage, but there's more going on than you might think.

<details>
<summary>Before you read on: what would you need, to get across that room? Try to list a few things.</summary>

Here's our list.

- **Something to see with.** The torch only lights up a patch at a time, but that's enough to tell you where the walls
  are.
- **Knowing where your own hand is.** The torch shows you a wall in front of *it*. To know where that wall is from
  where you're standing, you have to know where you're holding the torch, and which way it's pointing.
- **Legs that do what you ask.** You decide "forward a bit, then left", and you don't think about each muscle.
- **A feel for how far you've gone.** Even with the torch off you'd know roughly, because you can count your steps.
- **A picture of the room in your head**, which you build up as you go, and an idea of where you are in it.
- **A route** to the door on that picture, and a way to change it when there turns out to be a chair in the way.

</details>

Our robot is in much the same position. It's a small four-legged robot, standing at one end of an obstacle course that
it has never seen, and we'd like it to get to the other end by itself. It's going to need everything on that list, and
in this tutorial we'll give it each one in turn.

## The stack

Each of those abilities is a piece of software, and most of them build on the ones before. There's no point in
planning a route before there's a map, and there's no map without something to see with. So we'll put them together
from the bottom up, like a tower of blocks.

![The stack as a tower of seven blocks, with RViz beside it](media/stack.png)

*The stack that we're going to build. Each block gets a part of this tutorial to itself.*

Starting from the bottom:

- **A robot.** Something with motors and sensors. To begin with it'll be a simulated one, and later on the real thing.
  Either one gives the layers above it the same readings to work with. (Part 3)
- **Frames.** Where each part of the robot is: where a sensor sits on the body and, later, where the body is in the
  room. (Part 4)
- **Lidar.** The robot's torch is a lidar, a sensor that measures the distance to whatever is around it. This layer
  tidies up what it sees. (Part 5)
- **Walking.** Turning "go forward, turn left" into the motion of twelve motors. (Part 6)
- **Odometry.** The robot's own reckoning of how far it has gone. (Part 7)
- **A map**, drawn as the robot goes, and the robot's place on it. (Part 8)
- **Navigation.** A route to the goal, and the walking commands to follow it. (Part 9)

Off to the side is **RViz**. It isn't a layer of the stack. It's a window that shows us what the robot is seeing and
what it has worked out, and we'll have it open the whole time.

At the top of each part you'll find a small copy of this picture, to show how far up the tower we've got.

## Nodes and topics

All of this is built with **ROS 2**, a set of libraries and tools for building a robot's software. There's a lot to
ROS, but to follow this tutorial you only need two ideas.

The first is that a robot's software isn't one big program. It's lots of small ones, and each has one job: one reads
the lidar, one works out how to move the legs, one draws the map. ROS calls each of these running programs a **node**.

The second is how the nodes talk to each other. Think of a group chat for each subject. The node that reads the lidar
posts every new scan in a chat called `/scan_raw`. Any node that's interested in scans has joined that chat, and gets
all of them. The lidar's node doesn't need to know who's reading. ROS calls these chats **topics**. In ROS terms, the
lidar's node *publishes* on the topic `/scan_raw`, and the others *subscribe* to it.

![Two nodes subscribed to a topic that a third node publishes on](media/ros_topics.gif)

*One node publishing messages on a topic, and two nodes subscribed to it. From the
[ROS 2 documentation](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

That's what lets us swap one program for another. We'll be doing it twice: you'll get to choose between two ways of
walking, and at the end the simulator makes way for the real robot.

## How each part goes

Parts 3 to 9 each add one layer, and they all go the same way:

1. We look at the problem that the layer is there to solve.
2. We start the layer with one command, in a terminal of its own.
3. We check it with another command, `ros2 run mini_pupper_4_bringup check` followed by the layer's name. It listens
   for a few seconds and prints `PASS` or `FAIL`, with a hint when something's missing.
4. We have a look at what's changed in RViz.
5. There's something to try, if you've got a couple of minutes to spare.

We won't be going deep into the theory behind any of the layers. The aim is to know what each one is for, and how to
tell that it's working.

Here and there you'll come across a question with its answer folded away, like the one at the top of this page. Have a
guess before you open it.

## Further reading

- The ROS 2 documentation's [basic concepts](https://docs.ros.org/en/jazzy/Concepts/Basic.html) page gives the bigger picture of what ROS is made of.
- Its tutorials on [nodes](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) and [topics](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) go into the two ideas on this page, with commands to try.
