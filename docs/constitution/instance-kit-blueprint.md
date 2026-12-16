# Instance Kit Generation Blueprint

This blueprint is the authoritative specification for designing (`/pipeline`), building (`/build`), spawning (`/new-instance`), auditing, and upgrading (`/evolve`) a hybrid **Instance Kit (`کیت مصداق`)** inside `deliverables/instance-kit/`. Every default below follows **Informed Override** (`docs/constitution/protocol.md` §1.5) and may be adapted when the user explicitly chooses a different layout or policy.

## 1. Standard Hybrid Folder Layout (`deliverables/instance-kit/`)

```text
deliverables/instance-kit/
├── .gitignore                              ← Excludes docs/secrets/, *.local.md, .env*, caches, heavy temp outputs,
│                                             and assets/binaries/* (keeping !assets/binaries/README.md & assets/manifest.json tracked)
├── README.md                               ← Instance Kit version: X.Y.Z, purpose, custom step commands, quick start
├── AGENTS.md                               ← Host entry pointer (references docs/constitution/protocol.md & docs/)
├── CLAUDE.md                               ← Byte-identical copy of AGENTS.md
├── GEMINI.md                               ← Byte-identical copy of AGENTS.md
├── .claude/commands/<custom-step>.md       ← Custom Two-Boundary step commands (direct start at Step 1)
├── .opencode/commands/<custom-step>.md     ← Byte-identical copies
├── .agents/skills/<custom-step>/SKILL.md   ← Byte-identical copies
├── docs/
│   ├── constitution/protocol.md            ← Instance Shared Core Protocol (baked-in defaults, Informed Override,
│   │                                         No-Jumping review rounds, silent local Git Source: commits, Build Journal, Clean-Room)
│   ├── commands/<custom-step>.md           ← Canonical custom step commands (valid YAML name & description)
│   ├── profile.md                          ← Baked-in conversation, document, & audience languages + inherited capabilities
│   ├── status.md                           ← Stamped by /new-instance (Instance slug, Instance Kit version, Meta-Kit path,
│   │                                         Created, Status, and Step Rail e.g. ✅ /step1 · 🔵 /step2 · ⬜ /wrap)
│   ├── instance-feedback.md                ← Structured secret-free feedback template completed by the final wrap-up step
│   └── runs/                               ← Append-only per-step analysis rounds, human gate feedback, & Build Journals
│       └── README.md                       ← Brief guide to append-only run logs and Build Journals
├── assets/
│   ├── rules.md                            ← Compiled Master Rules / Checklist from Meta-Kit's docs/living/rules.md
│   ├── tests/                              ← Optional verification specs, rubrics, behavioral scenarios, test runners
│   ├── tools/                              ← Optional helper scripts (CLI, cloud runners, formatters)
│   ├── manifest.json                       ← Optional heavy binary inventory (immutable versioned filename, SHA-256, notes)
│   └── binaries/                           ← Optional git-ignored heavy models/datasets (e.g., model-v1.0.pth + README.md)
├── input/                                  ← Clean drop folder for this Instance's concrete input(s) (with README.md)
└── deliverables/                           ← Clean-room output folder for this Instance's finished result(s) (with README.md)
```

Include only the optional `assets/` subfolders (`tests/`, `tools/`, `manifest.json`, `binaries/`) that the workflow actually uses.

## 2. Five Mandatory Instance Kit Invariants

### Invariant 1 — Direct-Start Design (Zero `/start` Inside Instances)
- Bake default conversation, document, and audience languages plus inherited operator hardware/tool capabilities directly into `deliverables/instance-kit/docs/profile.md` during `/build`.
- `/new-instance` stamps instance metadata (`Instance slug`, `Instance Kit version`, `Source Meta-Kit path`, `Created`) and initializes silent local Git automatically.
- Spawned Instances open straight at custom **Step 1** with zero setup ceremony and **no `/start` command** inside `deliverables/instance-kit/`. Individual Instances may still override languages or capabilities in `docs/profile.md` via Informed Override.

### Invariant 2 — Two-Boundary Step Rule (`قاعده دو مرز گام`) & Safe Re-Runs
- Split the Instance workflow into custom slash commands strictly along two objective boundaries:
  1. **Human Verification Gate (`دروازه راستی‌آزمایی انسانی`):** A human must inspect, listen, read, test, or make judgment calls before the next phase proceeds.
  2. **Model / Execution-Mode Switch (`تغییر مدل یا محیط اجرا`):** The step switches AI model tier, fresh-eyes review context, or execution environment (for example, local script, browser runner, or cloud GPU).
- Every custom step command must be safely re-runnable for tuning or rework: re-running a step appends the next sequentially numbered file inside `docs/runs/` (`NN-<step>-*.md`) rather than overwriting prior user feedback or Build Journals.
- Always include a final wrap-up step (for example, `/wrap`) that verifies `deliverables/` is clean-room, writes the domain Final Instance Report inside `docs/runs/`, populates secret-free `docs/instance-feedback.md`, updates `docs/status.md` (`Status: completed`), and commits with `Source: assistant`.

