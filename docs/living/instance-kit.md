# Instance Kit Contract & Component Manifest

Populated and updated via `/pipeline` (and updated during `/build` and `/evolve`). Defines the complete 6-field contract and component build inventory for `deliverables/instance-kit/`.

## Instance Kit Contract

- **Path & Exact Format:** `deliverables/instance-kit/` *(exact layout and bundled asset types converged in `/pipeline`)*
- **Audience & Voice:** *(Target Instance operator and AI coding agents; baked-in languages and tone)*
- **Core Value / Thesis:** *(What repeatable outcome this Instance Kit delivers cleanly on every run)*
- **Explicit IN / OUT Scope:**
  - **IN:** *(Included workflow shell, rules, tests, scripts, models)*
  - **OUT:** *(Explicitly excluded items)*
- **Structure / Key Components:** *(Summary of `workflow-shell` and `assets/` components)*
- **Agreed Verification Checks:** *(Mandatory Fresh-Eyes Clean-Room Semantic Audit plus agreed component checks)*
- **Heavy Binary Asset Copy/Link Policy:** Smart Hybrid default *(copy lightweight files; relative symlink immutable versioned binaries listed in `assets/manifest.json` on the same filesystem — overridable to Full Copy)*
- **Instance Kit Version:** `1.0.0`
- **Status:** `planned`

## Component Manifest

| Component | Path inside `deliverables/instance-kit/` | Kind | Build Plan Ref | Verification Check | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
