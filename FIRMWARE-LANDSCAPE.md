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

# BATCH 6 — Humanoids, Arms, Lean Autopilots, and the FOC Foundation (filed Dec 9, 2026)

Full-stack humanoid and legged platforms, open robot arms, lean research autopilots, and the FOC libraries that drive the joints underneath everything else.

## 🤖 Full-Stack Humanoid & Legged Platforms

- **OpenLoong (Qinglong)** — One of the few open-source humanoids that explicitly claims "full-size + full-stack." The software backbone is a ROS-free layered C++ control framework (OpenLoong-Framework) paired with a MuJoCo MPC+WBC dynamics stack (OpenLoong-Dyn-Control), so researchers can choose between the real-robot/full-chain simulation path and the research-oriented dynamics path. The main repository is Apache-2.0, and the stack extends down to a hardware driver SDK, locomotion control, and a distributed bus layer for joint control. The closest open counterpart to a production humanoid software stack.
- **RW-02OP** — The world's first full-size heavy-load dual-wheel-legged robot open-source platform, released by the Chengdu Humanoid Robot Innovation Center in early 2026. The open package covers the full hardware-software-algorithm chain: 3D structural models, hardware system diagrams, BOM, MJCF model files, simulation framework, and controller code. At 1.1 m tall, 21 kg, and 10 kg payload, designed for stairs, slopes, soft ground, and gravel — a strong reference for hybrid wheel-legged firmware that must switch between rolling and stepping modes.
- **Berkeley Humanoid Lite** — A fully open, 3D-printable humanoid whose embedded code, training, and deployment frameworks are all published. The firmware layer splits into the main codebase and a separate low-level control submodule handling CAN communication and joystick command broadcasting. The motor controllers run custom ESC firmware (Recoil-Motor-Controller-BESC) on STM32, and the docs provide a step-by-step firmware flashing and actuator calibration procedure — one of the few humanoids that documents the bring-up sequence rather than just the policy training.
- **Open Duck Mini v2** — A small 3D-printed biped running a 50 Hz ONNX policy directly on a Raspberry Pi Zero 2 W. The design and runtime split into Open_Duck_Mini (hardware, Apache-2.0) and Open_Duck_Mini_Runtime (the on-robot code). Notable because the entire inference stack fits on a sub-$20 companion computer — a practical reference for edge-deployed locomotion firmware.

## 🦾 Open Robot Arms & Manipulation Firmware

- **reBot Arm B601 (DM and RS variants)** — Seeed Studio's "truly open-source" 6-DOF desktop arm. Everything released: hardware schematics, complete BOM, assembly videos, Python SDK, ROS 2 drivers, simulation models, and LeRobot integration. The two variants differ in actuator choice (Damiao vs. RS motors) but share the same LeRobot robot type and joint names, so firmware and policy code are portable between builds. The most complete open arm stack in the low-cost category.
- **BCN3D Moveo + Aero Hand** — A community build coupling a 6-DOF Moveo arm with a custom tendon-driven, 7-DoF 3D-printed hand. Firmware target is ESP32-S3 running micro-ROS, with ROS 2 Jazzy on a Raspberry Pi handling vision and IK. The repository publishes full hardware CAD, firmware, ROS 2 nodes, a macOS GUI, and stereo calibration/IBVS vision code — a good example of the MCU-plus-companion-computer split for manipulation.
- **OpenArm 1** — A research-grade 6-DOF arm designed specifically for back-drivable teleoperation and imitation-learning data collection. Hardware files (URDF, STEP, STL) and ROS 2 packages are open, and it exports data in LeRobot HDF5 format. Control interface is USB (RS-485) at 50 Hz, with 1 kg payload and ±1 mm repeatability — a useful reference for firmware that prioritizes transparent torque feedback over industrial stiffness.

## ✈️ Flight Controller Firmware (Lean, Research-First)

- **ROSflight 2.0** — A deliberately lean ROS 2 autopilot built by researchers for researchers. Not full-featured; it prioritizes understandability and modularity so the inner-loop controller and state estimator are not black boxes. The same code runs in software-in-the-loop simulation and on hardware with no changes — the key to its sim-to-real story. Hardware results show it can control a multirotor over a serial connection at 400 Hz while closing all control loops on the companion computer.
- **ROScopter** — Builds on ROSflight 2.0 by moving the entire autonomy stack to the companion computer — estimation, path planning, and control loops all run off-board, with the embedded FCU acting as a thin actuator interface. A clean separation-of-concerns reference for firmware that must support rapid algorithm iteration without reflashing the flight controller.
- **rustflight** — A no_std Rust port of Betaflight 2026.6.2 for STM32F4 whoops, without FFI. Includes host tooling for flashing, recording, analysis, tuning, and SITL. The most direct example of bringing memory-safe systems programming into flight firmware while preserving the Betaflight feature set.

## ⚙️ Motor Control & FOC Firmware (The Joint-Level Foundation)

- **SimpleFOC v2.4.0** — The most widely used open FOC library for BLDC and stepper motors. The 2026 release adds STM32 multi-motor low-side current sensing (one ADC per motor), ESP32 safety optimizations, Teensy 4 phase-state support, and current/voltage feed-forward terms in the motor classes. Now supports all closed and open-loop modes with any torque control mode, including estimated-current control without a current sensor.
- **espFoC v3.0.1** — A modular, real-time FOC library for the ESP32 family (ESP32, S3, P4) on ESP-IDF. Runs the entire FOC current loop in a single interrupt per PWM period in Q16.16 fixed point, with a sensored stack (rotor sensor) and a sensorless stack (flux observer). Includes automatic phase-map discovery — pulsing voltage at standstill to identify the correct wiring — a genuinely useful firmware-level convenience for bring-up. Deliberately leaves velocity and position loops to the application via a regulation callback, keeping the core deterministic and composable.
- **VESC (bldc)** — The reference open high-current motor controller ecosystem, covering DC, BLDC trapezoidal, and FOC modes across multiple power-stage board variants. Firmware repository is GPLv3, hardware repository is CC BY-SA 4.0, and the documentation covers SWD debugging and IMU integration. One important caveat from the robotics community: VESC was not originally designed for high-frequency robot joint control, so bus timing, multi-axis synchronization, and deterministic 1 kHz torque commands require independent validation.

## 🛡️ Safety-First Robot OS & Update Firmware

- **TurboPi OpenSource OS** — A community-driven, Raspberry Pi-based robot OS with an explicit "E-Stop always wins" safety principle. Provides signed release promotion with rollback, no forced auto-updates, browser-based teleoperation, and voice interaction, with a planned ROS 2 migration path. A useful reference for firmware that must remain safe even when the cloud or companion computer is compromised.
- **NVIDIA Halos + QNX OS for Safety 8.0** — Also in Batches 3–5, the production form: the production safety stack for humanoids and AMRs. Halos Core is a safety OS running Linux and QNX on IGX Thor, with a Functional Safety Island on the SoM; QNX OS for Safety 8.0 supplies the deterministic microkernel RTOS foundation, and the two are integrated into a single certified-capable stack for regulated edge AI. This is the layer most open projects skip entirely — and the one that matters for deployment in spaces shared with people.

## 🎯 Where to Start (Batch 6)

