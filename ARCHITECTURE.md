# ARCHITECTURE — Physical Substrate → Constrained Communication → Structural Transfer

## Layer 1 — The Physics-Faithful Substrate (stop using kinematic toys)

Most MARL benchmarks abstract away mass, momentum, and torque. **Swarm2D's** thesis identifies exactly why this is a trap: kinematic simplification "limits learning to symbolic coordination and contributes to the Sim-to-Real gap." Swarm2D positions itself in the **mesoscopic niche** — bridging low-level robotic control and high-level swarm strategy — by enforcing **continuous force–torque interaction** across heterogeneous agent morphologies, and introducing ecological dynamics where biomass is conserved.

The empirical payoff of physical fidelity: with even baseline CNN policies (not complex GNNs), Swarm2D observes distinct **skill decoupling** — agents master grappling before torque application — and the spontaneous emergence of **"cooperative pivoting"** to resolve physical credit assignment, alongside "strategic arbitration" and "instrumental pacifism" in a unified ecology. These behaviors are grounded in physics rather than heuristics — precisely what makes them transferable.

**Build task:** adopt Swarm2D as the primary substrate; standardize all embodied experiments through its PettingZoo API. Add a **kinematic-ablation mode** that strips physics constraints, so every result can be reported as a **delta between "disembodied" and "embodied" performance** — the magnitude of that delta is the sim-to-real risk premium for that policy class.

## Layer 2 — Constrained Communication (bandwidth is not a hyperparameter)

The first eight projects assume messages are free and instant. Embodied systems cannot afford that assumption. Two independent lines of work define the frontier:

**BVME (Bandwidth-constrained Variational Message Encoding) — what to transmit.** Naïve dimensionality reduction consistently degrades coordination, because deterministic projections lack a mechanism to control how compression occurs. BVME treats messages as samples from learned Gaussian posteriors regularized via KL divergence — principled, tunable control over compression strength through interpretable hyperparameters. Across SMACv1, SMACv2, and MPE, it matches or beats unconstrained baselines while using **67–83% fewer message dimensions**, with gains most pronounced on sparse graphs. Ablations reveal **U-shaped bandwidth sensitivity** — there is an optimal compression ratio, and both over- and under-compression hurt.

**FRESH-STG-MAPPO — when to transmit.** Formulates a freshness-constrained Dec-POMDP with a **Value-of-Information (VoI)-triggered selective communication** scheme. In six-seed Medium/Hard comparisons: VoI-triggered communication cuts packet volume by **81.7%** and link-occupancy proxy by **90.9%** versus full broadcast, while mean Age-of-Information falls by **~42%**. *The caveat is important:* the tracking-error improvement did not survive multiplicity correction — selective communication reduces bandwidth convincingly, but the downstream task benefit is more equivocal than the packet savings.

**Build task:** a **two-knob communication module** — BVME-style variational compression for *what* to send, VoI-triggered gating for *when* to send. Benchmark on both Swarm2D (physical fidelity) and SMACv2 (standardized comparison). **Report the Pareto frontier between coordination quality and communication cost — not a single operating point.**

## Layer 3 — Structural Sim-to-Real (constraints are the transfer mechanism)

The layer's central contribution. The dominant intuition says sim-to-real requires *more* — more domain randomization, more parameters, more capacity. **SwarmACB** (attention-based counterfactual policy gradients for behavior selection) inverts it: robots **arbitrate among predefined behavior modules** (phototaxis, aggregation, reactive sensorimotor routines) rather than learning low-level motor commands. This architectural choice reduces the variance of learned solutions, mitigating overfitting to simulation artifacts. Validated on five collective missions with **20 physical e-puck robots and 250 real-robot runs**, SwarmACB transfers successfully and substantially outperforms continuous-action baselines. The broader conclusion: **smaller, structured policies transfer more reliably than large, unconstrained ones** — challenging the assumption that scale is necessary for successful transfer.

**Complementary primitive: TAGR-MAPPO for fault-aware reconfiguration.** It separates physical presence from cooperative validity: a degraded UAV remains in the PyBullet simulator for dynamics and collision evaluation, but is **removed from the health-aware cooperative graph** and from residual policy execution after fault awareness. A compact GAT encoder represents the healthy topology; MAPPO learns bounded residual corrections around a PID-stabilized command. Stress tests include communication-radius reduction, independent communication dropout, delayed health labels, and delay jitter — exactly the conditions under which a naive fixed-vector policy fails silently.

**Build task:** implement SwarmACB as the default transfer architecture. For any policy using continuous low-level control, run a **structural-ablation comparison**: the same task with (a) full continuous actions, (b) behavior-module arbitration. The metric is not just task success in simulation — it is **transfer retention**: the fraction of simulated performance preserved on hardware. **Report transfer retention separately from sim performance**, because a policy that wins in simulation but transfers poorly is a simulation artifact, not a capability.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
