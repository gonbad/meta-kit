---
name: evolve
description: Close the active Meta-Kit version, audit completed Instance feedback across all 4 Instance Kit layers, converge upgrades into docs/living/, and prepare clean-room /build.
---

# /evolve

Close out the active Meta-Kit version (`vX.Y`) cleanly, audit completed **Instances** (`docs/instance-feedback.md` and relevant `docs/runs/` Build Journals), triage findings across all **4 Instance Kit layers** (workflow shell, Master Rules & glossary, verification & tests, bundled assets/models/scripts), converge improvements into `docs/living/`, and prepare the next clean-room `/build`.

Accepts optional arguments:
- One or more Instance slugs from `docs/living/instances.md` (for example, `/evolve 01-release-4-12` or `/evolve song-alpha song-beta`),
- Explicit Major rollover keyword (`major` or `v(X+1).0`, e.g., `/evolve major`),
- A direct improvement or defect note (for example, `/evolve tighten RTL punctuation rule in rules.md`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/rules.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, `docs/living/instances.md`, `docs/living/roadmap.md`, and `docs/living/method/`.

## Phase 1 — Close the active Meta-Kit version (`vX.Y` → default branch)

1. **Preflight check:**
   - Confirm active version (`vX.Y`), active version folder (`docs/versions/vX/vX.0/` for Major or `docs/versions/vX/vX.Y/` for Minor), active working branch (`vX.Y`), and default branch (`main` or `master`).
   - If the user passed arguments alongside `/evolve` AND Phase 1 needs to pause for review before rollover, preserve those arguments verbatim (with secret redaction) right away as the next sequentially numbered `NN-pending-evolve.md` inside `docs/versions/vX/vX.0/<NN>-closeout/` (when closing Major `vX.0`) or `docs/versions/vX/vX.Y/` (when closing Minor `vX.Y`), commit with `Source: user`, and reference its path in `docs/living/status.md` (`Waiting for user:` / `Next action:`).
   - Check for pending review files, unresolved inline `COMMENT:` / `نظر:` markers across `docs/versions/`, `docs/living/`, or `deliverables/instance-kit/`, uncommitted edits, or exposed secrets (`git status`, `git check-ignore`). Resolve open comments via normal review rounds before closing.
2. **Constitutional lessons curation:**
   - Gather uncurated **Lesson candidates** recorded across the active version folder plus any standing preference or Informed Override updates.
   - If uncurated candidates exist, open `NN-analysis-lessons.md` in `docs/versions/vX/vX.0/<NN>-closeout/` (Major) or `docs/versions/vX/vX.Y/` (Minor) proposing updates to `docs/living/method/conventions.md` (`[observed once]` vs. `[confirmed]`, Informed Override conventions, anti-patterns, pre-authorizations) and `docs/living/method/references.md` (`gold` vs. `avoid` exemplars), and converge through the normal review protocol before moving on. Skip cleanly if none exist.
3. **Sanitized Meta-Kit feedback check:**
   - If the closing version exposed friction in Meta-Kit's own protocol or commands (or if requested), write a uniquely named sanitized Markdown note in `docs/feedback/YYYY-MM-DD-<slug>.md` (Kit version from `docs/constitution/workspace.md`, affected rule/command, expected vs. observed behavior, impact, sanitized example — zero secrets, personal paths, or private data) and return its path.
4. **Confirm Minor vs. Major rollover and switch branches:**
   - Commit all converged closeout changes on `vX.Y` with `Source: assistant`.
   - Select the next version identifier (`vNEXT`) inspecting any direct argument or preserved `*-pending-evolve.md`:
     - **Minor `vX.(Y+1)` (default):** Feedback-driven Instance Kit upgrades, rule additions, step adjustments, test expansions, script fixes, or model retraining inside a lightweight flat folder **`docs/versions/vX/vX.(Y+1)/`**.
     - **Major `v(X+1).0`:** Selected when `major` / `v(X+1).0` is passed (or asked once in chat if the requested change structurally redesigns the entire workflow or Input/Output Contract), opening a staged delta folder **`docs/versions/v(X+1)/v(X+1).0/01-intake/`**.
   - **Irreversibility check:** If merging/pushing the default branch triggers an external publication or deployment, ask for explicit confirmation once unless pre-authorized in `docs/living/method/conventions.md`.
   - Switch to the default branch (`main`/`master`), merge `vX.Y`, push if backup enabled (verifying remote ref), delete the merged `vX.Y` branch locally (and remotely if pushed), create and switch to **`vNEXT`**, and create its matching folder (`docs/versions/vX/vX.(Y+1)/` or `docs/versions/v(X+1)/v(X+1).0/01-intake/`).

## Phase 2 — Audit completed Instance(s) & triage all 4 Instance Kit layers

5. **Identify target Instance(s) and read feedback (read-only):**
   - Match any explicitly named slug(s) in `docs/living/instances.md` (or inspect `docs/living/instances.md` for all un-evolved instances whose `<instance-path>/docs/instance-feedback.md` has a filled `Completed date:` and `Verdict:`). For every completed instance being audited, update its `Status` column from `active` to `completed` if still marked `active`.
   - Read each target instance's `docs/instance-feedback.md` and relevant Build Journals or Final Reports under `docs/runs/` strictly read-only — **never reading any instance's `docs/secrets/`**. Verify Section 5 (`Confirmed free of secrets...: yes`) and scan quoted feedback for any accidental credentials or personal paths before recording anything in `docs/versions/` (redacting per `docs/constitution/protocol.md` §5 if found). If the AI host sandbox restricts reading outside this repo root, ask the user to paste the relevant `instance-feedback.md` content or copy it into `existing/`.
6. **Capture evolve input & open 4-layer triage analysis:**
   - **If instance feedback and/or a user improvement note is available (including any preserved `*-pending-evolve.md`):**
     - If an input file is not already present (leaving any user-edited `00-evolve-input.md` or `01-intake/00-input.md` intact), save any user note verbatim (with secret redaction) plus exact references to audited instances as `00-evolve-input.md` (inside `docs/versions/vX/vX.(Y+1)/` for Minor) or `00-input.md` (inside `docs/versions/v(X+1)/v(X+1).0/01-intake/` for Major), committing user-supplied text with `Source: user`.
     - Immediately open the next sequentially numbered **`NN-analysis-evolve.md`** (typically `01-analysis-evolve.md`, inside the active folder) triaging every finding honestly across all **4 Instance Kit layers** (plus Meta-Kit method / Kit feedback when root cause lies there):
       - **Layer A — Workflow shell & custom steps** (`docs/living/pipeline.md`: step boundaries, Two-Boundary splits, model/mode handoffs, human gate timing, wrap-up step)
       - **Layer B — Master Rules & glossary** (`docs/living/rules.md`, `docs/living/glossary.md`: uncovered edge cases, new upstream/domain rules, terminology drift)
       - **Layer C — Verification & test scenarios** (`docs/living/pipeline.md`, `docs/living/instance-kit.md`: new regression scenarios, rubric updates, false-positive fixes)
       - **Layer D — Bundled assets, trained models, & helper scripts** (`docs/living/pipeline.md`, `docs/living/instance-kit.md`: script bugs, parameter tuning, new immutable versioned binary `-vX.Y.<ext>` & `manifest.json` updates)
     - Update `docs/living/status.md` explicitly:
       - `Lifecycle: active`, `Active phase: vNEXT`, `Active branch: vNEXT`, `Current focus: vNEXT evolve analysis`, `Active input:` (`00-evolve-input.md` or `01-intake/00-input.md`), `Pending review:` (`.../NN-analysis-evolve.md`), `Waiting for user: none`, `Next action: review NN-analysis-evolve.md and reply done`, dated closeout entry in `## History`.
       - Replace `## Progress` with the Minor summary line (for `vX.(Y+1)`) or reset to `🔵 01-intake · ⬜ /glossary · ⬜ /rules · ⬜ /pipeline · ⬜ /build · ⬜ /new-instance` (for `v(X+1).0`).
     - Commit (`Source: assistant`), push if backup enabled, and hand off linking `NN-analysis-evolve.md` for review with the Progress summary and standard command footer.
   - **If no completed instances and no improvement note exist yet:**
     - Create a short deletable `00-evolve-input.md` (Minor `docs/versions/vX/vX.(Y+1)/`) or `00-input.md` (Major `docs/versions/v(X+1)/v(X+1).0/01-intake/`) in `Document language` asking the user to list which instances to audit or what improvements to make, then save and reply `done` (`نوشتم`).
     - Update `docs/living/status.md` explicitly:
       - **Minor (`vX.(Y+1)`):** `Lifecycle: active`, `Active phase: vX.(Y+1)`, `Active branch: vX.(Y+1)`, `Current focus: evolve-input`, `Active input: docs/versions/vX/vX.(Y+1)/00-evolve-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: describe vX.(Y+1) instances or changes in 00-evolve-input.md and reply done`, Minor summary in `## Progress`, dated closeout entry in `## History`.
       - **Major (`v(X+1).0`):** `Lifecycle: intake`, `Active phase: v(X+1).0`, `Active branch: v(X+1).0`, `Current focus: 01-intake`, `Active input: docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: describe v(X+1).0 redesign goal or instances to audit in 01-intake/00-input.md and reply done`, reset `## Progress` to `🔵 01-intake · ⬜ /glossary · ⬜ /rules · ⬜ /pipeline · ⬜ /build · ⬜ /new-instance`, dated closeout entry in `## History`.
     - Commit (`Source: assistant`), push if backup enabled, and hand off summarizing what closed and inviting input followed by `done` (`نوشتم`), with Progress summary and standard command footer.

## Phase 3 — Converge & prepare clean-room `/build`

7. Follow `docs/constitution/protocol.md` §6 strictly on every review submission (`Source: user` checkpoint, next numbered `NN-analysis-evolve.md` whenever any new comment, disputed assumption, or unresolved question remains).
8. Once analysis converges with zero new comments, disputed assumptions, or open questions:
   - **Minor version (`vX.(Y+1)`):**
     - Apply all converged updates to the affected living docs (`docs/living/glossary.md`, `docs/living/rules.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, `docs/living/method/`), and record any deferred lower-priority upgrades in `docs/living/roadmap.md`.
     - Increment `Instance Kit Version:` in `docs/living/instance-kit.md` to `X.(Y+1).0` (matching the new Minor version) and reset every affected component's `Status` (plus overall `Status:`) to `planned` (ensuring any retrained heavy binary receives a fresh immutable versioned filename such as `-vX.(Y+1).<ext>`, and noting that `/build` will also sync `deliverables/instance-kit/README.md`'s version stamp).
     - Mark every audited instance in `docs/living/instances.md` as `evolved` with `Evolved In: vX.(Y+1)`.
     - Update `docs/living/status.md` (`Active input: none`, `Pending review: none`, `Waiting for user: none`, `Current focus: ready for fresh-session /build`, `Next action: start a fresh session and run /build`, dated history entry), commit (`Source: assistant`), and push if backup enabled.
     - **Stop cleanly** (never jumping directly into modifying `deliverables/instance-kit/`) and hand off offering **Comment** (linking updated `docs/living/` files and inviting inline comments followed by `I commented` / `نظر گذاشتم`) and **Continue** (start a **fresh session** and run **`/build`** to build `Instance Kit vX.(Y+1).0`), plus Progress summary and standard command footer.
   - **Major version (`v(X+1).0`):**
     - Update `docs/living/sources.md` with the `v(X+1).0` redesign scope, park any deferred ideas in `docs/living/roadmap.md`, increment `Instance Kit Version:` in `docs/living/instance-kit.md` to `(X+1).0.0`, and mark audited instances in `docs/living/instances.md` as `evolved` (`Evolved In: v(X+1).0`).
     - Recommend which staged commands need updates vs. can be skipped cleanly (`⏭️`), update `docs/living/status.md` (`Lifecycle: active`, `Current focus: 01-intake complete`, `Active input: none`, `Pending review: none`, `Waiting for user: none`, `✅ 01-intake` on the Progress Rail, recommended `Next action:`, dated history entry), commit (`Source: assistant`), push if backup enabled, and stop cleanly offering **Comment** (linking `docs/living/sources.md`, `I commented` / `نظر گذاشتم`) and **Continue** (the first recommended stage command: `/glossary`, `/rules`, or `/pipeline`), plus Progress Rail and standard command footer.