If your focus is humanoid firmware, start with **OpenLoong** for the full-stack control architecture and **Berkeley Humanoid Lite** for the motor-controller bring-up sequence. If you are building arms, **reBot B601** is the most complete open stack, and **BCN3D Moveo + Aero Hand** shows the MCU/companion split in practice. For flight firmware, **ROSflight 2.0** is the leanest research-first reference, and **rustflight** is the most interesting language-level experiment. At the joint level, **SimpleFOC** and **espFoC** cover the widest range of MCUs, while **VESC** remains the high-current power-stage reference — with the joint-control caveat noted above.

---

# BATCH 7 — Hardware Acceleration, Spinal Quadrupeds, Rust Autopilots, Safety Layers (filed Dec 9, 2026)

Hardware acceleration, spinal quadrupeds, Rust-based autopilots, and safety-layered MCU firmware — categories that expose the limits of the previous lists — plus newer entries in wearable robotics and agricultural autonomy.

## 🤖 Full-Stack Humanoid & Legged Platforms (New Entries)

- **RP1 (RoboParty)** — Also in Batches 3 and 5, now the most explicit "no black boxes" humanoid stack: mechanical CAD, schematics, PCB layouts, Gerber files, BOM, and assembly documentation published alongside the software. RP1_firmware contains the Linux BSP, USB-CAN bridge, low-level SDK, and packages beneath the control and learning layer. The separate ROMOMO repository provides the joint modules, firmware, and host tools, and the RP Hand repository includes the C++/Python/ROS 2 SDK for the dexterous hand. Configurations span 24, 28, 30, and 42 DoF; the training workspace covers AMP, BeyondMimic, and Parkour policies with RSL-RL.
- **ASTRA** — The only open quadruped in this list with a 3-DoF active spine — a deliberate departure from the rigid-torso design of every commercial platform. The firmware runs on two STM32H723VG boards (front and rear), with 2–3 FDCAN peripherals per board, USB CDC for Raspberry Pi communication, and a documented bring-up sequence (hardware_check → mujoco_interface → trot). The full stack — CAD, STM32 firmware, ROS 2 nodes, MuJoCo sim, and thesis — is released for roughly €1,500 in parts, and the spine can be locked rigid to baseline against conventional quadrupeds.

## ⚡ Hardware-Accelerated ROS 2 (The FPGA Layer Most Projects Skip)

- **KRS (Kratos Robotics Stack)** — The AMD/Xilinx-backed stack connecting ROS 2 to Zynq UltraScale+ MPSoC and Kria SOM platforms. Provides ament and colcon extensions to minimize work for package maintainers, and explicitly targets the determinism problem: ROS 2 on scalar CPUs is subject to OSI-stack uncertainty, while FPGA programmable logic can host real-time kernels and deterministic network paths. Built on ROS 2 + FPGA acceleration, not a new ROS distribution; includes reference architectures for hardware-accelerated perception and control.
- **ROS 2 Hardware Acceleration Working Group (HAWG)** — The community counterpart. Maintains acceleration kernels for ROS 2 and Gazebo over FPGAs and GPUs, including the AccNet UDP/IP FPGA IP core that offloads networking to the Zynq PL, ament_hardware_acceleration CMake macros, and ament_vitis for Vitis platform integration. The reference layer for deterministic sensor and actuator I/O that does not depend on the Linux scheduler.
- **Altera ROS Consolidated Robot Controller** — A concrete example design: a 6-axis robot controller running ROS 2 and MoveIt2 on an Agilex 5 FPGA, with motor drives and control handled by a Drive-on-Chip design integrated through a ROS Control hardware interface. The FPGA analogue of the MCU-plus-companion-computer split, useful when joint control rates or axis counts exceed what a single MCU can service.

## ✈️ Lean Research Autopilots (Rust and ROS 2)

- **Cybflight** — An embedded Rust autopilot (no_std) running the full stack — state estimation, MPCTC, and INDI — on a single STM32H743 without a companion computer. Reaches 12.38 m/s indoors and 31.4 m/s outdoors: direct evidence that demanding nonlinear control does not require offloading to Linux. Its architectural contribution is typed, replaceable interfaces separating hardware access, perception, estimation, planning, control, and actuation, with a vehicle description selecting concrete implementations at build time — replacing an estimator does not require reorganizing neighboring modules. The leanest research-first flight firmware in the current landscape.
- **ROSflight 2.0** — Also in Batch 6: the ROS 2-native counterpart — a deliberately lean autopilot running the same code in simulation and on hardware, with all control loops closed on the companion computer at 400 Hz over serial. The 2026 documentation emphasizes LTS ROS 2 support (Humble and Jazzy) and complete documentation as first-class goals.

## 🦾 micro-ROS Arm Teleoperation (Wireless, Safety-Hardened)

- **SO-ARM101 with XIAO ESP32-C3** — Also in Batch 5, in depth: a community firmware reference for wireless leader–follower teleoperation over micro-ROS Wi-Fi UDP. The follower publishes all six joint states on /joint_states and receives commands on /joint_command, with a startup handshake preventing unexpected position jumps, calibration and joint-limit checks, sequence checks, feedback watchdogs, safe hold-last-command behavior on feedback loss, and runtime Agent discovery from the computer's current Wi-Fi address so a hotspot change does not require reflashing. Provided as PlatformIO projects for both the wireless follower and wireless leader, with the required ESP32-C3 micro-ROS libraries included so users do not need to cross-compile micro-ROS.
- **BCN3D Moveo + Aero Hand** — Also in Batches 5–6: the full-stack counterpart — a 6-DOF Moveo arm with a custom 7-DoF tendon-driven hand, running ESP32-S3 micro-ROS firmware and a ROS 2 Jazzy stack with vision-based pick-and-place. The repository includes hardware CAD, firmware, ROS 2 nodes, an SDK, and a macOS GUI — one of the few open arms with a complete operator interface as well as the control stack.

## 🛡️ Safety-Layered MCU Firmware (Where Safety Does Not Depend on Linux)

- **OOMWOO I/O firmware** — A robot-vacuum MCU firmware for the STM32G473VCT6 with an explicit architectural rule: safety must never depend on Linux/ROS 2 — and it must never depend on the Arduino layer either. Split into three layers: a HAL/timer-ISR real-time core (deterministic, owned by the maintainer), FreeRTOS tasks (control loop, telemetry, charging supervisor, safety supervisor, soft real-time), and the Arduino/STM32duino API (community-owned, best-effort). The safety core is structurally isolated from contributor code; the MCU owns motors, encoders, sensors, battery charging, and hard safety while the companion computer runs ROS 2, SLAM, and Nav2. The board uses the Cortex-M4F FPU, HRTIM, five 12-bit ADCs, and CORDIC/FMAC accelerators to keep control math and current sensing independent of the application layer.
- **NVIDIA Halos** — Also in Batches 3–6: the production safety stack for humanoids and AMRs. The firmware-relevant point for this batch is the Halos Outside-In Safety Blueprint on GitHub, extending robot awareness using external cameras and AI agents beyond onboard sensors. Halos Core runs Linux and QNX on IGX Thor with a Functional Safety Island, and certification results are recognized by TÜV Rheinland, TÜV SÜD, UL Solutions, SGS, exida, and CertX.

