# FreeCAD connection and DWG viewing

Verified 2026-12-08 on the local Mac.

## FreeCAD MCP add-on

FreeCAD is 1.0.0. The MCP server package is 0.1.33; its old in-app add-on lacked version reporting. Installed the matching official `v0.1.33` add-on, revision `72ec8af8c2dd44455532c2aed643e93ff9cb7512`, with the previous add-on backed up outside `Mod` under the FreeCAD user-data `MCP-backups/FreeCADMCP-before-20261208` directory. Restarted FreeCAD and activated MCP Addon. Health check: add-on 0.1.33, protocol 6, version check OK, GUI healthy, local-only remote-connection setting preserved. No FreeCAD application upgrade was needed.

## DWG converter

Installed Homebrew LibreDWG 0.14 (GPL-3.0-or-later); this is a local external utility, not shipped project code. FreeCAD's Draft preference `TeighaFileConverter` points to `/opt/homebrew/bin/dwg2dxf`; verified detection before and after restart. Preserve source materials' independent ownership and rights.

Read-only reference: Craig's external `01_Received/DWGS` folder; local path recorded outside Git in `.local/source-directory.json`. All retained derived files belong in the Fives workspace. Never convert in place or save to the external reference tree.

One camera-detail source drawing (9501, revision R00) converted successfully to DXF and opened in FreeCAD as 991 objects. Local retained test output: `exports/dwg-view-test/camera-9501-R00.dxf` (ignored). Converter warnings included material/style classes and skipped hatch handles. This proves basic viewing, not full drawing fidelity, dimensions, layouts or engineering accuracy. Check annotations, hatches and dimensions against the original/approved PDF before using derived graphics in presentations.

## Sources and follow-up

See [source log](../../sources/source-log.md). No third-party viewer, cloud upload or FreeCAD application upgrade was performed. Native DWG-to-FreeCAD automatic import and the remaining source drawings have not been validated; the tested path was explicit local DWG-to-DXF conversion followed by FreeCAD DXF import.

## Kick Off viewing copies

Craig requested Kick Off first and then its lateral view. Matched `KICK OFF 119113-A-0318-4-P-8000-R00.dwg` and `KICK OFF - LATERAL VIEW 119113-A-0318-4-P-0002-R00.dwg` in the read-only source directory. Both converted with exit 0 to explicit ignored workspace outputs under `exports/kick-off/`. Converter diagnostics remain nonempty, so visual/annotation fidelity must be reviewed. The separate `GA KICK OFF` drawing was not substituted for the specifically named Kick Off drawing.

Verified import completion: Kick Off 8000 R00 has 3,146 objects; lateral view 0002 R00 has 11,578 objects. Both native FCStd viewing copies are saved in ignored workspace exports; first drawing is active and lateral view is the next document tab. The GUI operation exceeded its caller timeout but task-status readback confirmed successful completion; no retry or restart was performed.

## Title-block text finding

On inspection of Kick Off 8000 R00, the imported FreeCAD document had no text-bearing objects. Its converted DXF retains 83 TEXT, 149 MTEXT, 321 ATTRIB and 57 ATTDEF entities (including block definitions, not all necessarily visible). FreeCAD Draft preference `dxftext` was false. Therefore the geometry-only viewing copy does not establish annotation fidelity; text was not absent from the converted source. Reimport with text enabled and verify block attributes/title block before presentation use. No importer settings changed during this read-only check.
