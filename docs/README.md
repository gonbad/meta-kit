# Project vault

Open this `docs/` directory in Obsidian. Everything in this Meta-Kit Project runs inside one workspace, one vault, and a unified version history under `docs/versions/` (staged Major versions `v1/v1.0/`, `v2/v2.0/`, … and lightweight flat Minor iterations `v1/v1.1/`, `v2/v2.1/`, … opened via `/evolve`).

## How the vault is organized

- **[constitution/](constitution/protocol.md)** — Core rules: [protocol.md](constitution/protocol.md) (Shared Core Protocol: analysis rounds, Informed Override, Build Journals, clean-room deliverables, provenance, lessons, defect triage), [workspace.md](constitution/workspace.md) (Kit Family identity, 3-term `Meta-Kit` → `Instance Kit` → `Instance` architecture, Two-Boundary Step Rule, languages, capabilities, Git), [instance-kit-blueprint.md](constitution/instance-kit-blueprint.md) (complete generation, spawning, and audit specification for `deliverables/instance-kit/`), and [examples.md](constitution/examples.md) (4 recurring workflow archetypes + general applicability).
- **`living/`** — Editable converged truth updated after each stage's analysis converges:
  - Project & workflow docs: [status.md](living/status.md), [profile.md](living/profile.md), [sources.md](living/sources.md), [glossary.md](living/glossary.md), [rules.md](living/rules.md), [pipeline.md](living/pipeline.md), [instance-kit.md](living/instance-kit.md), [instances.md](living/instances.md), and [roadmap.md](living/roadmap.md)
  - **`living/method/`** (`متد`) — Standing [conventions](living/method/conventions.md) and `gold`/`avoid` [references](living/method/references.md)
- **`versions/`** — Append-only history grouped by Major line (`v1/`, `v2/`, …): staged Major kickoffs (`v1/v1.0/`, `v2/v2.0/`, …) with sequentially numbered stage subfolders, and lightweight flat Minor iterations (`v1/v1.1/`, `v1/v1.2/`, `v2/v2.1/`, …) ([overview](versions/README.md)).
- **`feedback/`** — Write-only sanitized Meta-Kit feedback notes ([overview](feedback/README.md)).
- **`secrets/`** — Git-ignored local credentials (never committed).

The built hybrid **Instance Kit (`کیت مصداق`)** lives outside `docs/` in root **[deliverables/](../deliverables/README.md)** (`deliverables/instance-kit/`). Spawned **Instances (`مصداق`)** live in sibling `../instances/<slug>/` (default, overridable) and are tracked in [living/instances.md](living/instances.md).

## Commands

`/start` (setup & intake) · `/glossary` (shared vocabulary) · `/rules` (I/O contract & Master Rules) · `/pipeline` (Instance steps, verification & component plans) · `/build` (clean-room Instance Kit build) · `/new-instance` (spawn standalone Instance) · `/evolve` (close version, audit Instance feedback & upgrade Instance Kit)