## 📡 Swarm & Mesh Firmware (Leaderless and Hardware-Agnostic)

- **ftSwarm** — A PlatformIO library for building swarms from ESP32-based Fischertechnik controllers. The goal is explicitly leaderless small networked controllers that can act as independent robots or as a single task-solving swarm. A low-cost entry point for swarm firmware where the communication layer is the library, not a custom stack.
- **swarm-robot-mesh-system** — Uses painlessMesh on ESP8266/ESP32 to build a decentralized mesh with ROS/Gazebo compatibility, real-time messaging, and scalability to multiple nodes, under MIT.
- **OpenSwarm** — A different split: all slave control logic runs on a central Linux master (sensor processing, state machines, kinematics, actuator commands), with slaves discovered via UDP HELLO broadcast and commanded directly by IP. Together these three represent the spectrum from fully decentralized mesh to centralized master with thin slaves — the same design axis that matters in embodied MARL coordination.

## 🦿 Wearable & Agricultural Firmware (New Categories)

- **ExoStack** — A modular ROS 2 framework for wearable robots that configures ESP32 boards as micro-ROS sensing and actuation hubs (ESA library) and supplies multi-hub synchronization, gait-event detection, profile generation, motion planning, cost evaluation, and human-in-the-loop optimization as configuration-instantiated nodes on the host (ExoCore). The cleanest example of the MCU-as-hub, host-as-optimizer split for exoskeletons, reusing standard message types to avoid maintaining a custom micro-ROS interface. (Extends the ExoCore entry in Batch 3.)
- **Sowbot** — Also in Batch 4: a containerized ROS 2 Jazzy stack for agricultural robotics with RTK-GNSS localization, STM32-based hardware control, dual-SBC architecture, and a hardwired 24V safety loop (E-stops, bumpers, radar) independent of ROS, ArduPilot, and the SBCs.
- **Agri-OpenCore (AOC)** — Also in Batch 4: reusable ROS 2 Humble and Jazzy container images (including CUDA variants), topological navigation, runtime safety monitoring, and digital twin generators for farm environments.

## 🎯 Where to Start (Batch 7)

If your priority is humanoid or legged firmware, **RP1** is the most complete open stack, and **ASTRA** is the right reference for active-spine control on a hobbyist budget. If you are working on deterministic or high-axis-count control, **KRS** and the **HAWG AccNet core** are the FPGA entry points, while **Cybflight** is the leanest research autopilot if you want Rust and no companion computer. For arm teleoperation, **SO-ARM101 + XIAO micro-ROS** is the most safety-hardened wireless reference, and **OOMWOO** is the best example of structurally isolating safety from the contributor-facing layer. For swarms, **ftSwarm** and **painlessMesh** cover the low-cost decentralized end, and **OpenSwarm** covers the centralized-master end.

---

# BATCH 8 — Unusually Complete Platforms (filed Dec 9, 2026)

A wave of projects that are unusually complete — full-stack humanoids, hardware-partitioned micro-ROS vehicles, and FPGA-accelerated ROS 2 stacks that close gaps the previous lists only hinted at.

## 🤖 Humanoids & Full-Stack Legged Platforms

- **RoboParty RP1 (ROBOTO 01)** — Also in Batches 3, 5, 7, now the most explicit "full-stack open-source humanoid" claim yet. Debuted at IROS 2026; builds on the 2,500-star RPO project and publishes everything: mechanical CAD, schematics, PCB layouts, joint modules, training code, and even the full-machine test plan (整机测试方案). RP1_firmware bundles the Linux BSP, USB-CANFD bridge firmware, and software package sources — the layer that actually connects simulation to the physical robot. Its PartyOS platform integrates UFO (Unsupervised Foundation Optimization for motion), which discovers locomotion skills through unsupervised RL without predefined trajectories, supporting skill transitions, disturbance recovery, and fall recovery. The Romomo actuator modules deliver up to 160 N·m joint peak torque, and the IROS "Kick Me" demo showed the robot recovering balance after being pushed and kicked.
- **NanoLoong-Bipedal (青龙 Nano v2.0)** — The lowest-friction entry point for bipedal RL: a 60 cm, 10-DoF, all-brushless biped with total cost under ¥15,000. Publishes mechanical STEP assemblies, URDF, electrical schematics, PCB files for the main control and remote boards, a three-layer software stack (training, sim2sim, policy export), and both x86_64 MuJoCo and ARM64 real-robot policies (policy_x64_cpu.so, policy_arm64_cpu.so). The critical detail is zero-hardware reproduction: run the entire RL pipeline without buying the robot, then replicate from the drawings if you choose to build it. Control runs at 100 Hz policy / 1 kHz low-level.
- **RIG-TARS (LuwuDynamics)** — The ESP32-S3 counterpart: an on-device PPO fall-recovery policy running directly on the microcontroller, with a CMA-ES-optimized gait for forward, reverse, and turning motion at a 500 Hz motion-control loop, IMU attitude estimation via a Mahony filter with gyro-bias estimation, and heading hold that estimates yaw drift and adjusts hip strokes. Includes a MuJoCo training pipeline, 21 preset motions, local wake-word voice control, BLE remote, and MCP tools for motion, calibration, and status — a direct example of firmware exposing itself as a tool interface for higher-level agents.
- **TNY-360 V2** — A 3D-printable quadruped built around an ESP32-S3 with ESP-IDF, using 12 modified MG996R servos with small circuits added to report shaft position. The firmware splits across the ESP32-S3's two cores: one core runs Wi-Fi and the web server, the other runs motion control. Supports phone/gamepad driving and block-based programming via TNY-Coder; GitHub hosts the 3D designs, PCB files, and firmware. Kits start at €289.
- **Domino** — A 12-servo quadruped using an ESP32 DevKit + PCA9685 servo controller, with inverse kinematics in the Arduino-based firmware for standing, stowing, tilting, and an early diagonal gait. What makes it useful is the companion Quadruped Studio desktop application: CAD inspection, simulation testing, servo calibration, gait parameter adjustment, telemetry, diagnostics, and recording — so control development does not require the physical robot. Publishes STEP/URDF/USD models, KiCad PCB files, firmware, and simulation resources under MIT.
- **Spiderbot** — The energy-efficiency outlier: an open-source hexapod using a passive spring-assisted four-bar linkage to mechanically support body weight with only 2-DoF per leg. Standing power consumption is 1.5 W — a 90%+ reduction over the unsprung version and up to 96% over comparable 3-DoF hexapods — and the passive compensation extends to 3.25 kg payload with no additional torque requirement. Costs under $400, making it suitable for large-scale multi-agent experiments; the authors validate an RL policy trained in mjlab with successful sim-to-real transfer. All CAD, assembly instructions, training and deployment code, and model checkpoints are released.

## 🦾 Robot Arms & Manipulation Firmware

