# SHS_VehicleCore systems, catalog, Enforce script traps

## Core is the source mod

- `F:\Lucalis Git\SHS-Mods\SHS_VehicleCore` (ID SHSVehicleCore, GUID 6AF40CB78A2C3AB9). Plan/inventory `Docs\PLAN.md`. Credits (e.g. CC-BY M242 to cgmekamono) in `Docs\CREDITS.md`.
- Lives in Core: weapons, turrets, ammo, MFD/HUD/avionics, ground MFD, camera, fast rope (incl. roper graph copies), sling load, towing/winch, gear control, fire suppression, wheel spin, seat-switch turret fix, door toggle action, turret door actions, bays/racks, rearm, smoke, mines, medical monitor, editor labels, catalogs.
- Vehicle mods keep only their own model, mounts/posts, FRIES/hook hardware parts and prefabs. Core files never reference a vehicle mod (strip vehicle-only asi rows from template copies).
- Script folders: `Scripts/Game/SHS/{AirDefence,Debug,Editor,FastRope,Medical,Mines,Rearm,SlingLoad,Smoke,Towing,UI,Vehicles,Weapons}`; `Vehicles/Avionics`, `Vehicles/GroundMfd`.
- Several sessions own different Core scripts (camera/avionics by the UH-60 engine session, etc.): message the owning session rather than editing its files.
- Core changes reach every vehicle: rerun the layer scan over Core for every vehicle that mounts the changed part.

## Catalog

- Every SHS vehicle and version goes in Core: `Configs/EntityCatalog/US/SHS_VehicleCore_Vehicles_US.conf` and `Vehicles_EntityCatalog_US.conf` (USSR for Russian vehicles). Entries carry `SCR_EntityCatalogEditorData` + `SCR_EntityCatalogSpawnerData`. Arrays in override files need `+{` to append.
- Never propose removing or moving catalog entries, or the empty same-GUID catalog stubs in vehicle mods (owner, 15 Dec, firmly). Note: on 30 Nov the Stryker entries were moved to the Stryker mod with the owner's yes and the Titan plan said "never in Core's"; the 15 Dec ruling replaced that.
- GM filter "SHS Vehicles": Core `Scripts/Game/SHS/Editor/SHS_EditorLabels.c` auto-tags vehicle prefabs by path (`SHS_`) and needs `ENTITYTYPE_VEHICLE`, so labels must be appended (`m_aAuthoredLabels + {`).

## Rearm

Rearm area = the vanilla repair support station range (owner rule, no crates). `SHS_VehicleRearmAction` in Core's `Vehicle_Base.et` override; refills turret mags, pods, spare boxes, flares, smoke, fire bottles.

## Towing and winch (installed 17-18 Dec; door tear-out confirmed in game)

- Core `Scripts/Game/SHS/Towing/` (SHS_TowComponent, SHS_WinchPartComponent, SHS_TowCable, SHS_TowActions, SHS_TowDisplay, SHS_TowDoorAction), HUD layout `UI/layouts/SHS/SHS_Tow_HUD.layout`, component + actions in Core's `Prefabs/Vehicles/Core/Vehicle_Base.et` override.
- Physics = sling pattern: line worked out on the server, forces sent 10 Hz to each vehicle's simulating machine.
- Weight rule: tows ≤ 1.5× own mass AND engine ≥ 8 kW/t of both together (`EngineGetPeakPower` is kW); override `m_fMaxTowKgOverride`.
- The winch lives on a **winch PART prefab** slotted on `v_winch_slot` (`EntitySlotInfo Winch`), with `SHS_WinchPartComponent` (9,000 kg, 40 m, explicit fairlead). Owner: *"take the winch off the MRAP and make it its own prefab like I did for the Titan"*. If winch actions vanish, check the winch prefab first (Workbench resaved a stale copy without the component twice).
- Tow line: round steel wire, 12-sided tube, radius 0.011, gantry crane cable emat `{1C8CA76ED832109C}`; drawn as a chain of rigid 0.3 m piece entities moved every frame (re-shaping a MeshObject does nothing after SetObject).
- Parked vehicles sleep (EOnFrame/EOnSimulate stop): tick from the call queue while a line is out.
- Wrecks are towable (IsWreck = DamageManager IsDestroyed). Door tear-out works on map doors without RplComponent (delete locally by origin + model on every machine; torn door becomes own GenericEntity, Debris layer while tumbling, then static on Main at the server pose).

## Ground MFD

`SHS_GroundMfdComponent` (pages RWS/NAV/VEH/WINCH/CREW, own layout) on ground vehicles; CROWS operator station `SHS_CROWSMfdComponent` (sensor picture via `$rendertarget`). Owner pattern: CROWS operated from the front passenger seat with a dash MFD toggling gunner mode (Humvee/MRAP); the Stryker has no cab display.

## Mines (Buffalo)

Wheels are raycasts and never set off mines: Core `Scripts/Game/SHS/Mines/SHS_VehicleMineTrigger.c` (modded `SCR_PressureTriggerComponent`, server 10 Hz, wheel contact within 0.32 m, mass/wheels ≥ mine min weight). Script-driven arm bones: `GetAnimation().SetBoneMatrix(owner, id, DELTA FROM BIND)` in EOnPostFrame + `GetPhysics().UpdateGeometries()`. A child arm entity's VC/VS colliders overlapping the hull made the truck "fly away": the arm keeps only UTM_FG.

## Enforce Script traps (each found in a test)

- One bad file fails the whole Game module. New `.c` files need the owner's compile/reload.
- `out` is a keyword. Helper names can clash with vanilla classes (`MapLine`): prefix helpers (Av-, SHS_). SHS classes `sealed` unless another SHS mod extends them.
- No double indexing (`m[3][0]`): copy to a vector first.
- No `%` on floats. Bit ops inside a float expression fail ("Unknown operator &"): extract to an int.
- `Math.Min` returns float; a float array index reads raw bits (index 1065353216). Use int indices. Headless compile does not catch it.
- `GetBoneIndex` returns hashes that can be negative: only `-1` means missing.
- A child part gets no `EOnSimulate`; a seated character is a child of the vehicle (`CoordToParent` gives vehicle space; use `GetWorldTransform`).
- `BindVariableFloat` only binds variables of the character's own graph (returns -1 otherwise).
- RPC max ~8 params (pass angles via `Math3D.MatrixToAngles`).
- Render-target colours need `Color.FromSRGBA`; layout hide keyword `"Is Visible" 0`; font size `"Font Size"`; CanvasWidget draws in raw pixels while widgets are DPI-scaled (scale by `GetWorkspace().DPIScale`; canvas reports 0 size on its first draw). `ProjWorldToScreen` already returns layout units.
- `AudioSystem.PlaySound(wav)` is silent: play through a `.acp` bank with `PlayEvent`.
- Client projectiles ignore script velocity/transform changes (engine sim owns them); "Suspicious parent velocity" pairs on a trail = something fights the engine projectile sim.
- Vanilla input configs: merge into `chimeraInputCommon.conf` `{795184CF9AD764DB}` with `ActionRefs +{`; list binds in `keyBindingMenu.conf` `{4EE7794C9A3F11EF}`. Another mod overriding the same files can drop one side's binds *(untested)*.
- Remove debug prints, recorders and test values before release; keep WARNING prints.

## Git

SHS-Mods is shared (other contributors; owner uses GitHub Desktop, autostash). Commit only when asked. Before pushing, check unpushed owner commits and blob sizes (6 GB non-LFS commit gave HTTP 500); to ship only our files build a commit on origin/main with a temporary `GIT_INDEX_FILE`. Never touch the owner's staged files or autostash entries.
