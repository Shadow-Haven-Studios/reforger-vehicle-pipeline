# Blender MCP for Reforger assets

## Safe use

- The owner keeps their own Blender windows open on the same machine. Heavy work runs **headless** in a separate process: `"C:\Program Files\Blender Foundation\Blender 5.3\blender.exe" -b --factory-startup --python <script>` (or `-b <file> -P <script>`). `execute_blender_code_for_cli` fails here (no BLENDER_PATH).
- Use the live Blender MCP (`mcp__Blender__*`) only for inspection or small edits in a file the owner is working in; inspect before changing; never destructive changes without confirmation.
- **One heavy job at a time** (UH-60 scenes 10–13 GB each). At most two light jobs (single gun file). Run sequential batches in one background loop. Stop only your own `-b ... -P` processes by PID/command line; never `taskkill blender.exe`.
- **Keep owner-placed parts**: rebuild only the objects named in the request; record each old object's `matrix_world` and reapply it; never reset a whole collection that holds hand-placed parts.
- Never edit the delivered source file; split into a work `.blend`. Freeze each passed stage (`approved_<date>/`). Before re-exporting a live model, export the live source unchanged and compare with the live FBX: the newest `.blend` is not always what is live (UH-60 `gear_v3` had seats 25 cm back; `Airframe_Work\flir\cmp.py` compares).
- Blender 5.3 is the owner's; the K-17/hook script needed Blender 5.0 once (note in shs-towing-winch). The generic Blender skills in `~/.claude/skills` (blender-director etc.) are for modelling style; this file covers the Reforger specifics.

## Frames, axes and scale

- Enfusion forward = Blender **+Y**; Blender (x right, y fwd, z up) → Enfusion (x, z, y). Some work blends build with front = -Y (vehicle left = +X) and rotate 180° before export: know which one your file uses.
- Real scale, ground at z 0, origin at mid-length for ground vehicles, **mast on the origin** for helicopters. Measure against a real three-view; never eyeball a perspective render. Sources were off: UH-60 15% oversize, Buffalo 7% small, Titan ~4% short, S-97 ~1.9 units long.
- Derive vehicle left/right from the hull (hatches, periscopes), never assume.
- Weapon/attachment bones point **+Y with roll 0**, or attached weapons come out tilted 90°.
- Bones the engine reads as frames must carry the **vanilla bone frames**: identity frames stood the UH-60 main rotor on end. UH-1H values: hull `v_rotor` local X = up; rotor-part `v_rotor` = (X, Z, -Y); rotor-part `v_root` = 180° about (0,1,1); stepIn points face the aircraft. A canted tail fan needs `v_rotor` X on the true disc axis (the graph spins a tail rotor about X, a main rotor about Z). Read frames from a vanilla xob with `Airframe_Work/scripts/vworld.py <xob> bones`.
- **Rename every bone the donor's clips drive by name** (doors, cyclic, collective, pedals → `v_<type>_...`): the UH-1H clips moved our same-named door bones and the pilot door vanished.

## Rig

- Vanilla names where the engine reads them: `v_root > v_body`, `v_rotor`, `v_tail_rotor`, wheel bones, `pilot_idle`, `copilot_idle`, `driver_idle`, `stepIn_*`, `stepOut_passanger_*` (vanilla spelling), `passenger_NN_idle`. Ground vehicles reused MaxxPro bone names (RG-33L, Titan); slots `v_turret_slot`, `v_winch_slot`.
- Rigid weighting, one bone per part; every vertex needs a bone. Split pedals by island, not height. Levers and handles get their own bones (hub moves, base plate stays).
- Prove nothing stretches: pose every bone, check edge lengths (UH-60 worst 0.002 mm).
- Hinges: fit each hinge to the hull edge and check both poses (RAH-66 bay/gear doors hung 6–31 cm off). Find the model's own gear bay before fitting a fold (Invictus). Left doors open with a negative axis angle (Titan). Engine open sign = minus the Blender right-hand angle about bone Z (S-97/RAH/Invictus scripts).
- Moving an appended armature does not move its (unparented, armature-modifier) meshes: set the meshes' `matrix_world` too.
- Far LODs need vertex group names too (RG-33L LOD3/4 doors froze at range).

