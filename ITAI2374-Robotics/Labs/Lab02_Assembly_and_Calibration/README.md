# Lab 2: PiDog Assembly and Calibration

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Take a PiDog kit from a table of loose parts to an assembled, powered robot whose 12 servos are aligned well enough to stand and walk.

## Approach
Followed the official assembly manual: chassis, Raspberry Pi on standoffs, Robot HAT stacked on top, legs, then the battery pack underneath. Mounted the camera, IMU, ultrasonic module and touch sensors, routed the cables, and ran the calibration routine on all 12 servos to check each joint's neutral position.

## Results
The robot was fully assembled and powered on with the HAT status lights on, and all 12 servos were calibrated. The build is documented in a 22-photo log in four stages in [`photos/`](photos/), and I made a components slide deck from it.

## Build photos

| <img src="photos/01-acrylic-leg-pieces-laid-out.jpg" width="220"> | <img src="photos/02-base-plate-with-standoffs.jpg" width="220"> | <img src="photos/03-pi-seated-on-bracket.jpg" width="220"> |
| --- | --- | --- |
| <img src="photos/04-securing-standoffs.jpg" width="220"> | <img src="photos/05-fitting-pi-onto-base.jpg" width="220"> | <img src="photos/06-ribbon-cable-to-pi.jpg" width="220"> |
| <img src="photos/07-wiring-harness-to-pi.jpg" width="220"> | <img src="photos/08-display-board-installed.jpg" width="220"> | <img src="photos/09-controller-board-stacked.jpg" width="220"> |
| <img src="photos/10-board-stack-ribbon-routed.jpg" width="220"> | <img src="photos/11-securing-stack.jpg" width="220"> | <img src="photos/12-servo-controller-with-servos.jpg" width="220"> |
| <img src="photos/13-servo-cables-plugged-in.jpg" width="220"> | <img src="photos/14-controller-powered-status-lights.jpg" width="220"> | <img src="photos/15-fastening-component.jpg" width="220"> |
| <img src="photos/16-servos-staged-around-assembly.jpg" width="220"> | <img src="photos/17-electronics-stack-servo-leads.jpg" width="220"> | <img src="photos/18-servos-and-leg-pieces-sorted.jpg" width="220"> |
| <img src="photos/19-leg-segments-hardware.jpg" width="220"> | <img src="photos/20-attaching-legs-to-servos.jpg" width="220"> | <img src="photos/21-assembled-body-with-servos.jpg" width="220"> |
| <img src="photos/22-battery-pack-mounted.jpg" width="220"> |

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`0_calibration.py`](https://github.com/sunfounder/pidog/blob/main/examples/0_calibration.py)
- [`servo_zeroing.py`](https://github.com/sunfounder/pidog/blob/main/examples/servo_zeroing.py)
- [`1_pidog_init.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/1_pidog_init.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
sudo python3 0_calibration.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
Careful, ordered work pays off. Most problems in a build like this come from a connector that isn't fully seated or a servo horn mounted at the wrong angle. Next time I would label servos and cables as I connect them and test power and calibration before everything is closed up.

## Files
- [Lab02_Writeup_Esbeide_Ibarra.pdf](Lab02_Writeup_Esbeide_Ibarra.pdf)
- [Lab02_PiDog_Components_Slides.pdf](Lab02_PiDog_Components_Slides.pdf)
