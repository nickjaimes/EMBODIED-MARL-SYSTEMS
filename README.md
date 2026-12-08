# EMBODIED & MARL SYSTEMS

**Where the stack stops operating on tokens and symbols — and must act through mass, momentum, torque, acoustic delays, and actuator noise.**

Project 9 — the final layer of the QUENNE agent-economy series. The previous eight projects live in a world where a "message" is delivered instantly and an "action" is a discrete choice. Embodied systems break both assumptions simultaneously. And the research of the past year has converged on a surprising answer: **the sim-to-real gap is not closed by bigger models or more domain randomization — it is closed by structural constraints that make the policy incapable of exploiting simulation artifacts in the first place.**

## The three layers

| Layer | Question | Best-in-class reference |
|---|---|---|
| **Physics-Faithful Substrate** | Does the benchmark preserve force–torque interaction, or is it kinematics in disguise? | Swarm2D (PyBullet + PettingZoo, continuous force–torque, ecological dynamics) |
| **Constrained Communication** | How do agents coordinate when messages are compressed, delayed, or dropped? | BVME (67–83% fewer message dimensions) + FRESH-STG-MAPPO (81.7% packet reduction via VoI-triggered selective communication) |
| **Structural Sim-to-Real** | What architectural constraints make a learned policy deployable on physical hardware? | SwarmACB (behavior-module arbitration, 20 e-puck robots, 250 real runs) |

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## Where Embodied MARL fits — the complete stack

| Layer | Project | Function | Embodied MARL's role |
|---|---|---|---|
| Commerce | Marketplace | Discovery, delegation, payment | Physical-task agents require transfer-validated credentials |
| Trust | Reputation | Evidence-based scoring | Sim-only evidence is discounted for embodied claims |
| Security | Collusion Detection | Multi-modal detection | Physical coordination leaves actuator-level signatures |
| Correctness | ExComm | Error control | Embodied errors are irreversible; verification must precede action |
| Meta | Evaluation Science | Decides if it works | Transfer retention becomes a mandatory release threshold |
| Continuity | Social Memory | Cross-session state | Embodied interaction history updates relationship state |
| Assembly | Team Composition | Who works together | Team size is constrained by physical communication topology |
| Stress Test | Competitive Companies | Adversarial validation | Physical competition exposes coordination failures simulation hides |
| **Grounding** | **Embodied MARL** | **Physical deployment** | **The stack stops being purely symbolic** |

The first eight projects build a symbolic infrastructure — agents that exchange messages, remember interactions, and evaluate outputs. This layer grounds that infrastructure in physics: **the final validation that the stack's abstractions survive contact with mass, delay, and hardware.** Without it, the entire package remains a simulation of an agent economy; with it, the economy can act in the world.

## 🎯 The Complete Package — all nine layers

| # | Project | Core contribution |
|---|---|---|
| 1 | Decentralized Marketplace | Discovery, delegation, and payment across organizational boundaries |
| 2 | Portable Reputation | Sybil-resistant, evidence-based trust that travels with the agent |
| 3 | Collusion Detection | Multi-modal detection of coordinated deception |
| 4 | ExComm | Exploration-stage error correction with soft updates and diversity preservation |
| 5 | Evaluation Science | CLEAR metrics, pass^k consistency, predictive failure auditing |
| 6 | Persistent Social Memory | Selective routing and relational state that survives sessions |
| 7 | Adaptive Team Composition | Task-conditioned team size, roles, and topology |
| 8 | Competitive Companies | Adversarial stress-testing of organizational forms |
| 9 | Embodied MARL | Physical grounding with structural sim-to-real transfer |

A stack that can discover trustworthy agents, catch their errors, detect their collusion, evaluate their reliability, remember their history, compose them into teams, stress-test them against competitors, and deploy them in the physical world. Each layer is buildable today with the open-source anchors cited throughout.

**The next step:** choose a vertical slice — one task domain (e.g., multi-drone inspection or AUV tracking) and one minimum viable stack of three layers (marketplace + reputation + ExComm, or memory + composition + evaluation) — and build it end-to-end before expanding horizontally.

## Status — honest frame

**Blueprint / concept stage.** This repository holds the complete design: the physics-faithful substrate with kinematic ablation, the two-knob constrained-communication module, SwarmACB structural transfer with transfer-retention reporting, the 11-week roadmap, and the four hard problems. No code is running yet, and no hardware has been touched.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