- **reBot Arm B601-RS** — Also in Batch 6 (the DM variant), now joined by the RS variant: moves to 48V Robstride Dynamics quasi-direct-drive motors, and the core software is upgraded to MotorBridge — a one-stop motor control and debugging platform supporting multiple motor brands (DAMIAO, Robstride, High Torque, MyActuator, etc.), with drag-and-drop graphical control, one-click zero-point calibration, built-in model visualization, and a Beta AI Agent for assisted initialization. The open-source scope now includes not just the arm but the enclosure design and BOM for the 48V power supply, keeping the "True Open-Source" promise from the core to the peripherals.
- **OpenAMRobot 2.0** — Evolving into a dual-arm mobile manipulation platform with two 7-DoF OpenArm 2.0 arms on a lifting column (shoulder height 1,000–1,350 mm). The compute split is NVIDIA Jetson Orin NX + STM32H723 running micro-ROS for the mobile base, with hub motors, holding brakes, a 25.6V LiFePO4 battery, wireless charging, and emergency-stop controls. The software stack combines ROS 2, Nav2, MoveIt 2, and ros2_control, and the embodied AI workflow includes demonstration recording, dataset preparation, an ACT imitation-learning baseline, and policy evaluation. Licenses are split: MIT for software, CC BY 4.0 for documentation, CERN OHL v2 Permissive for hardware. Note that the 2.0 features are planned, with physical acceptance testing scheduled for late Nov–Dec 2026.
- **Mini-Arm** — The minimal, fully reproducible arm: a 6-DoF, 95% 3D-printable, sub-$100, sub-1 lb robot running on a Raspberry Pi Pico 2 with CircuitPython, with an internal IK solver on the microcontroller. The repository includes ROS 2 packages, URDF/MoveIt2 config, real-time servo control, prebuilt firmware, CAD/STL, and BOM — a clean reference for firmware that owns inverse kinematics at the edge.

## 📡 micro-ROS & Hardware-Partitioned Vehicles

- **Official micro-ROS component for ESP-IDF** — Now in the ESP Component Registry, making ESP32/ESP32-S3/ESP32-C3/ESP32-C6 participation in ROS 2 a first-class ESP-IDF workflow (idf.py create-project-from-example, idf.py build/flash/monitor). Uses eProsima Micro XRCE-DDS over UDP by default, with the board running rcl/rclc and the Agent on the host handling DDS entity creation. This is the missing integration layer that makes the SO-ARM101 and other micro-ROS projects reproducible without custom cross-compilation.
- **Hardware-partitioned micro-ROS mini-vehicle** — Also in Batch 5, in depth: a clean architectural reference for perceive–decide–act on two MCUs. An ESP32 camera node streams frames over Wi-Fi to a host for neural inference and state estimation, while an ESP32-S3 chassis controller runs a per-wheel PID loop under a micro-ROS client. The finding that matters is quantitative: wireless sensing, not neural inference, dominates latency (100 Hz median capture-to-actuation), and the firmware absorbs wireless variability with a watchdog that holds the last safe command. Twelve autonomous sessions completed with zero collisions or manual interventions, and encoder–IMU fusion cut odometry loop-closure error by 59.5 ms. Firmware, host software, and the deployed policy checkpoint are MIT-licensed.
- **SO-ARM101 wireless teleoperation** — Also in Batches 5 and 7, in depth: the safety-hardened arm example. Two XIAO ESP32-C3 boards run micro-ROS over Wi-Fi UDP: the follower publishes all six joint states on /joint_states and receives commands on /joint_command, with a startup handshake preventing position jumps, calibration/joint-limit/command-step/bus-health checks, sequence checks, feedback watchdogs, safe hold-last-command, and session recovery. A particularly practical detail: runtime Agent discovery from the computer's current Wi-Fi address means a hotspot change does not require reflashing. Both wired-leader and wireless-leader modes are documented, and the code is in the soarm101-drone-teleop repository.

## ✈️ Sim-to-Real & Aerial Platforms

- **AirGym** — Also in Batches 1, 2, and 4, in depth: the full-stack aerial RL reference — an Isaac Gym benchmark spanning multiple tasks, PX4-aligned parallel control matching the native PX4 inner loop with maximum error below 10⁻⁵, onboard inference, command bridging, and physical deployment. In physical quadrotor tests, domain randomization reduced outdoor tracking error by up to 41%, and dynamic-obstacle avoidance achieved >90% success for objects thrown at 10–15 m/s. The AirGym-Real module directly loads pretrained models and supports onboard visual-inertial pose estimation, ROS topic publishing, and one-shot scripted deployment.

## ⚡ FPGA-Accelerated ROS 2

- **KRS (Kratos Robotics Stack)** — Also in Batch 7: the AMD/Xilinx-backed stack for running ROS 2 efficiently on Zynq UltraScale+ MPSoC and Kria SOM. Not another ROS distribution but an engineering toolchain + architecture specification: extensions to ament and colcon to minimize maintainer workload, real-time ROS 2 support to address the OSI-stack uncertainty that CPU-hosted ROS 2 suffers from, and reference designs for FPGA-accelerated perception and control. The right entry point when joint control rates or axis counts exceed what a single MCU can service.
- **Reconfigurable FPGA framework for DAG acceleration (2026 DSD paper)** — A reconfigurable FPGA framework for near-linear DAG acceleration with ROS 2 integration, demonstrating deployment of flexible task graphs within a real robotic software stack. The research-grade counterpart to KRS — useful when the acceleration workload is a directed acyclic graph of perception/control kernels rather than a single fixed pipeline.

## 🎯 Where to Start (Batch 8)

If your priority is a complete humanoid stack, **RP1** is the most open and the most current. For bipedal RL without hardware, **NanoLoong** is the lowest-friction path. If you want on-device RL on an MCU, **RIG-TARS** is the cleanest ESP32-S3 example. For arms, **reBot B601-RS** is the most complete open ecosystem, and **Mini-Arm** is the minimal reproducible reference. For micro-ROS vehicles, the **hardware-partitioned mini-vehicle** is the best architectural lesson, and the **official ESP-IDF component** makes it reproducible. For FPGA acceleration, **KRS** is the production entry point.

---

# BATCH 9 — Teleoperation Cockpits, Exoskeleton Reliability, Budget Quadrupeds (filed Dec 9, 2026)

Humanoid teleoperation cockpits, firmware-level network redundancy for exoskeletons, and a wave of low-cost quadruped platforms that make RL-to-hardware pipelines reproducible on a hobbyist budget.

## 🕹️ Humanoid Teleoperation: The Exoskeleton Cockpit

- **HOMIE (InternRobotics/OpenHomie)** — The most direct reference for isomorphic exoskeleton teleoperation. The core design argument: copying joint angles directly from an exoskeleton that is physically isomorphic to the robot eliminates inverse kinematics entirely — the operator's arm is a physical copy of the robot's arm, so the exoskeleton's forearm angle is already the value the robot needs. The system pairs isomorphic exoskeleton arms with motion-sensing gloves and a pedal for locomotion, liberating the operator's upper body for simultaneous pose capture. Total hardware cost is roughly $500 — roughly an order of magnitude below a motion capture rig — and the gloves are detachable so they can be reused with exoskeletons isomorphic to different robots. The repository is C++, has 627 stars, and was last updated 75 days before late November 2026.
  - *Why this matters for firmware:* most humanoid teleoperation stacks assume a MoCap rig and a retargeting pipeline. HOMIE removes both, which means the firmware's job shifts from solving IK to faithfully transmitting joint angles under latency and safety constraints — a simpler problem, but one that must be solved at the MCU level to avoid the compounding errors of the capture→retarget→IK chain.

