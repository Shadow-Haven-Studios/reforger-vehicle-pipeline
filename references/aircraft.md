# Helicopters: rotors, gear, flight tuning, lights, avionics, sling, fast rope

Full narrative: `G:\SHS Modding\Vehicles\Airframe_Work\docs\SHS_Helicopter_Build_Guide.md` (sections 0-18) and `UH60_Findings_Lights_Sling_Physics_2026-12-08.md`. This file is the checklist form plus later findings (S-97, Invictus, RAH-66, UH-1Y).

## Base and crew roles

- Base = child of `UH1H_base.et {D03C0F6044DB5208}`. UH1H_base has only pilot/co-pilot compartments; cabin seats on the UH-1H are VehPart slots, so a new cabin has no get-in until you add seats.
- Tandem attack helis: the owner set **pilot in the BACK, gunner in the FRONT** (RAH-66 and Invictus). Seat bone names must follow (pilot_idle = rear). Boarding sides were set by the owner per aircraft (RAH: pilot right, gunner left). Ask; don't assume.
- Crew roles, canopy opening side, fold-out steps: owner choices per aircraft (Invictus gull-wing BR/FL; RAH kick-steps + fold-out step).

## Rotors

- Per rotor: Static, Spinning (blur) and Destroyed models + debris; xobs keep the vehicle origin and have their own `v_root` + `v_rotor` (tail part's bone is also `v_rotor`); slot prefabs `VehPart_UH1H_rotor_main/tail` children (RegisteringComponentSlotInfo RotorMain/RotorTail).
- Vanilla bone frames (see [blender.md](blender.md)). Main spins about Z, tail about X; canted fans need X on the fan axis.
- Blur = real hub + disc with planar UVs, opacity following blade coverage, no shadows, emat AlphaMul 1.5. Blades almost invisible at speed → raise opacity (RAH: body .50-.72, ring .70, cap .88). UH-1Y: rotor showed with no visible disc, cause not found *(open)*.
- Blade droop/coning: per-blade bones flap > pitch > bend, each with the `v_rotor` frame, driven by graph nodes from `ROTOR_RPM_0`.
- Rotor colliders need `usage` too (rotor flew through trees untagged). Hit zone `RotorMain_Shaft` ColliderNames must match collider names in the xob.
- Values: UH-60 main 258 rpm / 16.36 m, tail 1190 / 3.35 m; UH-1Y 14.58 / 2.59 m.

## Landing gear

- Wheeled gear = Mi-8 pattern (`LandingGearWheel`); own bones per strut with vanilla frames.
- Wheel colliders start above full stroke; model pose fully extended → `MaxTravelDown 0`, `MaxTravelUp` = measured stroke (UH-60 0.15). Default droop floats the body.
- `suspension_N` sign unreliable: `clamp(abs(suspension_N), 0, travel)`. UH-60 mains SpringRate 380, dampers 5955/9528.
- Wheels don't spin: the heli sim has its own graph copy and `wheel_N` stays 0; `SetFloatVariable` writes the other copy. Use Core `SHS_HeliWheelSpinComponent` (bones + radii; `Animation.SetBoneMatrix` from bind in EOnFrame + EOnPostFrame; remove wheel bones from the graph's suspension mask). Flip `m_fDirection` if backwards.
- Retractable gear: script-driven bones (S-97/RAH/Invictus `*_GearComponent` via `SetBoneMatrix`), controlled by Core `SHS_GearControlComponent` (server decides; 80 km/h auto limit and crew action - those values are Claude's picks, not the owner's). Never restore the old height-only gear script copy. Gear retracts in flight (owner).
- Fire suppression: Core `SHS_FireSuppressionComponent` (2 bottles, crew-fired, refilled by Rearm).

## Flight tuning