### Invariant 3 — 5-Host Command Collision Watchlist
Check every proposed custom Instance step name against built-in commands across all 5 host surfaces (Claude Code, Codex CLI, Codex Desktop/IDE, OpenCode, and Antigravity) — plus the active host's currently installed commands — before locking `/pipeline`. Keep custom step names lowercase kebab-case (`[a-z0-9]+(?:-[a-z0-9]+)*`) with valid YAML frontmatter (`name` matching filename and single-line `description`), omit `start` (per Invariant 1), and avoid these high-risk built-in host command names:

```text
plan, review, run, verify, design, feedback, update, clean, init, status, diff,
export, reset, resume, share, stop, tasks, undo, help, new, debug, fork, loop,
schedule, voice, model, context, compact, clear
```

Mirror every canonical `docs/commands/<step>.md` byte-identically into:
- `.claude/commands/<step>.md`
- `.opencode/commands/<step>.md`
- `.agents/skills/<step>/SKILL.md`

### Invariant 4 — Full Shared Core Protocol Inside Every Instance
Generated `deliverables/instance-kit/docs/constitution/protocol.md` must embed the full **Shared Core Protocol**:
- Verbatim preservation of first-hand user notes and chat inputs inside append-only `docs/runs/NN-user-message.md`, with automatic secret redaction into git-ignored `docs/secrets/credentials.md`.
- Numbered review rounds (`docs/runs/NN-analysis-<step>.md`) with inline `COMMENT:` / `نظر:` reconciliation and strict **No-Jumping** whenever unresolved feedback exists.
- **Informed Override** on every rule, default parameter, and checklist item (explaining risk once, logging the override in `docs/runs/` and `docs/instance-feedback.md`, and complying).
- Silent local Git (`Source: user` checkpoint before AI edits, `Source: assistant` commit after handoff; zero remote prompts unless the user explicitly asks).
- Mandatory durable Markdown **Build Journal (`گزارش زنده ساخت`)** (`docs/runs/NN-build-journal-<step>.md`) with numbered subtasks (`⬜`/`🔵`/`✅`/`⚠️`) and live obstacle/fix logging for any long or multi-step execution.
- Clean-Room `deliverables/` (final outputs only, zero internal run debates or temporary scratch clutter).

### Invariant 5 — Structured Secret-Free `docs/instance-feedback.md` Schema
Every Instance Kit includes a pristine `docs/instance-feedback.md` populated by the final wrap-up step so `/evolve` can audit completed runs reliably:

```markdown
# Instance Feedback

- Instance slug: <stamped by /new-instance>
- Instance Kit version: <stamped X.Y.Z>
- Source Meta-Kit path: <stamped relative path>
- Completed date: YYYY-MM-DD
- Verdict: succeeded | partial | failed

## 1. Uncovered Rules & Edge Cases
*(New upstream changes, domain corner cases, or rule gaps encountered during this run.)*

## 2. Step, Human-Gate & Model-Switch Friction
*(Steps that were too coarse, too granular, unclear, or awkward across model/mode switches.)*

## 3. Verification & Quality Findings
*(Checks that caught real issues, missed defects, or produced false alarms.)*

## 4. Asset, Model & Script Issues
*(Bugs, parameter drift, missing helpers, or model quality limits observed in assets/.)*

## 5. Cleanliness Guarantee
- Confirmed free of secrets, API keys, tokens, personal local paths, and raw private credentials: yes | pending
```

## 3. Spawning, Heavy Binary Assets & Sandbox Portability

- **Default Instance location:** `/new-instance [slug]` creates sibling `../instances/<slug>/` (nephew of the Meta-Kit project folder) and refuses to overwrite an existing non-empty folder. Users may override the destination path on any call or set a standing preference in `docs/living/method/conventions.md`.
- **Smart Hybrid Binary Asset Default (overridable):**
  - Copy all lightweight files (workflow shell, `assets/rules.md`, `tests/`, `tools/`, `manifest.json`) fresh into every spawned Instance so each run stays editable and isolated.
  - Give every heavy binary under `assets/binaries/` an **immutable versioned filename** (for example, `voice-v1.0.pth` rather than `voice.pth`) and record its filename, SHA-256 checksum, and notes in tracked `assets/manifest.json`.
  - When spawning on the same filesystem under the Smart Hybrid default, link each heavy binary inside `<target>/assets/binaries/<filename>` via a relative symlink resolved from `<target>/assets/binaries/` to the immutable versioned file inside Meta-Kit — under the default sibling `../instances/<slug>/` layout, `../../../../<meta-folder>/deliverables/instance-kit/assets/binaries/<name>-vX.Y.<ext>` (in general, `../../<relative-meta-path>/deliverables/instance-kit/assets/binaries/<name>-vX.Y.<ext>`) — so multiple Instances avoid disk bloat while later `/evolve` retraining (`-v1.1.<ext>`) preserves older Instances untouched.
  - Whenever the user or `docs/living/instance-kit.md` selects **Full Copy** portability (or across filesystems/OS environments where symlinks are unsuitable), copy the binary files directly instead and verify SHA-256 checksums.
- **Host-sandbox fallback:** If the active AI host restricts file writes outside the Meta-Kit repository root, `/new-instance` prints a single self-contained shell script that performs the exact copy/link, metadata stamp, and silent local `git init`, then waits for user confirmation before recording the Instance active in `docs/living/instances.md`.
