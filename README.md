# Fives — Nucor furnace presentation material

Create clear presentation material for the Nucor furnace using **FreeCAD** for source geometry and **Blender** for presentation scenes, stills and animation.

Start with [agent guidance](AGENTS.md), [backlog](docs/backlog.md), [workflow](docs/wiki/workflows/presentation-pipeline.md), [handoff](docs/handoff.md) and [memory wiki](docs/wiki/index.md).

| Path | Intended content |
| --- | --- |
| `cad/` | Native FreeCAD models and model notes |
| `blender/` | Native Blender scenes |
| `assets/` | Cleared textures, images and supporting assets with provenance |
| `presentations/` | Presentation sources and storyboards |
| `tools/` | Reusable modeling/export/render helpers |
| `docs/` | Requirements, decisions, references and project memory |
| `exports/`, `renders/` | Ignored generated output |

Remote: `git@github.com:cwinbama/fives.git`. Initial baseline: `main`; subsequent work uses scoped `codex/` branches.

External furnace drawings are available as read-only references. FreeCAD MCP and a representative local DWG-to-DXF viewing test are verified; see [setup evidence](docs/wiki/workflows/freecad-dwg-setup.md). No presentation model or CAD-to-Blender round trip is verified. Confirm audience, model scope and deliverable format with Craig.