Owner 16 Dec: *"Tune the helis to realistic speeds and power".*
- Mass-only scaling of the UH-1H sim gives a Huey (98 kn).
- The second `ForceSpeedCoefs` value (vanilla −14.5) is the strong lever: more negative = less lift lost with speed; retune Force with it (Force min ≈ 0.245 × max keeps the neutral-collective sink). Lowering drag or raising Force alone never passed ~100 kn.
- `SetThrottle` is the engine, not the collective; scripts cannot move the collective.
- **Fly candidates on the headless flight bench before installing** (`side-session-notes\local_796e7f1d-...\flightbench\`, README there; one test server at a time). Check a 4 t sling load still lifts. Bench measures airframe limits with script-held attitude; scripted thrust and real controls are not included.
- Installed (bench only): UH-60 161 kn / 8.2 m/s climb; S-97 241 kn; Invictus Force 3675 15000 + ForceSpeedCoefs 3 −45 (187 kn with governor); RAH-66 Force 5575 22300, ForceSpeedCoefs 3 −29, LiftSpeedForce 100000, FrictionForceZ 100 (171 kn). Keep each aircraft's flight numbers in a json the prefab generator reads (`rework/flight.json`).
- Scripted thrust (pusher prop, compound thrust, wing lift) must run on the **owner AND the server** (`!rpl || IsOwner() || Replication.IsServer()`); owner-only thrust rubber-banded the S-97 above ~81 kn.
- Engine: `HelicopterEngine` TwinEngine, RPMMax/RPMIdle (twin turbine matching Mi-8 sound curves 19500/15000), StartUpTime/ShutdownTime; sound projects copied from the nearest vanilla aircraft with bones remapped. Exhaust effects ray-cast onto the duct mouths. Autorotation is our own component.

## Lights

- Override inherited `BaseLightManagerComponent "{51F88B1C7D1C1F11}"`: light slots by GUID, emissive surface slots by name.
- **Give every inherited slot your own position** (`LightPositionInfo` `PivotID ""` + offset); skipped slots float beside the fuselage at the donor's spots. UH-1H slot GUIDs are listed in the findings doc.
- Beam pitch `Angles x 0 0`, negative = down. Interior: dim red cabin, dim green cockpit (owner), no shadows/volumetric.
- Lens parts on `VehicleEmissiveSurface_Base.et` with `RigidBody { SimState None }`.
- **Switch contexts where the pilot can look**: measure the angle from the pilot's eye (overhead console was ~100° off on the UH-60; glareshield row, radius 0.035, `Omnidirectional 1`). UH-1Y overhead contexts at up 2.24 worked (owner confirmed).
- Night check every light in game.

## Avionics, MFD, camera (Core)

- MFD unit, pages, pilot HUD, CDU pages are Core (`Scripts/Game/SHS/Vehicles/Avionics`, `UI/layouts/SHS/Avionics`); aircraft supply screen faces. Draw the live picture on the real display faces (move the glowing pane faces to a `$rendertarget` material with planar UVs) rather than overlay quads (Invictus v2). One `$rendertarget` per entity.
- `SHS_AvionicsDisplayComponent` windows (`m_bFill` reflow), power/page actions per window; `m_iCycle 1` windows get the CAM page.
- Sensor camera: Core `SHS_AircraftCameraComponent` on the root prefab (`m_sSensorName`, `m_vLens` in engine space, `m_sYawBone`, `m_sPitchBone`, limits incl. `m_fDownLimit`); `SHS_AvionicsCameraAction` keys per CAM window (functions: 0 next view, 1 zoom, 2 day/NV/WHOT/BHOT, 3 take control, 4 recenter on gun, 5/6 zoom, 7/8 brightness). Rig: yaw bone + child pitch bone at the ball centre. Gunner (CopilotCompartment) steers. Spec: `side-session-notes\local_0be2da24-...\mfd-sensor-camera.md`. Other sessions own these Core scripts: don't edit them per aircraft.
- Ground vehicles get `SHS_GroundMfdComponent`, never aircraft avionics.
- Script traps: see [core-systems.md](core-systems.md).

## Sling load and fast rope (Core)

- Aircraft supplies only hardware (hook/boom model, agreed bone names, slot). Fast rope bones `v_fries_boom_X`, `v_rope_eye_X`, `v_rope_slide_X1/2`, `v_fries_coil_X`; rope start height on the FRIES component = cabin floor (UH-1Y 0.82, UH-60 0.25). Hook bones `v_hook_gimbal`, `v_hook_body`, `v_hook_load`; set `m_fMaxLoadKg`, axle and jaw points.
- Networked load pattern: the server runs the rope and replicates force + load offset (10 Hz); every other machine parents the load to the hook (`hook.AddChild(load, -1, AUTO_TRANSFORM)`, local transform per frame in EOnFrame + EOnPostFrame). Setting world transforms per frame jitters; ownership transfer didn't work.
- Lift point = virtual apex above the load's CoM; swing damping 1.0 /s; take-up ≤ 1 m/s; pull cap 4 G (= 4·m/M G on the aircraft).
- Static props (arsenals) become liftable with `Physics.CreateDynamicEx` + one box `PhysicsGeomDef`; their trimesh colliders fall through terrain.
- Remove `[SHS_SLING]`/`[SHS_FASTROPE]` debug before release.

## Medical variant

Core `SHS_PatientMonitorComponent` on the entity with the screen mesh + `$rendertarget` emat override; patients = occupants of `SCR_PatientCompartmentSlot`. No red cross.