## 🛡️ Exoskeleton Firmware: Network Redundancy at the Firmware Layer

- **FRER-Inspired Exoskeleton Network (University of São Paulo)** — A firmware-level reliability contribution for lower-limb rehabilitation exoskeletons. Implements an IEEE 802.1CB-inspired Frame Replication and Elimination for Reliability (FRER) mechanism on ESP32 COTS hardware, using a master-slave design with FreeRTOS dual-core segregation and a hybrid CAN FD + Ethernet communication architecture. The empirical results are unusually rigorous: 449,994 logged cycles across 40 independent runs, with 0% packet loss including 113,969 cycles under physical fault injection; baseline network latency is 3,877 ± 1 µs, and under the most adversarial condition (bus severance + concurrent video traffic) the total response stays at 58.1% of the 20,000 µs transparency budget at p99.9. The full repository includes firmware, hardware documentation, analysis scripts, and all raw telemetry logs.
- **ExoStack (CSIR-CMERI)** — Also in Batches 3 and 7: the complementary software architecture layer. A modular ROS 2 framework where the ESA library configures ESP32 boards as micro-ROS sensing and actuation hubs, and ExoCore supplies multi-hub synchronization, gait-event detection, profile generation, motion planning, cost evaluation, and human-in-the-loop optimization as configuration-instantiated nodes. The key design principle: hardware drivers and algorithm plugins can be added through defined interfaces without modifying the generic processing nodes — so changing a sensor, actuator, or optimization strategy does not propagate through the entire stack. Demonstrated on two pneumatic exosuits with timing characterization across three embedded computers.
- **StrideMate** — The low-cost counterpart: a dual-ESP32 walking-assist exoskeleton with firmware, a Wi-Fi dashboard, and documentation, updated in late October 2026.
- **TAKTO ONE** — Also in Batch 3: remains the reference for hand exoskeleton firmware — a Teensy 4.1 reads twelve finger joints with magnetic encoders and drives tendons through Dynamixel servos, with the control loop running at up to 2 kHz and CAD, KiCad PCBs, Teensy firmware, a live 3D twin, and BOM all published.

## 🦿 Low-Cost Quadrupeds: The RL-to-Hardware Pipeline on a Budget

- **Low-cost servo quadruped RL platform (STM32F427)** — The most direct answer to "how do I run the entire firmware → simulation → policy training → real robot chain without brushless actuators?" Uses servos instead of brushless motors and costs a few hundred RMB, with STM32F427 firmware and a Python environment wrapper, updated in early November 2026. The lowest-friction entry point for testing whether a learned policy survives contact with real servo dynamics.
- **Botzo Quadruped (IE Robotics & AI Lab)** — A 3D-printable 12-DoF quadruped with total BOM below €500. The firmware brain is an inexpensive STM32 or ESP32, and the distinctive approach is learning-first: instead of hand-tuned gaits, the robot is trained via reinforcement learning in a PyBullet simulation that mirrors the real mechanics, then the policy is distilled and transferred to the physical bot with almost no re-tuning. The repository already contains the full inverse-kinematics engine, URDF files, Gazebo/ROS 2 bringup, and a reward-shaping pipeline, and all CAD (FreeCAD source + STLs), firmware, and simulation assets are MIT-licensed. The frame has universal mounting rails on the back, head, and abdomen for LiDAR, arms, or extra compute without redesigning the chassis.
- **OpenCat ESP32 (Petoi)** — Also in Batch 2: remains the most mature low-cost quadruped framework. Runs the OpenCat gait and RL framework on the BiBoard (ESP32), supports up to 12 servos, and is explicitly positioned as a physical AI platform for gait research, RL, and sim-to-real work rather than a toy.
- **ASTRA** — Also in Batch 7: remains the reference if you need an active spine — two STM32H723 boards, FDCAN, and a documented bring-up sequence — but Botzo and the servo RL platform are the right starting points if the goal is reproducibility on a tight budget.

## ⚙️ Motor Control & Actuation Primitives

- **BPI-JC10 (Banana Pi + Fortior)** — Also in Batches 2, 5, 7: now the most complete open joint-level motor driver. Pairs a dual-core RISC-V controller with a hardware-accelerated FOC engine (5 µs calculation), supports CAN FD up to 5 Mbit/s, dual magnetic encoders, and MIT-mode control at 48V / 6Arms rated, 28Arms peak, with 6 Nm rated / 18 Nm peak torque. The open release includes firmware source (FTM32Forge IDE), schematics, the FU7512L datasheet, mechanical files, and development documentation. This is the actuator-level foundation that humanoids, quadrupeds, and exoskeletons all ultimately depend on.
- **Mini-Arm** — Also in Batch 8: remains the minimal reproducible arm — a 6-DoF, 95% 3D-printable, sub-$100 robot running on a Raspberry Pi Pico 2 with CircuitPython, with an internal IK solver on the MCU and ROS 2 packages, URDF, and MoveIt2 config included.
- **OpenManipulator-X** — Provides a micro-ROS + Zephyr RTOS reference on STM32F407, demonstrating the micro-ROS integration path with standard ROS 2 tools like RViz.

## ✈️ Research Autopilots (Unchanged References, Still the Leanest)

- **ROSflight 2.0 and ROScopter** — Also in Batch 6: remain the leanest research-first autopilots. ROSflight closes all control loops on the companion computer at 400 Hz over serial, runs the same code in simulation and hardware, and is explicitly designed for researchers rather than full-featured hobbyist use. ROScopter moves the entire autonomy stack — estimation, planning, and control — to the companion computer, allowing application code to be developed entirely in Linux regardless of whether it touches high- or low-level loops. The explicit framing is that PX4 and ArduPilot are feature-rich but black-box, and debugging errors in them is time-intensive — which is precisely the gap these lean stacks fill.

## 🌾 Agricultural Robotics (Sowbot, Still the Reference)

- **Sowbot** — Also in Batches 4 and 7: remains the most complete open agricultural stack — a containerized ROS 2 Jazzy system with RTK-GNSS localization and STM32-based hardware control, running on a dual-SBC architecture. The project has 106 GitHub stars and is explicitly pre-field-trial, with a noted transition from ESP32 to STM32 for the microcontroller.
- **Agri-OpenCore (AOC)** — Also in Batches 4 and 7: provides the reusable ROS 2 Humble and Jazzy container images (including CUDA variants), topological navigation, runtime safety monitoring, and digital twin generators for farm environments.

## 🎯 Where to Start (Batch 9)

If you are building humanoid teleoperation, **HOMIE** is the most direct reference and eliminates the IK/retargeting pipeline entirely. For exoskeleton firmware, **FRER** is the right reliability layer (firmware-level network redundancy) and **ExoStack** is the right software architecture (modular micro-ROS hubs + host-side HIL optimization). For low-cost quadruped RL, **Botzo** (€500, learning-first, MIT) or the **STM32F427 servo platform** (few hundred RMB) are the lowest-friction paths to a complete firmware→sim→policy→hardware loop. At the actuator level, **BPI-JC10** is the most complete open joint driver, and **Mini-Arm** remains the minimal reproducible arm.

---

# BATCH 10 — AI Brains On-Device, the Middleware Fork, Phone-Bodied Robots (filed Dec 9, 2026)

