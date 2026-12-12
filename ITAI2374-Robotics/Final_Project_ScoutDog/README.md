# ScoutDog: Supervised PiDog Control and Observation

**ITAI 2374 Final Project | Team 3 | December 8, 2026**
**Team:** Armani Roblero Mejia, Esbeide Ibarra, Ibrahim Hasan, Idris Junaid

> This is a team project. The code here is copied from our team repository, [IdrisJunaidAI/ScoutDog](https://github.com/IdrisJunaidAI/ScoutDog) (maintained by Idris Junaid), so I can show it in my portfolio. All four of us share credit, and authorship and history stay in the team repo.

## Problem

A PiDog out of the box runs scripted demos one at a time. We wanted one supervised system where an operator can watch what the robot sees, drive it safely from a browser, let it follow a person, and try local AI for simple patrol decisions. We also wanted clear limits so it never pretends to be a fully autonomous security robot.

## Approach

**Hardware added to the PiDog**
- Raspberry Pi 5 + Robot HAT, 12 leg servos plus tail, forward ultrasonic sensor
- **Arducam OwlSight OV64A40** camera on CSI (we modified the head to fit it)
- **HUSKYLENS** AI vision sensor on I2C address `0x32` (added by the team)
- Heat sinks on the Pi for passive cooling

**Software architecture**

```
Browser dashboard (static/index.html, app.js, style.css)
        │  JSON commands + status, session cookie + CSRF
        ▼
server.py  (ThreadingHTTPServer, camera stream, ~50 ms watchdog)
        │
        ├── control.py    ownership, leases, epochs, range guards, Stop
        ├── hardware.py   camera/sensor adapters, interruptible gait
        ├── head.py       bounded head moves (yaw ±30, roll ±20)
        ├── sensors.py    HUSKYLENS I2C protocol + checksum checks
        ├── following.py  direct person following (no LLM per step)
        ├── patrol.py     bounded local-AI patrol (llama3.2:3b via Ollama)
        └── vision.py     advisory scene description (qwen3-vl:2b), cannot move the robot
```

**Key design choices**
- **Safety first:** every movement goes through the controller. Stop changes the command epoch so old requests can't restart motion. A browser lease of 1.2 s and a 10 s per-action timeout disable motion if the operator walks away.
- **Person following** uses HUSKYLENS box coordinates directly: left if the box center is below x=115, right above x=205, otherwise forward. It pauses when the person is near (ultrasonic < 65 cm or a large box) or when more than one person is visible.
- **AI patrol** asks a local model for an action, but only from an allowed list, and it re-checks sensors before every step. Limits: 120 s, 12 cycles, 48 decisions, and no AI turns or reverse.
- **Continuous gait:** an early version returned to Stand between strides and rocked backward. Joining gait frames directly fixed it.

## Results

| Check | Outcome |
| --- | --- |
| Automated tests | **195 mocked tests passed**, both locally and on the Pi |
| Stationary person watch | AI chose Object recognition; a real person detection stopped the run (0 walking cycles) |
| AI patrol (Normal speed) | 4 completed cycles, then disarmed near its time budget |
| Gait fix | 3 full Brisk cycles + part of a 4th in a 12 s test; much smoother |
| Final person-following run | 29 movement commands sent, 24 completed (20 forward, 4 right curves), with pauses for near/multiple people; operator Stop ended it |
| Scene description (qwen) | Advisory output in about 125 s, too slow for live steering |

Details: [`results/VERIFIED_RESULTS.md`](results/VERIFIED_RESULTS.md) and the test log [`results/verification.csv`](results/verification.csv).

These counts are servo-command completions, not measured distances or proof of tracking the same person. The mocked tests check the logic, not physical balance or collision avoidance.

**Demo video:** [Watch the ScoutDog demo (Google Drive)](https://drive.google.com/drive/folders/16Y5A9btu2KNmkTWei4IUS7WjdrwOYUC8?usp=sharing)

## How to run

Requirements are listed in [`requirements.txt`](requirements.txt). The verified Pi setup: Raspberry Pi 5, Debian Trixie, Python 3.13.5, PiDog 1.4.0, Robot HAT 2.5.8, Picamera2 0.3.39, Ollama with `llama3.2:3b` and `qwen3-vl:2b-instruct`.

**Preview on any computer (no robot needed):**
```bash
cd code
python3 server.py --mode preview --port 8788
# open http://127.0.0.1:8788/  (telemetry is illustrative)
```

**On the configured robot:**
```bash
cd code
python3 server.py --mode robot --port 8787
# the server binds to localhost; reach it through an SSH tunnel:
# ssh -L 8787:127.0.0.1:8787 <user>@<pi-ip>
```

**Run the tests:**
```bash
cd code
python3 -m unittest discover -s tests -v
node --check static/app.js     # optional JavaScript syntax check
```

More detail is in [`code/RUNNING.txt`](code/RUNNING.txt). Safety: use a clear floor, unplug the charger, stay beside the robot. The physical power switch is the hardware stop.

## Data

No training dataset. ScoutDog uses live sensor readings and pretrained models. See [`data/Data_Access.md`](data/Data_Access.md).

## What I learned / next steps

Working on ScoutDog taught me how sensors, vision, AI models and robot control fit together, and why supervision and safety checks matter as much as features. I learned to tell apart what tests prove (logic) and what only a physical trial can show (balance, real distance). I also got real practice debugging as a team: the head command failed at first because of a wrong HAT address, and the gait rocked until we removed the Stand reset.

Next steps: measure actual walking distance and stop time, test following under different lighting and with several people, improve ultrasonic reliability, and only then look at mapping or autonomous recovery.

## Documents

| File | Description |
| --- | --- |
| [ScoutDog_Technical_Report.pdf](docs/ScoutDog_Technical_Report.pdf) | Full design and evaluation |
| [ScoutDog_Project_Summary.pdf](docs/ScoutDog_Project_Summary.pdf) | Two-page summary |
| [ScoutDog_Presentation.pdf](docs/ScoutDog_Presentation.pdf) / [.pptx](docs/ScoutDog_Presentation.pptx) | Team slides |
| [ScoutDog_Reflection_Esbeide_Ibarra.pdf](docs/ScoutDog_Reflection_Esbeide_Ibarra.pdf) | My course and project reflection |

## Credits

Built on SunFounder [PiDog](https://github.com/sunfounder/pidog), [Picamera2](https://github.com/raspberrypi/picamera2), [HUSKYLENS](https://github.com/HuskyLens/HUSKYLENSPython) and [Ollama](https://ollama.com). Vendor code and pretrained models keep their own licenses. The team repository has no license yet, so please ask the team before reusing this code.
