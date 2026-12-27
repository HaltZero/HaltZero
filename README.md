# HaltZero

Computer vision systems, applied AI tools, and interactive 3D engineering — focused on **verifiable behavior, reproducible tests, and clear engineering evidence** for job applications and graduate research.

> Quick Links: **[Springline · 回澜](https://github.com/HaltZero/huilan-dive)** · **[Smart Road Guardian · 智环卫士](https://github.com/HaltZero/street-inspection-lab)** · **[Zhisuda · 职速达](https://github.com/HaltZero/zhisuda-showcase)** · **[Campus Office Automation · 高校办公自动化系统](https://github.com/HaltZero/campus-office-automation-showcase)**

---

## Featured Projects

| Project | Domain | Key Evidence & Entry |
| --- | --- | --- |
| **[Springline · 回澜](https://github.com/HaltZero/huilan-dive)** | Interactive 3D / WebGL 2 | [Live Play](https://huilan-dive.pages.dev/) · [Source](https://github.com/HaltZero/huilan-dive/blob/main/src/geometry.js) · [Tests](https://github.com/HaltZero/huilan-dive/blob/main/docs/verification.json) · v2.8.1 verified (93 + 19 tests, 114 route replays) |
| **[Smart Road Guardian · 智环卫士](https://github.com/HaltZero/street-inspection-lab)** | Computer Vision & Field Ops | Led a 5-person team (vehicle vision, admin & worker apps) · [Synthetic sensitivity demo & tests](https://github.com/HaltZero/street-inspection-lab) |
| **[Zhisuda · 职速达](https://github.com/HaltZero/zhisuda-showcase)** | Applied AI & Desktop Workbench | [Website](https://zhisuda.zhijingplatform.top/) · [Changelog](https://zhisuda.zhijingplatform.top/changelog/) · [Stale-suggestion demo & tests](https://github.com/HaltZero/zhisuda-showcase) |
| **[Campus Office Automation · 高校办公自动化系统](https://github.com/HaltZero/campus-office-automation-showcase)** | Database & Workflow Systems | [Sanitized test cases](https://github.com/HaltZero/campus-office-automation-showcase/blob/main/docs/attachment-test-cases.md) · [SQLite idempotency demo & tests](https://github.com/HaltZero/campus-office-automation-showcase) |

---

### 1. Springline · 回澜 (`Three.js` · `WebGL 2` · `JavaScript`)

[![Springline cave diving cover](https://raw.githubusercontent.com/HaltZero/huilan-dive/main/cover.jpg)](https://huilan-dive.pages.dev/)

A first-person cave diving game with solo missions and multiplayer exploration running directly in desktop and mobile browsers.

- **Play live**: [https://huilan-dive.pages.dev/](https://huilan-dive.pages.dev/)
- **Source highlights**: unified visual/collision geometry ([`src/geometry.js`](https://github.com/HaltZero/huilan-dive/blob/main/src/geometry.js)), spatial culling ([`survey/visibility.js`](https://github.com/HaltZero/huilan-dive/blob/main/survey/visibility.js)), and room relay logic ([`network/room.js`](https://github.com/HaltZero/huilan-dive/blob/main/network/room.js)).
- **Test & replay evidence (v2.8.1)**: **93 standard tests + 19 multiplayer tests**, plus **114 simulated route replays** (38 entry/mission pairs × 3 simulation rates). See [`docs/verification.json`](https://github.com/HaltZero/huilan-dive/blob/main/docs/verification.json), [`tests/summary.mjs`](https://github.com/HaltZero/huilan-dive/blob/main/tests/summary.mjs), and [`network/tests/tags.test.mjs`](https://github.com/HaltZero/huilan-dive/blob/main/network/tests/tags.test.mjs).

---

### 2. Smart Road Guardian · 智环卫士 (`Python` · `Computer Vision` · `Systems Integration`)

Street-inspection workflow spanning vehicle-mounted vision capture, management backend/portal, and worker-side client delivery.

- **Role**: Led a **5-person team** coordinating integration across vehicle-mounted vision, management portal, and worker-side client.
- **Public artifact**: [`HaltZero/street-inspection-lab`](https://github.com/HaltZero/street-inspection-lab) — a **standalone synthetic Python example** (`inspection.py`) with bilingual analysis, exact result tables, and standard-library unit tests showing how missed visits (`None`) versus observed zeros (`0`) change full-schedule bounds and street rankings.
- *Boundary note*: All data in the public repository is synthetic only; private source code, field data, and unpublished research metrics are excluded.

---

### 3. Zhisuda · 职速达 (`Electron` · `React` · `TypeScript` · `Python`)

An AI-assisted job-search workbench focused on resume editing, side-by-side comparison, explicit save state, and manual review before adopting suggestions.

- **Public links**: [Official Website](https://zhisuda.zhijingplatform.top/) · [Changelog](https://zhisuda.zhijingplatform.top/changelog/)
- **Public showcase**: [`HaltZero/zhisuda-showcase`](https://github.com/HaltZero/zhisuda-showcase) — includes a **standalone fictional Python demo and unit tests** demonstrating atomic stale-suggestion invalidation when a user edits a resume draft before adopting or undoing AI proposals.
- *History note*: References an early external public version ([`zsrd-xto/zhisuda-desktop`](https://github.com/zsrd-xto/zhisuda-desktop)) without copying its code. No production source, user data, or installers are published here.

---

### 4. Campus Office Automation · 高校办公自动化系统 (`Vue 3` · `FastAPI` · `MySQL` / `SQLite`)

A relational database course project unifying announcements, official documents, meetings, mail, attachments, and office-supply requests.

- **Public showcase**: [`HaltZero/campus-office-automation-showcase`](https://github.com/HaltZero/campus-office-automation-showcase) — preserves sanitized attachment acceptance cases alongside a **standalone SQLite idempotent supply-claim demo and unit tests** (`BEGIN IMMEDIATE`, unique idempotency key replay/conflict handling, and conditional stock deduction).

---

## Verification Principles

- **Separate evidence from claims**: synthetic demos, simulated replays, and production behavior are always labeled distinctly.
- **Fail closed on stale state**: guard writes with revisions, explicit scopes, and idempotency keys rather than overwriting newer user edits or double-charging state.
- **Test the contract**: every standalone public example ships with zero-dependency standard-library unit tests that anyone can run in seconds.
