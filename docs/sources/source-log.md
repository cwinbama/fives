# Source log

Accessed 2026-12-08.

| Source | Type/status | Supported claim and application | Limits |
| --- | --- | --- | --- |
| Craig's setup request, 2026-12-08, current chat | User requirement / accepted | Use `git@github.com:cwinbama/fives.git`; initial commit; Nucor furnace presentation material with FreeCAD and Blender | No furnace specifications or assets supplied |
| [Uros AGENTS](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/AGENTS.md) | Published primary policy / inspected | Project onboarding, registration and durable memory | Does not certify runtime compliance |
| [Manifest](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/standards/manifest.json) | Published primary policy / inspected | Release 1.8.0, pinned revision `7056216880fdbedf050667e6f1ca642662f46cf0` | Recheck for future assignments |
| [Operating standard](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/standards/repository-operating-standard.md) | Published primary policy / inspected | Initial commit naming, Git checkpoints, provenance and commercial rights | Project-specific verification still required |
| [Registration](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/standards/agent-registration-and-reconciliation.md) | Published primary policy / inspected | Local draft allowed without delivery access; acceptance is distinct | No Uros acceptance yet |
| [Agent template](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/templates/AGENTS-template.md) and [memory template](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/templates/memory-wiki.md) | Published templates / adapted | Root guidance and curated wiki layout | Documentation adoption only |
| [Secrets](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/security/secrets.md) | Published primary policy / inspected | Keep secret values outside Git | No credential provisioning or recovery audit performed |

## FreeCAD/DWG setup — 2026-12-08

- [FreeCAD MCP official release](https://github.com/neka-nat/freecad-mcp/tree/v0.1.33), primary source, inspected release `72ec8af8c2dd44455532c2aed643e93ff9cb7512`: matching in-app add-on required; local health independently verified after restart.
- [FreeCAD DWG documentation](https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/FreeCAD_and_DWG_Import.md), archived official documentation, inspected: DWG support uses external conversion; installed FreeCAD 1.0 importer independently confirmed LibreDWG support.
- [Homebrew LibreDWG formula](https://formulae.brew.sh/formula/libredwg), primary package documentation, inspected: converter utilities and GPL-3.0-or-later license. Web listing reports a newer version; this machine's Homebrew installed 0.14, verified with `dwg2dxf --version`.
- Craig's current-chat instruction: external `01_Received` source directory is strictly read-only; retained artifacts belong in the Fives workspace. Local test read one camera-detail drawing; no source files modified. Fidelity remains unverified because conversion reported warnings.
