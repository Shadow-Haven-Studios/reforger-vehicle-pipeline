# Seats, get-in/out clips, anchors, graphs and events

Every rule here cost at least one owner test round. Check them all before the first install of any seat or clip.

## Pipeline

1. Solve poses in Blender on the Reforger character rig (headless scene scripts; `crew/s.py`, `gi.py`, `k17_board.py`, `tt_board.py`).
2. Audit (below), render stills, then a review video. Owner passes.
3. Export through the EBT ([blender.md](blender.md)), add events to the `.txa`, let Workbench build the `.anm`. Never hand-write `.anm` (silently rejected, or a flag-byte mismatch crashes the game in AnimUpdate).
4. Wire `.asi` lines; point the prefab's `VehicleAnimationComponent` / `AnimInjection` at your `.asi`.
5. Install under a new file name per change (`_v2`, `_v3`): changed `.txa`/`.asi` do not rebuild.
6. Owner tests. Map every line you did not author to the closest vanilla clip (same seat type and side): HARD RULE.

## Anchors: where the clip plays from

**Get-in/out clips (door → seat):**
- The game plays the clip's EntityPosition track from the door's `EntryPositionInfo` bone (`stepIn_*`). The bone's position AND facing must equal frame 0 of EntityPosition (Blender bone Y = engine local Z = EP column 2). A 44° mismatch seated the S-97 pilot 1 m outside. Set the step-in bone from the clip's frame 0 and re-export the hull.
- One door shared by several seats: all their clips start at the same point (`boardfix.py`).
- Door clips start and end on the get-in entry point (Titan).
- `ExitPositionInfo` = the seat (exit start), per seat via `OverrideExitPositionInfo`. When a seat plays vanilla get-out clips, put the exit point where the donor's is (UH-1Y: 0.8 m up, ~0.41 m inboard of the step-in line, 0.1 m ahead) or the character is aligned into the ground. Exit points never on a bone that turns with a turret ring (use `v_root`).
- Exit heading for a ramp door: `AlignDuringGetOut 1` + `GetOutAligningTeleport 1` (M1025_armed_M2HB).

**Seated clips:**
- Pilot/co-pilot/driver (vehicle compartments): vanilla convention: clip in vehicle space, EntityPosition ON the seat pivot bone with the vanilla clip's EP rotation (180° yaw from rig rest; character faces EP-local +z). Check by decoding next to a vanilla clip (EP T/R, Hips T). Confirmed on the S-97.
- Characters in a compartment generally: the engine uses the bind pose for EP; clip space = the compartment's `PivotID` bone, not the entity origin.
- Turret seats (door guns): the gunner sits at the mount's `gunner_root` whatever PivotID says; keep PivotID `gunner_root` and build clips in that space with EP = bind. The character must face the rig's own forward in clip space (UH-60 door-gun space faces the other way: `ebt_export.py` turns the clip 180° about the pivot).
- Each seat ROW needs its own idle clip with EP at that seat (LAV pattern).
- A seated pose with unposed fingers = your clip is not playing; check bindings before touching clip maths.

## Events (EBT exports none)

Add to the `.txa` before `$custProps`:
```
$events {
 #event <frame> "Event_Vehicle_CanFinishAction" "AnimSrcEventGeneric { ... }" <UserInt> 0 "" 0
}
```
(copy the exact text the Animation Editor saves).
- **Get-in and get-out**: an `Event_Vehicle_CanFinishAction` pair near the end, UserInt 1 then UserInt 0 a few frames later; get-ins also `Event_VehicleGetInEnter`. Without it the player is locked in the seat. Copy the MRAP clips' pattern, not the vanilla UH-1H pilot get-in (it has none).
- **Seated door clips** (01_OpenDoor_In / 01_CloseDoor_In lines; the game closes the door again after get-in): `Event_Vehicle_CanFinishAction` UserInt 2, MainPathOnly 1, or the passenger freezes with no Get Out/Switch Seat.
- **Vehicle-side cabin door clips** (`Vehicle.PassengerX.01_*Door_*`): `Event_Vehicle_CanFinishAction` MainPathOnly 1 with **UserInt = the door's AnimDoorIndex** (UH-60: left cabin 2, right cabin 3; pilot/co-pilot door-in clips carry a 1-then-0 pair). Wrong index → seats with `SkipCharacterDoorAnimationsFromSeat 1` get GetOutVehicle refused whenever the door is closed; with the door open it "works", hiding the bug. In LAV/M998 rear-door `v_` clips the UserInt is also the door index (L=2, R=3).
- **Seat switch** clips: one event, UserInt 2, at last-4 frames (LAV25 pattern).
- **Canopy/hatch cue clips** that a get-in waits on need the pair too (Invictus get-in stuck).
- **Litter/patient hold clips** need it too; door index -1 boarding still failed until `m_bSHSTeleport 1` (Core `SHS_GetInTeleport.c`) on both patient actions.
- Compare every event VALUE (not only names) with Bohemia's clip.
- Door sound events must name bones that exist and sounds the vehicle's own `.acp` has.

## Graphs and .asi

