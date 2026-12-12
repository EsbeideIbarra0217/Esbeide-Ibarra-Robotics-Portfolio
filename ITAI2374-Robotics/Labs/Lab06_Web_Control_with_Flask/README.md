# Lab 6: Web Control with Flask (Sensor-Driven Behavior Part 2)

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Sequence several actions into one program, and drive the robot from a web browser instead of a terminal.

## Approach
Used action composition from the intermediate examples to chain behaviors. Built a basic Flask web app on the Raspberry Pi with movement buttons and a live camera feed, then tested it from a browser.

## Results
Movement commands, status updates and the camera stream worked through the browser. This web-control idea later grew into the ScoutDog dashboard in the [final project](../../Final_Project_ScoutDog/).

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`2_function_demonstration.py`](https://github.com/sunfounder/pidog/blob/main/examples/2_function_demonstration.py)
- [`custom_actions.py`](https://github.com/sunfounder/pidog/blob/main/examples/custom_actions.py)
- [`13_camera_easy_use.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/13_camera_easy_use.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples
sudo python3 2_function_demonstration.py   # action composition demo
```

The Flask app I built ran on the lab Pi (start it with `sudo python3 app.py`, then open `http://<pi-ip>:5000` in a browser). For a full, documented web-control app, see the ScoutDog dashboard in [`Final_Project_ScoutDog/code`](../../Final_Project_ScoutDog/code/).

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
Web technologies can make a robot much easier to control and monitor from different devices. I got practice connecting Python, Flask, networking and hardware.

## Files
- [Lab06_Writeup_Esbeide_Ibarra.pdf](Lab06_Writeup_Esbeide_Ibarra.pdf)
