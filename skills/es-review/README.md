# `es-review`

Audit and review pre-existing embedded systems and robotics code **before merging, flashing, or running on hardware** — built for microcontrollers (ESP32, STM32, Arduino, etc.) and single-board computers (Raspberry Pi, Jetson, etc.) in **C/C++** and **Python**, especially safety-critical, actuated, and human-in-the-loop systems.

## When to Use

Invoke `es-review` before:
- Flashing firmware or running a control script on bench or live hardware
- Merging a PR or committing a `git diff` that touches hardware I/O, control loops, ISRs, or safety logic
- Auditing legacy scripts or modules for silent safety hazards, unit mismatches, or hot-path bottlenecks

*(For designing new code or major architectural rewrites from scratch, use [`es-architect`](../es-architect/README.md) first.)*

## How to Use

Point your agent to specific files, a module, a repository, or your current `git diff`:

> "Use `es-review` to audit `src/torque_controller.cpp` before we flash it to the ESP32 for bench testing."

> "Run `es-review` on my current `git diff` against `main` — focus on timing jitter and safe disarm."

> "Use `es-review` to check our Raspberry Pi CAN logger for crash-safe logging and hot-loop overhead."

## What to Expect (Workflow)

`es-review` is **strictly read-only** during the audit and delivers findings immediately without making you answer upfront questions:

1. **Read-Only Recon & Blast Radius** — Detects Full/Targeted Audit vs. PR/Diff mode, identifies hardware/bus context, and scales checks to **Actuated** vs. **Non-Actuated** code.
2. **Systematic Audit Pass** — Checks code with exact `file:line` evidence across three ranked priorities:
   1. **Safety & Robustness (10/10)** — Output boundary clamps, `NaN`/`Inf` leaks, safe startup/disarm (`Ctrl+C`/`SIGTERM`/exception), fault latching, comms watchdogs, sensor faults, `dt` spikes, unbounded I/O hangs, and unit/sign mismatches.
   2. **Predictable Runtime Efficiency & Embedded Traps (9/10)** — Hot-path blocking I/O or heap churn, `millis()`/`micros()` rollover, MCU `double` traps, ISR `volatile`/atomicity hazards, wall-clock `time.time()` usage, and unframed high-rate packets.
   3. **Clarity & Reviewability (8/10)** — Missing units in names, buried magic limits/pins, tangled safety/control flow, and stale hardware comments (ignoring style-linter trivia).
3. **Structured Audit Report** — Delivers:
   - **Pre-Flight Verdict:** `Do Not Run on Hardware`, `Fix High Risks Before Live Run`, `Safe for Bench Test`, or `Ready`
   - **Severity-Ranked Findings:** Blockers, High, Medium, and Low with concrete hardware risk and minimal fix
   - **Failure-Mode Coverage Matrix:** Covered / Partial / Missing status with code evidence
   - **Unverified Hardware Assumptions:** Explicitly calls out anything the code doesn't specify
   - **Bench & Fault-Injection Verification:** Concrete tests tied to the findings
4. **Optional Confirmed Fixes** — Only edits code if you explicitly ask (e.g., *"fix all Blockers and Highs"*), applying minimal, surgical changes and handing off to `es-architect` if a deeper redesign is needed.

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

Copy this `es-review/` folder into your tool's skills directory (e.g., `.agents/skills/es-review/`, `.claude/skills/es-review/`, `.codex/skills/es-review/`, or `.cursor/skills/es-review/`).

---

*Skill definition: [`SKILL.md`](SKILL.md)*
