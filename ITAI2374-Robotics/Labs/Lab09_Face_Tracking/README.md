# Lab 9: Vision-Guided Behavior, Face Tracking

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Make the PiDog notice a person and keep their face centered in the camera as they move.

## Approach
Started from the SunFounder face-detection example and connected detection to the head servos so the head follows the detected face. Explored linking detection to behaviors such as greeting or following. Troubleshot detection accuracy and camera positioning.

## Results
PiDog tracked my teammate Armani's face and adjusted its head to keep him centered as he moved around.

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`7_face_track.py`](https://github.com/sunfounder/pidog/blob/main/examples/7_face_track.py)
- [`13_camera_easy_use.py`](https://github.com/sunfounder/pidog/blob/main/basic_examples/13_camera_easy_use.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
sudo python3 7_face_track.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
Real-time computer vision is sensitive to lighting, camera angle and detection accuracy. It was exciting to see the robot make decisions from camera input instead of fixed commands.

## Files
- [Lab09_Writeup_Esbeide_Ibarra.pdf](Lab09_Writeup_Esbeide_Ibarra.pdf)
