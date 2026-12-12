# Lab 10: Autonomous Navigation and Multi-Sensor Fusion

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Combine several sensors so the robot makes better navigation decisions than it could with one sensor.

## Approach
Ran the ultrasonic obstacle-avoidance example, then combined the dual touch sensors and sound-direction sensing. Tested with my teammate Ibrahim using his hand as an obstacle.

## Results
PiDog detected the obstacle and changed its behavior, and also reacted to touch and sound direction while moving.

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`3_patrol.py`](https://github.com/sunfounder/pidog/blob/main/examples/3_patrol.py)
- [`8_ultrasonic_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/8_ultrasonic_read.py)
- [`12_dual_touch_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/12_dual_touch_read.py)
- [`11_sound_direction_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/11_sound_direction_read.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
sudo python3 3_patrol.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
Combining data from several sensors makes a robot more reliable, and each sensor covers gaps the others miss.

## Files
- [Lab10_Writeup_Esbeide_Ibarra.pdf](Lab10_Writeup_Esbeide_Ibarra.pdf)
