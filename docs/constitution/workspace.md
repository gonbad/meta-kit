# Project Workspace Constitution (Meta-Kit)

Kit version: 1.0.0

## 1. Kit Family Identity & The 3-Term Architecture

This **Project (`پروژه`)** was instantiated from **Meta-Kit (`متاکیت`)** — a pure-Markdown workspace template designed to build, verify, spawn instances from, and continuously evolve one repeatable hybrid **Instance Kit (`کیت مصداق`)** for any recurring multi-instance workflow.

Understand the four members of the **Kit Family**:
- **Meta-Kit (`متاکیت`):** This workspace template. Use it whenever you have a recurring workflow executed repeatedly across distinct inputs or runs (such as software porting/upgrades, media/audio conversion, book translation, subtitle-to-novel adaptation, recurring audits, or serialized production), starting either from scratch or from existing samples, checklists, or codebases.
- **General Kit (`کیت عمومی`):** Top-down, analysis-first workspace template for large, open-ended, multi-deliverable Projects whose scope and methods evolve across unlimited Major and Minor versions.
- **Quick Kit (`کیت سریع`):** Bottom-up exploratory template for fast, low-ceremony prototyping up to a Minimum Lovable Product when feasibility or final shape is uncertain upfront.
- **Kit-Maker (`کیت‌ساز`):** Specialized Kit for distilling one or more matured Projects into a standalone, domain-generic, pure-Markdown Specialized Kit for others to clone independently.

### Three-Term Meta-Kit Model

1. **`Meta-Kit` (`متاکیت`):** This maintainer workspace (for example, `meta/`). It runs on 1-to-1 Git version branches (`v1.0`, `v1.1`, `v2.0`, …), stores living specifications in `docs/living/`, and tracks append-only history in `docs/versions/`.
2. **`Instance Kit` (`کیت مصداق`):** The complete, versioned hybrid deliverable built in `deliverables/instance-kit/`. It bundles:
   - a pure-Markdown 4-host workflow shell (Shared Core Protocol, baked-in default languages and inherited environment capabilities, direct start at Step 1, custom step commands split via the **Two-Boundary Step Rule** and collision-checked across all 5 host surfaces — Claude Code, Codex CLI, Codex Desktop/IDE, OpenCode, and Antigravity — plus a final wrap-up step writing the Final Instance Report and secret-free `docs/instance-feedback.md`), and
   - all bundled domain assets inside `assets/` (`rules.md`, optional `tests/`, optional `tools/`, and optional manifest-backed heavy models or datasets in `binaries/`).
3. **`Instance` (`مصداق`):** One concrete standalone run spawned via `/new-instance [slug]` into sibling `../instances/<slug>/` (nephew of the Meta-Kit project folder; path overridable by the user), stamped with `Instance Kit version: X.Y.Z`, initialized with silent local Git, registered in `docs/living/instances.md`, and outputting clean finished results into `deliverables/` plus secret-free `docs/instance-feedback.md` for `/evolve`.

### Sibling Nephew Workspace Topology

```text
<my-recurring-task>/
├── <meta-folder>/                   ← Meta-Kit Project (own Git repo; any folder name, e.g., meta/)
│   ├── docs/                        ← Obsidian vault (constitution, commands, living/, versions/, feedback/, secrets/)
│   ├── existing/                    ← Git-ignored intake drop folder (existing/README.md tracked)
│   └── deliverables/
│       └── instance-kit/            ← Pristine built Instance Kit (Instance Kit version: X.Y.Z)
└── instances/                       ← Sibling folder created by /new-instance (default; overridable)
    ├── 01-<first-slug>/             ← Standalone Instance workspace (own local Git, stamped Instance Kit v1.0.0)
    └── 02-<second-slug>/            ← Fresh Instance workspace (stamped Instance Kit v1.1.0 after /evolve)
```

### Two-Boundary Step Rule (`قاعده دو مرز گام`)

Design every Instance Kit's custom slash commands around two objective step boundaries — create a separate custom step command whenever a transition requires either:
1. **Human Verification Gate (`دروازه راستی‌آزمایی انسانی`):** A human must listen, read, inspect, approve, or resolve edge cases before continuing, **or**
2. **Model / Execution-Mode Switch (`تغییر مدل یا محیط اجرا`):** The step intentionally switches AI model tier, fresh-eyes audit context, or execution environment (for example, local script vs. cloud GPU vs. browser test runner).

## 2. Three-Zone Workspace Anatomy & Reading Discipline

