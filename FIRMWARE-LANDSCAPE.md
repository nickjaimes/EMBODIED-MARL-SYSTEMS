# FIRMWARE LANDSCAPE — The Physical Layer's Building Blocks

Robotics firmware projects grouped by the problem they solve. They connect directly to this repo's layers — the Physics-Faithful Substrate and Structural Sim-to-Real. (Founder's research, filed Dec 9, 2026.)

## 🧩 micro-ROS & Standardized Firmware Frameworks

Bringing the ROS 2 ecosystem down to resource-constrained microcontrollers (MCUs) — the bridge between high-level agent logic and low-level hardware.

- **husarion/rosbot-firmware** — Production-quality, unified firmware for STM32F4 MCUs powering ROSbot 3 and ROSbot XL. Translates MAVLink v2 into a clean ROS 2 API; the MCU handles real-time tasks while the companion computer runs ROS 2. A strong reference for a five-layer firmware architecture (communication, perception, orchestration, interface, actuation) built as independent FreeRTOS tasks.
- **micro-ROS (general)** — The standard for bringing ROS 2 to MCUs. Supports FreeRTOS, Zephyr, and NuttX; the recommended path for porting ROS 2 to platforms like STM32, ESP32, and Arduino without maintaining a custom protocol.
- **Open Dynamic Robot Initiative — master-board** — Open hardware and firmware for the Solo Quadruped master board. A high-quality reference for torque-controlled robot firmware, with an active community (139 stars).

## 🤖 Agent-Governed Robot Firmware (LLM / Edge AI)

Direct physical embodiments of the agent stack, where an LLM or edge AI model dictates high-level goals to firmware running on the MCU.

- **FOFOCA (ESP32 + ESP32-C3 + Raspberry Pi 5)** — Open-source household robot reference design. An ESP32 handles real-time motor control (PWM, sensor polling), an ESP32-C3 drives a status display over MQTT, all orchestrated by a local LLM (Nemotron Nano 8B) on an edge server with zero cloud dependency. A blueprint for splitting real-time control from AI reasoning.
- **NASA REACH** — A distributed framework integrating locally hosted LLMs, computer vision, and responsive control over ROS 2. Translates spoken commands into structured procedures entirely on edge hardware, closing the gap where cloud-based LLM robotics fails.
- **LuwuDynamics rig_omni** — Open-source ESP32-S3 firmware featuring voice AI, emotion animation, IMU balance control, and MCP (Model Context Protocol) remote tools — a direct example of exposing firmware capabilities as tools for an agent to call.

## 🦿 Sim-to-Real Firmware & RL Deployment

The hard problem of taking a policy trained in simulation and running it reliably on physical firmware.

- **AirGym (PX4-aligned)** — Open-source full-stack platform for aerial robots. Integrates an Isaac Gym benchmark with a PX4-aligned parallel controller (matching errors below 10⁻⁵), onboard inference, and physical deployment. In real tests, domain randomization reduced outdoor tracking error by up to 41%.
- **On-Device SNN Locomotion (€100 Quadruped)** — A complete sim-to-real pipeline using Spiking Neural Networks (SNNs) on a Raspberry Pi 4. Implements 232 Izhikevich neurons with reward-modulated STDP directly on the robot, demonstrating that biologically grounded learning can be deployed on extremely cheap hardware.
- **LuwuDynamics xgorider2_rl** — A reinforcement-learning balance controller that runs directly on a stock ESP32, trained in MuJoCo with PPO. A minimal, low-cost example of closing the RL-to-firmware loop.

## 🛠️ Open Hardware & Reproducible Firmware

Openness and reproducibility first — ideal bases for research and extension.

- **NeuralNexus Arm (STM32H743)** — Open, low-cost 6-DOF robotic manipulator. A single STM32H743 MCU runs interrupt-driven firmware at a 2 kHz update rate, combining onboard stepper drivers for the wrist with external drivers for high-torque joints. All design files and firmware released openly.
- **NanoLoong-Bipedal** — Open-source bipedal robot providing the complete chain from mechanical structure and electrical schematics to RL motion control. Designed so you can run the full RL pipeline without owning hardware, or replicate the robot from the drawings.

