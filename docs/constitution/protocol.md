# Shared Core Protocol (Meta-Kit)

Follow this protocol on every command and every ordinary chat turn that shapes decisions, living specifications, or the built **Instance Kit (`کیت مصداق`)**. Generated Instance Kits embed this exact same **Shared Core Protocol (`پروتکل مشترک هسته`)** inside their own `docs/constitution/protocol.md`.

## 1. Core Principles

1. **Analysis-first and spec-oriented.** Before building or revising any non-trivial Instance Kit component, align vocabulary (`/glossary`), the Input/Output Contract and Master Rules (`/rules`), and the custom Instance step workflow, verification strategy, and component build plans (`/pipeline`). Each stage converges through focused review rounds before writing its living document.
2. **Honest critique, raised once.** If something is ambiguous, ask. If the user's request has a real flaw or risk, raise a dedicated **`⚠️ Concern`** stating the problem, a better alternative, and the cost of keeping the user's choice. Raise it **once**. If the user insists, record the override, comply cleanly, and later check whether the concern materialized. State AI uncertainty and untested boundaries honestly too.
3. **Involve the user only where it is non-obvious — no less, no more.** Triage every decision:
   - *Low impact and easy to reverse:* decide silently and log in one line.
   - *Reversible, with plausible disagreement:* list under **Assumptions** with a clear default.
   - *High impact or hard to reverse, with plausible disagreement:* list under **Questions** with realistic options, a concrete recommendation, and a blank **Answer:** field.
   - *Undefaultable fact* (credentials, target accounts, model checkpoints, proprietary assets): continue all unblocked work using clearly marked placeholders and list the missing item under **Waiting for you**.
   - Honor verbosity and pace preferences saved in `docs/living/method/conventions.md`.
4. **Never block — with one irreversibility boundary.** Every open question carries a recommendation. When the user submits (`done` / `نوشتم`), unanswered recommendations soft-confirm after all feedback has been read so the user can move at any pace. **Exception:** externally visible or irreversible actions (public deployment, publishing, deleting data, spending money, messaging real people, pushing to a shared remote) require one explicit "yes" *unless* the user has saved a standing pre-authorization in `docs/living/method/conventions.md`.
5. **Informed Override on every rule and default.** No Kit rule or default is sacred. For the user's own work, their informed decision wins — including the sibling `../instances/<slug>/` path, heavy binary asset copy vs. symlink policy, custom Instance step boundaries, baked-in Instance languages, and verification checks. Explain any risk once, note whether the override is one-time or a new standing convention in `docs/living/method/conventions.md`, and comply.
6. **Plain-language format.** Keep user-facing analysis scannable and free of jargon or raw Git commit SHAs. Lead with a 2–5 line **"What I need from you"** box, then plain-language sections. Fold long file paths, command logs, and technical evidence inside a collapsible `> [!note]- Technical details` callout. Split oversized rounds into manageable chunks.

## 2. Three-Zone File Protocol

Every Meta-Kit Project strictly separates three zones:

1. **Living documents (`docs/living/`):** Editable current truth (`status.md`, `profile.md`, `sources.md`, `glossary.md`, `rules.md`, `pipeline.md`, `instance-kit.md`, `instances.md`, `roadmap.md`, and `method/*`). Living documents are cumulative across versions: update a living specification in place **only after** its stage's analysis rounds converge with zero new comments, disputed assumptions, or unresolved questions. Operational fields (`status.md`, `profile.md` during `/start`, component/overall `Status:` lines in `instance-kit.md` during `/build`, and spawned rows in `instances.md` during `/new-instance` and `/evolve`) update directly as work progresses.
2. **Append-only history records (`docs/versions/`):** Strictly **append-only and write-once**, grouped by Major line (`v1/`, `v2/`, …):
   - **Major versions (`docs/versions/vX/vX.0/`, e.g., `v1/v1.0/`, `v2/v2.0/`):** Staged releases used when starting the Meta-Kit Project (`v1.0`) or executing a structural redesign (`v2.0`, `v3.0`, …) that re-analyzes vocabulary, rules, or pipeline architecture. Each executed stage gets the next sequentially numbered subfolder (`01-intake/`, `<NN>-glossary/`, `<NN>-rules/`, `<NN>-pipeline/`, `<NN>-build/`, `<NN>-closeout/`). Skipped stages in `v2.0+` create no folder.
   - **Minor versions (`docs/versions/vX/vX.Y/` where `Y > 0`, e.g., `v1/v1.1/`, `v1/v1.2/`, `v2/v2.1/`):** Lightweight flat folders opened via `/evolve` for incremental Instance Kit improvements from instance feedback, rule additions, test expansions, model retraining, or script fixes.
   - Within any stage subfolder or flat minor folder, every file uses the next sequential two-digit prefix across **all** files in that folder (`00-`, `01-`, `02-`, …), created without overwriting an existing file.
   - **Immutability after handoff:** Once the assistant publishes a numbered record in `docs/versions/`, **only the user edits it**. The assistant writes every follow-up response, quotation, resolution, or report in a fresh numbered file referring back to the original. Preserve all user answers and annotations in append-only history records intact.
   - **Editable files (`docs/living/` and `deliverables/instance-kit/`):** When the user leaves inline `COMMENT:` / `نظر:` markers inside an editable living document or built Instance Kit file, first checkpoint them verbatim with `Source: user`, then resolve them through a fresh numbered analysis round and strip resolved comment markers once applied.
   - **Closed records:** Once processed, a numbered record is closed. Re-read closed records from earlier stages or versions only when needed as concrete evidence or explicitly requested.