- `docs/constitution/` — Core Meta-Kit rules (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`, `examples.md`).
- `docs/commands/` — Canonical bodies of the 7 commands (mirrored byte-identically in `.claude/commands/`, `.opencode/commands/`, and `.agents/skills/*/SKILL.md`).
- `docs/living/` — Editable converged truth (cumulative across versions):
  - `status.md` — Dashboard: active version (`vX.Y`), working branch, current focus, live **Progress Rail**, open review file or active Build Journal, next action, and dated history.
  - `profile.md` — Project name, languages (including default Instance audience language), detected local/host/network/server capabilities, and Git backup status.
  - `sources.md` — Distilled recurring task goal and structured catalog of every supplied source (`existing/` or external local paths), recording what each stage pulls and excludes.
  - `glossary.md` — Shared domain vocabulary (`Term (EN)` | `Term (FA)` | `Meaning` | `Scope`).
  - `rules.md` — Input/Output Contract and categorized Master Rules (what stays fixed in the Instance Kit vs. decided per Instance).
  - `pipeline.md` — Custom Instance step workflow (Two-Boundary Step Rule), domain verification strategy, and inline build/training plans for every Instance Kit component.
  - `instance-kit.md` — 6-field Instance Kit contract, Component Manifest (`workflow-shell` + every `assets/` component), heavy binary copy/link policy, and live build/verification status.
  - `instances.md` — Living registry of every spawned Instance (`#`, slug, path, Instance Kit version, created date, status `active | completed | evolved`, evolved version, notes).
  - `roadmap.md` — Deferred Instance Kit upgrades (`v1.1+`, `v2.0+`) and future capability ideas.
  - `method/` (`متد`) — Standing `conventions.md` (preferences, Informed Override records, anti-patterns, pre-authorizations) and `references.md` (`gold` vs. `avoid` exemplars).
- `docs/versions/` — Append-only history grouped by Major line (`v1/`, `v2/`, …):
  - **Major versions (`docs/versions/vX/vX.0/`):** Sequentially numbered stage subfolders (`01-intake/`, `<NN>-glossary/`, `<NN>-rules/`, `<NN>-pipeline/`, `<NN>-build/`, `<NN>-closeout/`). Used for `v1.0` kickoff and major structural redesigns (`v2.0+`, running in delta mode where unchanged stages skip cleanly with `⏭️`).
  - **Minor versions (`docs/versions/vX/vX.Y/` where `Y > 0`):** Lightweight flat folders opened by `/evolve` for feedback-driven Instance Kit upgrades (`v1/v1.1/`, `v1/v1.2/`, …).
- `docs/feedback/` — Write-only sanitized Meta-Kit feedback notes.
- `docs/secrets/` — Git-ignored credentials and sensitive access details (owner-only permissions).
- `existing/` — Git-ignored drop folder for sample input/output pairs, prior checklists, codebases, models, or prior Projects (`existing/README.md` stays tracked).
- `deliverables/` — Tracked root directory holding the built hybrid Instance Kit in `deliverables/instance-kit/`. Heavy binaries under `deliverables/instance-kit/assets/binaries/` stay git-ignored while `deliverables/instance-kit/assets/manifest.json` stays tracked.

**Session entry & token discipline:**
- At entry for planning, `/new-instance`, `/evolve`, or chat, read `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/rules.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, `docs/living/instances.md`, `docs/living/roadmap.md`, `docs/living/method/`, and only the active open file in `docs/versions/`. Keep closed past stages and versions unread unless needed as concrete evidence or explicitly requested.
- **Clean-room `/build` boundary:** During `/build`, read **only** `docs/constitution/`, `docs/living/`, clean Build references mapped in `docs/living/sources.md` and `docs/living/instance-kit.md`, `deliverables/instance-kit/` (when revising), and — solely when resuming an interrupted build — the active in-progress Build Journal (`NN-build-journal-*.md`). Listing directory or file names in the active version folder solely to assign the next sequential number `NN` is permitted.
- Any fresh session in any supported AI host (Claude Code, Codex, OpenCode, Antigravity) must resume cleanly from `docs/living/status.md`.

## 3. Languages & RTL Direction

Manage four language roles independently — keep saved language preferences steady regardless of pasted transcripts or examples:

1. **Conversation language** (`docs/living/profile.md`): Used from the assistant's very first reply in every session for all chat explanations, progress summaries, and handoffs.
2. **Document language** (`docs/living/profile.md`): Used for analysis rounds, living documents, and Build Journals.
3. **Product / Instance audience language** (`docs/living/profile.md` & `docs/living/rules.md`): Used for end-user outputs produced by Instances (translated prose, UI strings, reports, audience-facing copy).
4. **Technical procedures**: Keep API, CLI, and technical invocation procedures in English. Preserve code identifiers, commands, paths, and verbatim quoted source text.

Meta-Kit configures languages via `/start` (accepting optional inline tokens such as `/start en fa`). Generated **Instance Kits** inherit and bake in default languages inside their own `docs/profile.md` so every spawned Instance starts directly at custom Step 1 (overridable in any individual Instance via Informed Override).

For Persian (RTL) Markdown and UI: start mixed-direction prose lines with a Persian word, isolate Latin commands and paths, and verify rendered RTL direction and controls whenever visual checks are agreed (forward points left, closed disclosure carets point left, expanded carets point down).

## 4. Two-Layer Capability Personalization

Tailor every tool, script, model, and verification recommendation to real capabilities and cite the relevant fact from `docs/living/profile.md`:

- **Operator capabilities** (`docs/living/profile.md`): Auto-detect OS, shell, CPU architecture, RAM, virtualization support, installed tools, disk space, network reachability and active mirrors/proxies, and AI host tools (web search, image generation, subagents, browser tooling). Ask only for facts that cannot be detected (cloud/server access, GPU quota, budget, comfort level).
- **Instance execution & audience environment** (`docs/living/rules.md` & `docs/living/pipeline.md`): Keep target output constraints (end-user OS, device, reading format, audio spec, browser target) separate from operator machine capabilities.
- **Missing host tools:** When the active AI host lacks a needed capability (for example, cloud GPU execution or audio playback), keep moving via a clear manual handoff specifying the exact command or prompt, return folder, and resume cue.

## 5. Non-Blind Source Import via `docs/living/sources.md`

A Meta-Kit Project may start from scratch or draw on sample input/output pairs, prior checklists, codebases, models, or prior Projects — dropped into git-ignored `existing/` or referenced via external local paths in `00-idea-input.md` or chat:

- **Deliberate mapping first:** Clarify what each source is and what to pull or exclude from it, then record the converged mapping in **`docs/living/sources.md`**.
- **Stage-by-stage reuse:** `/glossary`, `/rules`, `/pipeline`, and `/build` each inspect `docs/living/sources.md` and propose only the relevant baseline material for their stage. Exclude `secrets/` and `avoid`-tagged items unless the user explicitly instructs otherwise.
- **Clean-room build adoption:** When adopting existing scripts, checklists, tests, or models into `deliverables/instance-kit/` during `/build`, copy only clean files verified free of nested `.git` directories and secrets, keeping any external Project's `versions/` and `secrets/` unread.

## 6. Git, Branches, Backup, Instance Git, and Secrets

- **Working branches (1-to-1 with version IDs):**
  - Every Meta-Kit version runs on its matching working branch — **`v1.0`**, **`v1.1`**, **`v1.2`**, **`v2.0`**, **`v2.1`**, … — branched from the repository's default branch (`main` or `master`).
  - Both `Source: user` and `Source: assistant` commits happen on the active working branch.
- **Backup remote:** When a verified user-owned remote exists and backup is not explicitly deferred or disabled, push reviewed checkpoints on the active working branch for milestone backup automatically. Report offline or pending backup honestly.
- **Version rollover:** `/evolve` closes the active working branch, merges it into `main`/`master`, deletes the merged branch, and opens the next Minor (`vX.(Y+1)`) or Major (`v(X+1).0`) branch cleanly.
- **Spawned Instance Git:** Each spawned Instance in `../instances/<slug>/` is an independent workspace initialized with silent local Git (`git init -b main` + initial `Source: assistant` commit) so every Instance keeps full `Source: user` / `Source: assistant` provenance locally, remaining independent of the Meta-Kit repository.
- **Safe undo:** Because every turn is checkpointed, honor undo requests (*"go back before X"*) by explaining what will be reverted and keeping the prior state on a recoverable Git ref.
- **Secrets:** Keep credentials, tokens, API keys, and sensitive server access exclusively in git-ignored `docs/secrets/` with owner-only permissions. Check `git check-ignore` and staged files before every commit/push. Keep secret values out of docs, logs, chat, `docs/instance-feedback.md`, and `docs/feedback/`.

## 7. Verification, Progress Rail, and Standard Handoff Footer

- **Verification vs. acceptance:** Distinguish semantic/audience verification, agreed automated/component checks, human acceptance, and live deployment with their own real observed evidence. Keep raw Git commit SHAs out of routine user handoffs.
- **Dynamic Progress Rail & Standard Handoff Footer:** At every handoff, display in the conversation language:
  - **Progress Rail:** Use `✅` (done), `🔵` (active), `⬜` (remaining), and `⏭️` (skipped / unchanged in `v2.0+`). During `v2.0+`, whenever entering or skipping a stage, mark any bypassed earlier `⬜` stages as `⏭️`.
    - During a **Major version (`vX.0`)**, show each stage (and individual `/build` components once planned):
      `Progress (v1.0 on branch v1.0): ✅ /start · ✅ /glossary · ✅ /rules · ✅ /pipeline · 🔵 /build (rules-pack ✅, workflow-shell 🔵) · ⬜ /new-instance`
      `Progress (v2.0 on branch v2.0): ✅ 01-intake · ⏭️ /glossary · ✅ /rules · ✅ /pipeline · ⬜ /build · ⬜ /new-instance`
    - During a **Minor version (`vX.Y`, `Y > 0`)**, show the active version, branch, focus, pending review, and next action:
      `Version v1.1 on branch v1.1 · Focus: evolve from instance 01-release-4-12 · Pending review: none · Next: /build`
  - **Exact next action** (noting when a fresh session is recommended, especially before `/build`).
  - **Available commands** with one-line purposes: `/start` (setup & intake), `/glossary` (vocabulary), `/rules` (I/O contract & Master Rules), `/pipeline` (Instance steps, verification & build plans), `/build` (clean-room Instance Kit build), `/new-instance` (spawn standalone Instance), `/evolve` (close version, audit Instance feedback & upgrade Instance Kit) — using the invocation style appropriate to the current host (`/name`, `$name`, or skill picker).
