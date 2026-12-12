# Collaborative Assembly Cell Simulator

**[Open the simulator in your browser](https://abubakrfaez.github.io/collaborative-cell-sim/)**. It works with a mouse, or with a finger on a phone or tablet.

<p align="center">
  <img src="assets/screenshot.png" alt="Top view of the cell: the UR10e places a finished part on the outfeed while the operator, inside the reduced speed zone, carries a new part" width="760">
</p>

A top view of a collaborative robot cell, built to show how speed and separation monitoring (ISO/TS 15066) works. You play the operator and keep the conveyor fed. A UR10e picks each part, assembles it at the nutrunner fixture and places it on the outfeed. Step into the amber zone and the robot slows down. Step into the red zone and it stops. Every stop shows up in your cycle time.

## How to use it

- Move the operator with the mouse, or with your finger.
- Touch the blank rack to pick up a part, then carry it to the load point on the conveyor. The conveyor holds up to four parts.
- Outside both circles the robot runs at full speed. In the amber zone it runs at reduced speed, and in the red zone it makes a protective stop.
- Press the space bar for an emergency stop, and again to release it. **RESET RUN** starts again.
- Time runs 10 times faster than real time. The panel shows times in real seconds.

## The panel

| Reading | Meaning |
|---|---|
| Units built | Finished parts placed on the outfeed |
| Avg cycle | Average time per part, green at or below the 75 s target |
| Projected / day | Parts per day at that cycle time, green at or above the 200 target |
| Safety state | Full speed, reduced speed, protective stop or emergency stop |
| Robot state | The step the robot is on: idle, reach, grip, move to the fixture, assemble, move to the outfeed, release |
| Stops | How many times the robot was stopped in the middle of its work |

## The real cell

The layout follows a semi-automated assembly cell for a belt roller support, designed in a group project at Aston University. In that design:

- The robot is a UR10e. The UR5e was rejected because it could not carry the nutrunner with its tool changer, or take the 80 Nm reaction torque.
- A Siemens S7-1200 PLC is the master. A SICK microScan3 laser scanner watches three zones around the robot, following ISO/TS 15066.
- The target is a 75 s cycle time and 200 units per day.

## What is simplified

- The UR10e is drawn from above as a two-link arm.
- The zone sizes, robot speeds and pauses are chosen for the demonstration. They are not the scanner settings or robot program of the real cell.
- The parts per day figure assumes the production time of the real target: 200 units at 75 s, about 4.2 hours.

## Run it yourself

The simulator is one file, `index.html`, with no libraries and no build step. Download it and open it in any modern browser.

It is written in HTML, CSS and plain JavaScript, and drawn on a canvas. The arm uses two-link inverse kinematics, the robot's sequence is a state machine, and the safety state comes from the operator's distance to the robot base.

More projects: [github.com/abubakrfaez](https://github.com/abubakrfaez)
