# `es-architect`

Design and plan embedded systems and robotics code **before writing code** — built for microcontrollers (ESP32, STM32, Arduino, etc.) and single-board computers (Raspberry Pi, Jetson, etc.) in **C/C++** and **Python**, especially safety-critical, actuated, and human-in-the-loop systems.

## When to Use

Invoke `es-architect` before implementing:
- New motor/actuator controllers, firmware modules, or hardware interfaces
- Sensor-fusion, comms (CAN, UART, SPI, I2C, USB), or state-machine logic
- Safety layers (watchdogs, fault latching, safe startup/disarm)
- Major rewrites or refactors of existing hardware code

*(For auditing code that already exists or reviewing a `git diff` / PR, use [`es-review`](../es-review/README.md) instead.)*

## How to Use

Ask your agent to use `es-architect` and describe what you want to build, your target hardware, and any relevant files or specs:

> "Use `es-architect` to plan an ESP32 torque controller receiving CAN commands from a Jetson Orin Nano at 200 Hz."

> "Let's use `es-architect` before adding IMU fault detection and safe shutdown to our prosthetic ankle Python script."

> "Use `es-architect` to design a non-actuated 500 Hz IMU + load-cell data logger on Raspberry Pi."

## What to Expect (Workflow)

`es-architect` guides a focused engineering session rather than an interrogation, automatically scaling rigor to the task's **blast radius** (full physical-contract and failure-mode scrutiny for actuated/human-in-the-loop code; lightweight data-integrity and timing scrutiny for non-actuated scripts):

1. **Hardware & Code Recon** — Silently reads your repo, configs, pinouts, and protocols first so it won't ask questions already answered in code.
2. **Align on Language & Physical Contracts** — Confirms 2–5 key terms, units, sign conventions, coordinate frames, and operating limits before designing.
3. **One-at-a-Time Decisions & Failure Modes** — Walks through only the open decisions that affect safety, state transitions, failure handling, or loop timing, proposing a concrete recommendation each time.
4. **Implementation Blueprint & Verification Ramp** — Once settled (`Blueprint ready.`), presents a concise blueprint with a **Failure modes → Safe behavior** table and a staged **Verification ramp** (offline → unloaded bench → fault injection → live), then waits for your explicit confirmation.
5. **Implementation & Pre-Handoff Self-Audit** — Writes code after confirmation, enforcing three priorities in strict order:
   1. **Safety & Robustness (10/10)** — Output boundary clamps, `NaN`/`Inf` guards, safe startup/disarm (`Ctrl+C`/exception), fault latching, comms watchdogs, bounded I/O timeouts.
   2. **Predictable Runtime Efficiency (9/10)** — Zero hot-path heap churn or blocking I/O, monotonic clocks, rollover-safe timing, MCU-appropriate float precision, safe ISR handoffs.
   3. **Clarity & Readability (8/10)** — Units in names, centralized limits/pins, flat control flow, clear separation of I/O, control, safety, and logging.

## Installation

### Antigravity / `agy` (Plugin — Recommended)

Install the parent repository as a plugin so all skills load automatically:

```bash
# Global (from a local clone)
agy plugin install /path/to/epic-prosthesis-skills

# Or clone directly into global plugins
git clone https://github.com/AnthonyNgCodes/epic-prosthesis-skills.git ~/.gemini/config/plugins/epic-prosthesis-skills
```

### Standalone (Any `SKILL.md`-Compatible Agent)

Copy this `es-architect/` folder into your tool's skills directory (e.g., `.agents/skills/es-architect/`, `.claude/skills/es-architect/`, `.codex/skills/es-architect/`, or `.cursor/skills/es-architect/`).

## Credits

Heavily inspired by [CodeWithClinton/architect_skill](https://github.com/CodeWithClinton/architect_skill).

---

*Skill definition: [`SKILL.md`](SKILL.md)*
