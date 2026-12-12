# Data access

ScoutDog doesn't use a training dataset.

- **Live sensor data:** ultrasonic distance, battery voltage, CPU temperature and HUSKYLENS detections are read on the robot while it runs. They're shown on the dashboard and are not stored in this repo.
- **Camera frames:** the OwlSight stream is viewed live. Snapshots for scene description are downsized and their metadata is removed. No images of people are kept in this repo.
- **Pretrained models:** `llama3.2:3b` and `qwen3-vl:2b-instruct` are pulled through Ollama (`ollama pull <model>`). HUSKYLENS uses its built-in on-device recognition.
- **Labels:** [`../code/husky_labels.json`](../code/husky_labels.json) maps HUSKYLENS IDs to names (Object recognition ID 1 = "person" on our hardware). Update it if you teach the sensor new targets.
- **Test results:** recorded checks are in [`../results/verification.csv`](../results/verification.csv).
