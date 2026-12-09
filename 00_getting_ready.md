# Part 0. Getting ready

In this tutorial we'll put together the software that lets a small four-legged robot find its own way through an obstacle
course, first in a simulator, then on the real robot. Everything runs inside a **container**: a small, ready-made Linux
system with ROS 2, the simulator and all of the robot's software already installed. It's a big download, so in this part we
get it ready and check that it runs.

> [!NOTE]
> **Coming to a workshop?** Please do this part at home before the day, and run the `docker pull` command below once more
> the day before.

In this part we'll cover:

- What you'll need
- Installing Docker
- Downloading the image
- Starting your container
- Checking that it all works

## What you'll need

- **A laptop** running Windows 10 or 11, macOS (an Apple chip or an Intel one), or Linux.
- **About 10 GB of free disk space**: the image takes about 6 GB once it's unpacked, and Docker needs some room of its own.
- **A web browser.** The robot's windows show up in a browser tab.
- **A decent internet connection**, for the download of a little over 1 GB.

You don't need to know ROS, or anything about robots. It'll help if you've used a terminal before, at least to type a
command and read what it prints. We'll explain the rest as we go.

## Installing Docker

Docker is the program that runs containers.

- **On Windows or a Mac**, install **Docker Desktop**, following Docker's own guide for
  [Windows](https://docs.docker.com/desktop/setup/install/windows-install/) or
  [Mac](https://docs.docker.com/desktop/setup/install/mac-install/). On a Mac, pick the download that matches your chip
  (Apple or Intel: the Apple menu, then "About This Mac", tells you which). Once it's installed, open Docker Desktop, accept its terms,
  and wait until it says **Engine running**. It may ask you to sign in: you can skip that. Docker Desktop doesn't start
  by itself when your laptop starts, so open it each time before using the commands below. On Windows, the installer may ask you to turn on WSL 2
  (the part of Windows that runs Linux programs) and to restart your laptop: say yes to both.
- **On Linux**, install **Docker Engine** with [Docker's guide](https://docs.docker.com/engine/install/) for your
  distribution, and then follow its
  [post-installation step](https://docs.docker.com/engine/install/linux-postinstall/) that lets you use Docker without
  `sudo`. If Docker isn't running later on, `sudo systemctl start docker` starts it.

Now open a terminal (on Windows, **PowerShell**; on a Mac, **Terminal**) and check that it works:

```bash
docker run --rm hello-world
```

It prints a few lines starting with `Hello from Docker!`. If it says it can't connect to the Docker daemon (on Windows:
`failed to connect to the docker API at npipe:...`), Docker isn't running yet: open Docker Desktop (or, on Linux, start
the Docker service), wait for it, and try again.

## Downloading the image

An **image** is the container's starting point: everything installed, ready to go. Let's download ours:

```bash
docker pull ghcr.io/mangdangroboticsclub/mini-pupper-4-ros-workstation
```

This is the big download, so it may take a while. You'll see a list of layers, each with its own progress bar. When it's
done, it prints `Status: Downloaded newer image` (or, if you already had the latest one, `Image is up to date`).

## Starting your container

Now we make a container from the image. It's the one you'll use for the rest of the tutorial, so it's worth getting right:

```bash
docker run -d --name pupper -p 127.0.0.1:6082:6082 -e NOVNC_BIND=0.0.0.0 -e ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST ghcr.io/mangdangroboticsclub/mini-pupper-4-ros-workstation sleep infinity
```

There's quite a lot in that line, so let's break it down:

- `-d` starts the container in the background, and `--name pupper` gives it a name, so that we can talk to it later.
- `-p 127.0.0.1:6082:6082` and `NOVNC_BIND=0.0.0.0` let the browser on your laptop reach the container's desktop. The
  `127.0.0.1` part means "this laptop only", so nobody else on the network can.
- `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST` keeps the robot's programs talking only to each other, inside the container,
  and not to anything else on the network.
- `sleep infinity` is what the container runs while we're not using it: nothing, for as long as we like.

It prints a long string of letters and numbers (the container's ID), and that's it.

## Checking that it all works

The image comes with a check that starts a simulated robot, opens RViz (the window where we'll watch the robot) on a
desktop that you can see in your browser, and measures how fast your laptop runs the simulation:

```bash
docker exec -it pupper /entrypoint.sh setup_check
```

It takes under a minute, and then it prints something like this:

```
Starting the desktop...
Starting the simulator and RViz (this takes under a minute)...
PASS  /clock at 203 Hz (needs 100)
PASS  /joint_states at 200 Hz (needs 150)
PASS  /imu/data at 100 Hz (needs 80)
PASS  /scan_raw at 10 Hz (needs 8)
sim: PASS

Simulation speed: 1.00 x real time (1.0 is full speed).

Now open this address in your web browser: http://localhost:6082/vnc.html?autoconnect=true&resize=scale
You should see RViz: a grid on a dark background, with the Displays panel on the left.

setup check: PASS
Press Ctrl-C when you've seen RViz in the browser.
```

Open that address. You should see RViz filling the browser tab: a grid on a dark background, with a panel called
Displays on the left. Don't worry that it shows a warning and not much else: nothing else is running yet, and that
comes in the parts that follow. Once you've seen it, go back to the terminal and press Ctrl+C. It prints `Stopped.` and gives you your prompt back.

If you got `setup check: PASS` and RViz in your browser, you're all set. It's also worth noting the simulation speed: if
it's well below 1, your laptop finds the simulator hard work. (At a workshop, please tell the organisers in advance.)

## If something went wrong

- **A `FAIL` line** comes with a hint underneath. The full logs are in `/tmp/setup_check` inside the container.
- **`port is already allocated`** or **`address already in use`** when starting the container means another program is
  using port 6082 (Docker may print the container's ID first, as if it had worked). Close that program, or restart your
  laptop, then run `docker rm pupper` and start the container again.
- **`Conflict. The container name "/pupper" is already in use`** means you've made it before. That's fine:
  `docker start pupper` brings it back.
- **You closed the terminal without pressing Ctrl+C**, and the check won't finish (it
  normally takes under a minute): press Ctrl+C (it may print a long Python error, which is harmless), run
  `docker restart pupper`, then the check.
- **Anything else**: start again with a fresh container. `docker rm -f pupper` removes it, and then the `docker run`
  command makes a new one.

## Stopping, and coming back

When you're done, `docker stop pupper` stops the container. It takes about ten seconds and prints `pupper` when it's
finished. `docker start pupper` brings it back, just as you left it, and then the `docker exec` commands work again.

**To get the newest image** later on, run the `docker pull` command once more: if we've improved anything since, it
downloads just the part that changed. Your container was made from the old image, so swap it for a new one:

```bash
docker rm -f pupper
```

and then run the `docker run` command from [Starting your container](#starting-your-container) again.