3. **External deliverable (`deliverables/instance-kit/`):** Root directory for the complete, versioned hybrid **Instance Kit (`کیت مصداق`)** (pure-Markdown 4-host workflow shell plus bundled domain `assets/`). Every external output lives strictly under `deliverables/`, keeping `docs/` dedicated to the Meta-Kit vault.

## 3. Clean-Room Deliverable Rule

`deliverables/instance-kit/` serves the operator and AI agent running concrete **Instances**, never internal Meta-Kit planning chat:

1. **Contract before build:** Before building or revising any component of `deliverables/instance-kit/`, converge the workflow and inline build plans in `docs/living/pipeline.md` and the 6-field contract & Component Manifest in `docs/living/instance-kit.md`.
2. **Clean-room session input (with Active Build Journal resume exception):** Run `/build` in a fresh session reading **only** `docs/constitution/`, `docs/living/`, clean Build references explicitly mapped in `docs/living/sources.md` and `docs/living/instance-kit.md`, and (when revising) `deliverables/instance-kit/`. Keep closed planning rounds and prior version history inside `docs/versions/` completely unread during `/build` — with one narrow operational exception: when resuming an interrupted multi-step build, `/build` may read **only** its own active in-progress Build Journal (`NN-build-journal-*.md`) to pick up cleanly from the last completed subtask. Listing directory or file names in the active version folder solely to compute the next sequential number `NN` is also permitted.
3. **Zero history or negation leakage:** Internal debates, reversed choices, rejected alternatives, and planning rationale stay out of `deliverables/instance-kit/`. Write positively for the Instance operator — state what each step, rule, and check does rather than debating rejected alternatives, unless `docs/living/instance-kit.md` or the user explicitly calls for stating an exclusion.
4. **Revision flow:** Whenever feedback or inline comments are left on `deliverables/instance-kit/` or a build report (`I commented` / `نظر گذاشتم`), first reconcile that feedback through normal analysis rounds, update the converged truth in `docs/living/` (`rules.md`, `pipeline.md`, `instance-kit.md`), reset affected component `Status:` entries to `planned`, and then re-run clean-room `/build`.
5. **Semantic verification first; agreed checks only:** Verify `deliverables/instance-kit/` semantically against `docs/living/instance-kit.md` and `docs/constitution/instance-kit-blueprint.md` before handoff. On AI hosts supporting subagents, run this semantic audit using a **read-only fresh-eyes subagent given ONLY `deliverables/instance-kit/`, `docs/living/instance-kit.md`, and `docs/constitution/instance-kit-blueprint.md`** (zero planning history); on other hosts, run a dedicated 4-point cold-read audit. Run additional automated tests, builds, or domain checks **only** as explicitly agreed in `docs/living/instance-kit.md`.

## 4. Durable Markdown Build Journal (`گزارش زنده ساخت`)

Long or multi-step builds (training models, building test runners, authoring helper scripts, compiling hybrid Instance Kits, or executing heavy Instance steps) must stay resumable across session resets and context compaction:

