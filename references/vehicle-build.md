# Making a vehicle in Enfusion, end to end

Stage order that every SHS vehicle followed. Show renders or a video at the end of each stage and wait for the owner's pass; freeze the passed files in `approved_<date>\`. Templates to copy: UH-60 (`Airframe_Work`, helicopters), MaxxPro/RG-33L/Buffalo (`Mrap_Work`, wheeled with turret), K-17 (`K17 Boomerang\PORT_PLAN.md`, 8x8 APC with Core turret), Titan (`Titan_Work\PORT_PLAN.md`, 4-door truck from a DG/Unreal pack), S-97/Invictus/RAH-66 (script-driven aircraft parts).

## 0. Before starting

- Which mod? Airframes = own mod each; ground vehicles = own mod (SHS MRAP, SHS Stryker, SHS K17, SHS Titan). Core (`F:\Lucalis Git\SHS-Mods\SHS_VehicleCore`, GUID 6AF40CB78A2C3AB9) is a dependency. The owner creates the addon; confirm which copy Workbench loads (OneDrive `ArmaReforgerWorkbench\addons\` vs `F:\Lucalis Git\SHS-Mods\`).
- Look in the owner's places before saying a model is missing (`C:\Denied Ground\Content`, `G:\SHS Modding\Vehicles`, `G:\Vehicles`).
- Unreal/DG sources: export headless from a scratch `.uproject` copy (`Titan_Work/ue_scratch`, `Mrap_Work` MaxxPro export, `-run=pythonscript`); Denied Ground itself is never opened. Ask for the workstation slot first.
- Warn up front that scripted detail tops out at blockout quality for complex vehicles.

## 1. Survey (stage 0)

Inventory objects, tris, bounding boxes, materials, UV sets, bones, images; unit scale, negative scales, non-manifold, modifiers; compare with real dimensions; texture set names and what each livery changes; what is modelled open/closed; what is missing (hook, handles, interior). Write a `PORT_PLAN.md`.

## 2. Split (stage 1)

- Copy, never the delivered file. Bake modifiers, apply transforms, fix flipped normals, Reforger axes, real scale.
- Split by role: hull, each door/hatch/ramp, moving windows, seat groups, controls per side, wheels, turret (yaw) / gun (pitch) / launchers, rotors, interior, cockpit. Map seller names to roles; island vertex counts as fingerprints. Pack meshes of thousands of loose fragments: split by geometric cut and check with renders (Titan).
- Interiors: owner's choice (MaxxPro kit reused for RG-33L/Buffalo; K-17 built to photos part by part). Fit parts to a ray-cast inner envelope; face every screen/seat to its operator with an explicit yaw helper; BVH clipping scan of interior vs exterior; close-ups at the joints.

## 3. Rig, seats, colliders (stage 2)

See [blender.md](blender.md) (bones, frames, colliders). Seats: fit a soldier to the seat before fixing seat bones (helmet clearance; Titan cab was too low, ribs flattened + ×1.038 scale). Step-in bones on the ground at the door entry, facing per the clip frame 0; step-out bones on the real floor.

## 4. Poses and animation (stage 3+)

See [seats-and-animation.md](seats-and-animation.md). Order: rest poses → control motion → gunner aim → troops → idles → boarding per lane → doors by hand → crew boarding → unconscious/dead. Every clip audited (in-betweens, full scene, hands, joints) and shown as video before export.

## 5. LODs, FireGeo, rotors, wreck

- LOD0 full; LOD1+ per part from LOD0 ([blender.md](blender.md)).
- FireGeo layout copied from the nearest vanilla vehicle; each piece on its bone; < 40k tris; doorways open.
- Wreck (if the owner asks): own model with damage story, inner walls, per-part far LODs, colliders carved, optional blood layer (maroon, glossy, pooled; MRAP wreck waited on BI's answer about blood). Wired via `SCR_WheeledDamageManagerComponent > hit zone SCR_FlammableHitZone Hull > m_pDestructionHandler > m_sWreckModel` (LAV25 pattern). The engine deletes wheels/turret when the hull dies, so armed variants needed whole-wreck models (MRAP).

## 6. Textures

[substance-painter.md](substance-painter.md). Tan + Green per ground vehicle (one NMO shared); liveries for aircraft swap only exterior maps.

## 7. Export + import

FBX settings and read-back in [blender.md](blender.md); import flow in [workbench-netapi.md](workbench-netapi.md). Ask first. Folder layout: `Assets/Vehicles/<Wheeled|Helicopters>/<Name>/<Part>/` with the model and its own `Data/`; turret/weapon parts in Core `Assets/Vehicles/<System>/` or `Assets/Weapons/...`.

## 8. Prefab

Generate prefabs from a script (`prefab/gen.py`, `s9a_prefabs.py`, `tt_prefab.py`, `rah_prefab.py`, `inv_wb.py prefab`) with fixed GUIDs, a written-files list, and a dry diff against the live file. Never hand-patch only the live file: generators must match what is installed.

**Inherit from vanilla:**
- Helicopters: child of `UH1H_base.et {D03C0F6044DB5208}` (Mi-8 for a wheeled twin pattern; UH-60/Invictus/RAH/UH-1Y/S-97 all on UH1H_base). Rotor parts children of `VehPart_UH1H_rotor_main_base` / `_tail_base`.
- 8x8/APC: LAV25_base child (Stryker, K-17); Core turret = `LAV25_turret_base` child. K-17 plan first named BTR-70 for the driving model; installed on LAV25.
- MRAPs: M923A1-based prefab with the Stryker graph; Titan uses the Stryker graph unchanged (doors Ia 0-3 = SeatType Ic 0-3).
- Livery/camo prefabs are children that swap emats.

**Override rules:**
- To change an inherited array item, **reuse its GUID**; a new GUID adds a duplicate (light slots, contexts, barrels).
- **`m_aAuthoredLabels + { TRAIT_ARMED }`**, never `m_aAuthoredLabels { ... }`; vanilla `UH1H_armed.et` is the pattern. Grep every vehicle prefab for `m_aAuthoredLabels {`.
- **Seat overrides: write the full vanilla block.** `PilotCompartmentSlot CopilotCompartment : "{FA11A8598F401058}...PilotCompartment_Base.conf" { AutoConnectToTurret ... }` replaced the whole inherited seat and the RAH-66 gunner lost "Get in". A short block naming the config parent wipes the inherited slot. Say a prefab override is unproven until it has been loaded.
- **Every inherited position is the donor's**: action contexts, light slots, sound points, exhaust effects, battery switch (one sat 2.6 m under the floor), door entry/exit points. Re-position each one.
- **`PivotID ""` keeps the inherited bone**; write `PivotID "v_root"` for vehicle-space offsets.
- `EntitySlotInfo PivotID "codriver_idle"` does not resolve on vehicle slots: use vehicle-origin offsets.
- Empty donor slots you don't use (cockpit panels, gunner seats, cargo seats, glass, decals).
- A plain `additionalActions { }` block in a child kept the inherited actions (Medical UH-60) *(observed once)*.
- Inherited LAV driver turn-out: `CanTurnOut 0` on the PilotCompartmentSlot.
- Inherited sound components name donor bones you lack and spam AUDIO warnings every frame: copy the nearest vanilla `.acp`, remap bones, override. `.acp` metas need the `AudioProjectResourceClass` block.
- Slot-spawned parts that inherit `Vehicle_Part_Base`'s empty `SCR_DamageManagerComponent` fail ("HitZoneContainers require at least one hitzone"): set `SCR_DamageManagerComponent {3EBB276D48AFFF41} Enabled 0` (Stryker kits).
- Child part with actions: `RplComponent`, `AllowCrossHierarchy 1` on its ActionsManager, and a `RegisteringComponentSlotInfo` with `RegisterActions 1` in the vehicle's SlotManager. Parts with seats inherit `Vehicle_Cargo_Base.et`. A child part gets no `EOnSimulate`; tick from the root.
- Mass/handling scaled from the donor by mass ratio; wheel/gear values, rotor RPM and diameters, hit zones, wreck model.
- Variants: base → standard → loadout children that only swap slots (RAH-66 Hellfire/Rockets/Gun/Unarmed).

**Install order:** parts (rotors, wheels, turret in Core) → base → variants → catalog, registering each pass and filling GUID placeholders between steps.

## 9. Seats, doors, graph

[seats-and-animation.md](seats-and-animation.md).

## 10. Systems

Turrets/weapons ([turrets-and-weapons.md](turrets-and-weapons.md)), aircraft systems ([aircraft.md](aircraft.md)), Core systems and catalog ([core-systems.md](core-systems.md)).

## 11. Catalog + GM image

- Add each vehicle and version to Core's `Configs/EntityCatalog/US/SHS_VehicleCore_Vehicles_US.conf` / `Vehicles_EntityCatalog_US.conf` (USSR list for the K-17) with `SCR_EntityCatalogEditorData` + `SCR_EntityCatalogSpawnerData`.
- GM preview images: render 400×300 front-left in Blender (`STRYKER/gmimg/` pipeline: resolve.py → gm_render.py → install_gm.py; `pv_uh60.py`/`pv_rah66.py` house style), copy into `UI/Textures/EditorPreviews/Vehicles/<Type>/<Name>/`, register, set `m_Image`. A changed image needs a new file name.

## 12. Test

[test-checklist.md](test-checklist.md). Then tell the owner exactly what is installed, staged and untested.
