---
name: pipeline
description: Converge custom Two-Boundary Instance step commands, verification strategy, and component build plans into docs/living/pipeline.md and docs/living/instance-kit.md.
---

# /pipeline

Design the complete **Instance Kit (`کیت مصداق`)** workflow, domain verification strategy, and inline component build plans so clean-room `/build` can construct `deliverables/instance-kit/` reliably without guesswork.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/rules.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, and `docs/living/method/`.

## 1. Design the three coupled parts

1. Check `Active phase` in `docs/living/status.md` and `docs/living/sources.md`:
   - **During `v1.0`:** Propose a crisp baseline drawing on `docs/living/rules.md`, `docs/living/profile.md` (tailoring tools, runtimes, and GPU/cloud choices to real detected capabilities), `docs/constitution/instance-kit-blueprint.md`, `docs/constitution/examples.md`, and any mapped references in `docs/living/sources.md`.
   - **During `v2.0+` or Minor versions `vX.Y` (`Y > 0`) — cumulative delta mode:** Preserve working step designs and component plans in `docs/living/pipeline.md` and `docs/living/instance-kit.md`, proposing **only** the new or changed steps, verification rules, or asset components. During `v2.0+`, if nothing in the pipeline or manifest changes, confirm `Instance Kit Version:` in `docs/living/instance-kit.md` matches `X.0.0` and any upstream-modified component (such as `rules-pack`) is marked `planned`, mark `⏭️ /pipeline` (and any bypassed earlier `⬜` stages `⏭️`), update `Next action: start a fresh session and run /build`, commit with `Source: assistant`, and hand off straight to fresh-session `/build`.
2. **Part A — Custom Instance Step Commands (Two-Boundary Step Rule):**
   - Decompose a single concrete Instance run into custom, lowercase kebab-case slash commands strictly following the **Two-Boundary Step Rule (`قاعده دو مرز گام`)**: create a separate command boundary whenever a transition requires either a **Human Verification Gate** or a **Model / Execution-Mode Switch**.
   - Check every proposed step name against the **5-Host Command Collision Watchlist** (Claude Code, Codex CLI, Codex Desktop/IDE, OpenCode, and Antigravity) in `docs/constitution/instance-kit-blueprint.md` §2 (Invariant 3) and the active host's installed commands so zero built-in command collisions occur.
   - Bake default conversation, document, and audience languages (inheriting `docs/living/profile.md` unless overridden here) plus inherited operator capabilities into the Instance Kit so spawned Instances start directly at custom **Step 1** with **zero `/start` command**.
   - Define safe re-run behavior for iterative steps (appending the next numbered round inside `docs/runs/` without overwriting prior user feedback) and specify the final wrap-up step (for example, `/wrap`) that checks Clean-Room `deliverables/`, writes the Final Instance Report, and completes secret-free `docs/instance-feedback.md`.
3. **Part B — Domain Verification Strategy:**
   - Choose verification methods tailored strictly to the domain and operator environment in `docs/living/profile.md`: human sensory/editorial rubrics, objective automated scripts/checks, or AI-executed behavioral test scenarios.
4. **Part C — Instance Kit Contract (6-Field Brief) & Inline Component Build Plans:**
   - Inventory every component to be built inside `deliverables/instance-kit/`:
     - Always include `workflow-shell` (the pure-Markdown 4-host shell per `docs/constitution/instance-kit-blueprint.md`),
     - Include `rules-pack` (`assets/rules.md`, compiled from `docs/living/rules.md`),
     - Include every needed domain asset component (`assets/tests/`, `assets/tools/`, `assets/binaries/` + `assets/manifest.json`) with concrete **inline build, training, packaging, and verification plans** right inside `docs/living/pipeline.md`.
   - Complete all 6 contract fields in `docs/living/instance-kit.md` (`Path & Exact Format`, `Audience & Voice`, `Core Value / Thesis`, `Explicit IN / OUT Scope`, `Structure / Key Components`, `Agreed Verification Checks`), confirm the **Heavy Binary Asset Copy/Link Policy** (defaulting to **Smart Hybrid** — relative symlinks to immutable versioned filenames in `assets/manifest.json` on the same filesystem, overridable to **Full Copy** via Informed Override), and set the target `Instance Kit Version:` (`1.0.0` on `v1.0`, `X.0.0` on `vX.0`, `X.Y.0` on `vX.Y`).

## 2. Run focused review rounds

5. Determine the active record folder from `Active phase` (`vX.Y`) in `docs/living/status.md`:
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-pipeline/`** (typically `04-pipeline/`).
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
6. Open the next numbered analysis file (`NN-analysis-pipeline.md`) with:
   - **What I need from you** (2–5 lines)
   - **Proposed Custom Instance Step Sequence** (step command, Two-Boundary reason, model/mode, human gate, re-run behavior, collision-check result)
   - **Proposed Verification Strategy**
   - **Proposed Instance Kit Contract & Component Manifest + Inline Build Plans** (citing `docs/living/profile.md` capabilities)
   - **`⚠️ Concerns`**, **Assumptions** (including Smart Hybrid binary policy & baked-in language defaults), and **Questions** (with recommendations and blank **Answer:** fields).
7. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, mark any bypassed earlier `⬜` stages `⏭️` in `v2.0+`, set `🔵 /pipeline` on the Progress Rail during Major versions `vX.0`, and set `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline `COMMENT:` / `نظر:` notes and `done` (`نوشتم`), and show the Progress Rail.
8. On submission, follow `docs/constitution/protocol.md` §6 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open the next sequentially numbered `NN-analysis-pipeline.md` rather than writing `docs/living/pipeline.md` or `docs/living/instance-kit.md` early.

## 3. Converge and hand off

9. Once a round converges with zero new comments, disputed assumptions, or open questions:
   - Write or update **`docs/living/pipeline.md`** and **`docs/living/instance-kit.md`** cleanly (setting affected component statuses and overall `Status:` to `planned`).
   - Update `docs/living/status.md` (`Pending review: none`, `Next action: start a fresh session and run /build`, dated history entry; during Major versions `vX.0`, mark `✅ /pipeline` and expand `⬜ /build (<component-1> ⬜, <component-2> ⬜, …)` on the Progress Rail).
   - Commit with `Source: assistant` and push if backup is enabled.
10. Stop cleanly at the stage boundary — never silently jump into building `deliverables/instance-kit/`. Hand off offering both routes:
    - **Comment:** Link `docs/living/pipeline.md` and `docs/living/instance-kit.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
    - **Continue:** Start a **fresh session** and run **`/build`** (or `/build <component>` to build one component at a time),
    - Updated Progress Rail and standard command footer.
