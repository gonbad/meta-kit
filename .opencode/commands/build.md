---
name: build
description: Build or revise deliverables/instance-kit/ (assets and workflow shell) from a clean-room session with a durable Build Journal, fresh-eyes audit, and agreed checks.
---

# /build

Build or revise the complete hybrid **Instance Kit (`کیت مصداق`)** inside `deliverables/instance-kit/`. Accepts an optional component name from `docs/living/instance-kit.md` (for example, `/build rules-pack`, `/build voice-model`, `/build test-runner`, or `/build workflow-shell`); when omitted, builds all remaining unverified components in manifest order.

**Recommended:** Run `/build` in a **fresh chat session** so internal planning debates stay completely outside `deliverables/instance-kit/`.

## 1. Strict Clean-Room Reading Boundary (Active Build Journal Exception)

1. Read **ONLY** the following files:
   - `docs/constitution/` (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`, `examples.md`)
   - `docs/living/` (`profile.md`, `status.md`, `sources.md`, `glossary.md`, `rules.md`, `pipeline.md`, `instance-kit.md`, `method/`)
   - **Clean Build references ONLY:** sample outputs, scripts, tests, checklists, or asset paths explicitly mapped to `/build` in `docs/living/sources.md` and `docs/living/instance-kit.md` (verified free of nested `.git` directories and secrets).
   - **Target deliverable when revising:** existing files inside `deliverables/instance-kit/`. If any unreconciled inline `COMMENT:` / `نظر:` markers remain inside `deliverables/instance-kit/`, pause `/build` and reconcile them through normal review rounds into `docs/living/` first (`docs/constitution/protocol.md` §3.4); strip only already-reconciled comment markers during the clean-room rebuild.
   - **Active Build Journal resume exception:** If resuming an interrupted multi-step build, read **ONLY** the active in-progress Build Journal (`NN-build-journal-*.md`) recorded in `docs/living/status.md` to continue from the last completed subtask without duplicating work.
2. **STRICT PROHIBITION:** Do **NOT** read closed planning rounds, intake debates, or prior version history inside `docs/versions/` (nor any external Project's `versions/` or `secrets/`). Listing directory or file names inside the active version folder solely to compute the next sequential number `NN` is permitted.

## 2. Select target component(s) and validate contract

3. Confirm `docs/living/instance-kit.md` has a complete converged 6-field contract and Component Manifest (and matching inline build plans in `docs/living/pipeline.md`). If not yet converged, pause and invite the user to run `/pipeline` first.
4. Select target component(s):
   - If a `<component>` argument was supplied, match it against the Component Manifest in `docs/living/instance-kit.md`.
   - If omitted, select all components whose `Status` is not `verified` (`planned` or `built`) in manifest order (building domain `assets/` components before `workflow-shell` so the shell references verified asset paths accurately). If every component is already `verified`, report that and ask which component to revise (`/build <component>`).
   - If any undefaultable external fact or asset is missing (for example, raw training recordings, private credentials, or cloud GPU login), complete all unblocked components using clearly marked placeholders and list every missing item under **Waiting for you** in the build report.

## 3. Create or resume the Durable Markdown Build Journal (`گزارش زنده ساخت`)

5. Determine the active build folder from `Active phase` (`vX.Y`) in `docs/living/status.md` (listing directory/file names only to compute `NN`):
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-build/`**.
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
6. Before executing any non-trivial asset build, model training, test/script authoring, or Instance Kit assembly, create the next sequentially numbered **`NN-build-journal-<component>.md`** (or `NN-build-journal-instance-kit.md` when building all components together) — or resume the active in-progress Build Journal recorded in `docs/living/status.md`:
   - Break work into concrete numbered subtasks (`⬜` pending · `🔵` in progress · `✅` done · `⚠️` blocked/retried).
   - Update `docs/living/status.md` immediately so `Current focus:` and `Active input:` point to the live Build Journal and current subtask.
   - As each subtask runs, append real-time entries on disk recording every runtime error, environment quirk, root cause, workaround or fix, observed verification output, and mid-build decision before moving on.

## 4. Build cleanly into `deliverables/instance-kit/`

7. Construct or update target components strictly inside **`deliverables/instance-kit/`** following `docs/constitution/protocol.md` §3 (Clean-Room Deliverable Rule) and `docs/constitution/instance-kit-blueprint.md`:
   - **Domain `assets/` components:**
     - Compile `docs/living/rules.md` into clean, audience-ready `deliverables/instance-kit/assets/rules.md` (zero planning debate or rejected-alternative leakage).
     - Build, train, or adopt configured `assets/tests/`, `assets/tools/`, and `assets/binaries/` per the inline build plans in `docs/living/pipeline.md`.
     - For any heavy binary under `assets/binaries/`, save it under an **immutable versioned filename** (for example, `<name>-v1.0.<ext>`), keep `assets/binaries/README.md` clear, and write/update tracked `deliverables/instance-kit/assets/manifest.json` with exact filename, SHA-256 checksum, size, and notes.
   - **Pure-Markdown 4-Host `workflow-shell`:**
     - Generate `.gitignore`, `README.md` (stamped with `Instance Kit version: X.Y.Z` matching `docs/living/instance-kit.md`), byte-identical `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md`, `docs/constitution/protocol.md` (embedding the full Instance Shared Core Protocol), baked-in `docs/profile.md`, pristine `docs/status.md` and `docs/instance-feedback.md` (matching the 5-section secret-free schema in `docs/constitution/instance-kit-blueprint.md`), `docs/runs/README.md`, `input/README.md`, and `deliverables/README.md`.
     - Write every custom Two-Boundary step command in canonical `docs/commands/<step>.md` (valid `name`/`description` YAML frontmatter, safe re-runs appending to `docs/runs/`, final wrap-up step writing Final Instance Report + `docs/instance-feedback.md`, **zero `/start` command**) and mirror each file **byte-identically** into `.claude/commands/<step>.md`, `.opencode/commands/<step>.md`, and `.agents/skills/<step>/SKILL.md`.
   - **Version stamp sync on asset-only rebuilds:** Whenever `Instance Kit Version:` in `docs/living/instance-kit.md` is newer than the `Instance Kit version:` line in `deliverables/instance-kit/README.md`, update `deliverables/instance-kit/README.md` to match `X.Y.Z` even if `workflow-shell` was not otherwise modified.
   - **Clean-room hygiene:** Verify zero nested `.git` directories, zero secrets or personal home paths, and zero internal Meta-Kit debate/negation leakage inside `deliverables/instance-kit/`.

## 5. Semantic verification first; agreed checks only

8. **Step A — Mandatory Isolated Fresh-Eyes Clean-Room Semantic Audit:**
   - On AI hosts supporting subagents, launch a **read-only fresh subagent** given **ONLY** `deliverables/instance-kit/`, `docs/living/instance-kit.md`, and `docs/constitution/instance-kit-blueprint.md` (zero Meta-Kit planning history) asking it to audit and flag:
     1. Any Meta-Kit planning history, internal jargon, or suspicious negation leakage,
     2. Audience/tone/language alignment (and, when `workflow-shell` is built, baked-in languages and direct start at Step 1 with zero `/start`),
     3. Strict adherence to IN/OUT scope and the Component Manifest (and, when `workflow-shell` is built, Two-Boundary Step Rule clarity, safe re-run support, canonical `docs/commands/` + 3 host mirror directory byte-parity covering all 4 hosts, and Shared Core Protocol fidelity),
     4. When `workflow-shell` is built, secret-free `docs/instance-feedback.md` 5-section schema completeness.
   - For single-component `/build <component>` runs prior to building `workflow-shell`, scope Step A to the built component(s) and run the full end-to-end audit once `workflow-shell` (or the complete Instance Kit) is built.
   - On AI hosts without subagents, execute that exact same 4-point cold-read audit explicitly.
   - Repair every real defect caught by the audit and re-verify before proceeding.
9. **Step B — Agreed Component / Automated Checks Only:**
   - Run **only** the verification checks explicitly agreed in `docs/living/instance-kit.md` for the built component(s) (plus `assets/manifest.json` SHA-256 verification whenever binaries are built, and byte-parity verification across canonical `docs/commands/`, the 3 host mirror directories, and the 3 host pointers whenever `workflow-shell` is built).
   - Record real observed evidence honestly in the Build Journal and build report; never claim checks that did not run.

## 6. Record build report and hand off

10. Write the next sequentially numbered **`NN-build-report.md`** (or `NN-build-report-<component>.md`) inside the active build folder summarizing built component paths, `Instance Kit version: X.Y.Z`, Build Journal reference, semantic audit findings & repairs, agreed verification evidence, and any **Waiting for you** items.
11. Update `docs/living/instance-kit.md` (component `Status` → `verified` or `built`; overall `Status:` → `verified` once every component is `verified` with zero blockers) and `docs/living/status.md` (`Current focus:`, `Active input: none`, `Pending review: none`, `Waiting for user:`, `Next action:`, dated history entry; during Major versions `vX.0`, update the staged Progress Rail marking `<component> ✅` or `🔵`, `🔵 /build` while other components remain, and `✅ /build` once all components are `verified`; during Minor versions `vX.Y`, update the Minor summary line). Commit with `Source: assistant` and push if backup is enabled.
12. Hand off in the conversation language offering both routes:
    - **Comment:** Link `deliverables/instance-kit/` and the build report inviting feedback (`I commented` / `نظر گذاشتم`). Any comment reopens analysis in `docs/versions/` to update `docs/living/` before re-running clean-room `/build`.
    - **Continue:** Name the next unfinished `/build <component>` (recommended in a fresh session) or **`/new-instance`** once `deliverables/instance-kit/` is verified and ready to run.
    - Show the updated Progress Rail and standard command footer.
