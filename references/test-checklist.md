# Test checklist before calling a vehicle done

From the UH-60 build guide §17 plus later ground-vehicle findings. Report each item as passed in game / headless-tested / untested.

## Before asking the owner to test

- [ ] Log of the last install clean: no new `(E)`, no "Collider is not valid", no "Wrong GUID", no per-frame AUDIO warnings.
- [ ] **Layer scan** clean over the vehicle mod AND Core (every `GeometryParam` has a `LayerPreset`):
  ```python
  import re, glob
  for root in ('F:/Lucalis Git/SHS-Mods/SHS_VehicleCore/', 'F:/Lucalis Git/SHS-Mods/<vehicle mod>/'):
      for p in glob.glob(root + '**/*.xob.meta', recursive=True):
          gp = re.findall(r'GeometryParam (\S+) \{(.*?)\n    \}', open(p, errors='replace').read(), re.S)
          bad = [n for n, b in gp if 'LayerPreset' not in b]
          if bad: print(p, bad)
  ```
  Then walk the prefab tree of the exact variant the owner drives (every `Prefab "..."` slot and parent).
- [ ] New `.xob.meta` diffed against the backup (gamemats not reset).
- [ ] Reference check: every `{GUID}path` in the mod resolves (`all_refs.py`, `rg_refs.py` pattern: "0 bad").
- [ ] No `m_aAuthoredLabels {` plain blocks; no `PivotID ""` where vehicle-space offsets were meant; full seat override blocks.
- [ ] Every child part reviewed for a live body (`SimState`) against vanilla; helicopters: none.
- [ ] Back-face / see-through test on every LOD; interior escape-ray test.
- [ ] LOD0 = full source (tri count equals source).
- [ ] Generator scripts reproduce what is installed (dry diff = 0 lines); nothing lives only as a hand patch.

## Flight and physics

- [ ] Unarmed and every armed variant: past 20 m/s nose-down, hard brake, hard turns; no jerk, no tumble.
- [ ] **Driven or flown on the Workbench Dedicated Server Tool**, not only play mode (single-player never shows client-collision faults). If it misbehaves: layer scan first, recorder second, change something third. Server smooth + client thrown = colliders/layers.
- [ ] Gear compresses both sides; body sits on the wheels at start; retract/extend at the right speeds.
- [ ] Rotor upright, right axis, blur swaps in, blades droop at rest. Flight numbers from the bench.
- [ ] Ground vehicles: drive past 15-20 km/h on the DS Tool with the turret variant.

## Crew and animation

- [ ] Driver/pilot/co-pilot: hands on controls over the whole range, feet on pedals, no leg-pose layers from the donor graph.
- [ ] Every seat: get in/out from its door (action menu AND vanilla keybinds), idle, switch seats (and fire after switching), unconscious, dead.
- [ ] Gunners: hands on grips over the aim range, fingers posed (clip really playing), boarding.
- [ ] All doors open/close from inside and outside; nobody frozen after a door action.
- [ ] Every unauthored line falls back to a vanilla clip.

## Damage

- [ ] Rays through open doorways pass; closed doors stop them; glass gamemat right (armoured glass where needed).
- [ ] Engines, gearbox, fuel, rotors take damage; wreck appears in the right place, no see-through holes.

## Systems

- [ ] Every action context reachable from its seat (measured from the eye).
- [ ] Night check of all lights and switches.
- [ ] Screens, HUD, camera, countermeasures, weapons in every group, rearm, fast rope, sling, towing/winch as fitted.
- [ ] GM entry in Core catalog, preview image, "SHS Vehicles" filter shows every version.

## Release

- [ ] Debug prints, recorders, test layers and test values removed.
- [ ] Addon size against the ~250 MB target; unused textures removed.
- [ ] Nothing committed unless the owner asked.
