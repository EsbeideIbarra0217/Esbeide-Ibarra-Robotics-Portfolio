# ITAI 2374 Robot Operating Systems & Platforms

Houston Community College, Fall 2026. Platform: SunFounder PiDog V2 on a Raspberry Pi 5 with the Robot HAT.

The course went from vocabulary and hardware basics, to building the robot, to sensor and vision behaviors, to connecting language models, and ended with a team capstone.

## Final project

| Project | Summary |
| --- | --- |
| [ScoutDog](Final_Project_ScoutDog/) | Team 3 capstone. Browser dashboard, OwlSight camera, HUSKYLENS person following, bounded local-AI patrol, 195 passing mocked tests. |

## Labs

| Lab | Topic | Main skills |
| --- | --- | --- |
| [Lab 2](Labs/Lab02_Assembly_and_Calibration/) | PiDog assembly and calibration | Wiring, Robot HAT, 12-servo calibration |
| [Lab 3](Labs/Lab03_Motion_and_Action_Control/) | Foundational motion and action control | Leg and hip assembly, servo routing |
| [Lab 5](Labs/Lab05_Sensor_Behavior_and_Remote_Control/) | Sensor-driven behavior and remote control | Touch and sound triggers, keyboard control, SSH |
| [Lab 6](Labs/Lab06_Web_Control_with_Flask/) | Web control | Action composition, Flask app, live camera feed |
| [Lab 7](Labs/Lab07_Balance_and_Recovery_IMU/) | Balance and recovery | IMU, fall detection, get-up routine |
| [Lab 9](Labs/Lab09_Face_Tracking/) | Vision-guided behavior | Face detection driving head servos |
| [Lab 10](Labs/Lab10_Sensor_Fusion_Navigation/) | Multi-sensor navigation | Ultrasonic avoidance, touch, sound direction |
| [Lab 12](Labs/Lab12_LLM_Agent_Integration/) | LLM agent integration | Voice to LLM to robot action, cloud vs. local models |

## Assignments

| Assignment | Topic |
| --- | --- |
| [A01](Assignments/A01_Robotics_AI_Glossary/) | Robotics and AI glossary |
| [A02](Assignments/A02_Robot_Sensors/) | PiDog V2 sensors, actuators, autonomy and safety |
| [A03](Assignments/A03_Raspberry_Pi_5_Hardware/) | Raspberry Pi 5 hardware for robotics |
| [A04](Assignments/A04_Robot_HAT_Hardware/) | Robot HAT hardware |

## Running PiDog code

The labs use the SunFounder PiDog library on the Raspberry Pi:

```bash
# on the Raspberry Pi (Raspberry Pi OS)
git clone https://github.com/sunfounder/pidog.git
cd pidog && sudo pip3 install . --break-system-packages
cd examples
sudo python3 0_calibration.py     # calibrate servos once
sudo python3 7_face_track.py      # example: face tracking
```

Full setup steps are in the [SunFounder PiDog docs](https://docs.sunfounder.com/projects/pidog/en/latest/).
