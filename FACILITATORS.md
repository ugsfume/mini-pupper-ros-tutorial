# For facilitators: running the robot part of a workshop

This page is for the people who prepare the robots and help on the day. It isn't part of the tutorial's site.
Attendees work through Parts 0 to 10 in simulation (Part 11 is optional), then Parts 12 to 14 on a real Mini Pupper 4+, one robot per group.

## Before the day: each robot

Flashing and setting up a robot follows the
[Mini Pupper 4+ ROS 2 image's README](https://github.com/mangdangroboticsclub/mini-pupper-4-pi-image); here is what to add for a workshop.

1. **Flash a card** with the image. Use good-brand cards, and boot every card once before the day. A tool such as
   balenaEtcher can write several cards at once. Bring two spare flashed cards.
2. **Wi-Fi:** put the workshop router's network in `network-config` before the first boot (README, step 3).
3. **First login:** choose one workshop password for all robots; attendees will type it.
4. **ROS domain:** 20 + the group's number (group 1: 21, group 2: 22, ...). `robot_link` then tells attendees
   "linked to group N's robot", which is an easy check that they reached the right one.
5. **Calibrate** each robot (README, step 6). A FAIL on the get-up's range is fine: the stack doesn't use the get-up.
6. **Firmware:** the servo board's firmware stops the servos at its overheating limit: 60 °C in the published releases so
   far, 75 °C in the build the image was tested with (the image's release notes say which). With 60 °C, plan more rests.
7. **One start with a goal** (Parts 13 and 14), with a laptop linked. If the start fails with `Nav2 did not come up`, check the
   lidar's cable: a loose one lets the lidar spin but sends no data.
8. **A label on the robot:** the group number, the password, and its address (fixed by the router, below).
9. **Batteries:** charged, plus spares and chargers; one charge lasts roughly a session of starts.

## The router

- One router just for the workshop, with a password and no sign-in page.
- **Client isolation (also called AP isolation) off**, and not a guest network: laptops must reach the robots directly
  (ssh and the link both do).
- A reserved address for each robot (DHCP reservation), so the address on its label stays right.
- Test it beforehand with every robot and a few laptops connected.

## Laptops

- Attendees do Part 0 before the day, including the image download: 30 downloads at once at the venue would be slow.
- On Windows, Docker Desktop doesn't start by itself: if `docker` can't connect, open Docker Desktop and wait for
  "Engine running".
- VPNs must be off for the robot part.

## On the day

- Simulation first (Parts 1 to 10), then the robots (Parts 12 to 14).
- During a goal, nobody stands inside the course or within about 20 cm of its walls: the lidar sees people as obstacles.
- Check where the robot starts before each run.
- **Heat:** the start shows the hottest servo before it arms. At 60 °C or more, rest the robot for ten minutes, limp or
  switched off. A robot left standing still is loaded and keeps warming; limp or off is what cools it.
- After a run ends the robot lies limp until Enter; about 2 seconds after Enter it stands itself up. Keep hands clear.

## When something goes wrong

**A robot:**
1. Is it on and charged? Does its screen show an address?
2. Can the group log in (`ssh ubuntu@<address>`)? If not: same Wi-Fi, VPN off, the router's isolation.
3. The start's `FAIL:` line says what stopped it (Part 13 lists the common ones). `a locomotion node is already running`
   means two robots share a ROS domain.
4. A lost terminal: log in again and `tmux attach`.
5. Hot servos: rest it.

**A laptop:**
1. Docker Desktop running ("Engine running")?
2. The container running (`docker start pupper`), with no simulation in it when linking to a robot?
3. `robot_link`'s message: `can't reach a robot` (network, VPN, the robot's start not running); a running simulation;
   a frozen picture (`robot_link --stop`, then again).

**Fallbacks:** goals typed at the robot's prompt need no laptop; a teammate's laptop can watch the same robot.