## LODs

- **LOD0 = full source mesh**, triangulated only, source normals kept. Never decimated, never "lighter".
- LOD1+ built from the full LOD0, decimated per part (decimating a joined mesh shreds it). After each collapse, flip turned-over faces back to the facing of the nearest LOD0 face (Titan hull LOD1: 1,581 turned back).
- Decimation traps: remove the `custom_normal` attribute first, keep rotor blades and tiny panel islands whole, then `set_sharp_from_angle` (32°) or buttons render as cylinders. Protect UV seam/open-edge verts (decimate vertex group) on near LODs of lettered parts or lettering drags across seams. Collapse stalls on some closed hub parts: rebuild them (hull or voxel remesh, project UVs back). Protect thin rods (grab bars) and controls the hands grip (Titan steering wheel became a jagged slab). Remove loose verts (Titan FBX 86 MB until removed).
- Keep interior shells and engines in far LODs or the sky shows through.
- Counts used: UH-60 hull 201k/74k/35k/11k/3.9k; Titan hull 82.9k/34.4k/19.3k/10.5k/5.3k; K-17 341k/158k/48k/15k.

## Back faces (Unreal / seller sources)

- Enfusion culls back faces; Blender renders both sides, so review renders hide holes. Review in EEVEE with backface culling, not Cycles.
- Unreal packs were two-sided: run a ray visibility test per LOD (`Titan_Work/scripts/tt_backface.py`, `tt_bf_show.py`; K-17 `bf6.py` 828 eye points × 1500 rays). Fix real gaps with closure panels; inward-facing seller parts get flipped (RAH-66 `rw_facing_probe.py`, `rw_inv_probe.py` signed volume per closed island). The Titan "reversed copy" fix looked bad and was reverted: the real cause there was LOD0 decimation.
- Interior parts poking through the hull: after any interior change render the exterior from several angles; six-direction escape-ray test per interior part (K-17). Tessellate large flat liner quads before any hull warp.
- Wrecks: give the skin an inner wall (solidify 2 cm, `thickness_clamp=1`).

## Colliders

Names and layers:

| Prefix | Use | `usage` custom property |
|---|---|---|
| `UCX_VC_*` | convex, VehicleComplex | `VehicleComplex` |
| `UCX_VS_*` | convex, VehicleSimple | `VehicleSimple` |
| `UTM_FG_*` | trimesh hit geometry | `FireGeo` |
| `UCS_FG_*` / `UBX_FG_*` | capsule / box internals (engine, gearbox, fuel tank) | `FireGeo` |
| `UCX_P_*` | projectile body (elongated convex) | `Projectile` |
| buildings `UTM_*` | building collision | `BuildingFireView` |

- **Every collider needs `usage`**, exported with `use_custom_props=True`. A LayerPreset typed only into `.xob.meta` is thrown away on the next import. An untagged collider collides with its own vehicle on the driver's machine only: rubber-banding on dedicated servers (UH-60 hull, CROWS boxes on MRAPs). Turrets, guns, mounted parts: `FireGeo` only.
- **Every collider needs a material named `<gamemat>_<GUID16>`** (e.g. `metal_CE9253778DD8FBDE`, `SHS_MaxxPro_Hull_CBD072206831497B`) or Workbench assigns the dead `material/metal.gamemat`.
- **Hull-shaped**: separate wall, roof, floor, pillar slabs with real openings; doors/ramps/hatches/windows have their own colliders weighted to their bones. A single convex over a cabin is a box. Prove with rays: every open doorway passes, every closed one hits, plus hole scans. Live heli colliders close every window: carve them out for a wreck.
- Floor colliders match the visible floor to the millimetre (UH-60 cabin 0.676).
- **Wheel and landing-gear colliders start above full stroke** or the springs never load.
- Skid aircraft: the vanilla door accessibility trace box (0.2–1.6 m up) hits skid colliders; override the box (UH-1Y 0.30–1.60 m).
- Import rejects:
  - Workbench welds points closer than ~5 mm, then rejects folded convex hulls ("Face is degenerated ... Collider is not valid") and **deletes their GeometryParams from the meta**. Grid-snap/weld 8–25 mm and triangulate (`Airframe_Work/scripts/export/colfix.py`); `bmesh.convex_hull` + `dissolve_limit` makes non-planar ngons.
  - Sliver triangles (altitude < 0.34 mm) drop the convex (`nosliver()` in `rgw_fin.py`).
  - `UCL_` cylinders/capsules fail ("Invalid collider"): use `UCX_`. `UCS_` capsules must be elongated (a sphere gives "Capsule has wrong extents") and not slanted in two axes. *(One MRAP wheel `UCL_VC_wheel` did build; treat UCL as unreliable.)*
  - Trimesh FG pieces under ~40k tris each (bigger ones were silently dropped on buildings).
  - The importer merges same-layer trimeshes on one bone into one collider (names vanish, gamemats survive): check vertices, not names.
