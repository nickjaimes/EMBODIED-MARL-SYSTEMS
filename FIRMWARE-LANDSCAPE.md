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

# BATCH 3 — New Territories (filed Dec 9, 2026)

Categories the previous batches did not cover: full-stack humanoids, wearable robotics, safety-certifiable firmware, real-time fieldbus control, and marine/underwater systems.

## 🤖 Full-Stack Humanoid Firmware (Open Down to the Joint)

- **RoboParty RP1 (ROMOMO joint firmware + RP1_firmware)** — The most complete open humanoid platform released in 2026. Not just a control SDK — the ROMOMO joint firmware and host tools are published alongside mechanical CAD, schematics, PCB layouts, and a Linux BSP + USB-CAN bridge for the robot's own firmware layer. The full stack includes ROS 2 deployment software, reinforcement-learning training workflows (Isaac Lab, AMP, BeyondMimic), and URDF/MJCF models, all under GPLv3 where applicable. The RP1 comes in 24, 28, 30, and 42 DoF configurations — a reference for agentic humanoid firmware where the low-level joint bus and the high-level ROS 2 graph are both inspectable.

## ✋ Wearable & Exoskeleton Firmware

These projects run the control loop on the device, without a PC tether — the right pattern for wearable agents.

- **TAKTO ONE (Teensy 4.1)** — A fully actuated hand exoskeleton that reads twelve finger joints with magnetic encoders and drives tendons through Dynamixel XC330 servos. The Teensy runs the control loop at up to 2 kHz, with firmware frames at 50 Hz and a 60 Hz browser/AR twin for live visualization. Every finger drive was tested on hardware; the design includes EMG sensing and two BNO085 IMUs.
- **OpenExo (dual Teensy microcontrollers)** — An open-source modular exoskeleton whose electronics and software are designed around CAN communication, allowing researchers to choose among AK-series motors without changing the firmware architecture. The codebase includes Android and iOS apps, a Python GUI, and an SD card logging layer — a full wearable firmware ecosystem rather than a single control sketch.
- **ExoCore / micro-ROS ESA library** — A research-grade firmware layer that configures ESP32 boards as micro-ROS sensing and actuation hubs for exoskeletons. Handles multi-hub synchronization, gait-event detection, profile generation, motion planning, and human-in-the-loop optimization as configuration-instantiated nodes.

## 🛡️ Safety-Certifiable Firmware (The Layer Most Open Projects Skip)

- **NVIDIA Halos for Robotics** — The first full-stack safety system aimed at humanoids and industrial robots sharing space with people. The open-source piece is the Halos Outside-In Safety Blueprint on GitHub, which extends robot awareness using external cameras and AI agents beyond onboard sensors. The firmware-relevant layers are Halos Core (a safety OS running Linux and QNX on IGX Thor, with a Safety Extensions Package and Holoscan SensorBridge for safe real-time control) and the Functional Safety Island on the IGX SoM. The significance for firmware builders is the certification pathway: Halos elements undergo third-party inspection by TÜV Rheinland, TÜV SÜD, UL Solutions, and others, and the Halos AI Systems Inspection Lab is the first ANAB-accredited program for AI functional safety in physical AI.

## ⚡ Real-Time Fieldbus & Motion Control Firmware

The low-level buses that connect firmware to joints at deterministic rates.

- **SOEM (Simple Open EtherCAT Master)** — A user-space, ANSI-C EtherCAT MainDevice library (GPLv3 + commercial dual license) for real-time embedded and general-purpose OSes. Supports Linux, Windows, RT-Kernel, RTEMS, VxWorks, and macOS; the lightweight counterpart to the kernel-space IgH EtherCAT Master. The right starting point for a custom joint bus where you control the main device firmware directly.
- **WMX ROS 2 package (Movensys)** — An open-source ROS 2 interface to WMX3, a PC-based real-time EtherCAT motion control SDK. Exposes the WMX3 C++ API as ROS 2 nodes, topics, services, and actions, allowing integration with MoveIt2 and Nav2 without vendor-specific control code. Requires WMX3 3.6u3+ and ROS 2 Humble or Jazzy on Ubuntu 22.04.
- **AgiBot X1 DCU driver** — The Domain Control Unit firmware for a humanoid platform, using EtherCAT to communicate between the main controller and actuators, integrated with the AimRT framework for transmission, IMU data publishing, and joint control interfaces.

## 🌊 Marine & Underwater Firmware