- Copy the vanilla workspace (`.ast`, `.agr`, `.agf`, `.aw`, vehicle `.asi`, player `.asi`): UH1A for helicopters, LAV25/Stryker for wheeled. Shared-system graphs (FastRope roper, FRIES) live in Core.
- `.ast` Vehicle Columns must stay **alphabetically sorted** ("Animation graph is invalid").
- New player `.asi` lines go **inside `Lines{}` before the RBF block** (` RBF AnimSetInstanceSourceRBFArray`), or the clips are ignored.
- Raise `SeatPositionType` max when exceeding 15 seats.
- A vehicle whose door bones have their own names must run its own graph copy; on the vanilla graph our door clips did not work from the seats (UH-1Y).
- **Inherited player graph layers**: the LAV25 driver chain blends Clutch/Throttle leg poses at weight 1.0 and Brake while braking; vanilla leg clips put the K-17 driver's boots on the cushion. Walk the copied `.agf` from the seat's group (DriverGRP), list every Source line that poses that seat, and replace every `VehicleActions.Veh/Play.*` line (engine start/stop, lights, gear, handbrake, horn, Turnout_ variants) with your seated clips before the first test. Buffalo: rebuilt brake/clutch as the rest leg pose.
- The steering clip must carry IK target tracks (profile `103_FullBodyABS_IKTargets`: Spine_IK_Target = Spine5, foot/hand targets, Camera = Head). Rigs without those bones need them added at export (`k17_ebt.py`).
- Partial clips (handbrake, light, gear) need spine + both arms or the lean vanishes.
- Helicopter control lines: `VehicleActions.Veh/Play.SteeringMain` 9-frame 3×3 grid (frame 4 centre, input × 0.35), `Play.Collective` 11 frames `(Collective+1)/2`, `Play.Pedals` 11 frames `(AntiTorque+1)/2`, frame 10 = right pedal forward. The same line plays a `v_` clip on the aircraft and a `p_` clip on the pilot. After renaming control bones, wire your own.
- Turret gunner graph injection: `Turret_Base` has `AnimInjection AnimationAttachmentInfo "{5242E42C74AC2BF7}"` with `BindingName "Vehicle"`. A child prefab must override THAT object id (or set BindingName "Vehicle"); a new id drops the binding and your clips never play.
- A copied door-gun `.asi` that keeps vanilla transition clips pulls feet to the donor's foot spots (feet IK comes from Transition_LeftToRight/RightToLeft; hands from the turret's ikTargets on the pitch bone).
- Door command parameters: Ia = anim door index, Ib = door state, Ic = seat type. One ramp serves several seats by Ic.
- Troop cabins on helicopters: simplest working pattern = vanilla Huey cargo seats (inherit `CargoCompartment_UH1H_Left/Right.conf`, SeatType 2/3, vanilla passenger clips, S-97 pattern) with own get-in only. The UH-60's own per-seat graph (GroupSelect per seat, SeatType 5+k, seats on the hull cabin doors, no extra per-lane door infos) also passed. Extra per-lane door infos replayed the door opening and snapped bodies to the roof.
- Script can only bind variables of the character's own graph (`player_main.agr`): use existing vars (CrankX, CrankY, CyclicAside/Forward, AntiTorque, Collective) for script-driven poses.
- `PointInfo Angles x y z` (ikTargets) = R = Ry(y)·Rx(−x)·Rz(−z); derive target angles from the built clip's hand rotation relative to the pitch bone.

## Doors

- Engine door actions (OpenDoorAction/CloseDoorAction in a CompartmentDoorInfo) are wired only when some compartment lists that door in its `DoorInfoList { N }`. For a door nobody boards through use Core `SHS_VehicleDoorToggleAction` (`m_iDoorIndex`) in the vehicle's ActionsManager additionalActions.
- Turret seats that must open a hull door first: Core `SHS_TurretDoorGetIn/OutAction` (`m_iHullDoor`), MaxxPro/Titan/K-17 pattern (CompartmentDoorReference did not open the ramp for the gunner).
- Doors open to a reachable angle: a seated pilot can't reach a 100° door (UH-1Y 65°); an 80° Titan door needed a pull strap.
- `CompartmentAccessibility` trace must not cross the vehicle's own colliders.

## Audits before any video

- Audit in-betweens, not only keys (blends put knees 51 mm through a sill). Solve gunner aim grids as one blended set.
- Audit against the full scene (window frames, glass, door tops, overhead console); hidden parts give false passes. A constant penetration depth over many frames = passing through a thin part.
- Hands and steering wheels (owner: *"you have a habit of not checking yourself when it comes to steering wheels this is training for you"*): Enfusion finger bone 1 = metacarpal (inside the palm), 2 knuckle, 3 middle, 4 end, 5 tip; thumb CMC = bone 2. Before showing a grip: measure bone lengths; orthographic cut through the fist (bar inside, no finger through it); view from the dash side (fingers cover the rim); skin (not bones) within ~2 mm with the wheel turned; any search result on its limit = failed; elbows below shoulders, clear of the door, left matches right; delete old renders first; check the LOD mesh you fit to; per-thumb-bone gap. Tools: `Mrap_Work\scripts\anim\handlab.py`, `wheel2.py`, `jscan.py` (joint ranges vs Bohemia crew clips); interpolate hands in the forearm frame. Palm normal vs cross(finger, thumb). Render a control's label before choosing it as a hand target.
- Seated gunners stay planted: pin the hips, turn with the spine.
- Feet don't twist; front half of the foot on the step; knees like a real body (Invictus rule).
- Co-pilot is not a mirror when both collectives are on the left; left seats may not be mirrors (UH-1Y).
- Deltas from vanilla clips on a differently angled spine fold the wrong way; pose relaxed states directly. Unconscious/dead = vanilla clips as per-bone local deltas on the passed seated pose, with hips/feet pinned.
- Every clip starts and ends on the same base pose (no leg jumps at hand-over).
- Boarding speed: owner found MaxxPro boarding too slow; gunner ~4.5 s, troops ~4 s were accepted.
