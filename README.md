<div align="center">

# KARTHIK SUBRAMANI

### `GAMEPLAY SYSTEMS` • `GAME AI` • `RUNTIME TELEMETRY & TOOLING` • `GAME ECONOMY`

📍 Mumbai, India | 🎯 Open to Relocation in Tokyo, Japan

**M.Sc. Engineering and Computer Science** — GISMA University of Applied Sciences, Germany

*Developing player-responsive gameplay systems, Dynamic Difficulty Adjustment (DDA) frameworks, runtime memory diagnostics, and mathematically balanced game economies.*

</div>

---

### 🔒 Portfolio & IP Transparency Note

To respect intellectual property and third-party engine/game licensing, proprietary game binaries and restricted assets are withheld from public repositories. Every project below links directly to its architectural documentation, telemetry logic, and iterative build history. Full walkthroughs, code reviews, and live telemetry demonstrations are available upon request during technical interviews.

---

## ⚡ Engineering Arsenal

| Domain | Technologies, APIs & Tooling |
| :--- | :--- |
| **Core Programming** | `C++` • `Python` |
| **Runtime & Memory Diagnostics** | `Win32 API` • `pymem` • `Cheat Engine` • `NFSVLTEd` • Process Attachment, DLL Integration & Pointer-Chain Analysis |
| **Game Engines & Frameworks** | `Unreal Engine 5 (5.8.4)` • `Blueprints` • State-Machine, Progression & Economy Architecture |
| **AI & Local Backend Tooling** | `Ollama` (`Phi-3` / `Mistral`) • `FastAPI` • Local LLM Inference & Session Persistence |
| **QA & Telemetry Workflow** | `Git` • `GitHub` • Crash/Regression Reproduction, Telemetry Logging & Iterative Build Archiving |

---

## 🚀 Featured Systems & Engineering Projects

<table>
<tr>
<td width="50%" valign="top">

### 🏎️ [PRIMUS (v0.2.7)](https://github.com)

**Player-Responsive Intelligence Managing User Scenarios**

An experimental, low-level runtime telemetry and Dynamic Difficulty Adjustment (DDA) framework developed across **26 iterative builds** for closed-source racing game architectures.

- **Closed-Source Runtime Memory Mapping:** Investigated static/dynamic pointer chains and implemented Win32 process attachment to extract live player velocity and race-state telemetry without source access.
- **Real-Time Behavioural Modelling:** Maintains a rolling history window of player velocity and acceleration deltas to compute a bounded player-aggression score (`0–10`).
- **Rule-Based DDA Evaluation Engine:** Converts behavioural aggression telemetry into a bounded difficulty scale (`0–20`) with controlled variance and live terminal monitoring.
- **Cross-Engine Exploration:** Investigated runtime telemetry and experimental DLL/memory-write pathways across **EAGL** (*Need for Speed: Most Wanted 2005*), **Re-Volt Engine** (*Re-Volt*), and **Juice Games Engine** (*Juiced 2: Hot Import Nights*).

`C++` `Python` `Win32 API` `pymem` `Cheat Engine` `Game AI` `DDA`

</td>
<td width="50%" valign="top">

### 🥛 [A Glass of Water](https://github.com)

**Systems-Driven Psychological Horror (Unreal Engine 5.8.4)**

A solo first-person psychological horror project architected around interdependent survival telemetry, procedural spatial escalation, and diegetic tension loops.

- **Verified Playable Baseline:** Built on **UE 5.8.4** (First-Person Survival Horror template) with confirmed player locomotion, camera rigging, and interior level blockout (*Modern House Pack Vol. 1* staged).
- **Three-Variable Survival State-Machine (Architected):** Interdependent *Thirst*, *Awareness*, and *Sleepiness* telemetry loops driving movement responsiveness, sensory distortion shaders, and threat spawn thresholds.
- **Algorithmic Consumable Modifiers:** Multi-tiered state overrides including delayed debuffs, placebo/crash fatigue loops, and late-game ceiling expansions.
- **Procedural & Companion AI Design:** Dynamic night-cycle corridor topology lengthening and post-Day 14 spatial-radius safe-zone projection.