The same MCU-plus-companion-computer pattern, brought into acoustic communication, pressure tolerance, and fault-aware mission execution.

- **SMAUG AUV (ESP32, C++/Arduino)** — Firmware for an autonomous underwater vehicle managing motor actuation, inertial/pressure/temperature/humidity/echosounder sensors, and underwater acoustic communication, with serial and Bluetooth interfaces for command and configuration.
- **hangar (Raspberry Pi, Linux)** — A lightweight module system for small ROVs. Every vehicle function is its own process, managed by a supervisor that starts, watches, and restarts them; modules exchange fixed-size messages through shared-memory topics, and each message records the input messages it was computed from — a provenance record that feeds a learning loop where training rows are joined from provenance and streamed to a topside trainer.
- **SURA (ROS 2, heterogeneous marine)** — An open-source ROS 2 architecture for surface and underwater robots, with reusable modules for hardware interfacing, perception, state estimation, control, mission execution, and system supervision. A transversal safety framework monitors health, communication, power, and operational constraints, enabling fault-aware mission execution and predefined safe behaviors.
- **Orca4 (ROS 2 + ArduSub + Gazebo)** — A set of ROS 2 packages for the BlueROV2, using ArduSub as the flight controller and mavros as the GCS. Runs in Gazebo Harmonic with standard buoyancy, hydrodynamics, and thruster plugins, and adds ORB_SLAM2 stereo pose estimation plus Nav2 plugins for 3D environments (straight_line_planner_3d, pure_pursuit_3d).

## 🎯 Where to Start (Batch 3)

If you are building the physical layer of the agent stack, **RP1** is the most complete humanoid reference, and **SURA** or **hangar** are the right marine counterparts. If your focus is safety-certifiable deployment, **NVIDIA Halos** is the only open blueprint with a formal certification pathway. For wearable agents, **TAKTO ONE** and **OpenExo** show how to keep the control loop on-device at kilohertz rates.

---

# BATCH 4 — Operating Systems, Fleets, Security, Surgery, Farms (filed Dec 9, 2026)

Categories the previous batches did not cover: embodied AI operating systems, fleet operations middleware, OTA/firmware security stacks, surgical robotics firmware, agricultural robotics, and RTOS selection guidance.

## 🧠 Embodied AI Operating Systems

Full OS stacks built specifically for robots, not general-purpose Linux with ROS bolted on.

- **openEuler Embedded 26.03 / IB-Robot** — The first openEuler release providing an out-of-the-box OS for embodied AI, built on the Intelligence BooM stack. IB-Robot is an open-source full-stack robotics project that natively supports MuJoCo and Gazebo for seamless Sim2Real switching, pre-installs drivers for motors, cameras, LiDAR, and voice sensors, and supports ACT, Pi0.5, and GR00T large models. It integrates leRobot and ROS/ROS2 ecosystems and offers microsecond-level (μs) real-time response for industrial control. The 26.09 release adds an embodied Agent framework, voice, perception, and navigation capabilities, plus a refactored inference architecture.
- **OpenMower v1.4.0** — A complete open-source robotic mower spanning firmware, PCB hardware, and software stack. The September 2026 release ships a single unified firmware binary with runtime robot detection (no more hardware-specific builds), proper charger/BMS logic with safe fuse limits, a Buildroot-based embedded OS, MQTT telemetry streaming, and a Docker-based simulator for hardware-free development.

## 📡 Fleet Operations & Middleware

Solving the "Tower of Babel" problem — making heterogeneous fleets from different vendors interoperable.

- **OpenRobOps (InOrbit.AI)** — An Apache 2.0 open-source robot operations and fleet management stack, and the world's first ISO 21423 reference implementation. ISO 21423 is the upcoming international standard for communication and data exchange between industrial mobile robots (IMRs) and fleet managers. OpenRobOps gives OEMs a production-grade fleet manager out of the box — observability, fleet control, and standard-compliant interoperability — so they stop falling into the "build trap" of reinventing basic fleet backends.
- **NexusOS** — A universal robotics OS and fleet middleware explicitly engineered to solve ROS 2's limitations. Provides zero-dependency hardware abstraction (normalizing Serial, CAN, Modbus, ROS 2, and MicroPython into unified schemas), WAN-resilient telemetry via Protocol Buffers over WebSockets/gRPC, and a cloud fleet orchestration dashboard. Unifies mobile rovers, robotic arms, quadrupeds, and drones under a single messaging, control, and safety framework without ROS version lock-in.