A clear shift: VLA models are getting concrete on-device deployment targets, low-cost humanoids are redefining the "perception and compute unit," and the ROS 2 middleware itself is branching beyond micro-ROS.

## 🧠 On-Device VLA Deployment: From "Run in the Cloud" to "Sized for the NPU"

- **Renesas SmolVLA-450M on R-Car X5H (runner v0.1.0)** — The most concrete on-device VLA firmware binding package to date. Not a paper but a deployable runner: mixed-quantized weights, the runner, firmware, and recorded samples are all released, with a warm-state median latency of 65.0 ms per observation on the board. The firmware constraints are stated honestly: the compiled example only accepts the fixed English prompt "pick up the cube" (5 tokens), because the NPU execution graph is compiled for that 5-token length; having the weights and code does not mean the robot is plug-and-play. The outputs map to five joints and a gripper on the SO-100, predicting 50 future time steps × 32 padded dimensions. The value of this project is not the model itself but the demonstration that once a VLA is compiled to a fixed NPU execution graph, firmware must treat prompt length, action dimensionality, and control frequency as static constraints, not arbitrary runtime inputs.
- **OpenEAI-Platform** — The "full-stack open-source" version of the same trend: a 6+1 DoF low-cost arm + reproducible VLA. OpenEAI-VLA is built on Qwen3-VL-4B with a Diffusion Transformer action head, trained in two stages, using only open-source robot and multimodal data. On four real manipulation tasks, OpenEAI-Arm outperforms two commercial 6+1 DoF arms under the same policy, and OpenEAI-VLA reaches success rates comparable to the large-scale-pretrained pi0 baseline with limited pretraining data. Hardware designs, drivers, models, and the training/data pipeline are all promised to be open-sourced upon paper acceptance.
- **MiniCPM-Robot** — Takes the visual-context-efficiency route: 60 frames of history traditionally require 125 TFLOPs per decision step to recompute, while streaming inference needs only 3.3 TFLOPs; visual token compression drops from 256 to 64 (4×), supports up to 1 minute of visual context, and sustains 5+ Hz on the Unitree Go2 Edu's native onboard compute with roughly 180 ms end-to-end latency. These numbers directly define the I/O contract firmware must support: low-frequency, long-context streaming perception, not high-frequency short frames.
- **OpenARM OS** — An attempt to package these capabilities into an embodied-agent operating system: positioned as an "agentic OS for OpenARM hardware," built on BrainRT Middleware and DimOS, integrated with Hugging Face LeRobot, with the goal of letting OpenARM-class hardware be "vibecoded" via natural language and work seamlessly with cameras, LiDAR, actuators, and VLA models. It contrasts with RP1 / Berkeley Humanoid Lite in the earlier lists: the latter are hardware-first full stacks, while OpenARM OS is a middleware-first full stack.

## 📡 The ROS 2 Middleware Fork: micro-ROS Componentization vs. nano-ros's no_std Route

- **micro-ROS in the ESP-IDF Component Registry** — Also in Batch 8: the most important "infrastructure-level" change in this batch. micro_ros_espidf_component is now a first-class citizen: idf.py add-dependency brings it in, and it supports creating ROS 2 nodes, publishers, subscribers, services, and timers on ESP SoCs. The default middleware remains eProsima Micro XRCE-DDS over UDP, with rcl/rclc running on the board and the Agent on the host creating DDS entities on its behalf. This substantially reduces the friction that previously required manual micro-ROS cross-compilation for projects like SO-ARM101, turning ESP32 participation in the ROS 2 graph from "needs special handling" into a "standard ESP-IDF workflow."
- **nano-ros** — A completely different route: a no_std ROS 2 client, Rust-first with C/C++ APIs, running on bare metal, Zephyr, FreeRTOS, NuttX, and ThreadX, with pluggable middleware backends (Zenoh / Cyclone DDS / XRCE-DDS), nodes, topics, and message pools sized at compile time, and heap usage depending on the chosen middleware. The comparison with micro-ROS is structural: micro-ROS is commercially supported, has an official board list, and is eProsima-led; nano-ros is maintained by a single research lab with no commercial support, but gains Rust memory safety, optional no_std, and compile-time resource determinism. For firmware teams, this is a fork worth evaluating seriously — especially in safety-critical or extremely resource-constrained scenarios.
- **micro-ROS on the RZ/V2N Cortex-M33** — The Renesas-side integration: there is no ROS 2 installed on the M33; micro-ROS acts as a thin client that translates messages into real DDS traffic that joins the rest of the ROS 2 graph. Complements the ESP-IDF component by covering Renesas MPU + Cortex-M co-processor heterogeneous architectures.

## 🦿 Low-Cost Humanoids: Redefining the "Perception and Compute Unit"

- **PhoneBot** — The most radical architecture in this batch: it uses a commodity smartphone as the primary sensing and compute unit. The phone's IMU, cameras, wireless connectivity, and onboard processing are all reused, while the lower body is driven by 13 low-cost actuators, with the phone mounted in the torso handling perception, control computation, and user interaction. Supports stable walking, visual following, conversational interaction, filming, and mobile teleoperation, with hardware and software fully open-sourced. Its firmware implication: you no longer need a separate companion computer + camera module + IMU board — the phone is the perception-and-compute stack; firmware only needs to handle real-time actuator closed loops on the MCU and delegate high-level perception and policy to the phone.
- **Microban** — Another kind of minimalism: about 30 cm tall, 19 Dynamixel XL330 servos, a Raspberry Pi Zero 2 W, all structural parts PLA-printed, targeting $550–600. Software is controlled via Makefile over SSH, with keyboard/Bluetooth gamepad support; a separate MuJoCo RL environment mjlab_microban provides a velocity-tracking walking policy transferable to the real robot. Documentation includes the full BOM, purchase links, Onshape assembly model, and step-by-step build guide. Its value is as the lowest-barrier entry point to "build your own humanoid and do sim-to-real," with the firmware layer deliberately kept thin and complexity pushed to RL training and mechanical assembly.
- **Berkeley Humanoid Lite ($5,000, desktop 3D-printed)** — Also in Batch 6: remains the benchmark for a "full-stack open-source humanoid" — hardware design, embedded code, training, and deployment frameworks are all released. Together with Microban and PhoneBot it forms a clear spectrum: Berkeley Lite is research-grade full-stack, Microban is the hobbyist sim-to-real entry point, and PhoneBot reconstructs the perception stack from commodity hardware.

## ⚙️ FOC and Actuator Control: From Library to "Control Engine"

