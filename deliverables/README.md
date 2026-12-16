# Deliverables

This Meta-Kit Project produces one complete, versioned hybrid **Instance Kit (`کیت مصداق`)** inside `deliverables/instance-kit/`.

- Every component inside `deliverables/instance-kit/` (the pure-Markdown 4-host workflow shell plus domain `assets/` such as `rules.md`, verification specs/test runners, helper scripts, and optional manifest-backed binaries) is specified first in [docs/living/pipeline.md](../docs/living/pipeline.md) and [docs/living/instance-kit.md](../docs/living/instance-kit.md), then built cleanly via `/build`.
- Heavy binaries under `deliverables/instance-kit/assets/binaries/` are git-ignored by default while `deliverables/instance-kit/assets/manifest.json` stays tracked with immutable versioned filenames and SHA-256 checksums.
- Run `/new-instance [slug]` to spawn clean standalone Instance workspaces in sibling `../instances/<slug>/` from this verified Instance Kit.
