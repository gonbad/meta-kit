# Project versions

All append-only Meta-Kit version history lives here, grouped by **Major line** (`v1/`, `v2/`, `v3/`, …), with every version folder matching its Git branch (`v1.0`, `v1.1`, `v2.0`, `v2.1`, …):

- **Major versions (`vX/vX.0/`, e.g., `v1/v1.0/`, `v2/v2.0/`):** Staged releases used when creating the first **Instance Kit (`1.0.0`)** or performing a major architectural redesign (`2.0.0`, `3.0.0`, …). Contains sequentially numbered stage subfolders (`01-intake/`, `<NN>-glossary/`, `<NN>-rules/`, `<NN>-pipeline/`, `<NN>-build/`, `<NN>-closeout/`). In `v2.0+`, unchanged stages can be skipped cleanly (`⏭️`) without creating empty folders.
- **Minor versions (`vX/vX.Y/` where `Y > 0`, e.g., `v1/v1.1/`, `v1/v1.2/`, `v2/v2.1/`):** Lightweight flat folders opened via `/evolve` for feedback-driven Instance Kit upgrades (rule additions, step adjustments, verification upgrades, helper script fixes, or model retraining). Each folder holds `00-evolve-input.md`, numbered analysis rounds (`01-analysis-evolve.md`, …), any Build Journal (`NN-build-journal-*.md`), and the build report (`NN-build-report.md`).
