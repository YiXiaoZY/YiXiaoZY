<h2 align="center">Hi，我是 Mr.萧 👋</h2>
<p align="center">
  <b>机器人系统工程 · 视觉感知 · 具身智能落地</b><br/>
  从视觉感知、VLA 训练到多机总控，把机器人和 AI 真正连到一起
</p>

---

### 🙋 关于我

- 🎯 方向：**视觉算法 / 机器人应用与系统工程**
- 🏆 **RoboMaster 视觉算法组组长**：基于 ROS2 / C++ 开发视觉自瞄系统
- 🦾 **人形机器人算法实习**：底层控制、VR 遥操作 + LeRobot VLA 训练、机械臂视觉抓取
- 🛰️ **机器人总控系统实习**：多品牌人形机器人的接入、遥测、远程控制与调度
- 🔭 目前在做：**大模型 Agent + ROS2**，用自然语言给机器人下达任务，并加上安全约束

### 🛠️ 技术栈

| 方向 | 技术 |
|---|---|
| 机器人 | ROS2 Humble / ROS1 Noetic · Unitree SDK2 · Booster SDK · 机械臂 SDK 对接 · 串口通信 · systemd 部署 |
| 视觉感知 | OpenCV · RGB-D · 相机内参与手眼标定 · PnP 位姿解算 · EKF 状态估计 |
| 深度学习与具身智能 | PyTorch · YOLOv8 / RT-DETR · ByteTrack · FaceNet · VR 遥操作数据采集 · LeRobot VLA 训练 |
| 边缘部署 | Jetson AGX Orin · Orange Pi 5 · CUDA · ONNX · OpenVINO |
| 后端与通信 | FastAPI · SQLite · MQTT (Mosquitto) · HMAC 签名 · WebRTC (go2rtc) |
| 前端 | Vue 3 · TypeScript · Vite |
| 语言 | C++ · Python · TypeScript |

### 📌 代表项目

#### [WonderMeet：多品牌人形机器人总控平台](https://github.com/YiXiaoZY/wondermeet)
统一接入宇树 G1、加速进化 K1、高擎 Mini Pi 等多家厂商机器人的场馆级总控系统。
- **机器人侧**：ROS2 / ROS1 → MQTT 桥接，消息采用 HMAC-SHA256 签名
- **控制通道**：租约 + 心跳 + 序列号 + 看门狗，默认只读，支持急停
- **平台侧**：FastAPI + Vue 3，提供遥测、健康状态、定时动作编排、同型号群控
- **视频**：机器人前置摄像头回传，场馆摄像头经 RTSP → WebRTC 实时预览

#### [booster_robot_ws：K1 机器人端 ROS2 工作空间](https://github.com/YiXiaoZY/booster_robot_ws)
运行在加速进化 K1 上的机器人端服务：遥测上报（C++）、带安全机制的控制通道（Python）、摄像头 NV12 → JPEG 推流，通过 systemd 开机自启。

#### [g1_ws](https://github.com/YiXiaoZY/g1_ws) · [Mini_pi_plus_ws](https://github.com/YiXiaoZY/Mini_pi_plus_ws)
宇树 G1、高擎 Mini Pi+ 的机器人端接入工作空间（bringup、控制桥接、MQTT 通信）。

#### RoboMaster 视觉自动瞄准系统
- 传统视觉 + 神经网络完成装甲板检测，相机内参 / 手眼标定，PnP 位姿解算与 yaw 优化
- EKF 整车状态估计 + 弹道补偿，输出云台 yaw/pitch 与开火决策，完成 5 米内实车击打验证
- ROS2 Humble / C++ 多线程视觉流水线，图像与下位机四元数对齐、串口通信；能量机关识别模型 OpenVINO 部署
- 复现与适配：FYT2024_vision · sp_vision_25

#### [orangepi：边缘视觉安防与远程推理监控平台](https://github.com/YiXiaoZY/orangepi)
Orange Pi 5 采集端 + PC 端 FastAPI 推理服务，YOLOv8n 行人检测 + ByteTrack 跟踪 + FaceNet 1:N 人脸比对，陌生人告警、串口门禁联动、Web 状态监控与 SSH 一键部署。

#### [transformer-det-compare：CNN 与 Transformer 检测器对比](https://github.com/YiXiaoZY/transformer-det-compare)
在同一数据集上对比 YOLOv8n 与 RT-DETR-L 的 mAP 和推理延迟，一条命令完成训练、评测、测速，并自动生成报告。

### 🏆 荣誉

- 2025 RoboMaster 超级对抗赛（全国赛）**三等奖**；哨兵机器人**一等奖**；南部赛区二等奖
- 2025 RoboMaster 高校联盟赛 3v3：英雄**一等奖**、哨兵二等奖

### 📫 联系我

- 📧 yixiaoziyue@gmail.com
