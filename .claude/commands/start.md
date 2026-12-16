---
name: start
description: Configure Meta-Kit languages (optional inline args), environment capabilities, Git backup, and v1.0 branch, then complete intake into docs/living/sources.md.
---

# /start

Configure this **Meta-Kit (`متاکیت`)** workspace and run intake so every later stage (`/glossary`, `/rules`, `/pipeline`, `/build`) shares exact languages, local capabilities, and non-blind source rules. Accepts optional inline language arguments (for example, `/start en fa`, `/start fa en`, or `/start en`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, and `docs/living/sources.md`. All paths are relative to the workspace root. Ask setup questions one at a time in chat.

## 1. Resume or update an already configured Project

1. Inspect `docs/living/status.md` and `docs/living/profile.md` before changing anything.
2. If `Lifecycle: intake` (awaiting or completing intake for the active major version `vX.0`), check whether the active intake file (`00-idea-input.md` or `00-input.md`) has been edited, files were dropped inside `existing/` (beyond `existing/README.md`), or the user supplied chat input: if none of these occurred, remind the user to fill in the intake guide (or drop materials in `existing/` / describe their recurring task in chat) and reply `done`; otherwise route straight to **Section 5 (Complete intake into `docs/living/sources.md`)** unless the user asked for a settings change.
3. If setup is complete (`Lifecycle: active`):
   - If the user supplied an explicit settings change (inline language tokens, conversation/document/audience language, remote backup, or cloud/server update), apply it directly, update `docs/living/profile.md` and `docs/living/status.md`, commit with `Source: assistant`, and hand back to the saved focus and next action.
   - If invoked with no change, display the current status (version, branch, Progress Rail, languages, backup, key capabilities) and ask what they want to change or resume.
4. If setup is partial (`Lifecycle: fresh` with some fields set), reuse saved choices and continue from the next unanswered question or check.

## 2. Choose languages (optional inline args or one chat question at a time)

5. Parse any inline language arguments passed with `/start` (such as `en`, `fa`, `english`, `persian`, or other clear language names):
   - **Two valid language arguments** (for example, `/start en fa` = Conversation: English, Document: Persian): save both `Conversation language` and `Document language` directly in `docs/living/profile.md` on disk and skip interactive language prompts.
   - **One valid language argument** (for example, `/start en`): save `Conversation language` directly in `docs/living/profile.md`, then ask only for `Document language`.
   - **Zero arguments:** if `Conversation language` is unset, ask only this bilingual question first:

     > Which language would you like to use in chat? **English (recommended)** or **Persian**?
     >
     > زبان گفت‌وگو را چه انتخاب می‌کنید؟ **انگلیسی (پیشنهادی)** یا **فارسی**؟

     Save the answer immediately in `docs/living/profile.md` on disk (defer committing until the `v1.0` branch is active in Step 9). From the next reply onward, use the chosen conversation language for every question, explanation, progress summary, and handoff, regardless of the user's input language.
6. Next, if `Document language` is still unset, ask which language to use for ordinary notes, analysis rounds, and Build Journals (recommend English if comfortable, Persian otherwise). Keep it independent of conversation language. Generated **Instance Kits** inherit these defaults automatically (overridable in `/pipeline` or per Instance), target output copy follows the Instance audience language, and technical API/CLI procedures stay in English. Save immediately in `docs/living/profile.md` on disk.

## 3. Auto-detect local capabilities, Git, and backup

7. Detect and record in `docs/living/profile.md` without asking unnecessary questions:
   - OS, shell, CPU architecture, RAM, virtualization support, key installed tools, and disk space.
   - Network reachability and any active mirrors or proxies when relevant.
   - Current AI host capabilities (such as web search, image generation, subagents, or browser tooling). Canonical `docs/commands/` and all 3 host mirror directories (covering Claude Code, Codex, OpenCode, and Antigravity) are installed so any host can resume later.
   - Project name derived from the folder name (ask only if genuinely ambiguous).
   - Collect server, cloud, or GPU access details only when the recurring workflow needs them (never store secrets inside `profile.md`; use git-ignored `docs/secrets/`).
8. Inspect Git, default branch (`main` or `master`), effective `user.name`/`user.email`, and all remotes:
   - If extracted from a ZIP without `.git`, initialize Git cleanly on `main` committing the pristine template first (temporarily keeping the pristine `docs/living/profile.md` for that initial `main` commit, then checking out `v1.0` in Step 9 and re-writing the captured `profile.md` fields on `v1.0` so `main` stays pristine). Preserve existing history and branches. Never push a user Project back to the Meta-Kit template's upstream repository.
   - Reuse effective local or inherited Git identity without asking. Write missing identity fields locally only (keep global Git config untouched); ask only for values still unknown.
   - Reuse working authentication (credential manager or CLI login). Keep passwords and tokens out of URLs, prompts, and chat.
   - If a verified user-owned push remote already exists, enable milestone backup automatically (respecting any saved deferral/disablement) and verify a real push/ref. If no user-owned remote exists and no decision is saved, ask once whether to connect one now or defer (remind them they can connect later by re-running `/start`).
   - Check ancestor Git roots; if intentionally nested inside an enclosing repo, offer a local Git exclude.
9. Ensure the initial working branch **`v1.0`** exists and is checked out from the default branch (`main`/`master`) so `v1.0` work stays isolated until `/evolve`. Verify `.gitignore` covers `**/secrets/`, caches, `/build/`, `/existing/*` (keeping `existing/README.md`), and `/deliverables/instance-kit/assets/binaries/*` (keeping `assets/manifest.json` and `binaries/README.md` trackable).

## 4. Prepare intake and hand off

10. Inspect `docs/versions/v1/v1.0/01-intake/00-idea-input.md`. If untouched and `Document language` is not English, localize that guide in place while keeping it short and deletable. If the user already described their recurring workflow in chat during `/start`, preserve it verbatim as the next sequentially numbered `docs/versions/v1/v1.0/01-intake/NN-user-message.md` (with secret redaction) in a `Source: user` commit.
11. Update `docs/living/profile.md` and `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v1.0`, `Active branch: v1.0`, `Current focus: 01-intake`, `Active input: docs/versions/v1/v1.0/01-intake/00-idea-input.md`, `Progress: 🔵 /start · ⬜ /glossary · ⬜ /rules · ⬜ /pipeline · ⬜ /build · ⬜ /new-instance`, `Next action: provide recurring task goal and existing materials, then reply done`), commit with `Source: assistant`, and push `v1.0` if backup is enabled.
12. Hand off in the conversation language with:
    - A **6-line protocol overview** (open `docs/` in Obsidian; work moves through focused stage commands with numbered analysis rounds; leave inline `COMMENT:` / `نظر:` notes or answer questions, save, and reply `done` / `نوشتم`; unanswered recommendations soft-confirm so you are never blocked; every Kit rule or default obeys Informed Override; Git checkpoints user and assistant edits separately via `Source:`).
    - The **2 intake spots**:
      1. **Existing materials (optional):** Drop sample input/output pairs, prior checklists, codebases, scripts, models, or prior Projects into `existing/` (git-ignored) — or list their local paths inside `00-idea-input.md` — and clarify what to pull from each and what to exclude.
      2. **Task input:** Edit `docs/versions/v1/v1.0/01-intake/00-idea-input.md` (or describe directly in chat).
    - Invite the user to supply whatever fits and reply `done` (`نوشتم`). Show the Progress Rail and standard command footer.

