# Lab 3: Foundational Motion and Action Control

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Build the locomotion system (legs and hips) and connect the twelve metal-gear servos and sensors to the Robot HAT so coordinated movement is possible.

## Approach
Built each leg from brackets and angle plates, mounted the legs to the chassis, and assembled the hips so the servo arms lined up. Then attached the remaining body panels, routed all servo cables to the HAT, and installed the sensors. Tested basic leg, head and tail movement with the starter scripts.

## Results
A complete PiDog body with legs mounted and servos wired to the HAT. Build photos are in [`photos/`](photos/).

## Build photos

| <img src="photos/02-parts-and-instruction-booklet.jpg" width="220"> | <img src="photos/03-servos-legs-brackets-sorted.jpg" width="220"> | <img src="photos/04-leg-segments-in-a-row.jpg" width="220"> |
| --- | --- | --- |
| <img src="photos/05-assembling-leg-piece.jpg" width="220"> | <img src="photos/06-finished-leg-assemblies.jpg" width="220"> | <img src="photos/07-legs-attached-to-body.jpg" width="220"> |
| <img src="photos/08-assembled-body-legs-mounted.jpg" width="220"> |

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`2_legs_control.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/2_legs_control.py)
- [`3_head_control.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/3_head_control.py)
- [`4_tail_control.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/4_tail_control.py)
- [`6_do_preset_actions.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/6_do_preset_actions.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
sudo python3 6_do_preset_actions.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
The structure and the electronics depend on each other. Legs only work if they're built with precise alignment, and they only move if the servos are wired to the right HAT ports. Labeling each servo cable would make checking the wiring much easier.

## Files
- [Lab03_Writeup_Esbeide_Ibarra.pdf](Lab03_Writeup_Esbeide_Ibarra.pdf)
