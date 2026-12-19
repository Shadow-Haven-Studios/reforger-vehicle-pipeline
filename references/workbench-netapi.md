# Enfusion Workbench through the Net API

## The rule

Never call the enfusion-mcp `wb_*` tools (`wb_state`, `wb_reload`, `wb_launch`, `wb_play`, `wb_resources`, ...). When they cannot reach Workbench they launch a new Workbench on the SHS_Structures project (three were started by mistake on 26/27 Nov). Read-only enfusion-mcp tools such as `game_browse`/`asset_search` returned nothing anyway (index had 0 files): read the paks directly instead (below).

## The client: netapi.py / wbapi.py

The durable copy is `G:\SHS Modding\Vehicles\Mrap_Work\scripts\anim\netapi.py` (also `Mrap_Work\winch\netapi.py`; older sessions called it `wbapi.py`). Every vehicle's `wb.py` imports it. Protocol: EBT protocol version 1, client "Blender 4.2", content type "JsonRPC", length-prefixed UTF-8 strings, to `127.0.0.1:5776`:

```python
import socket, struct, json
def _s(b): b = b.encode('utf-8'); return struct.pack('<I', len(b)) + b
def call(func, timeout=120, **kw):
    kw['APIFunc'] = func
    s = socket.create_connection(('127.0.0.1', 5776), timeout=timeout)
    s.sendall(struct.pack('<I', 1) + _s('Blender 4.2') + _s('JsonRPC') + _s(json.dumps(kw)))
    # reply: status string, then body string (each u32 length + bytes)
```

CLI: `"C:\Users\fanni\AppData\Local\Programs\Python\Python313\python.exe" -I netapi.py RegisterResource "{\"path\": [\"F:\\...\\x.png\"]}"`.

Calls that work:
- `RegisterResource` with `path` = a list of files: PNGs (Workbench writes `.edds` + `.edds.meta` with the GUID), emats, prefabs, `.acp`, `.txa` (a new `.txa` needs two calls: the first writes the meta, the second builds the `.anm`), graph files (register `ast`, `agf`, `agr`, `aw` in that order; agr before agf fails).
- `ExportFBXResource` with `resourcePath`, `exportSkinning` (true for skinned models), `exportMorphs` false, `exportSceneHierarchy` false, `materialOverrides` []: imports an FBX into an `.xob`. One FBX per call.
- `GetGameMaterials`.
- `GetAnimationExporProfileChannelsInfo`, `ExportTXAResource` (used by the EBT).
- Not available in the owner's projects: `EMCP_WB_Reload` ("Undefined API func"), a rebuild handler (RebuildResourceFiles lives only in the Naval project). **The owner compiles scripts**; you cannot.

Port checks:
- `netstat -ano | grep :5776` shows which PID owns the port; check that process's window title so you import into the right project (MRAP once went to the SHS_Vests Workbench).
- Port 5776 closed = Net API off in that project (`enableNetApi=false`, port 5775 in the registry, S-97 14 Dec). Ask the owner to turn it on.
- After an out-of-memory crash the closed Workbench keeps running windowless and holds 5776.
- A Steam Tools update without the matching game update breaks the Game module and the Net API (1.9.0.42).

## Logs: play mode and errors

- Workbench logs: `C:\Users\fanni\OneDrive\Documents\My Games\ArmaReforgerWorkbench\logs\logs_<date>\console.log` (also `error.log`, `script.log`). Read them first; never guess.
- **Pick the live log by the newest `console.log` FILE mtime** (or the Workbench process start time with two Workbenches open), not the newest folder name.
- **Play mode check:** last `OnGameStateChanged = GAME` later than the last `Workbench Reload Game took` means the owner is playing. Live game output lines (e.g. `[SHS_...]` prints) also mean play. Then wait or ask; never import, register or EBT-export.
- console.log is buffered: the owner's newest play may not show yet; ask when in doubt.
- After every import grep the new log lines for `(E)` and "Collider is not valid".

## Import flow (the recipe every vehicle used)

Scripts to copy: `UH1Y_Work/scripts/export/wb.py` (port of `Airframe_Work/scripts/export/wb.py`), K-17 `s8a_import.py`, Titan `tt_import.py`, S-97 `s97_wb.py`, RAH `rah_wb.py`.

1. **Ask for the Workbench slot** (project open on the right mod, not playing). Note memory before heavy imports.
2. `copy`: staging → mod folder, new files only, never overwrite.
3. `reg`: `RegisterResource` each PNG that has no `.edds.meta`. **Do NOT pre-write `.edds.meta`** (RegisterResource then does nothing). Wait for the last `.edds`, then read each GUID from the meta Workbench wrote (`Name "{GUID}path.edds"`).
4. `stage`: write `.emat` + `.emat.meta` (fixed GUIDs) using those texture GUIDs, and `.xob.meta` per model:
   - `FBXResourceClass PC`, `ExportSkinning 1` for skinned models, `MaterialAssigns` (SourceMaterial → AssignedMaterial emat), `MeshParams`, and per collider `GeometryParam <name> { LayerPreset "VehicleComplex|VehicleSimple|FireGeo|Debris" SurfaceProperties { "{GUID}...gamemat" } Mass 0 Margin 0 }`. Tail of the meta copied from a working xob.meta (MaxxPro base).
   - Emat kinds: `MatPBRBasic { BCRMap NMOMap }`; glass `MatPBRBasicGlass { BlendMode AlphaBlend CastShadow 0 AlphaMul 0.3 }`; rotor blur `MatPBRBasic { Cull none Emissive ... BlendMode AlphaBlend OpacityMap }`; decal `Sort decal`; screen/render target `MatCommon` with `AlbedoMap "$rendertarget"` (one `$rendertarget` per entity: atlas small displays).
   - Point every FBX material at a real emat before import: Workbench auto-creates empty emats for unmatched materials and the automatic re-import after that froze it.