## 📡 Multi-Robot Coordination at the Firmware Level

Coordination logic embedded directly into the MCU — relevant for swarms and distributed teams.

- **ESP32-based Formation Control** — A distributed formation control system where the ESP32 dual-core runs time-critical control loops (50–100 Hz) under FreeRTOS, while a consensus controller runs at 10–50 Hz for formation optimization, communicating neighbor states via Bluetooth TDMA.
- **Microkernel-based Swarm Control** — A patent describing a microkernel OS for mine multi-robot systems. A state synchronization service maintains consistency across robot nodes using a Bayesian fault-tolerant consensus mechanism over a deterministic message bus, ensuring real-time reliability.

## Where to start

If you want to build the physical layer of the stack, **FOFOCA** or **husarion/rosbot-firmware** are the most complete starting points, while **AirGym** and **NeuralNexus** are best if your focus is specifically on sim-to-real transfer or open hardware reproducibility.

---

# BATCH 2 — The 2026 Developments (filed Dec 9, 2026)

The most recent 2026 developments in agent-governed firmware, sim-to-real deployment, and swarm-native hardware.

## 🤖 Agent-Governed Firmware (LLM Directly on the Robot)

These projects let an LLM or coding agent control the robot by exposing native firmware interfaces, rather than building a rigid new abstraction layer.

- **OpenRUA (Terminal World Labs)** — An open-source "robot-use agent" that exposes the robot's native ROS 2 interface (ros2 CLI, rclpy) directly to an off-the-shelf coding agent like Claude Code or Codex. The agent works on the robot like a developer on a live codebase — writing short Python scripts to process camera streams or control motion based on real-time feedback. Achieves 99.0% on CaP-Bench and 87.0% on LIBERO-PRO without task-specific training, and works across five simulators plus physical ROS 2 hardware.
- **Microduck ROS 2 (Pollen Robotics)** — A complete ROS 2 simulation and policy runtime for the 14-servo RL biped, running in MuJoCo with the exact BAM XL330 actuator model the policies were trained on. Includes an LLM agent (microduck_agent) that turns plain English (typed or spoken) into tool calls — "go to the kitchen and sit" — and executes them via Nav2 and standard ROS 2 topics.
- **automatika_embodied_agents** — A ROS-indexed package for creating VLM-powered agents that can answer questions about what they see, with every AI component running on a built-in local server.
- **ORMS-Lib (Open Robotics Manipulation Skills)** — A ROS 2-based software stack for the euROBIN Task Board Challenge. Uses pydantic_ai to enforce strict JSON-schema generation for deterministic task sequencing, bridging high-level cognitive orchestration with low-level physical control.

## 🦿 Sim-to-Real Firmware & RL Deployment (Batch 2)

Closing the loop from GPU training to physical firmware, with a strong emphasis on deployable inference and reproducible tooling.

- **AirGym (PX4-aligned)** — Also in Batch 1: Isaac Gym benchmark with a PX4-aligned parallel controller matching the native PX4 inner loop with maximum errors below 10⁻⁵; domain randomization reduced outdoor tracking error by up to 41% in physical tests.
- **Legbot Lab (Robot-Nav)** — An Isaac Lab training and Sim2Real deployment framework for a 12-DoF, ~14 kg quadruped. Complete pipeline: Isaac Lab GPU training → MuJoCo DDS simulation → ONNX Runtime C++ controller on an Orange Pi, with a 1 kHz safety FSM and CycloneDDS middleware shared between simulation and real hardware.
- **On-Device SNN Locomotion (€100 Quadruped)** — Also in Batch 1, with new detail: runs on a €100 Freenove Robot Dog Kit with a Raspberry Pi 4; 232 Izhikevich neurons with reward-modulated STDP directly on the robot. The trained "brain" transfers to hardware and persists across sessions — a loaded brain achieves competence 1.0 from step 1, versus 2,000 steps for a fresh brain.
- **NanoLoong-Bipedal** — Also in Batch 1, with new detail: you can run the full RL pipeline without owning hardware (a modelt.pt and .so are included), or replicate the robot from the drawings.