## 🔐 OTA & Firmware Security (The Layer Most Open Projects Skip)

- **Pollen Robotics Reachy Mini OTA recommendation** — A detailed production OTA stack proposal for consumer robots. The recommended four-layer architecture: (1) A/B redundancy via Raspberry Pi tryboot; (2) delta/adaptive updates using Rugix Ctrl (Rust, content-defined chunking, best-in-class efficiency) or RAUC adaptive mode; (3) Uptane for update security and EU Cyber Resilience Act (CRA) compliance; (4) keeping the app/OS split so apps update independently of the base OS. Also benchmarks RAUC, Mender, and SWUpdate, noting that A/B is now "table stakes" and delta efficiency is the real differentiator.
- **nebi-patch** — A hardened firmware patcher, verifier, and uploader for Beni (LZ110/LZ100) robots. Verifies all SHA-256/MD5 checksums, permissions, and AVB/bootloader invariants before applying OTA patches from a patch directory — a practical example of supply-chain verification before deployment.

## 🛡️ Edge AI Safety Sensing

- **TinyFusion-ROS** — A modular edge AI safety framework pairing a microcontroller-based TinyML node (Arduino Nano 33 BLE) with a ROS 2 controller (Raspberry Pi + TurtleBot3). The TinyML model classifies proximity risk into Safe, Caution, and Danger states (85.7% accuracy) and transmits compact confidence-aware safety events that the ROS controller converts into Continue, Slow down, Stop, and Hold actions. A complementary edge safety layer that runs independently of the main compute stack.
- **NXP Robotics Edge Platform v1.0.0** — NXP's unified robotics development platform combining ROS 2 Jazzy with Real-Time Edge and industrial protocols for i.MX processors. Ships with Linux 6.12.34 with PREEMPT-RT, Yocto 5.2, and pre-integrated packages for Navigation2, MoveIt2, ORB-SLAM3, NXP-optimized vSLAM, and RealSense cameras. A production-grade reference for ROS 2 on real-time edge hardware.

## 🏥 Surgical Robotics Firmware

- **Open-source RCM controller for laparoscopic surgery** — A robot-agnostic Remote Center of Motion (RCM) controller using a closed-form analytical velocity solver that enforces the trocar constraint deterministically without iterative optimization. Operates in Cartesian space, letting any industrial manipulator (UR5e, Franka Panda) function as a surgical robot. Integrated into a full-stack ROS-based platform supporting teleoperation, demonstration recording, and learned policy deployment. RCM deviations remain sub-millimeter across phantom, ex vivo, and in vivo porcine procedures.
- **da Vinci X/Xi Instrument Module (ARTS)** — An open-source module that lets researchers use da Vinci X/Xi instruments on a UR5/UR5e arm. Five motors transmit torque through timing belts to spring-loaded drive discs, and an electrosurgical interposer records the timing and source of every activation command. CAD, firmware, and ROS 2 driver are in the ARTS repository under hardware/tool_adapter/ and arts_ros2_ws/src/arts_embedded/arts_dv_tool_driver/.

## 🌾 Agricultural Robotics Firmware

- **Agri-OpenCore (AOC)** — Reusable ROS 2 packages and container images for agri-robotics — ROS 2 Humble and Jazzy base images with CUDA variants, topological navigation for fleet-scale farm routing, runtime safety monitoring (sentor), human detection from cameras and LiDAR, and digital twin generators for tomato farms and glasshouses. Its navigation and fleet coordination technology was licensed to a university spinout (JABAS.AI) and is used by the SowBot open platform.
- **Sowbot (ROS 2 Jazzy + ArduPilot)** — A containerized ROS 2 Jazzy stack for autonomous agricultural robotics: RTK-GNSS localisation, STM32-based hardware control, a dual-SBC architecture (one SBC for perception, one for navigation), and an ArduPilot flight controller (LEVIA-H7 running ArduRover) for motion execution. Includes a hardwired 24V safety loop (E-stops, bumpers, radar) independent of ROS, ArduPilot, and the SBCs — a rated stop function that survives software failure.
- **Agibot** — An open-source modular swerve-drive robot platform for agricultural robotics research and education, designed to be low-cost and flexible for autonomy experimentation.

## ⚙️ RTOS Selection Guidance for Robotics Firmware

A technical comparison of the three RTOSes supported by micro-ROS (FreeRTOS, Zephyr, NuttX):

