# Meta-Kit

> **Status: deprecated** — Superseded by **[Kit](https://github.com/gonbad/kit)** (guided full workspace) and **[Light Kit](https://github.com/gonbad/light-kit)** (minimal workspace). This repository is preserved for existing projects and reference.

Kit version: 1.0.0

**Meta-Kit** (`متاکیت`) is a pure-Markdown, 7-command workspace template for designing, building, verifying, spawning instances from, and continuously evolving one repeatable hybrid **Instance Kit (`کیت مصداق`)** for any recurring multi-instance workflow — whether starting from scratch or from existing sample input/output pairs, checklists, or codebases.

## How the 3-term system works

1. **Meta-Kit (`متاکیت`):** This workspace template, used in your maintainer workspace (for example, `meta/`) to design, verify, and upgrade your workflow over version branches (`v1.0`, `v1.1`, `v2.0`, …).
2. **Instance Kit (`کیت مصداق`):** The complete, versioned hybrid deliverable built inside `deliverables/instance-kit/`. It bundles a pure-Markdown 4-host workflow shell (custom step commands split via the **Two-Boundary Step Rule**, baked-in default languages and environment profile, and direct start at Step 1) together with all domain assets (`assets/rules.md`, verification specs or test runners, helper scripts, and optional manifest-backed models).
3. **Instance (`مصداق`):** One concrete standalone run spawned via `/new-instance [slug]` into sibling `../instances/<slug>/` (default, overridable), stamped with `Instance Kit version: X.Y.Z`, initialized with silent local Git, registered in `docs/living/instances.md`, and writing clean outputs to `deliverables/` plus secret-free `docs/instance-feedback.md` for `/evolve`.

## Quick start

1. Create a repository from this template (or extract it into a fresh folder, e.g., `my-workflow/meta/`).
2. Open the folder in your AI host (Claude Code, Codex, OpenCode, or Antigravity) and open `docs/` as a vault in Obsidian.
3. Run `/start` (optionally with inline languages such as `/start en fa`; in Codex CLI use `$start`, or pick the `start` skill on desktop hosts) to configure languages, environment capabilities, Git backup, and intake.
4. Provide your recurring task goal and any sample input/output pairs, checklists, or references in `existing/` or `docs/versions/v1/v1.0/01-intake/00-idea-input.md`, then follow the commands below.

## Kit Family

Choose the template that fits your task:

- **[Meta-Kit](https://github.com/gonbad/meta-kit)** *(this template)* — Build, verify, spawn instances from, and evolve one repeatable hybrid **Instance Kit** for recurring multi-instance workflows (software porting, audio/media conversion, book translation, subtitle-to-novel adaptation, recurring audits, serialized production).
- **[General Kit](https://github.com/gonbad/general-kit)** — Top-down, analysis-first workspace for large, open-ended, multi-deliverable Projects with evolving methods across unlimited versions.
- **[Quick Kit](https://github.com/gonbad/quick-kit)** *(planned / coming soon)* — Ultra-minimal bottom-up workspace for exploratory first-time prototyping up to a Minimum Lovable Product.
- **[Kit-Maker](https://github.com/gonbad/kit-maker)** *(planned / coming soon)* — Specialized Kit for distilling one or more matured Projects into a standalone, shareable pure-Markdown Specialized Kit.

## Commands

- **`/start`** — Configure languages (with optional inline arguments like `/start en fa`), environment capabilities, Git backup, and `v1.0` branch, then complete intake into `docs/living/sources.md`.
- **`/glossary`** — Extract, align, and converge shared domain vocabulary into `docs/living/glossary.md`.
- **`/rules`** — Converge the Input/Output Contract and categorized Master Rules into `docs/living/rules.md`.
- **`/pipeline`** — Design custom cross-host collision-free Instance step commands (checked across all 5 host surfaces via the Two-Boundary Step Rule), verification strategy, and inline component build plans in `docs/living/pipeline.md` and `docs/living/instance-kit.md`.
- **`/build`** — Build or revise `deliverables/instance-kit/` (hybrid assets + pure-Markdown workflow shell) from a clean-room session with a durable Markdown Build Journal, semantic fresh-eyes audit, and agreed verification checks.
- **`/new-instance`** — Spawn a clean standalone Instance workspace into sibling `../instances/<slug>/` (default, overridable), stamp `Instance Kit version`, initialize silent local Git, and register it in `docs/living/instances.md`.
- **`/evolve`** — Close the active Meta-Kit version, audit completed instances' `docs/instance-feedback.md` and Build Journals across all 4 Instance Kit layers (workflow, rules, verification, assets), converge improvements into `docs/living/`, and prepare the next clean-room `/build`.

See the [Project vault overview](docs/README.md), the [Shared Core Protocol](docs/constitution/protocol.md), and the [Instance Kit Blueprint](docs/constitution/instance-kit-blueprint.md).