## ⚙️ Open-Hardware Joint & Motor Controllers

The building blocks for arms, quadrupeds, and humanoids — open FOC firmware running on custom MCU boards.

- **BPI-JC10 (Banana Pi + Fortior)** — An open-source motor driver for robotic joints, built around a dual-core RISC-V controller with a hardware-accelerated FOC engine (5µs calculation time). Supports CAN FD up to 5 Mbit/s, dual magnetic encoders, and MIT-mode control (position, speed, torque) at 48V / 6Arms rated, 28Arms peak. Firmware source, schematics, and mechanical files are all open.
- **ApexDrive-Core** — A Python/ROS 2 actuator control engine targeting STM32G4 bare-metal firmware. Provides a unified FOC core shared across host simulation, HIL testing, and embedded targets, with a ros2_control plugin, Linux SocketCAN transport, and a hardware Safe Torque Off (STO) path that trips in under 40 ns independent of software.
- **moteus (mjbots)** — The established open-source brushless servo controller stack — driver PCB, firmware, FOC, encoders, and CAN-FD — targeting legged and arm joints with position, velocity, and torque control.

## 📡 Swarm-Native Hardware & Coordination (Batch 2)

Mesh networking and phase synchronization embedded directly into the firmware, removing the need for a companion computer on every robot.

- **AERVYN Swarm-Native Flight Controller** — A custom flight controller with a dual-processor architecture: an STM32H753 FMU for flight control and a dedicated ESP32-S3 as networking co-processor for Wi-Fi/BLE mesh. Triple-redundant IMUs for swarm-proximity safety; designed to avoid strapping a Raspberry Pi or Jetson to every drone just for mesh networking.
- **Sovereign-MicroSwarm-v1** — A 1.48 MB neural model for ultra-low-latency micro-agent synchronization across 8 parallel microcontrollers (ESP32-S3, STM32, Pico W). Computes phase alignment (Kuramoto order parameter) and task allocation in under 0.008 ms on an MCU C-runtime, enabling physical formation sync without solving matrix differential equations at runtime.
- **Host-Controller Fleet Architecture** — A decoupled pattern: an STM32/ESP32-class base controller runs reactive firmware for motion, torque, and sensors, while a Jetson/Pi acts only as a minimum functional bridge to the network — or, in a "Zero-Host Configuration," the fleet operates with no central host at all.

## 🐕 Quadruped & Biped Firmware (RTOS + ROS 2 Split)

The common pattern: a real-time MCU running FreeRTOS for motor control, paired with a companion computer running ROS 2 for perception and autonomy.

- **Orion Quadruped (STM32F401 + Jetson Orin Nano)** — A fully open-source 12-DoF robot dog. An STM32F401 running FreeRTOS handles five real-time tasks — inverse kinematics, gait generation, IMU, battery monitoring, and Jetson communication — while the Jetson runs Isaac ROS, Nav2, and slam_toolbox for autonomy. All source, STM32 firmware, PCB designs, and URDFs are published.
- **OpenCat ESP32** — The most-starred open-source quadruped project. Runs an RTOS on ESP32 for inverse kinematics and gait generation, with the entire stack — gait engine, IK, servo calibration, and IMU balancing — validated at scale.
- **NextPal (STM32F103)** — A 12-servo quadruped firmware using FreeRTOS tasks for IK and control; a lighter-weight alternative for custom builds.

## Where to start (Batch 2)

If you want to extend the physical layer further, **OpenRUA** is the most direct bridge from the agent stack to real hardware, while **BPI-JC10** and **ApexDrive-Core** provide the open actuator-level foundation for building custom joints.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
