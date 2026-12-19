---
name: reforger-vehicle-pipeline
description: Shadow Haven Studios' Arma Reforger modding pipeline - Substance Painter MCP texturing, Blender MCP prep (LODs, colliders, FBX, EBT animation export), the Enfusion Workbench Net API (netapi.py / wbapi.py on port 5776) and the end-to-end recipe for building SHS vehicles and aircraft (prefabs, seats, get-in clips, turrets, landing gear, flight tuning, Core catalog, test checklist). Use this skill for ANY SHS / Reforger / Enfusion / Workbench work - a new vehicle or airframe, an import, a prefab or .asi edit, a texture pass, a collider or LOD export, a seat or animation clip, a Core system (towing, MFD, sling, fast rope) - even when the request only names one vehicle (MRAP, Stryker, K-17, Titan, Typhoon, UH-60, UH-1Y, S-97, Bell 360 Invictus, RAH-66) or one tool. Read it before the first Blender, Painter or Workbench call of the session.
---

# SHS Arma Reforger vehicle pipeline

Distilled from the SHS vehicle sessions of Nov-Dec 2026 (MaxxPro, RG-33L, Buffalo, Stryker, K-17, Titan, Typhoon, UH-60, UH-1Y, S-97, Bell 360 Invictus, RAH-66) and the owner's corrections. Every rule here cost the owner at least one test round. Facts marked *(unverified)* were never confirmed in game.

## Read first: the owner's hard rules

These are the owner's standing rules. Break one and the owner loses a day. Full list with the owner's own words and the reasons: [references/hard-rules.md](references/hard-rules.md).

1. **LOD0 is always full detail.** Owner, 17 Dec 2026: *"From now on Hard Rule LOD0 is always Full Detail LODs after can be decimated."* Triangulate only, keep source normals. Only LOD1 and lower are decimated, built from the full LOD0.
2. **Never call the enfusion-mcp `wb_*` tools** (`wb_state`, `wb_reload`, `wb_launch`, ...). They launch a second Workbench on the SHS_Structures project. Talk to Workbench only through `netapi.py` / `wbapi.py` on port 5776.
3. **Never import or register while the owner is in play mode.** An import during play hung Workbench and the owner had to kill it.
4. **Ask before closing Workbench**, and **no desktop clicks or keystrokes without asking** (the owner is using the machine).
5. **All animations go through the Enfusion Blender Tools** (`ebt.export_txa`, Workbench builds the `.anm`). Never hand-write `.anm`.
6. **Any vehicle action we did not make a clip for uses the vanilla clip** (owner, 18 Dec). Never a home-made placeholder.
7. **Colliders follow the hull shape and are open at the doors**; doors, ramps and hatches carry their own colliders. Every collider carries a `usage` tag.
8. **Vehicle textures 2K max**, small items lower; whole mod around 250 MB.
9. **Core is the source mod**: weapons, turrets and every shared system (and its graph copies) live in SHS_VehicleCore; vehicles are listed in Core's catalogs. Each airframe is its own mod.
10. **Commit only when asked. Full Python paths only** (`C:\Users\fanni\AppData\Local\Programs\Python\Python313\python.exe -I`; never `python3`/`py`).
11. **Renders/videos and an owner pass before every stage moves on; install only on an explicit go-ahead.** Report exactly what is installed, staged and tested.
12. Lock-on missile guidance is out of scope for this skill.

## Which reference to read

| Task | Read |
|---|---|
| Texturing, bakes, export presets, budgets | [references/substance-painter.md](references/substance-painter.md) |
| Any Blender work: safety, LODs, colliders, naming, FBX export, EBT export | [references/blender.md](references/blender.md) |
| Talking to Workbench, importing, registering, logs, script reload, play mode, dedicated server, headless tests | [references/workbench-netapi.md](references/workbench-netapi.md) |
| A new vehicle end to end (source to prefab) | [references/vehicle-build.md](references/vehicle-build.md) |
| Seats, get-in/out clips, anchors, graphs, .asi, events, doors | [references/seats-and-animation.md](references/seats-and-animation.md) |
| Turrets, weapons, weapon groups, seat switch, mounted-part physics | [references/turrets-and-weapons.md](references/turrets-and-weapons.md) |
| Helicopters: rotors, landing gear, flight tuning, lights, MFD/camera, sling, fast rope | [references/aircraft.md](references/aircraft.md) |
| Core systems, catalog, towing/winch, GM labels, Enforce script traps | [references/core-systems.md](references/core-systems.md) |
| Before calling anything done | [references/test-checklist.md](references/test-checklist.md) |
| Where each fact came from, and the open gaps | [references/sources-and-gaps.md](references/sources-and-gaps.md) |

The deepest single source is the UH-60 build guide: `G:\SHS Modding\Vehicles\Airframe_Work\docs\SHS_Helicopter_Build_Guide.md` (plus `UH60_Findings_Lights_Sling_Physics_2026-12-08.md` beside it). Read it when building an aircraft.

## The pipeline in one page

1. **Survey the source** (bought/supplied model; never edit the delivered file, work on copies). Inventory tris, parts, materials, UVs, scale, axes; compare with real dimensions; note what is modelled open/closed and what is missing. Licence questions the owner already settled are not re-asked.
2. **Work folder** `G:\SHS Modding\Vehicles\<Name>_Work\` with `scripts\`, `renders\`, `approved_<date>\` (freeze every passed stage there), `backup\`, `stage\`. Addon in `F:\Lucalis Git\SHS-Mods\<SHS Mod>\` (the owner creates it; check which copy Workbench loads).
3. **Blender prep, stage by stage, each shown to the owner:** split into parts by role, Reforger axes (front +Y in Blender, which is Enfusion forward), real scale, rig with vanilla bone names and frames, seats and step points.
4. **LODs and colliders:** LOD0 = full source. LOD1+ decimated per part from LOD0. Hull-shaped `UCX_VC_`/`UCX_VS_` slabs with real openings, `UTM_FG_` FireGeo, each with `usage` and a gamemat-named material. Prove with rays.
5. **Textures:** Substance Painter via the MCP (`execute_python`), BCR + NMO, DirectX normals, 2K max. Bake normal/AO; keep smooth normals.
6. **Import:** register PNGs → write emats with the GUIDs Workbench wrote → register emats → write xob metas → copy meta before FBX → `ExportFBXResource` → read `console.log` for `(E)`.
7. **Prefab:** child of the nearest vanilla vehicle; reuse inherited GUIDs to override; `m_aAuthoredLabels + { }`; full seat override blocks; empty unused donor slots; re-position every inherited point.
8. **Animation:** poses and clips solved in Blender, audited, shown as video, exported through the EBT, events added, `.asi` lines for every seat; vanilla clip on every line we did not author.
9. **Systems:** turrets/weapons in Core, gear, flight tune on the headless bench, MFD/camera, towing, catalog entry in Core, GM image.
10. **Test:** layer scan, Dedicated Server Tool run, the checklist. State what is untested.
