---
name: new-instance
description: Spawn a clean standalone Instance workspace into sibling ../instances/ from deliverables/instance-kit/ and register it in docs/living/instances.md.
---

# /new-instance

Spawn a clean, standalone **Instance (`مصداق`)** workspace from the verified hybrid **Instance Kit (`deliverables/instance-kit/`)**, stamp its metadata, initialize silent local Git, and register it in `docs/living/instances.md`. Accepts an optional slug (for example, `/new-instance 01-release-4-12` or `/new-instance song-alpha`) and an optional destination path override.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `instance-kit-blueprint.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, `docs/living/instances.md`, and `docs/living/method/conventions.md`.

## 1. Preflight & slug confirmation

1. Confirm `deliverables/instance-kit/` exists and check `Status:` and `Instance Kit Version:` in `docs/living/instance-kit.md`:
   - Proceed directly when `Status: verified`.
   - If `Status: built` (placeholders or pending checks remain), pause and raise a brief `⚠️ Concern` explaining what is unverified; proceed only if the user explicitly invokes Informed Override.
   - If `Status: planned` or `deliverables/instance-kit/` is missing, pause and invite the user to run `/build` first.
2. Determine the instance slug:
   - If the user passed a slug, normalize it to clean lowercase kebab-case (for example, `01-release-4-12` or `song-alpha`).
   - If omitted, ask **one crisp question in chat** for the instance slug (suggesting the next sequential prefix based on `docs/living/instances.md`, e.g., `01-<topic>`).
3. Determine the destination path:
   - Default to sibling **`../instances/<slug>/`** (nephew of this Meta-Kit project folder) — or honor any explicit path override supplied in the command or saved in `docs/living/method/conventions.md`.
   - **Non-overwrite guard:** Inspect the destination path first. If the target directory already exists and is non-empty, stop safely, report the collision, and ask the user for a fresh slug or different path.

## 2. Clean instantiation (with Smart Hybrid binary handling & sandbox fallback)

4. Check whether the active AI host can create and write files at `<target>/`:
   - **Normal direct spawn (filesystem writable):**
     1. Create `<target>/` and copy all lightweight pristine files from `deliverables/instance-kit/` cleanly (workflow shell, `assets/rules.md`, `assets/tests/`, `assets/tools/`, `assets/manifest.json`, and `assets/binaries/README.md`) — **excluding any `.git` directory, `docs/secrets/`, and heavy binary payloads inside `assets/binaries/*`**.
     2. **Apply the Heavy Binary Asset Policy** from `docs/living/instance-kit.md` (and any per-call user override) for every heavy binary listed in `deliverables/instance-kit/assets/manifest.json`:
        - **Smart Hybrid default (same filesystem):** Create relative symlinks inside `<target>/assets/binaries/<filename>` resolved from `<target>/assets/binaries/` pointing to the immutable versioned file inside Meta-Kit — under the default sibling `../instances/<slug>/` layout, `../../../../<meta-folder>/deliverables/instance-kit/assets/binaries/<filename>` (in general, `../../<relative-meta-path>/deliverables/instance-kit/assets/binaries/<filename>`) — so multiple Instances avoid disk bloat while future `/evolve` retraining (`-v1.1.<ext>`) leaves earlier Instances untouched.
        - **Full Copy (when selected by `instance-kit.md`, user override, or cross-filesystem constraints):** Copy the listed binary files directly into `<target>/assets/binaries/`.
        - Verify every required binary exists and matches its SHA-256 checksum recorded in `assets/manifest.json`.
     3. **Stamp Instance metadata:** Compute the clean relative path from `<target>/` back to this Meta-Kit folder (for example, `../../meta`):
        - Stamp **both** `<target>/docs/status.md` and `<target>/docs/instance-feedback.md` with `Instance slug: <slug>`, `Instance Kit version: <X.Y.Z>`, and `Source Meta-Kit path: <relative-meta-path>`.
        - Stamp `<target>/docs/status.md` additionally with `Created: YYYY-MM-DD` and `Status: active` (leaving `Completed date:` and `Verdict:` untouched in `<target>/docs/instance-feedback.md` for the final wrap-up step).
     4. **Initialize silent local Git:** If `git` is available, run `git init -b main` inside `<target>/` (reusing effective Git identity without prompting for a remote), verify `git check-ignore` covers `docs/secrets/` (and `assets/binaries/*` when binaries exist), and create the initial local commit (`Source: assistant`) recording the pristine spawned Instance.
   - **Host-sandbox fallback (AI host restricts writing outside the Meta-Kit repository root):**
     - Do not fail silently or write partial files. Output **one exact, self-contained shell script block** that creates `<target>/`, copies lightweight files (excluding `.git`, `docs/secrets/`, and `assets/binaries/*` payloads), creates the Smart Hybrid symlinks resolved from `<target>/assets/binaries/` (or Full Copy per policy), verifies SHA-256 checksums, stamps `docs/status.md` and `docs/instance-feedback.md`, and initializes silent local `git init -b main` + initial commit.
     - Update `docs/living/status.md` (`Waiting for user: run sandbox spawn script for <slug> at <target>/ and reply done`, `Next action: register <slug> in docs/living/instances.md once user confirms`), commit with `Source: assistant`, and invite the user to run that command in their terminal and reply `done` (`انجام شد`) before marking the Instance active in `docs/living/instances.md`.

## 3. Register Instance and hand off

5. Once `<target>/` is verified (directly on disk, or via user confirmation/output after running the sandbox fallback script):
   - Append the next sequential row to **`docs/living/instances.md`** (`# | <slug> | <relative-or-overridden-path> | <X.Y.Z> | YYYY-MM-DD | active | — | <short note>`).
   - Update **`docs/living/status.md`** (`Waiting for user: none`, dated history entry; during Major versions `vX.0`, mark `✅ /new-instance` once the first Instance is spawned; keep `Current focus:` and `Next action:` clear for running the Instance or spawning another).
   - Commit with `Source: assistant` and push if backup is enabled.
6. Hand off in the conversation language stating clearly:
   - Exact spawned Instance folder path to open in your AI host (and `<target>/docs/` in Obsidian),
   - Where to place this run's concrete input (`<target>/input/`),
   - The **exact first custom step command** from `docs/living/pipeline.md` to run inside the Instance (starting directly at Step 1 with baked-in languages and zero `/start`),
   - A reminder that once the Instance completes its final wrap-up step (filling `<target>/docs/instance-feedback.md`), you can return here and run **`/evolve <slug>`** to upgrade the Instance Kit.
   - Updated Progress Rail and standard command footer.