5. `regemat`: register the emats.
6. `fbx <rel> <skin>`: **copy the `.xob.meta` BEFORE the FBX** lands in the mod (the file watcher auto-imports an FBX on arrival, locks the meta, makes stray `_T.emat`, and once hung Workbench). Then `ExportFBXResource`, wait for the `.xob` to appear, read the log.
7. Prove it: log rebuild line + read the xob (strings `VehicleComplex`, `VehicleSimple` present; bones; collider count). Diff the new `.xob.meta` against the backup: a reimport rebuilds surface materials from FBX material names and reset custom armour gamemats to `armor_10mm` on two hulls; wait a few seconds before reading it.
8. Prefabs and clips last, in separate passes: parts first, then the prefabs that reference them (copying all at once gave a burst of "Wrong GUID" errors; a restart cleared it).

## Re-import and rebuild traps

| Change | What works |
|---|---|
| Changed FBX | Delete the `.xob` (keep the `.meta` so the GUID survives), call `ExportFBXResource` again. Rewriting only the meta does NOT rebuild (waited 420 s). `RegisterResource` does not rebuild an existing xob. |
| `.xob.meta` LayerPreset/gamemat edit | Wiped by the next `ExportFBXResource`; the layer must come from the FBX `usage` property. |
| Changed PNG | `RegisterResource` returns Ok but does not rebuild. With Workbench running, `touch` the PNG; the watcher logs "Reimporting 1 textures ... Build successful" (GUID unchanged). Textures rebuild only once the Workbench window has focus. Safest: a new file name (GM images, rotor blur `_A2`). |
| Changed `.txa` | The built `.anm` is NOT rebuilt (even with the .anm moved away). Install under a new name (`_v2`, `_v3`) and repoint the `.asi`. A fresh Workbench session also rebuilds. |
| Changed `.asi` | Not rebuilt reliably: publish under a new `_vN` file name. |
| Changed `.agr`/`.agf` | Loads only on a full Workbench restart (new log folder). |
| Pre-written `.anm.meta` | Makes RegisterResource do nothing: let Workbench write it. |
| Prefab open in a tab | Edits are cached; Workbench may later save its stale copy over yours (SHS_Titan_Winch.et lost its winch component twice). Ask the owner to close that prefab before you save. |
| New `.c` file | Not compiled until the owner compiles/reloads ("Unknown class" until then). |

Other import facts:
- `.anm` copied then `.meta` races the watcher ("Could not load metafile"); re-register.
- Building clips while prefabs/`.asi` already reference them crashed Workbench once (likely cause): build clips first, install graph + prefabs after.
- Importing with a world loaded but play stopped worked; prefabs installed with Workbench open and play stopped worked when the owner said it "doesnt need to be closed".
- Memory: heavy meshes with many UV islands OOM the importer (CROWS 171k split verts ate 100 GB). Test one heavy import with the owner told, watching memory.
- Do not batch-edit while Workbench is reimporting its own queue (owner: "overwhelming it"). Small batches.
- The Net API cannot load or spawn prefabs; the owner checks them in the world.

## Reading vanilla data

- Paks: `...\Arma Reforger\addons\data\*.pak` (PAC1 FORM; FILE chunk is a tree; zlib data). Reader: `Mrap_Work/scripts/pak.py` (`P = pak.load(); pak.read(P, path)`); also `Mrap_Work/scripts/anim/pak.py`. Rebuild the index after a game update.
- Vanilla GUIDs: `grep -a` the paks for `{GUID}path` references.
- Skeleton/frames: `xobb.py`, `vskel.py`, `vworld.py <xob> bones` (Airframe_Work), `xb3.py` (Mrap_Work tur).

## Testing without the owner's hands

- **Dedicated Server Tool** in Workbench loads mods from source (no publishing). Server log `Documents/My Games/ArmaReforger/logs`; clients `Documents/My Games/PeerPlugin1/logs`, `PeerPlugin2/logs`. A Workshop copy in `ArmaReforger\addons\<name>_*` shadows the source on peer clients ("script source code checksum does not match").
- **Headless server tests** with `ArmaReforgerServerDiag.exe` (`C:\Program Files (x86)\Steam\steamapps\common\Arma Reforger Server`): one at a time on this PC (port 2001, `-bindPort` ignored). Used for compile checks (scripts-only Core copy), seat/fire tests and the flight bench.
  - Flight bench: `side-session-notes\local_796e7f1d-28ed-4c98-84d8-094b6cd74b0e\flightbench\` (`run.sh <work dir> 190 [cfg.json]`, then `report.py`). Queues itself with a lock folder; run in the background; ~3 min, no window.
  - Trap: brand-new prefabs are missing from `resourceDatabase.rdb` until Workbench writes it; the test server spawns them but won't crew them. Test their content under an already indexed prefab name.
  - Headless compile does not catch runtime traps (float array index).
- Test layer: variants in `profile/Flightline_Layers/default.layer` (Workbench reloads the layer on change) for A/B isolation; throwaway child prefabs load fresh.
- Recorders: `SHS_MRAP_DriveRecordComponent.c` (wheeled), `SHS_UH60_NetRecordComponent.c` (aircraft), `[SHS_SLING] t` flight record. Remove before release.
- Passive look at the owner's screen: `PrintWindow(hwnd, dc, 2)` on the World Editor window (no focus change). No clicks.
