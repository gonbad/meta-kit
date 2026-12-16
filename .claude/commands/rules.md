---
name: rules
description: Converge the Input/Output Contract and categorized Master Rules into docs/living/rules.md.
---

# /rules

Define the **Input/Output Contract**, categorized **Master Rules**, and **Instance-Level Decision Boundaries** that govern every concrete run spawned from your **Instance Kit (`کیت مصداق`)**.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/rules.md`, and `docs/living/method/`.

## 1. Inspect mapped references and prior rules

1. Check `Active phase` in `docs/living/status.md` and `docs/living/sources.md`:
   - **During `v1.0`:** Inspect every sample input/output pair, existing checklist, style guide, codebase, or prior Project mapped to `/rules` in `docs/living/sources.md` (read-only on external paths; skip `secrets/` and `avoid`-tagged items unless explicitly instructed). Extract concrete patterns, repeated rules, and observed quality criteria rather than guessing abstractly.
   - **During `v2.0+` or Minor versions `vX.Y` (`Y > 0`) — cumulative delta mode:** Preserve settled contracts and rules in `docs/living/rules.md` and propose **only** additions, refinements, or corrections required by the active version. During `v2.0+`, if no rule changes are needed, mark `⏭️ /rules` (and any bypassed earlier `⬜` stages as `⏭️`) on the Progress Rail in `docs/living/status.md` without creating an empty folder, commit with `Source: assistant`, and hand off straight to `/pipeline`.
2. Structure the candidate rules across three clear parts:
   - **Input/Output Contract:**
     - Exact accepted input format(s), required structure, and pre-checks inside each Instance's `input/` folder.
     - Exact expected output format(s), directory layout, language/direction rules, and baseline quality acceptance criteria for each Instance's `deliverables/` folder.
   - **Categorized Master Rules:**
     - Group rules cleanly for the domain (for example: *Items to remove or exclude*, *Custom features or elements to add/preserve*, *Systematic or bulk transformation rules*, *Style, tone, RTL/LTR, or audio/visual quality invariants*, *Default tuning parameters*).
     - Keep every rule actionable, testable, and phrased using settled vocabulary from `docs/living/glossary.md`.
   - **Instance-Level Decision Boundaries:**
     - State explicitly which rules apply automatically on every Instance vs. which novel edge cases or subjective trade-offs must pause at a **Human Verification Gate** during an Instance run.

## 2. Run focused review rounds

3. Determine the active record folder from `Active phase` (`vX.Y`) in `docs/living/status.md`:
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-rules/`** (typically `03-rules/`).
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
4. Open the next numbered analysis file (`NN-analysis-rules.md`) with:
   - **What I need from you** (2–5 lines)
   - **Proposed Input/Output Contract**
   - **Proposed Categorized Master Rules** (with concrete examples pulled from supplied samples where available)
   - **Instance-Level Decision Boundaries**
   - **`⚠️ Concerns`** (ambiguous acceptance criteria, conflicting sample behaviors, or brittle rules)
   - **Assumptions** and **Questions** (disputable quality bars, default parameters, or edge-case policies, each with a recommendation and blank **Answer:** field).
5. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, mark any bypassed earlier `⬜` stages `⏭️` in `v2.0+`, set `🔵 /rules` on the Progress Rail during Major versions `vX.0`, and set `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline `COMMENT:` / `نظر:` notes and `done` (`نوشتم`), and show the Progress Rail.
6. On submission, follow `docs/constitution/protocol.md` §6 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open the next sequentially numbered `NN-analysis-rules.md` rather than writing `docs/living/rules.md` early.

## 3. Converge and hand off

7. Once a round converges with zero new comments, disputed assumptions, or open questions:
   - Write or update **`docs/living/rules.md`** cleanly (cumulative in `v2.0+`), ensuring it is ready to be compiled verbatim into `deliverables/instance-kit/assets/rules.md` during `/build`. If `docs/living/instance-kit.md` already lists `rules-pack` (during `v2.0+` or Minor `vX.Y`), reset `rules-pack` and overall `Status:` to `planned` so clean-room `/build` rebuilds it.
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during Major versions `vX.0`, mark `✅ /rules` and set `Next action: /pipeline`; during Minor versions `vX.Y`, set `Next action:` to the active iteration's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
8. Stop cleanly at the stage boundary. Hand off offering both routes:
   - **Comment:** Link `docs/living/rules.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During Major versions `vX.0`, run **`/pipeline`** (fresh or same session); during Minor versions `vX.Y`, continue `/pipeline` or `/build` as planned,
   - Updated Progress Rail and standard command footer.