## 5. Complete intake into `docs/living/sources.md`

13. Determine the active intake folder from `docs/living/status.md` (`docs/versions/vX/vX.0/01-intake/`). When the user submits intake (`done` / `نوشتم`), capture any substantive chat input as the next sequential `NN-user-message.md` inside that folder (with secret redaction), checkpoint with `Source: user`, and inspect the active intake file (`00-idea-input.md` in `v1.0`, or `00-input.md` in `v2.0+`) plus every item inside `existing/` or external paths mentioned (excluding `secrets/` and `avoid`-tagged items unless explicitly instructed). During **`v2.0+`**, if `00-input.md` or the user's message names completed Instances to audit (from `docs/living/instances.md`), delegate directly to **`/evolve` Phase 2** so instance feedback is audited across all 4 Instance Kit layers before stage triage.
14. **Deliberate source mapping (no blind copying):**
    - On an **initial intake submission** where existing sources were supplied or anything in the recurring goal, target audience language, or source mapping is ambiguous, open the next sequential `NN-analysis-intake.md` inside `docs/versions/vX/vX.0/01-intake/` proposing the distilled goal and exact per-source table (what to pull, what to exclude, and which stages use each source), update `docs/living/status.md` (`Pending review:`), commit with `Source: assistant`, and follow `docs/constitution/protocol.md` §6 on each subsequent review round (opening the next `NN-analysis-intake.md` only if new comments, disputed assumptions, or unresolved questions remain).
    - Once the active intake round converges with zero new comments, disputed assumptions, or open questions (or immediately on initial submission if no external materials were supplied and the goal is unambiguous):
      - Write or update **`docs/living/sources.md`** (expanding cleanly during `v2.0+` while preserving prior entries) and record `Default Instance audience language` in `docs/living/profile.md` if stated.
      - During **`v1.0`**: update `docs/living/status.md` (`Lifecycle: active`, `Current focus: intake complete`, `Active input: none`, `Pending review: none`, `Progress: ✅ /start · ⬜ /glossary · ⬜ /rules · ⬜ /pipeline · ⬜ /build · ⬜ /new-instance`, `Next action: /glossary`, dated history entry), commit with `Source: assistant`, push if backup is enabled, stop cleanly, and hand off offering both routes:
        - **Comment:** Link `docs/living/sources.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
        - **Continue:** Run **`/glossary`** (showing the updated Progress Rail and standard command footer).
      - During **`v2.0+`** (delta intake & stage triage): compare the new `vX.0` scope against existing `docs/living/glossary.md`, `docs/living/rules.md`, and `docs/living/pipeline.md`; update `Instance Kit Version:` in `docs/living/instance-kit.md` to `X.0.0`; explicitly recommend which stages need updates vs. can be skipped cleanly (`⏭️`); update `docs/living/status.md` (`Lifecycle: active`, `Current focus: 01-intake complete`, `Active input: none`, `Pending review: none`, marking `✅ 01-intake` and the recommended `Next action:`), commit with `Source: assistant`, push if backup is enabled, stop cleanly, and hand off offering both routes (comment on `sources.md` or run the recommended next stage command).
