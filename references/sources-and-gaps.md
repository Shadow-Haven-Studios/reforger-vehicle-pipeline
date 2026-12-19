# Sources and open gaps

Written 19 Dec 2026. When a fact here and a newer memory file disagree, trust the newer memory file and update this skill.

## Sources mined

- Auto-memory `C:\Users\fanni\.claude\projects\G--Denied-Ground\memory\`: all `reforger-*.md`, `shs-*` vehicle/airframe/Core files, `enfusion-mcp-launches-structures`, `blender-*`, `no-decimation-unless-asked`, `collider-hull-shape-rule`, `steering-wheel-hand-check`, `scripted-vehicle-interior-checks`, `core-systems-live-in-core`, `vehicle-vanilla-clip-fallback`, `unreal-port-backfaces`, `complex-models-limit`, `uh1y-recompiles-owned`, `owner-vest-library-quality-bar`, `shs-mods-push-trap`, `no-clicks-in-user-editor`, `workstation-python-alias-trap`, `shs-structures-reforger-mod`, `test-games-owner-grabs`, `workstation-gate-ask-first`.
- `G:\SHS Modding\Vehicles\Airframe_Work\docs\SHS_Helicopter_Build_Guide.md` and `UH60_Findings_Lights_Sling_Physics_2026-12-08.md`; `Airframe_Work\engine\FINDINGS.md`.
- `K17 Boomerang\PORT_PLAN.md`, `Titan_Work\PORT_PLAN.md`, `Typhoon VDV\README.md`.
- Scripts read: `Mrap_Work\scripts\anim\netapi.py`, `UH1Y_Work\scripts\export\wb.py`, `S97_Work\painter\sp_build.py`, `UH1Y_Work\scripts\tex\painter_stack.py` / `painter_src.py` / `painter_fbx.py`, flight bench `README.md` and `run.sh`.
- SHS-Mods: SHS_VehicleCore folder layout and catalog files (listing only).
- Shared notes: `local_796e7f1d…` (flight bench), `local_0be2da24…\mfd-sensor-camera.md`, this group's Typhoon/Stryker notes.
- Owner's Painter export presets folder (preset names; the `.spexp` is binary, so its exact channel map was read only partly).
- Session transcript search (Painter export call shape, bake call, MCP roots).

## Gaps: steps the sources did not settle

1. **FBX unit**: the K-17 plan says "FBX (cm)", while the UH-60/S-97 scripts export metres with `global_scale 1`. Which the importer requires was never written down. Copy the scripts of the vehicle being extended.
2. **Painter export preset channel map**: preset names and the BCR/NMO file names are known; the exact channel routing inside `Arma Reforger PBR (BCR+NMO).spexp` could not be read (binary). The BCR/NMO layout in substance-painter.md comes from the SHS packers, which match what Workbench accepted.
3. **Painter MCP high-level tools** (`create_project`, `apply_baking_preset`, `export_with_profile`): no session used them successfully on vehicles because the roots blocked the folders; every vehicle used `execute_python`. Whether they work once roots are set is untested.
4. **Ground-vehicle driving tuning** (engine, gearbox, suspension values for wheeled SHS vehicles): no recipe was recorded beyond "inherit from the donor and scale". MRAP checks found suspension/CoM normal.
5. **Smoke key**: Titan notes say Shift+G; a Core comment and the 27 Nov note say LCTRL+G. Check the binding conf.
6. **UH-1Y rotor disc invisible at speed**: cause not found.
7. **Bullets vs mounted parts**: with `SimState None`, whether door guns/mounts still take hits is unchecked.
8. **`UCL_` colliders**: rejected on aircraft, but one MRAP `UCL_VC_wheel` built. Unclear rule.
9. **Many installs are headless-tested only** (seat-switch turret fix, fire-mode key, towing parts, Invictus/RAH loadouts, K-17 boarding sets, UH-1Y armed versions, ground MFD, patient monitor action). Treat their recipes as likely, not proven.
10. **Vehicle sounds**: only copy-and-remap of vanilla `.acp` is recorded; ElevenLabs takes for the K-17 are unpicked; no general sound recipe.
11. **Typhoon VDV**: only a blockout stage exists; no Typhoon-specific lessons.
12. **Publishing to the Workshop**: not covered by any source (only the DS Tool shadowing trap).
13. **Gear/fire-bottle values** (80 km/h, 2 bottles, crew-fired) are Claude's picks the owner has not confirmed.
