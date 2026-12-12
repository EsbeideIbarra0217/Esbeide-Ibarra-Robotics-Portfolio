# Lab 5: Sensor-Driven Behavior and Remote Control (Part 1)

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Make the PiDog react to its environment in real time, and control it without being plugged into the Raspberry Pi directly.

## Approach
Ran the SunFounder intermediate examples that connect sensor input to actions, such as reacting to touch and to the direction of a sound. Used the keyboard-control example for direct driving. Set up SSH to the Pi and compared running the programs locally and remotely.

## Results
PiDog responded to touch and sound-direction input, and I could run and drive it over SSH from another computer with the same behavior as running locally.

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`4_response.py`](https://github.com/sunfounder/pidog/blob/main/examples/4_response.py)
- [`11_sound_direction_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/11_sound_direction_read.py)
- [`12_dual_touch_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/12_dual_touch_read.py)
- [`11_keyboard_control.py`](https://github.com/sunfounder/pidog/blob/main/examples/11_keyboard_control.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
ssh <user>@<pi-ip>
cd pidog/examples
sudo python3 11_keyboard_control.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
How sensing, decision-making and action connect, and how SSH and network control are used in robotics and embedded systems.

## Files
- [Lab05_Writeup_Esbeide_Ibarra.pdf](Lab05_Writeup_Esbeide_Ibarra.pdf)
