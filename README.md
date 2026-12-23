<p align="center">English | <a href="README.zh-CN.md">简体中文</a></p>

<h2 align="center">Hi, I'm Mr. Xiao 👋</h2>
<p align="center">
  <b>Robot Systems Engineering · Visual Perception · Applied Embodied AI</b><br/>
  From visual perception and VLA training to multi-robot control: connecting robots and AI for real
</p>

---

### 🙋 About me

- 🎯 Focus: **computer vision algorithms / robot applications and systems engineering**
- 🏆 **RoboMaster vision algorithm team lead**: built a visual auto-aim system with ROS2 / C++
- 🦾 **Humanoid robot algorithm internship**: low-level control, VR teleoperation + LeRobot VLA training, vision-based grasping with robot arms
- 🛰️ **Robot control platform internship**: integration, telemetry, remote control and scheduling of humanoid robots from multiple brands
- 🔭 Currently working on: **LLM agents + ROS2**, giving robots tasks in natural language with safety constraints

### 💼 Internship: Humanoid Robot Algorithms (2026.07–2026.10)

Contributed to the complete software system of a **dual-arm humanoid robot + AGV base** (ROS2 Humble, more than 20 packages). The system covers:

```text
VR teleoperation → trajectory smoothing → dual-arm control / grippers ── joint recording & replay ── multi-robot choreography ── web control
4 × RealSense (shared memory) → WebRTC video / vision-based grasping · AGV base control · MuJoCo simulation · Pinocchio kinematics
```

**What I worked on:**
- **Teleoperation workspace deployment**: unified multi-repository management (vcstool), one-command start / stop, resource monitoring and a web control panel
- **Robot dog edge integration**: the robot dog connects to the data platform on its own initiative, with status reporting, WebSocket remote control, snapshot upload, video and depth streaming, and systemd autostart
- **Web control features**: Cartesian jogging (with an enable switch and motion timeout), single-axis control sessions, API authentication, and added tests
- **AGV gamepad teleoperation**: control ownership between web and gamepad, a dead-man switch, and integration tests
- **Vision and grasping**: RGB-D target recognition and 3D grasp point calculation, camera depth alignment, camera streams to RTSP
- **Algorithms and embodied AI**: collected demonstration data through VR teleoperation and trained a LeRobot VLA to complete grasping; deployed a YOLOv8 inspection model on edge devices with CUDA

### 🛠️ Tech stack

| Area | Technologies |
|---|---|
| Robotics | ROS2 Humble / ROS1 Noetic · Unitree SDK2 · Booster SDK · robot arm SDK integration · serial communication · systemd deployment |
| Visual perception | OpenCV · RGB-D · camera intrinsics and hand-eye calibration · PnP pose estimation · EKF state estimation |
| Deep learning and embodied AI | PyTorch · YOLOv8 / RT-DETR · ByteTrack · FaceNet · VR teleoperation data collection · LeRobot VLA training |
| Edge deployment | Jetson AGX Orin · Orange Pi 5 · CUDA · ONNX · OpenVINO |
| Backend and communication | FastAPI · SQLite · MQTT (Mosquitto) · HMAC signing · WebRTC (go2rtc) |
| Frontend | Vue 3 · TypeScript · Vite |
| Languages | C++ · Python · TypeScript |

### 📌 Featured projects

#### [WonderMeet: control platform for multi-brand humanoid robots](https://github.com/YiXiaoZY/wondermeet)
A venue-level control system that brings together robots from several vendors, including the Unitree G1, Booster K1 and Hightorque Mini Pi.
- **Robot side**: ROS2 / ROS1 → MQTT bridges with HMAC-SHA256 signed messages
- **Control channel**: lease + heartbeat + sequence number + watchdog, read-only by default, with emergency stop
- **Platform side**: FastAPI + Vue 3, with telemetry, health status, scheduled action sequences and group control of same-model robots
- **Video**: robot front camera streaming, and live preview of venue cameras through RTSP → WebRTC

#### [booster_robot_ws: ROS2 workspace for the Booster K1](https://github.com/YiXiaoZY/booster_robot_ws)
Robot-side services running on the Booster K1: telemetry (C++), a control channel with safety mechanisms (Python), and NV12 → JPEG camera streaming, started on boot by systemd.

#### [g1_ws](https://github.com/YiXiaoZY/g1_ws) · [Mini_pi_plus_ws](https://github.com/YiXiaoZY/Mini_pi_plus_ws)
Robot-side workspaces for the Unitree G1 and Hightorque Mini Pi+ (bringup, control bridge, MQTT communication).

#### RoboMaster visual auto-aim system
- Armor plate detection with classical vision + neural networks, camera intrinsic / hand-eye calibration, PnP pose estimation and yaw optimization
- EKF whole-robot state estimation + ballistic compensation, outputting gimbal yaw / pitch and fire decisions; verified by live firing on a real robot within 5 meters
- Multithreaded ROS2 Humble / C++ vision pipeline, aligning images with quaternions from the lower-level controller, plus serial communication; power rune recognition model deployed with OpenVINO
- Reproduced and adapted: FYT2024_vision · sp_vision_25

#### [orangepi: edge vision security and remote inference monitoring](https://github.com/YiXiaoZY/orangepi)
Orange Pi 5 capture client + FastAPI inference service on a PC. YOLOv8n pedestrian detection + ByteTrack tracking + FaceNet 1:N face matching, with stranger alerts, serial door control, web status monitoring and one-command SSH deployment.

#### [transformer-det-compare: CNN vs. Transformer detectors](https://github.com/YiXiaoZY/transformer-det-compare)
Compares the mAP and inference latency of YOLOv8n and RT-DETR-L on the same dataset. One command runs training, evaluation and benchmarking and generates a report automatically.

### 🏆 Awards

- 2025 RoboMaster University Championship (national finals): **Third Prize**; Sentry robot **First Prize**; Second Prize in the Southern Region
- 2025 RoboMaster University League 3v3: Hero **First Prize**, Sentry Second Prize

### 📫 Contact

- 📧 yixiaoziyue@gmail.com
