# Recurring Workflow Examples

Meta-Kit is designed for recurring multi-instance workflows where you build one hybrid **Instance Kit (`کیت مصداق`)** and execute it repeatedly across new inputs while evolving it from real feedback. These four clean-room archetypes calibrate how `/rules`, `/pipeline`, and `/build` structure `assets/` and custom Two-Boundary step commands. Adapt them freely to your own craft.

## 1. Forked Software Client Upgrade

- **Recurring task:** Upgrade a customized client fork every time the upstream project cuts a new release while preserving custom features, branding, and behavioral guarantees.
- **Bundled `assets/` inside `deliverables/instance-kit/`:**
  - `assets/rules.md` — Categorized Master Diff Checklist (removed upstream features, custom features to carry forward, systematic branding/config rules, and per-release decision boundaries).
  - `assets/tests/` — Plain-language behavioral test scenarios plus a browser or UI test runner script.
- **Sample custom Instance commands (direct start at Step 1):**
  1. `/delta` — Compare the new upstream release against `assets/rules.md`, surface uncovered new upstream features and conflicts, and pause at a **Human Verification Gate** to decide how each new item should be handled.
  2. `/port` — Execute the converged porting plan using a **strong reasoning model** with a durable Markdown **Build Journal**, stopping at a **Human Verification Gate** for diff and build review.
  3. `/qa` — Switch to a **cost-efficient model + browser/automated runner** to execute `assets/tests/` behavioral scenarios and collect evidence.
  4. `/wrap` — Verify clean `deliverables/`, write the Final Upgrade Report, and fill secret-free `docs/instance-feedback.md` (new upstream changes feed directly into `/evolve` to expand `assets/rules.md` and `assets/tests/`).

## 2. Song Voice Conversion

- **Recurring task:** Convert vocal tracks of new songs into a target voice profile with consistent stem quality, pitch fidelity, and mix balance.
- **Bundled `assets/` inside `deliverables/instance-kit/`:**
  - `assets/rules.md` — Accepted audio formats, sample-rate/LUFS targets, default pitch/index parameters, and mixing invariants.
  - `assets/tools/` — Stem separation, cloud GPU runner, and final audio-mix helper scripts.
  - `assets/binaries/` + `assets/manifest.json` — Immutable versioned trained voice weights (for example, `singer-v1.0.pth` and `singer-v1.0.index`) linked via Smart Hybrid default on spawn.
  - `assets/tests/` — Human ear verification rubric (artifact check, timing alignment, vocal-to-instrumental balance).
- **Sample custom Instance commands (direct start at Step 1):**
  1. `/separate` — Split input track into vocal and instrumental stems; pause at a **Human Ear Gate** to approve stem cleanliness.
  2. `/enhance` *(optional)* — Run vocal cleanup/de-reverb when raw stems have bleed; pause at a **Human Ear Gate**.
  3. `/voice-swap` — Switch execution mode to **Cloud GPU** using versioned model weights from `assets/manifest.json` with a Build Journal; pause at a **Human Ear Gate** (re-runnable with tweaked parameters).
  4. `/mix` — Recombine converted vocals with instrumental stems using `assets/tools/` and `assets/rules.md`; pause at a **Human Ear Gate** for remix tweaks.
  5. `/wrap` — Export clean final masters into `deliverables/`, record parameter findings in `docs/instance-feedback.md` (informing `/evolve` rule tuning or v1.1 model retraining).

## 3. Book Translation

- **Recurring task:** Translate full-length books or technical volumes into a target language with consistent terminology, natural voice, and clean RTL or LTR typography.
- **Bundled `assets/` inside `deliverables/instance-kit/`:**
  - `assets/rules.md` — Translation register, formatting and RTL typography invariants, footnote rules, and proper-noun conventions.
  - `assets/tests/` — Style/voice rubric, living terminology checklist, and optional formatting linter script in `assets/tools/`.
- **Sample custom Instance commands (direct start at Step 1):**
  1. `/prep` — Extract book-specific proper nouns and chapter map against the shared glossary; pause at a **Human Glossary Gate**.
  2. `/translate` — Translate chapters in structured batches with a Build Journal; pause at a **Human Reading Gate** for tone and accuracy notes.
  3. `/polish` — Switch to a **fresh-eyes editorial model/pass** auditing flow, consistency, and RTL/LTR typography against `assets/rules.md`.
  4. `/wrap` — Compile clean final manuscript into `deliverables/` and log recurring idiom or typography findings in `docs/instance-feedback.md`.

## 4. Subtitle-to-Novel Adaptation

- **Recurring task:** Adapt episodic scripts or subtitle files into cohesive narrative prose chapters with steady voice, pacing, and character continuity.
- **Bundled `assets/` inside `deliverables/instance-kit/`:**
  - `assets/rules.md` — Point of view, narrative tense, dialogue-to-prose transformation rules, and scene-transition conventions.
  - `assets/tests/` — Narrative style guide, character voice sheets, and pacing/continuity rubric.
- **Sample custom Instance commands (direct start at Step 1):**
  1. `/outline` — Convert raw subtitle beats into scene-by-scene narrative outlines; pause at a **Human Plot Gate**.
  2. `/draft` — Write narrative chapters following `assets/rules.md` with a Build Journal; pause at a **Human Reading Gate**.
  3. `/continuity` — Switch to a **fresh-eyes audit model/pass** checking character voices, timeline consistency, and plot details.
  4. `/wrap` — Package clean chapters in `deliverables/` and capture adaptation patterns in `docs/instance-feedback.md`.

## General Applicability Beyond Conversions

The exact same `Meta-Kit` → `Instance Kit` → `Instance` lifecycle applies equally to **non-conversion recurring workflows** whenever you repeat a structured, human-gated production cycle across multiple runs — such as recurring client security or UX audits, serialized podcast/video episodes, recurring course modules, quarterly analytical reports, or repeatable onboarding packages.