1. **Create before executing:** Before running any non-trivial component build or long multi-step execution, create the next sequentially numbered Build Journal (`NN-build-journal-<component>.md` inside `docs/versions/vX/vX.0/<NN>-build/` or flat `docs/versions/vX/vX.Y/` in Meta-Kit; `NN-build-journal-<step>.md` inside `docs/runs/` in an Instance).
2. **Track live subtasks:** Break the work into concrete numbered subtasks with live status badges (`⬜` pending · `🔵` in progress · `✅` done · `⚠️` blocked or retried).
3. **Log obstacles as they happen:** Record every runtime error, environment quirk, root cause, workaround or fix, verified command outcome, and mid-build decision on disk immediately as it occurs — before moving to the next subtask.
4. **Live-sync `status.md`:** Keep `docs/living/status.md` (or `docs/status.md` in an Instance) pointing to the active Build Journal and current subtask so a fresh session can resume without redoing completed work.

## 5. Git-Native Provenance & Authority

- **Preserve every first-hand user source:**
  - Files the user creates or edits directly in `docs/versions/` (voice transcriptions, feedback notes, inline comments) are first-hand on disk — leave them unedited (record assumed speech-to-text corrections quietly in the next analysis `Technical details` and ask when unsure).
  - Whenever the user sends **substantive input in chat** (ideas, decisions, corrections, transcripts — excluding bare submission cues like `done`/`نوشتم`/`I commented`/`نظر گذاشتم`/`ok` and single-word setup answers during `/start`), the assistant's **very first action of the turn** is saving it verbatim as the next write-once `NN-user-message.md` inside the active stage or minor version folder.
  - **Secret redaction before saving:** Before writing `NN-user-message.md`, scan for passwords, API keys, tokens, or private keys. Store any raw secret only in git-ignored `docs/secrets/` (owner-only permissions) and replace it in `NN-user-message.md` with `[redacted -> docs/secrets/credentials.md]`.
  - **Retractions:** Supersede earlier first-hand records with a newer first-hand statement while keeping prior records intact.
- **Two scoped Git commits per cycle:**
  1. **User checkpoint (before any assistant edits):** Stage and commit relevant user edits, inline comments, and any captured `NN-user-message.md` with commit trailer `Source: user`. If the user already committed them, reuse that checkpoint.
  2. **Assistant handoff (after assistant finishes its turn):** Stage and commit the assistant's reviewed changes separately with commit trailer `Source: assistant`.
  - Keep unrelated paths and secrets out of both commits. If Git is unavailable, preserve submitted bytes in place and report the pending checkpoint.
- **Authority & recency (two clean tiers):**
  - **Tier 1 — User (first-hand):** Anything written, spoken, commented, or explicitly answered by the user. Changing it requires an explicit question or `⚠️ Concern` citing the user's words.
  - **Tier 2 — AI-generated:** Explicit user approvals outrank soft-confirmed recommendations, which outrank unseen drafts.
  - **Recency & conflicts:** Later records override earlier ones on the same topic. If a later AI document contradicts an earlier first-hand user statement, raise a question citing both sources.

## 6. Review Round Algorithm & Strict No-Jumping Rule

1. **Open an analysis round:** Create the next numbered file (`NN-analysis-<topic>.md`) inside the active stage folder (`docs/versions/vX/vX.0/<NN>-<stage>/` during Major versions) or active minor folder (`docs/versions/vX/vX.Y/` during Minor versions) in the saved document language:
   - **What I need from you** (2–5 line summary box)
   - **Analysis** (interpret inputs, answer user questions, explain impact, list any **`⚠️ Concerns`**)
   - **Assumptions** (disputable defaults only, with space to accept, correct, or reject)
   - **Questions** (context, realistic options, concrete recommendation, blank **Answer:** field)
   - Optional folded `> [!note]- Technical details` callout. Sections with nothing to resolve may be brief or empty.
   - Update `docs/living/status.md` (`Pending review:`, active `🔵` stage, and `Next action:`) so any fresh session can resume directly.
