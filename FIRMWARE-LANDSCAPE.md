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

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
