# 0001 — Separate engineering geometry from presentation scenes

Status: accepted project direction from Craig's setup request; detailed exchange format pending.

FreeCAD holds source geometry; Blender holds presentation scenes, materials, lighting, cameras and animation. Keep native source files separate from generated exports/renders. Record units, axes, tool versions and source revisions at every transfer. Choose an exchange format only after a representative round-trip check. This preserves editability and makes presentation assumptions traceable.