- **SimpleFOC v2.4.0** — Also in Batch 6: focuses its update on STM32 multi-motor low-side current sensing (one ADC per motor), ESP32 safety optimizations, Teensy 4 phase-state support, and current/voltage feed-forward terms in the motor classes. Now supports every combination of closed- and open-loop modes with any torque control mode, including estimated-current control without a current sensor.
- **espFoC v2.0.0** — Also in Batch 6 (v3.0.1): draws its boundary clearly — it only handles motor drive and the torque (Id/Iq) loop, while velocity and position loops are implemented by the application via a regulation callback; it emphasizes deterministic timing, separation of control logic from hardware drivers, and extensibility. Supports voltage mode (open-loop/sensored) and current mode (ADC shunt sensing + encoder or observer); inverters support 3-PWM (LEDC/MCPWM) and 6-PWM MCPWM (hardware dead-time), and rotor sensors support encoders and observers (sensorless is experimental). This restraint — "do only the most deterministic layer" — is exactly what robot joint firmware needs.
- **BPI-VP10 (Fortior + Banana Pi)** — Another full-stack open-source platform for hardware-accelerated FOC: FU7512L dual-core RISC-V + dedicated Motor Control Engine (ME2), 5 µs single-loop FOC execution time, supporting three-loop control. The software layer releases complete firmware source, including servo control algorithms and a Modbus-RTU protocol stack; the hardware layer releases complete schematics; the tooling layer includes PC tuning software and a chip emulator. Supports pulse/direction, analog 0–10V, and RS485 (Modbus-RTU), with encoder compatibility for absolute/incremental/Hall, positioning accuracy ±1 pulse, rated 15 Arms / peak 50 Arms / up to 6000 rpm, under BSD-3-Clause. Forms a product line with BPI-JC10: JC10 leans toward joint drive, VP10 toward 100W/200W servo applications.
- **ApexDrive-Core** — Also in Batches 2, 5, 7: remains the most complete layered reference for "ROS 2 down to bare-metal FOC" — the FOC core shares a single implementation across host simulation, HIL testing, and STM32 embedded firmware, software safety supervision continuously checks peak phase overcurrent, and the hardware layer includes SocketCAN transport, a ros2_control interface, and a bare-metal STM32G4 target.

## 🔧 Hardware-Partitioned Architecture: Firmware-Level Isolation of Safety and Real-Time

- **IEEE 2026 mini electric tractor** — A clear dual-processor deterministic architecture: a Raspberry Pi 5 + ROS 2 Jazzy handles high-level perception, localization, and SLAM; a Raspberry Pi Pico 2W + Zephyr RTOS + micro-ROS handles safety-critical actuator control and real-time motor control. LiDAR obstacle detection is based on the RPLIDAR S2E, with bounded-latency deterministic emergency braking. Belongs to the same design discipline as OOMWOO, Sowbot, and the hardware-partitioned micro-ROS vehicle from earlier lists: Linux can do intelligence, but it cannot do safety; the safety loop must live on the MCU/RTOS and be isolated from ROS 2's scheduling nondeterminism.
- **micro-ROS on the RZ/V2N** — Another partition: the Cortex-M33 acts as a thin ROS 2 node, running inside a heterogeneous MPU and sharing the DDS graph with the main processor. For Renesas RZ/V series users, this is the officially supported integration path.

## 🎯 Entry Points for This Batch

If the goal is on-device VLA firmware, the **Renesas SmolVLA runner** is the most concrete "compiled to an NPU execution graph" case, **OpenEAI-Platform** is the most complete open-source hardware + model pipeline, and **MiniCPM-Robot's** streaming-inference numbers (125 TFLOPs → 3.3 TFLOPs) are the baseline to benchmark against when designing the input contract.

If the goal is ROS 2 middleware selection, the **micro-ROS ESP-IDF component** is the default path for the ESP32 ecosystem, and **nano-ros** is a Rust/no_std alternative worth evaluating for extremely resource-constrained or safety-critical scenarios.

If the goal is low-cost humanoids, **PhoneBot's** "phone as compute and perception" is the least hardware-intensive architecture, **Microban** is the lowest-barrier sim-to-real entry point, and **Berkeley Humanoid Lite** remains the research-grade full-stack benchmark.

If the goal is actuator firmware, **BPI-VP10** is a new full-stack open-source option for 100W/200W servo applications, **espFoC** is the most restrained torque-loop implementation on ESP32, and **ApexDrive-Core** is the most complete reference for ROS 2 → bare-metal layering.

---

# BATCH 11 — The Re-Layering (filed Dec 9, 2026)

Robotics firmware undergoing a re-layering: VLA inference is being compressed onto onboard NPUs, legged robots are getting a general-purpose "brain" middleware, and a second and third embedded ROS 2 route are taking shape beyond micro-ROS.

## 🧠 Onboard VLA: From "Running in the Cloud" to "Compiled for the NPU"

- **LiteVLA (IEEE, 2026)** — The clearest "CPU-side VLA" route. Through LoRA parameter-efficient fine-tuning and 4-bit quantization, it lets a small multimodal Transformer complete on-device inference on resource-constrained hardware like the Raspberry Pi 4, unifying perception, planning, and control inside a single multimodal inference loop that directly outputs structured motion commands. Its positioning is explicit: disaster zones and underground facilities — scenarios with no external infrastructure — need "fully self-contained local intelligence."
- **Jetson-PI (PKU, 2026)** — Addresses a different layer of firmware constraint: perception–execution misalignment caused by asynchronous inference. Naive VLA inference on a Jetson Orin has roughly 1.4 s latency, giving only 0.7 Hz control frequency. Jetson-PI trains a lightweight future-correction module that conditions on already-committed actions to predict future environment representations, letting the action expert predict actions directly from future time steps; it also introduces confidence-based scheduling optimization that adaptively balances VLM and action-expert invocation. Combined with CUDA graph reuse, GPU-resident intermediate buffers, and flow unrolling, it achieves 8.66× and 5.41× control-frequency gains over naive PyTorch and vla.cpp respectively on Jetson Orin, and averages 14.8% higher success rate than VLASH on LIBERO. Code is open-sourced at PKU-SEC-Lab/Jetson-PI and Jetson-PI-Edge.
- **Pi0.5 on the Qualcomm Dragonwing IQ-9075** — The "vendor-bound NPU" route: building the VLA inference pipeline step by step on the Hexagon NPU, with self-contained documentation and a verifiable output at every step. Belongs to the same category as the earlier Renesas SmolVLA runner: once a VLA is compiled to a fixed NPU execution graph, the firmware's job shifts from "running the model" to "satisfying a static I/O contract."

## 🧠 A General-Purpose "Brain" for Legged Robots: BotBrain

- **BotBrain (BotBot, MIT License)** — Fills an obvious gap: not yet another robot hardware project but a ROS 2 middleware and hardware platform specifically for legged robots. Built from the ground up on ROS 2 Humble, it provides a preconfigured Nav2 + RTABMap VSLAM navigation stack, a complete lifecycle and state management system, and a clear interface for onboarding custom robot platforms. Currently supports the Unitree Go2, Go2-W, and G1 humanoid, with an architecture designed for easy extension. On the hardware side it open-sources a 3D-printable enclosure that houses an NVIDIA Jetson Nano and Intel RealSense camera, clip-mounted to quickly obtain an integrated perception-and-compute system; the whole system is teleoperated and task-planned through a web-based UI that communicates with the ROS 2 backend. For a team that needs to rapidly build upper-layer capabilities for a legged robot from zero, BotBrain saves the three most time-consuming chores: navigation-stack integration, lifecycle management, and hardware packaging.

## 📡 The Three-Way Fork in Embedded ROS 2 Middleware

A direct comparison published in November 2026 places all three routes side by side and gives clearer selection criteria (extending the fork first flagged in Batch 10):