- FireGeo layout for aircraft: copy vanilla `UH1H_base` (see [aircraft.md](aircraft.md) for gamemat GUIDs and hit-zone colliders).
- Blender object names are global: strip `.001` suffixes at export (one fresh file load per model) and purge orphan meshes and gamemat-named materials before export.
- UCX meshes render as white boxes: hide colliders in review renders.

## FBX export to Enfusion

Same settings everywhere (UH-60 `export/hull.py`, `parts.py`):

```python
bpy.ops.export_scene.fbx(filepath=..., collection=..., use_custom_props=True, add_leaf_bones=False,
    bake_anim=False, path_mode='STRIP', mesh_smooth_type='OFF', use_tspace=False)
```

- LODs as `<part>_LOD<k>` objects/collections; the xob holds all LODs, colliders and bones.
- Units: the K-17 plan says FBX in cm; the S-97/UH-60 scripts export metres with the settings above. *(Unverified which is required; copy the scripts of the vehicle you are extending.)*
- Read every export back (re-import in a clean scene, compare verts/bones/weights: `verify.py`, `bf_fbxchk.py`).
- Round-trip a live FBX without the source blend: import with `ignore_leaf_bones=False` (else zero-length bones drop and weights move), set `usage`, export with the same settings, compare per vertex.
- Smooth/weighted normals; faceted reduced curves were rejected.

## Animation export through the EBT

- Addon: `%APPDATA%/Blender Foundation/Blender/5.3/scripts/addons/EnfusionBlenderTools` (`txa` submodule). Needs a running Workbench (it sends frames over the Net API and Workbench writes the TXA and builds the `.anm`). Export only when Workbench is not in play mode and the owner gave the slot.
- Operator `ebt.export_txa`; set the primary armature (`ebt_txa_armature_primary`) and the export profile (`.apr`) per action entry. Character profiles used: `103_FullBodyABS_IKTargets` (crew, carries IK target tracks), `101_FullBodyABS` (gunner aim), `510_FeetIKTargets`, `501_IK` (weapon hand IK).
- Vehicle-bone clips: write your own `.apr` profiles (Scene_Root "TRG" + genFn `generateSceneRootMB`, `v_root`, `v_body`, then bones "TRA") into a folder named `export_profiles`, add it in-session with `operators.get_addon_preferences().profilesfolders.add().profile_folder = ...`.
- Additive clips: set `diff_pose_name` and `diff_pose_frame` on the action's export entry.
- **The EBT exports no events.** Add a `$events { #event <frame> "<Name>" "AnimSrcEventGeneric { ... }" <UserInt> 0 "" 0 }` block before `$custProps` in the exported `.txa`; Workbench builds them in. See [seats-and-animation.md](seats-and-animation.md).
- Reading a TXA: inside `$frame N {}` a missing `#t`/`#q` means "same as that bone's FIRST key", not the previous frame (`Titan_Work/scripts/anim/tt_ebt_verify.py`).
- If an old EBT fails with "Missing export profile", the 27 Nov launcher session rebuilt the exporter call: `GetAnimationExporProfileChannelsInfo` then `ExportTXAResource` over the Net API. Use the operator first.
- Crew rigs used: `ISV_Character_Anim.blend` (UH-60 crew scene `crew/s.py`); BI reference rigs in `Vehicle armaments\Work\BI_Reference\`. Fill helper-bone parents from `ch.data.bones` before posing (59 helper bones have no parent in the clip profile and mangle the jacket).
