# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Anchor |
|---|---|---|---|
| **1. Swarm2D substrate + kinematic ablation** | 1–2 | PettingZoo-standardized embodied benchmark; paired embodied/disembodied runs quantify the sim-to-real risk premium | Swarm2D |
| **2. BVME compression module** | 3–4 | Variational message encoder with tunable compression; reproduce the 67–83% dimension reduction on SMACv2 | BVME |
| **3. VoI-triggered communication gate** | 5 | Selective transmission policy; reproduce the 81.7% packet reduction on an AUV-style tracking task | FRESH-STG-MAPPO |
| **4. SwarmACB behavior arbitration** | 6–7 | Behavior-module policy for a Swarm2D collective mission; compare transfer retention vs. continuous-action baseline | SwarmACB |
| **5. Fault-aware graph masking** | 8 | TAGR-MAPPO-style health-aware graph; stress-test under dropout, delay jitter, radius reduction | TAGR-MAPPO |
| **6. Hardware or high-fidelity proxy validation** | 9–10 | Deploy the best policy on e-puck-class robots or a validated physics proxy; report transfer retention, not just sim success | SwarmACB hardware methodology |
| **7. Stack integration** | 11 | Embodied outcomes feed reputation (P2), composition (P7), and evaluation (P5) as transfer-validated evidence | Full stack |

---

## The hard problems

1. **The transfer retention metric is missing from most papers** — SwarmACB reports real-robot runs; FRESH-STG-MAPPO explicitly notes its results "do not constitute field validation"; TAGR-MAPPO supports "representation-level recovery in simulation, not a certified flight-safety system." This stack must **reject sim-only claims** for embodied agents. The evaluation layer (Project 5) should require a transfer retention number before an embodied agent's reputation evidence is accepted.
2. **Bandwidth's U-shaped curve is a design constraint, not a tuning detail** — BVME's ablations show both over- and under-compression hurt coordination. In a marketplace where agents operate over heterogeneous links, the compression ratio must be **negotiated per link**, not fixed globally. This is the embodied analogue of the memory-routing budget problem (Project 6) — and the two should share an allocation policy.
3. **Faults are not deletions** — TAGR-MAPPO's core insight: a degraded agent is physically present but cooperatively invalid. Most MARL fault handling either deletes the agent (unrealistic) or keeps it as a normal neighbor (misleading). Cooperative masking is the right primitive, but it requires a health signal that may itself be delayed or noisy — hence the stress tests on delayed health labels. **Health-signal latency is a first-class variable.**
4. **Structural constraints trade peak performance for transfer reliability** — SwarmACB's behavior-module policies may underperform continuous-action policies in simulation while outperforming them on hardware: structured policies transfer more reliably; they do not always score higher. The composition engine (Project 7) must therefore treat **simulation score and transfer retention as separate objectives**, not collapse them into one ranking.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