| Dimension | FreeRTOS | Zephyr | NuttX |
|---|---|---|---|
| POSIX compliance | Partial (wrapper) | Partial | Yes (most complete) |
| License | MIT | Apache 2.0 | BSD |
| Safety certification | SafeRTOS (DO178C, IEC-61508 SIL 3) | Not yet | No |
| Update cadence | Irregular | 3 months | ~3 months |
| Footprint | 236 B scheduler + 64 B/task | Small | Small |
| Networking | Vendor-specific modules | Native (BLE, 6LoWPAN, TLS, Wi-Fi) | Native |
| Best fit | Small-to-medium connected MCU products | Modern, Linux Foundation-backed ecosystems | Complex applications needing Unix-like interfaces |

The practical guidance: there is no single "best" RTOS — only the most suitable for the task. FreeRTOS is minimal and portable (one-click STM32CubeMX generation), Zephyr offers the strongest native networking stack and modern architecture, and NuttX provides the most complete POSIX layer for complex applications that need portability.

## Where to start (Batch 4)

If you want to extend further, **openEuler IB-Robot** is the most direct embodied-AI OS foundation, **OpenRobOps** is the right entry point for standard-compliant fleet management, and the **Reachy Mini OTA proposal** is the most complete open reference for secure, delta-based firmware updates.

---

# BATCH 5 — Humanoids in Depth, Safety OSes, New Senses (filed Dec 9, 2026)

Categories not yet covered: full-stack humanoid platforms in depth, hardware-partitioned micro-ROS vehicles, wireless teleoperation, actuator control engines, and safety-certified operating systems.

## 🤖 Full-Stack Humanoid Firmware (Everything Open, Nothing Withheld)

- **RoboParty RP1** — Also in Batch 3, in depth: the project states it plainly — "No black boxes, nothing withheld — full control handed back to the developer." The RP1_firmware repository contains the Linux BSP, USB-CAN bridge, low-level SDK, and packages beneath the robot's control and learning stack. The separate ROMOMO repository provides the joint modules, firmware, and host tools that drive the actuators. The hardware layer is equally open: mechanical CAD, schematics, PCB layouts, Gerber files, BOM, and assembly documentation all published. Configurations span 24, 28, 30, and 42 DoF; the stack includes Isaac Lab training workflows for AMP, BeyondMimic, and Parkour locomotion policies.

## 🚗 Hardware-Partitioned micro-ROS Vehicle (Perceive–Decide–Act on Two MCUs)

- **Two-MCU Ackermann vehicle (2026 IEEE paper)** — A low-cost miniature Ackermann vehicle organized as a hardware-partitioned perceive–decide–act agent. The workload splits across two microcontrollers: an ESP32 camera node streams frames over Wi-Fi to a host computer where neural inference runs, while an ESP32-S3 chassis controller executes safety-critical actuation in a per-wheel PID loop beneath a micro-ROS client. The key design lesson: wireless sensing, not neural inference, dominates latency, with a 100 Hz median capture-to-actuation delay. The firmware compensates with a watchdog that holds the last safe command when wireless variability spikes; the platform completed twelve autonomous sessions with zero collisions or manual interventions. Complete firmware and host software open source under MIT.

## 📡 Wireless Teleoperation with micro-ROS (Leader–Follower over Wi-Fi)

- **Seeed Studio SO-ARM101 wireless teleoperation** — A community project turning the SO-ARM101 robot arm into a wireless teleoperation system using two XIAO ESP32-C3 boards running micro-ROS over Wi-Fi UDP. The follower's XIAO publishes all six joint states on /joint_states and receives commands on /joint_command, with a startup handshake that prevents unexpected position jumps and safe hold-last-command behavior on feedback loss. A particularly practical firmware detail: runtime Agent discovery from the computer's current Wi-Fi address means a hotspot address change does not require reflashing the microcontroller. Full firmware and one-command teleoperation startup in the linked repository.

## ⚙️ Actuator Control Engine (Host-to-Bare-Metal FOC)

- **ApexDrive-Core** — Also in Batch 2, in depth: a Python/ROS 2 actuator control engine bridging high-level orchestration with bare-metal STM32G4 inverter firmware. Deliberately layered: a ROS 2 ros2_control SystemInterface plugin at the top, a Linux SocketCAN transport layer with Q15 fixed-point serialization and CRC16 validation, a shared FOC core with Clarke/Park transforms and space-vector modulation, and a bare-metal STM32G4 firmware layer with 25 kHz injected ADC conversion, 120 ns dead-time complementary PWM, and SPI absolute magnetic encoder support for AS5047P/MA730. Multi-tier safety: a hardware Safe Torque Off (STO) path tripping in under 40 ns via the timer break input, a software supervisor checking overcurrent, overvoltage, and thermal limits, and a 25 ms command watchdog requiring valid CRC-verified frames to maintain torque.

