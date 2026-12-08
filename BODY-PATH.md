# THE BODY PATH — Chosen for QUENNE

**Chosen by Muse, approved by the founder ("Yes — choose one body path for QUENNE"), Dec 9, 2026.**

## The path in one sentence

**Learn everything in the simulator first — build the body only when the lesson is proven.**
The NanoLoong road: zero-hardware reproduction first, a body under ¥15,000 only when it has earned its legs.

## Why this road, out of the whole catalog

1. **It is the founder's own philosophy, wearing robot clothes.** QUENNE already works mind-first: NORYEL MARCEL's mind is in school before its body exists; OMNIMIND graduated before it moved into the Home Dojo. A body path that begins with *zero hardware* is the same law — prepare the mind, prove the lesson, then build the body.
2. **It costs nothing to start.** NanoLoong-Bipedal publishes the full chain — mechanical drawings, schematics, PCB files, a three-layer software stack (training, sim2sim, policy export), and ready policies for both computer and robot — and the entire learning pipeline runs without buying anything. In the founder's rule: *we will just go for free.*
3. **It is honest all the way down.** The catalog's best projects share one habit — every limit written down. This road keeps that habit as law (see the Body Laws below).

## The chosen stack (one part per job, all from the catalog)

| Job | Chosen part | Why |
|---|---|---|
| Body reference | **NanoLoong-Bipedal** | Full chain open; zero-hardware reproduction; under ¥15,000 if built; 100 Hz policy / 1 kHz low-level |
| Training ground | **MuJoCo** (NanoLoong's own stack), later **Swarm2D** | Physics-faithful practice; team lessons come later on the substrate this repo's blueprint already chose |
| Safety law | **AXIS-OS principle + OOMWOO rule** | "AI proposes, code decides, the OS protects" — and safety never depends on the big computer |
| Motor foundation | **BPI-JC10** family, **SimpleFOC** for learning | The most complete open joint driver; the most widely used open FOC library |
| Small-chip road | **micro-ROS (official ESP-IDF component)** | The paved road between small chips and the robot world |
| Command reliability (later) | **FRER double-send** | Every critical command travels by two roads; zero lost messages in ~450,000 tested cycles |

## The QUENNE Body Laws (from the catalog's repeated lessons)

1. **Mind first.** No body is built for a mind that has not passed its lessons in simulation.
2. **Safety lives in its own room.** The guard is a small, separate layer that no AI output can bypass — the AI proposes, the guard decides.
3. **Never silently correct.** A rejected command is refused out loud, with the reason recorded — never quietly rewritten.
4. **Every limit written down.** What the body cannot do is stated in the open, in the same file as what it can.
5. **Learn in the game, prove it on the body.** No lesson is called real until it survives contact with physics.

## The steps

1. **Study (no hardware, no cost):** work NanoLoong's published pipeline in simulation — stand, step, recover — and record what the lessons teach.
2. **Grade the simulation honestly** against this repo's standard: report *transfer retention* (what survives the move toward reality), never sim score alone.
3. **Decide on hardware with the founder** — only after step 2, and only with the evidence on the table.
4. **Later, when one body walks:** the team lessons (Swarm2D), the double-send commands (FRER), and the fleet tower (OpenRobOps) join in that order — the same road the nine layers already walk: one slice first, then widen.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
