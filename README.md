# epic-prosthesis-skills

Custom agentic skills used for embedded systems & robotics development in the **EPIC Lab Prosthesis Team** — designed for microcontroller (ESP32, STM32, Arduino, etc.) and single-board computer (Raspberry Pi, Jetson, etc.) code in **C/C++** and **Python**, especially safety-critical human-in-the-loop and actuated systems.

## Included Skills

| Skill | Purpose | Workflow | File |
| :--- | :--- | :--- | :--- |
| **`es-architect`** | Plan new firmware, controllers, hardware interfaces, or major rewrites *before* writing code | Recon → Language & physical contracts → 1-at-a-time decisions → Blueprint & verification ramp → Confirm → Build & self-audit | [`skills/es-architect/SKILL.md`](skills/es-architect/SKILL.md) |
| **`es-review`** | Audit existing files/repos or review PRs/diffs *before* merging, flashing, or running on hardware | Read-only recon → Straight to structured audit report (verdict, findings, failure-mode matrix, bench checks) → Optional confirmed fixes | [`skills/es-review/SKILL.md`](skills/es-review/SKILL.md) |

## Shared Engineering Priorities

Both skills enforce the same three embedded engineering pillars in strict order and automatically scale depth by **blast radius** (full physical-contract and failure-mode scrutiny for actuated/human-in-the-loop code; lightweight data-integrity and timing scrutiny for non-actuated scripts):

1. **Safety & Robustness (10/10)** — Output boundary clamps, `NaN`/`Inf` guards, units & sign conventions, safe startup/disarm (`Ctrl+C`/exception), fault latching, comms watchdogs, and sensor/I/O failure handling.
2. **Predictable Runtime Efficiency (9/10)** — Protecting control and sampling hot paths from blocking I/O, heap churn, soft-float slowdowns, rollover/overflow bugs, unsafe ISR handoffs, and timing overruns.
3. **Clarity & Readability (8/10)** — Clean, manually reviewable code (units in names, centralized limits/pins, flat control flow, clear separation of I/O, control, safety, and logging) without style-linter nitpicks.

## Installation

### Antigravity (Recommended: Install as a Plugin)

Cloning this repo into your `plugins/` directory automatically loads **all** skills under `skills/` (via `plugin.json`) and lets you update everything with `git pull`:

```bash
# Project-level
git clone https://github.com/AnthonyNgCodes/epic-prosthesis-skills.git .agents/plugins/epic-prosthesis-skills

# Global
git clone https://github.com/AnthonyNgCodes/epic-prosthesis-skills.git ~/.gemini/config/plugins/epic-prosthesis-skills
```

To update later:
```bash
git -C ~/.gemini/config/plugins/epic-prosthesis-skills pull
```

### Claude Code

Clone the repo and copy or symlink the skills into your project or global `.claude/skills/` directory (or load the repo directly as a plugin via `.claude-plugin/plugin.json`):

```bash
git clone https://github.com/AnthonyNgCodes/epic-prosthesis-skills.git ~/.epic-prosthesis-skills

# Global skills (Linux / macOS)
mkdir -p ~/.claude/skills
ln -s ~/.epic-prosthesis-skills/skills/es-architect ~/.claude/skills/es-architect
ln -s ~/.epic-prosthesis-skills/skills/es-review ~/.claude/skills/es-review
```

### Codex / Cursor / `npx skills` / Other `SKILL.md`-Compatible Agents

Install via the Agent Skills CLI:
```bash
npx skills add AnthonyNgCodes/epic-prosthesis-skills
```

Or clone the repo and copy individual folders from `skills/` into your tool's skills folder (e.g., `.codex/skills/`, `.cursor/skills/`).

## Usage Examples

**Before writing new code (`es-architect`):**
> "Use `es-architect` to plan an ESP32 torque controller receiving CAN commands from a Jetson Orin Nano at 200 Hz."

> "Let's use `es-architect` before adding IMU fault detection and safe shutdown to our prosthetic ankle Python script."

**Before merging, flashing, or bench testing (`es-review`):**
> "Use `es-review` to audit `src/torque_controller.cpp` before we flash it to the ESP32 for bench testing."

> "Run `es-review` on my current `git diff` against `main` — focus on timing jitter and safe disarm."

## Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name` and `description`).
2. Keep each skill folder self-contained so it can be copied independently.
3. Add a row to the **Included Skills** table above and commit.

---

*`es-architect` was originally inspired by [CodeWithClinton/architect_skill](https://github.com/CodeWithClinton/architect_skill).*
