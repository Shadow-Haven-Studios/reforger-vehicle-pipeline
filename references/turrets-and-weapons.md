# Turrets, weapons, weapon groups, seat switch

Turrets, guns, launchers and their prefabs/ammo live in SHS_VehicleCore, each in its own asset folder. The vehicle mod only places them (slot on the hull) and owns vehicle-specific mounts/posts. (Lock-on missile guidance is out of scope here.)

## Models

- Weapon FBX: origin = trunnion, +Y = muzzle; bones `w_root`, `barrel_chamber[_NN]`, `barrel_muzzle[_NN]`, `eye`, hand bones. Mount FBX: `mount_root > yaw > pitch > slot_weapon`, frames copied from the vanilla mount. Turrets on vehicles: `v_turret_01`/`v_gun_01` (CROWS), `v_turret_yaw`/`v_gun_pitch` (RAH chin), turret xob in VEHICLE coordinates for ring turrets (MaxxPro).
- Left gun = rotated, not mirrored (lettering stays readable).
- Rockets attach at `barrel_chamber_NN` with the rocket origin at its tail (M229 Hydra ~1.66 m: chamber bone that far behind the pod face). FIM-92 model origin is mid-body.
- Sweep the gun through its limits against the hull (hits and 100 m lines of fire) before fixing yaw/elevation limits (`gun/lim.py`; Titan BVH sweeps ignoring 1-3 face grazes).
- Turret/gun colliders: `FireGeo` only (vanilla `M1025_Turret.xob` has one `UTM_FG_`). Untagged UBX boxes on the CROWS threw every MRAP on servers.

## Prefabs

- Door guns: turret base `HelicopterTurret_base.et {331F9DD9FDF1FD2F}`; weapon parent `MachineGun_Base {F54F6C453A8CB478}`; hand IK targets on the pitch bone. Don't add a `Hierarchy` component to weapons (MachineGun_Base has one).
- Cannon: inherit vanilla `Cannon_M242_LAV25_HEIT {DD96D9F427488A8C}` / APDST `{07843070CE218A01}`; material remap errors from the LAV25 parent need an own emat (K-17 2A42, Titan cannon).
- Missiles inheriting Hydra70 keep its `MagazineComponent.ItemModel` and `CartridgeModel`: override them.
- Belt rounds must be non-replicated (base them on a belt shell like 25x137 HEIT). Every new round must be in `AmmoList.conf` and appended (append-only order) to Core `Scripts/Game/SHS/Weapons/SHS_MagazineRepackingSystem.c` `s_aSHS_Ammo`, else a SetupAmmoComposition VM exception (RAH gunner lost Get in).
- Weapon on a turret slot with a Static RigidBody can't merge ("Trying to merge non-dynamic physics") and shoves ground vehicles: `RigidBody SimState Collision` + Mass and `MergePhysics 1` on the slot (M2 pattern) - **ground vehicles only**; see the helicopter rule below.
- M1025 roof turret slot `Offset 0 1.95 -0.14`; Stryker `v_turret_slot` offset `0 0.058 0` (measure the body, not min z).
- Prefab arrays: override inherited items by reusing their ID ("number of barrels must match the number of muzzle end positions" came from a duplicate).
- `DoReloadWeaponWith` must run on the operator's machine, not the server.

## Mounted-part physics (helicopters)

**Nothing mounted on a helicopter keeps a live collision body.** Two days lost:
- Door-gun mount inheriting `Turret_Base` (SimState Collision, Static 1) made armed UH-60s tumble. Fix: `RigidBody "{51ACD09C423F175F}" { SimState None }` in the door gun base.
- Gun weapons with `SimState Collision` (`SHS_DoorGun_{M134,GAU19,M2,M240D}.et`) made helis lose 6–12 m/s in a jerk at ~14 m/s nose-down. Fix `SimState None` (vanilla `MG_M60D_base` has `RigidBody { ModelGeometry 1 }` and no SimState).
- Apply to mounts, guns, lamp lenses, hooks, booms, any child part. Cost: bullets pass through those parts; hit geometry comes from the hull's FireGeo. Isolate physics faults with test helicopters (one part switched off per variant), never guess.

## Crew connection

