# Lab 7: Balance, Recovery, and Motion Refinement

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Use the IMU so the PiDog can tell when it has lost balance and get back up.

## Approach
Started from the seeded IMU examples and extended them with fall detection and a get-up recovery routine. Tuned motor speed and direction with the action-composition examples, and looked at obstacle-avoidance strategies.

## Results
Through repeated tests I could see how well the robot detected a disturbance and recovered, and where motion tuning made it smoother and more stable.

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`10_balance.py`](https://github.com/sunfounder/pidog/blob/main/examples/10_balance.py)
- [`10_imu_read.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/10_imu_read.py)
- [`6_be_picked_up.py`](https://github.com/sunfounder/pidog/blob/main/examples/6_be_picked_up.py)
- [`imu_read_calibrated.py`](https://github.com/sunfounder/pidog/blob/main/examples/imu_read_calibrated.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
sudo python3 10_balance.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
Real-time sensor feedback is what lets a robot adapt. Recovery behavior depends on reading orientation correctly and on coordinated motor actions.

## Files
- [Lab07_Writeup_Esbeide_Ibarra.pdf](Lab07_Writeup_Esbeide_Ibarra.pdf)