`Unreal Engine 5` `Blueprints` `Systems Design` `State Machines` `Game AI`

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 📖 [Project Resurrections](https://github.com)

**Turn-Based RPG Systems Bible & Economy Architecture**

A multi-volume Game Design Document (GDD) and systems engineering bible deconstructing monster-taming and turn-based RPG frameworks into quantitative, testable mathematical models.

- **Anti-Inflation Economy Architecture:** Balances currency faucets (battle payouts, world scavenging) against deliberate progression sinks (healing consumables, capture hardware, stat-training facilities).
- **Combat Math & Progression Curves:** Models turn-order priority queues, damage formulas, type-effectiveness multipliers, logarithmic XP curves, and soft spatial gating.
- **Hidden vs. Visible Mechanics:** Separates clean frontend UI indicators from backend deterministic/pseudo-random formulas (effort values, critical thresholds).
- **Tiered AI Decision-Tree Heuristics:** Scales opponent logic from predictable encounters to adaptive tactical trainers evaluating party weaknesses and resource conservation.

`Game Design` `Economy Design` `Combat Math` `Level Scaling` `AI Heuristics`

</td>
<td width="50%" valign="top">

### 🔧 [Chazz](https://github.com)

**Local AI Gaming & Technical Diagnostics Companion**

A locally hosted conversational assistant built for offline gameplay support and domain-specific engineering diagnostics (including ECU tuning, drivetrain diagnostics, and gear-ratio logic) without cloud dependencies.

- **Backend & Local Inference:** Powered by a **FastAPI** server integrated with local **Ollama** models (`Phi-3` default / `Mistral` configurable via environment variables).
- **Atomic Session Persistence:** Implements UUID-keyed browser local storage backed by atomic per-session JSON file persistence (`CHAZZ_DATA_DIR`) to prevent data corruption.
- **Interactive Workflow Controls:** Supports message editing, response regeneration, conversation clearing, `/api/health` diagnostics, and graceful offline error handling.

`Python` `FastAPI` `Ollama` `Mistral` `Phi-3` `Local AI`

</td>
</tr>
</table>

---

## 🏗️ System Architecture Snapshots

#### 1. PRIMUS — Closed-Source Runtime Telemetry & DDA Pipeline

```text
[Target Racing Process] ──▶ [Win32 Process Attachment] ──▶ [Pointer-Chain Telemetry Read]
                                                                       │
[Live Terminal Monitor] ◀── [DDA Scale Evaluator (0–20)] ◀── [Rolling Velocity & Aggression (0–10)]


🎮 Official Game Testing Experience

Invited Closed-Beta Testing | 2019–2025
Participated in officially invited closed-beta programmes across major AAA mobile, racing, and shooter franchises:
• Titles Tested: Call of Duty: Mobile, Call of Duty: Warzone Mobile, F1 23, F1 24, Battlefield 6, skate.
• QA & Telemetry Workflow:
	• Observed build stability, frame-pacing anomalies, and runtime crashes across pre-release builds.
	• Identified unexpected gameplay edge cases, physics/collision issues, and progression blockers.
	• Documented structured reproduction steps, exact occurrence conditions, and triggering actions.
	• Submitted tracked diagnostic feedback using assigned beta-tester identification codes.

💼 Professional Experience

5CA — Game Support Agent (Ubisoft Project)
May 2026 – August 2026 | Direct Contract | Remote
• Provided player-facing technical troubleshooting, account/platform diagnostics, and live-service issue escalation for Ubisoft titles.
• Documented recurring player-reported bugs, connectivity patterns, and reproduction details to support live operations and QA workflows.

🎓 Education

M.Sc. Engineering and Computer Science
GISMA University of Applied Sciences, Germany
October 2023 – October 2025
Bachelor of Commerce
University of Mumbai, India
2019 – May 2022

🔭 Areas of Interest

• Game AI and intelligent NPC / opponent decision-making.
• Dynamic Difficulty Adjustment (DDA) and player behaviour modelling.
• Adaptive gameplay systems and survival/tension state machines.
• Runtime telemetry, memory diagnostics, and game-process interaction.
• Game economy faucets/sinks, combat math, and progression scaling.
• Racing-game AI, vehicle telemetry, and physics/simulation systems.

📫 Connect

📧 Email: karthiksubramani725@gmail.com • 🐙 GitHub Repositories: github.com
Target Roles: New-Graduate / Junior Gameplay Systems Programmer • Engine & Tools Programmer • Game AI / Technical Systems Designer (Japan)
</div>
```
