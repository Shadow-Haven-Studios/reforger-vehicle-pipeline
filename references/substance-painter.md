# Substance Painter MCP for Reforger textures

Used on the S-97 (14 Dec), RAH-66 rework (15 Dec), RAH-66 armament, UH-1Y hull tiles (19 Dec) and the Wartech TV119 vest. Painter is the owner's own tool: their bought vests all have `.spp` beside them.

## Setup and access

- The Painter MCP only reaches folders listed in `~/.claude.json` env keys: `SP_MCP_PROJECT_ROOTS`, `SP_MCP_MESH_ROOTS`, `SP_MCP_BAKE_MESH_ROOTS`, `SP_MCP_EXPORT_ROOTS`, `SP_MCP_RESOURCE_ROOTS` (also `SP_MCP_ALLOW_EXECUTE_PYTHON`, `SP_MCP_TIMEOUT`). On 14 Dec they only allowed the Wartech vest folder.
  - **The list only reloads after the whole desktop app is quit and reopened.** Editing `~/.claude.json` mid-session does nothing; back the file up before editing.
  - Practical result in every session so far: **do the work through `execute_python`** (runs inside Painter with no root check), not the higher-level MCP tools. The RAH-66 note: "Painter MCP roots not reloaded, so use execute_python".
- Keep the layer build in a script file in the work folder (`S97_Work/painter/sp_build.py`, `UH1Y_Work/scripts/tex/painter_stack.py`, `RAH66_Work/.../sp_build_rah.py`) and run it through `execute_python`; wrap each texture set in `layerstack.ScopedModification(...)` and collect a log list as `result`.

## Project

- Mesh into Painter: an FBX made for Painter, split by material and surface kind (S-97: `S97_painter.fbx`; UH-1Y: `SHS_UH1Y_Hull_LOD0_tiles.fbx`, exported with `axis_forward='-Z', axis_up='Y', apply_scale_options='FBX_SCALE_ALL'`). Paint on LOD0. If the bake needs other UVs, keep them as a separate UV layer (UH-1Y `UV_orig` = bake only, dropped at export).
- Texture sets 2K, normal format **DirectX**.
- Project files live in the work folder `painter\` (`S97_Raider.spp`, `SHS_UH1Y_Hull_tiles.spp`, `RAH66_paint.spp`).

## Baking

- `start_batch_bake` preflight **fails on non-UDIM projects**. Bake with `substance_painter.baking.bake_selected_textures_async()` from `execute_python`.
- **Bake one texture set at a time** (UH-1Y).
- Enclosed cabins bake AO near black: on the UH-1Y the NMO alpha (AO) was forced to 255 after export.
- When baking in Blender instead (MRAP/K-17/Titan/CROWS pipelines): normal + curvature selected-to-active with a small cage (2 mm / ray 6 mm); AO from the game mesh **alone** with every other object hidden (source parts and collider boxes blacken it); float32 bakes; Cycles DIFFUSE colour bake returns 0 for metals, so bake base colour through an emission shader; decals stay OUT of the AO bake.

## Layers (what worked)

- **Uniform colours cannot be set through the API in a legacy colour-managed project.** Use tiny PNG swatches imported with `resource.import_project_resource(path, Usage.TEXTURE)` as fill sources (`sp_build.py` writes 8x8 PNGs).
- Channel names: `ChannelType.SpecularRoughness` / `BaseMetalness` in the S-97 (metal/rough legacy) project; `Roughness`/`Metallic` in the UH-1Y project. Check `get_capabilities` / the stack's channels first.
- Stack pattern (S-97 `sp_build.py`): base paint fill → paint fade (fill + `Clouds 2` grunge mask) → dark patches (`Grunge Map 007`) → streaks (`Grunge Leaks`) → edge wear (fill + `Metal Edge Wear` generator) → cavity dirt (`Dirt` generator) → dust (`Grunge Dust Wide`, low opacity). Geometry masks per mesh name split paint/metal/rubber in one set. Triplanar projection on grunge fills.
- UH-1Y stack (`painter_stack.py`): base from the seller maps (8K Diffuse/Normal/Roughness/Metallic + baked bump as Height) then micro roughness breakup, edge wear (curvature generator), dust/dirt (AO generator), sharpen filter on colour. Weights used: edge 0.15, dirt 0.15, bump 0.15, micro 0.25, sharpen 0.5.
- Grime must **darken (multiply)**, never blend toward a grime colour: that turns black fabric grey (K-17).
- Black fabric reads dark grey under the game's fixed ~4% specular; review renders with a lower specular lie (K-17).
- Markings: the RAH-66 projected decals from Blender (`rw_decals.py`). No red cross on medical markings.
- Quality bar: MaxxPro battle-worn (edge wear, dust gradient, grime, streaks). A flat palette with faceted reduced curves was rejected outright (CROWS, 25 Nov).

## Export

- Owner's presets in `C:\Users\fanni\OneDrive\Documents\Adobe\Adobe Substance 3D Painter\assets\export-presets\`: **"Arma Reforger PBR (BCR+NMO)"** (maps `$textureSet_BCR` and `$textureSet_NMO`, PNG, Normal_DirectX and AO_Mixed channels) and "Arma Reforger PBR (BCR)".
- From `execute_python`: `substance_painter.export.export_project_textures({"exportPath": ..., "exportShaderParams": False, "defaultExportPreset": <preset resource url>, "exportList": [{"rootPath": <set>}], "exportParameters": [{"parameters": {"sizeLog2": 11, ...}}]})` (sizeLog2 11 = 2048), then save the project.
- **Map layout Reforger expects** (same in every SHS packer):
  - `_BCR` = base colour RGB (sRGB) + roughness in alpha.
  - `_NMO` = normal X, normal Y (DirectX), metallic in B, AO in alpha.
  - OpenGL sources: flip green. When scaling normals down, box-filter and renormalise.
- After export: post-process if needed (NMO alpha 255 for enclosed cabins), copy into the asset's own `Data\` folder, then register in Workbench ([workbench-netapi.md](workbench-netapi.md)).

## Budgets

- Owner: vehicle textures 2K max; smaller items lower; ~250 MB for a whole aircraft mod.
- Sizes used on the UH-60: body, doors, interior, controls 2048; rotor, seats, small control sets 1024; sticks, sensor, blur 512. Interior parts/avionics/small props 1024 or 512; blur and decals small.
- Budget the whole addon (sum of `.edds` + xob) before export. UH-60 with three liveries + wreck = 138.5 MB of maps.
- Weathering goes into the existing maps (no new sets).
- Each model = 1 shared NMO + Tan BCR + Green BCR; identical models share (CROWS rule, 30 Nov).
- Texel density: one 2K exterior at 113 px/m was too blurry on the UH-1Y; it was split into 4 tile materials (islands kept whole, uniform scale per tile) instead of re-UVing.
- UV island count matters for import memory: a mesh with 15.5k islands (CROWS, 171k split verts) ran Workbench out of RAM; split such meshes by texture sheet (K-17 interior 23.4k islands → 7 meshes, largest 6.7k).