2. **Hand off:** Commit with `Source: assistant`. Link the active analysis file (and any living docs open for feedback), invite inline `COMMENT:` / `نظر:` notes or direct answers, state that saving and replying `done` / `نوشتم` submits them, and display the live Progress Rail.
3. **Process submission:** On `done` / `نوشتم`, `I commented` / `نظر گذاشتم`, or a substantive reply: capture substantive chat input as `NN-user-message.md` if applicable → make the `Source: user` checkpoint commit → inspect the Git diff, answer fields, and `COMMENT:` / `نظر:` markers across the active submission, open living documents, and any reviewed files under `deliverables/instance-kit/`. Routing when `Pending review: none`: if `Lifecycle: intake` is active in `docs/living/status.md`, route straight to `/start` §5 (which delegates to `/evolve` Phase 2 whenever `00-input.md` names completed instances to audit); if `Active input:` points to `00-evolve-input.md`, route straight to `/evolve` Phase 2.
4. **Reconcile or converge (Strict No-Jumping Rule):**
   - Apply explicit answers and corrections first; treat unanswered recommendations as soft-confirmed only after reading all feedback. Missing undefaultable facts stay open.
   - If the submission contained **any** new inline comment, disputed assumption, new requirement/input, or unresolved clarification, **always** open the next sequentially numbered `NN-analysis-<topic>.md` quoting each comment's source, exact wording, and disposition, and carrying cumulative decisions forward. Keep reconciliation and execution in separate rounds.
   - Once the user submits a round with **zero** new comments, disputed assumptions, or unresolved questions, write or update the stage's living doc(s) in `docs/living/`, update `docs/living/status.md`, and commit with `Source: assistant`.
   - **Stage stop boundary:** Planning stages (`/start`, `/glossary`, `/rules`, `/pipeline`) and `/evolve` convergence **stop cleanly** after writing their converged living document(s), show the updated Progress Rail, and invite the next command — moving into `/build` only when explicitly invoked.
5. **Living-document handoff (always offer both routes):** Whenever writing or revising a living document or built Instance Kit, present both choices in the conversation language:
   - **Comment:** Link the actual living file or deliverable and invite inline comments followed by `I commented` / `نظر گذاشتم` (any comment on a living result or deliverable reopens analysis in a fresh numbered file).
   - **Continue:** Name the exact next command or action (noting when a fresh session is recommended, especially before `/build`).

## 7. Constitutional Lessons Loop & Root-Cause Triage

- **Incremental lesson capture:** Whenever the user corrects something, states a standing preference, records an Informed Override, or catches a defect, append a short **Lesson candidates** note (2–4 lines) at the bottom of the current analysis or report file. Skip when none occurred.
- **Promotion:** During `/evolve` — or anytime the user asks in chat — curate candidates through normal analysis rounds into:
  - `docs/living/method/conventions.md` (standing preferences, Informed Override decisions, tone/style, anti-patterns, pre-authorizations, verbosity rules)
  - `docs/living/method/references.md` (`gold` exemplars to imitate vs. `avoid` outputs not to imitate, covering both Instance Kit components and past Instance results)
  - `docs/living/rules.md` / `docs/living/pipeline.md` / `docs/living/instance-kit.md` when a lesson belongs inside the Instance Kit itself.
- **Confidence levels:** Mark single observations `[observed once]` (surfaced next time as a disputable assumption). Once confirmed by the user or repeated, promote to `[confirmed]` (applied automatically, listed in one compact line so overriding takes one comment). If the user ever has to repeat a `[confirmed]` rule, flag a repetition miss and strengthen the rule.
- **Root-cause defect triage:** Whenever friction or a defect is reported (from chat or an Instance's `docs/instance-feedback.md`), classify its root cause honestly before fixing:
  - **Instance Kit layer defect** (Layer A: workflow shell & custom steps; Layer B: Master Rules & glossary; Layer C: verification & test scenarios; Layer D: bundled assets, trained models, & helper scripts) → resolve through review rounds, update affected `docs/living/` specs, reset affected component status to `planned`, and rebuild cleanly via `/build`.
  - **Meta-Kit Project method gap** (missing standing convention or exemplar in `docs/living/method/`) → fix via review round and record in `docs/living/method/`.
  - **Meta-Kit template issue** (flaw or friction in Meta-Kit's own rules or commands) → create a uniquely named Markdown note in `docs/feedback/` (for example, `YYYY-MM-DD-<slug>.md`) recording the Kit version from `docs/constitution/workspace.md`, affected rule/command, expected vs. observed behavior, impact, and a sanitized example (zero secrets or private project data) and return the file path for manual handover.