- Turrets without their own seat: the seat uses `AutoConnectToTurret "<UniqueTurretName>"` with `AutoConnectContextIndices 0x8 0` (RAH gunner) / `0x1F 0` (CROWS operator). AutoConnect only half-worked for the CROWS (fire yes, aim/camera no) and `CanBeOverridden` limits a turret to remote fire commands.
- **Seat switch drops the turret**: AutoConnectToTurret works for door get-in and teleport, not for SwitchSeat (`GetAttachedTurret()` stays null, fire key dead). Core `Scripts/Game/SHS/Vehicles/SHS_SeatSwitchTurret.c` re-attaches turrets whose unique name starts with **"SHS"**: name every seat turret `SHS...`. `AttachTurret`'s contexts argument is `ETurretContextID.TURRET_WEAPONCONTEXT` (= 8), not `1<<3`. Test with `GetInVehicle(forceTeleport false)` switches and check `GetContextIDs() == 8`; headless tests with SpawnDefaultOccupants + SetFireWeaponWanted passed while the player's key was dead.
- Free look freezes aim (an "elevation" complaint was free look).
- Sight on a remote turret: `UseWeaponSights 0`; put the sight PointInfo on the bore line just past the muzzle (CROWS `Offset 0 0.147 0.76`, front `0 0.147 0.86`; bone frame x right/y up/z fwd) to kill parallax.
- PIP optics: copy the SHS Optic Pack pattern (`F:\Lucalis Git\SHS-Mods\SHS Optic Pack`, e.g. HAMR_4x24.et): `optic_rear`/`optic_front` bones, eye = optic_rear `Offset 0 0 -0.11`, `m_fMainCameraFOV 0`, `SightsPriority 1`, `m_fNearPlane 0.01`, `m_fBasicParallax 1`, `m_fObjectivePIPEdgeMin 1`, own HDR emat inheriting `Optic_HDR_base.emat` with ReticleMap, lens MatCommon `$rendertarget`. Place sight discs with the prefab-editor gizmos; ask before inventing.

## Weapon groups (multi-weapon turrets)

Measured on the UH-60 DAP with a recorder:
- `m_aWeaponsGroupIds` are positions in the turret's weapon slot list, **ordered by WeaponSlotComponent GUID (ascending hex)**, not by `WeaponSlotIndex`. An added slot GUID below the inherited `{51ACD09C6BFEEE6A}` comes first.
- The HUD (`SCR_WeaponInfo_MultiWeaponTurret`) places icons by WeaponSlotIndex: set WeaponSlotIndex = slot position in GUID order. Compute group ids from sorted slot GUIDs (`dap_stage.py`).
- RIPPLE quantity = rounds per trigger press per weapon (~10/s; `SetRippleInterval` is empty) and cannot be stopped once started. For guns use **SALVO** (hold to fire, stops on release, ~30/s per gun). SEQUENTIAL was slower.
- `NextFireMode()` (key "TurretWeaponNextFireMode") only toggles fire modes and picks the first group of each; `NextWeaponsGroup()` ("TurretNextWeapon") cycles all. Core `SHS_FireModeKey.c` makes the fire-mode key step groups that share a mode *(headless-tested only)*.
- Tracer streak length follows `ProjectileVisibleTimeScale` (0.6 hides it in the gun).
- Split weapons by seat when the owner asks (RAH: gunner = chin gun turret `SHSRAHGUN`, pilot = hardpoints turret `SHSRAHPILOT`).

## Weapon bays and racks (Core)

`SHS_WeaponBayComponent`/Action and `SHS_BayRackComponent` (`m_bWithDoors`) are generic in Core (moved from the S-97). Engine open signs: doors and rack L −90 / R +90 (= minus the Blender open angle). Sensor-slaved guns: Core `SHS_SensorGunComponent` (`m_vPivot`, `m_fFrontDown`, `m_fFrontSector`) with TurretController `CanBeOverridden 1`, `GetUpdateEventsWhenEmpty 1`.

## Smoke

Core `SHS_SmokeLauncherComponent` (key Shift+G per the Titan log; a Core comment says Ctrl+G - the Titan notes say Shift+G is right *(verify in the binding conf)*). Core only allows PILOT/TURRET seats; the Titan commander is CARGO, so `SHS_GroundMfdSmokeAction` was added. Rounds from bone tubes on a turret child start inside the tube and dud: `m_fBoneClearance` 0.7 m.