## 🔧 Open-Source Motor Drivers for Robotic Joints

- **BPI-JC10 (Banana Pi + Fortior)** — Also in Batch 2, in depth: an open-source motor driver for robotic joints used in humanoids, quadrupeds, arms, and exoskeletons. Combines a dual-core RISC-V controller (FU7512L) with a hardware-accelerated FOC engine completing calculations in 5 µs, dual magnetic encoders for independent motor-shaft and gearbox-output tracking, and CAN FD up to 5 Mbit/s with native MIT-mode control (position, speed, torque). Operates at 48V with 6Arms rated / 28Arms peak, delivering 6 Nm rated torque and 18 Nm peak. Firmware source (developed in Fortior's FTM32Forge IDE), schematics, datasheet, and mechanical files all released openly.

## 🛡️ Safety-Certified Operating Systems for Physical AI

- **NVIDIA Halos for Robotics** — Also in Batch 3: the first full-stack safety system aimed at humanoids and industrial robots sharing space with people. The open-source piece is the Halos Outside-In Safety Blueprint on GitHub, extending robot awareness using external cameras and AI agents beyond onboard sensors. Firmware-relevant layers: Halos Core (a safety OS running Linux and QNX on IGX Thor, with a Safety Extensions Package and Holoscan SensorBridge for safe real-time control) and the Functional Safety Island on the IGX SoM. The certification pathway is formal: Halos elements undergo third-party inspection by recognized notified bodies, and the Halos AI Systems Inspection Lab is the first ANAB-accredited program for AI functional safety in physical AI.

## 🧠 Safe Humanoid OS (AI Proposes, Code Decides, OS Protects)

- **AXIS-OS** — An open-source operating system for humanoid robots built on a strict principle: "AI proposes, code decides, the OS protects" — a model's output never reaches a motor directly. The safety layer, JointSafetyGuard, rejects invalid values (NaN, infinity) and anything beyond per-joint position, velocity, torque, or acceleration limits, and critically, it never silently "corrects" a command. A proximity guard slows and stops the robot on unexplained obstacles regardless of whether they were recognized as a person, and a watchdog triggers emergency stop when a joint crosses a fatal threshold, with a separate supervisor monitoring the watchdog itself. The platform currently runs a Unitree G1 in NVIDIA Isaac Sim only and has never driven a physical robot — an honest limitation worth noting for anyone considering production deployment.

## 🦾 Gripper & End-Effector Firmware

- **PincOpen (Pollen Robotics)** — A ~€25 open-source parallel-finger gripper derived from Reachy 2's gripper, with an official ROS 2 hardware interface (pinc_open_driver) enabling use with ros2_control, including a URDF representation and the necessary controllers.
- **Aero Hand gripper** — Part of a full BCN3D Moveo 6-DOF arm stack running ROS 2 Jazzy and ESP32-S3 micro-ROS, with vision-based pick-and-place and a complete hardware/firmware/software repository.

## 📡 Sensor & Vision Firmware

- **4reel (Rootkit Labs)** — An open-source stereo vision board that processes images directly on its own hardware, with a Buildroot configuration and supporting scripts under MIT — a reference design for embedded stereo-vision systems.
- **Telemetrix4RpiPico (mirte-robot)** — A firmware layer for the Raspberry Pi Pico that handles feature detection and sensor I/O, with a documented release history.

## 📡 Swarm-Native Firmware & Testbeds

- **SwarmIT** — Turns a collection of robots into a programmable swarm testbed using the nRF5340 dual-core Cortex-M33 platform. One core runs the user application while the second handles radio communication with the testbed backend, allowing 110 robots to be reprogrammed with a 12 kB firmware in about a minute.
- **SwarmNxt** — An open-source aerial swarm platform built on OmniNxt drone hardware, providing a ROS 2-based multi-agent system with state estimation, planning, and depth estimation, plus automation tools for parallel software deployment and swarm-wide updates.

## Where to start (Batch 5)

If you want to extend further, **RP1** is the most complete humanoid reference, **ApexDrive-Core** is the right actuator-level foundation for custom joints, and **AXIS-OS** is the most explicit open implementation of the "AI proposes, OS protects" safety principle for humanoids.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
