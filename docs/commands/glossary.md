---
name: glossary
description: Extract, align, and converge shared domain vocabulary into docs/living/glossary.md.
---

# /glossary

Align shared domain terminology early so `docs/living/rules.md`, `docs/living/pipeline.md`, `deliverables/instance-kit/`, and every spawned **Instance** use consistent language.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, and `docs/living/glossary.md`. Also read the active version's intake input (`docs/versions/vX/vX.0/01-intake/00-idea-input.md` or `00-input.md`, or `docs/versions/vX/vX.Y/00-evolve-input.md`) if needed for raw domain phrasing.

## 1. Gather candidate terms

1. Check `Active phase` in `docs/living/status.md` and `docs/living/sources.md`:
   - **During `v1.0`:** If any source in `docs/living/sources.md` provides an existing glossary or established vocabulary for `/glossary`, inspect it read-only and propose it as the starting baseline, explicitly noting terms added, changed, or dropped for this Instance Kit. Ignore `secrets/` and `avoid`-tagged items unless explicitly instructed.
   - **During `v2.0+` or Minor versions `vX.Y` (`Y > 0`) — cumulative delta mode:** Preserve settled terms in `docs/living/glossary.md` and focus **only** on new or revised domain terms introduced by the active version. During `v2.0+`, if no new or changed terms are needed, state that briefly, mark `⏭️ /glossary` on the Progress Rail in `docs/living/status.md` without creating an empty folder, commit with `Source: assistant`, and hand off straight to `/rules`.
2. Extract key domain nouns, recurring artifacts, roles, quality criteria, and workflow concepts from the user's goal and mapped references. Suggest clearer alternatives wherever draft terms overlap or risk confusing Instance operators or end users.
3. **Example granularity (when starting from scratch):**

   | Term (EN) | Term (FA) | Meaning | Scope |
   | :--- | :--- | :--- | :--- |
   | **Vocal Stem** | لاین صدای خواننده | Isolated vocal audio track separated from instrumental accompaniment before conversion. | Instance Kit & Instances |
   | **Upstream Delta** | تغییرات نسخه بالادستی | Structured diff of files and behaviors added or modified since the last synced upstream release. | Instance Kit & Instances |

   Focus on genuine domain concepts (typically 5–20 rows); skip trivial everyday words.

## 2. Run focused review rounds

4. Determine the active record folder from `Active phase` (`vX.Y`) in `docs/living/status.md`:
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-glossary/`** (typically `02-glossary/`).
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
5. Open the next numbered analysis file (`NN-analysis-glossary.md`) with:
   - **What I need from you** (2–4 lines)
   - **Proposed Glossary Table** (`Term (EN)` · `Term (FA)` · `Meaning` · `Scope` · `Notes / alternatives`) — in `v2.0+`, show only added or updated rows clearly labeled against the existing glossary
   - Any **`⚠️ Concerns`** (for example, overloaded labels or technical jargon leaking into audience outputs)
   - **Assumptions** and **Questions** (only genuinely disputable naming choices, each with a recommendation and blank **Answer:** field).
6. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, `🔵 /glossary` on the Progress Rail during Major versions `vX.0`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline `COMMENT:` / `نظر:` notes and `done` (`نوشتم`), and show the Progress Rail.
7. On submission, follow `docs/constitution/protocol.md` §6 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open the next sequentially numbered `NN-analysis-glossary.md` rather than writing `docs/living/glossary.md` early.

## 3. Converge and hand off

8. Once a round converges with zero new comments, disputed assumptions, or open questions:
   - Write or update the settled 4-column table cleanly in **`docs/living/glossary.md`** (`Term (EN)` | `Term (FA)` | `Meaning` | `Scope`; cumulative in `v2.0+`; drop review-only columns like `Notes / alternatives`).
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during Major versions `vX.0`, mark `✅ /glossary` and set `Next action: /rules`; during Minor versions `vX.Y`, set `Next action:` to the active iteration's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
9. Stop cleanly at the stage boundary. Hand off offering both routes:
   - **Comment:** Link `docs/living/glossary.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During Major versions `vX.0`, run **`/rules`** (fresh or same session); during Minor versions `vX.Y`, continue the active iteration or run `/build` once specs settle,
   - Updated Progress Rail and standard command footer.