- **micro-ROS** — Remains the most mature ecosystem with the clearest commercial support. The middleware is fixed to XRCE-DDS, and the host side always requires a Micro XRCE-DDS Agent; it supports full topics, services, actions, and parameters (parameter clients via rclc). Supports FreeRTOS, Zephyr, and NuttX, plus modules for ESP-IDF, Mbed, ThreadX, and Arduino. The ESP-IDF Component Registry inclusion further lowers ESP32 onboarding friction.
- **nano-ros** — Its core difference is pluggable middleware: it can choose Zenoh, XRCE-DDS, or Cyclone DDS, and with Cyclone DDS it can even run without a separate process beside the device. Supports full topics, services, actions, and parameters, with a Rust-first language stack and C/C++ bindings, running on bare metal, Zephyr, FreeRTOS, NuttX, ThreadX, and Linux. The cost is maintenance by a single research lab with no commercial support, but it gains optional no_std, compile-time resource determinism, and Rust memory safety. nano-ros additionally introduces Kani bounded model checking and other formal-verification techniques — a dimension neither micro-ROS nor mros2 covers.
- **mros2** — A third route: a C++ subset with rclcpp-compatible APIs, middleware based on embeddedRTPS over lwIP, and no separate host-side process. But it supports only topics — no services, actions, or parameters — and OS support is limited to Mbed OS, ESP-IDF, and some POSIX. Suits minimal publish/subscribe-only scenarios where you don't want to introduce an Agent process.
- **Zenbedded** — The most noteworthy "fourth route" in this batch: packages Zephyr, Zenoh, and ROS 2 into a monolithic ros2_control framework, placing the transport layer, RTOS client library, and host-side hardware_interface plugin in a single repository, specifically solving the problem that "running ros2_control on a microcontroller usually means binding to heavyweight DDS serialization and a bridge process." For joint-control architectures centered on ros2_control, this is a more fitting vertical solution than generic micro-ROS.

## 🌊 Underwater Firmware: From "Modular Linux" to "Inference-Grade Recording"

- **hangar (v0.1.0, LGPL)** — Also in Batch 3, in depth: a Linux-native module system for small underwater vehicles, small enough to run on the vehicle's own Raspberry Pi. Its core design: every function is a separate process, started, watched, and restarted by a supervisor called hangard; processes exchange fixed-size messages over shared-memory topics, and each message records which input messages it was computed from — this provenance record is the basis for a subsequent learning loop. Measured numbers on a Pi 5: publishing 256 bytes with no readers takes 95 ns, reading the latest 256 bytes takes 156 ns, and at 1 kHz the median publish-to-waiting-reader-wakeup latency is 5.5 µs, p99 5.6 µs, with no torn reads and no lost wakeups. The honest limitations are also stated clearly: it has flown in Gazebo/ArduSub SITL and run on a real BlueROV2's computer, but has not yet unlocked or driven a real vehicle; the main battery is unconnected, and the safety module refuses to leave failsafe.
- **SMAUG AUV** — Also in Batch 3: the low-cost ESP32 route — C++/Arduino firmware managing motor actuation, inertial/pressure/temperature/humidity/echosounder sensors, and underwater acoustic communication, plus battery monitoring, LED control, and gateway-side GPS/GSM integration.
- **KTH's BlueROV2 platform** — Fills in the complete perception-and-control stack: an NVIDIA Jetson Orin NX + Intel RealSense D435i stereo camera housed in a modular pressure vessel, with water-calibrated stereo depth and real-time object detection providing relative position to a neighboring BlueROV2; a quaternion estimator fuses external pose and inertial measurements; and a 6-DoF nonlinear-model-based NMPC tracks navigation and docking trajectories. Also open-sources physics-based PX4 SITL and Gazebo environments, multi-robot simulation tools, and a low-cost physical docking station.

## ⚙️ Motor Control and Actuators: SimpleFOC and MOTEUS 2026 Updates

- **SimpleFOC v2.4.0** — Also in Batches 6 and 10: focuses its update on multi-motor scenarios — one low-side current-sense ADC per motor on STM32, improved ADC–timer alignment on ESP32 for more stable current sensing, and compatibility with the entire arduino-esp32 v3.x series.
- **MOTEUS (November 2026 refresh)** — Also in Batch 2: the control board remains STM32G4-based, with a new flexible I/O subsystem, expanded support for feedback encoder and peripheral types, and fully open software and hardware. Its positioning relative to SimpleFOC is unchanged: SimpleFOC is a general-purpose library across MCUs/drivers/sensors, while MOTEUS is a highly integrated reference hardware for legged robots and joints.
- **NXP unified robotics platform** — A "vendor-grade reference architecture": the open-source Robotics SDK integrates PX4, Zephyr, and ROS 2, paired with four reference designs — the NavQ95 companion computer (i.MX 95), the Tropic VMU/FMU flight-management unit (i.MX RT1064), the 100BASE-T1 sensor node (MCX N947), and an AM32-compatible ESC (MCX A13). Not a community project, but for teams needing chip-level secure boot, deterministic real-time control, and long-term supply, this is the most complete vendor-backed path. (Extends the NXP Robotics Edge Platform entry in Batch 4.)

## 🛡️ Deterministic Architecture: Zephyr Continues to Take Over the Safety-Critical Layer

- **IEEE 2026 mini electric tractor** — Also in Batch 10, clearer in this batch's comparison: a Raspberry Pi 5 + ROS 2 Jazzy handles high-level perception and SLAM, a Raspberry Pi Pico 2W + Zephyr RTOS + micro-ROS handles safety-critical actuator control and real-time motor control, and RPLIDAR S2E-based LiDAR obstacle detection achieves bounded-latency deterministic emergency braking.
- **Ambiq and Tapestry OS** — The other end of Zephyr: on the Apollo510 and Apollo330M Plus, Zephyr-based integration lets battery-powered sensors and robots share information and act cooperatively locally without a central controller or cloud connection. This is "decentralized coordination" landing at the MCU level — the same problem domain as the earlier swarm firmware (ftSwarm, painlessMesh), but with ultra-low-power SoCs as the carrier.

## 🎯 Entry Points for This Batch

If the goal is onboard VLA firmware, **LiteVLA** is the most complete CPU-side reference, **Jetson-PI** is the most deeply engineered asynchronous-inference path with open-source code, and the **Qualcomm/Renesas NPU runners** are the best teaching material for the "static execution-graph contract."

If the goal is legged-robot upper-layer middleware, **BotBrain** is currently the most complete MIT-licensed ROS 2 "brain," saving the repeated build-out of navigation-stack and lifecycle management.

If the goal is embedded ROS 2 middleware selection, **micro-ROS** remains the default, **nano-ros** is worth serious evaluation when you need Rust/no_std/compile-time determinism, and **Zenbedded** is the ros2_control-centric Zephyr vertical.

If the goal is underwater firmware, **hangar's** "process isolation + provenance recording + microsecond shared memory" is the cleanest Linux-native design, **SMAUG** is the lowest-cost ESP32 starting point, and **KTH BlueROV2** is the most complete open platform across perception–estimation–control–NMPC.

If the goal is actuator firmware, **SimpleFOC v2.4.0** and **MOTEUS** are the two most mature open-source options today, and the **NXP Robotics SDK** is the only vendor-grade path covering PX4/Zephyr/ROS 2 with chip-level reference designs.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
