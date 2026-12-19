# Owner hard rules and working rules

Quotes are the owner's own words as recorded in memory files. Dates are 2026.

## Owner rules (quoted where a quote exists)

| Rule | Owner's words / origin | Why |
|---|---|---|
| LOD0 full detail, never decimated; only LOD1+ may be decimated | 17 Dec: *"From now on Hard Rule LOD0 is always Full Detail LODs after can be decimated."* Also: *"do not Decimate it unless i fucking tell you to"*; *"they can have LODs but Never deCimate LOD0"* | Titan export collapsed hull LOD0 82.9k→50k: holes, flipped faces, moved verts in Enfusion. Pass this rule on in every modelling brief. |
| Any vehicle action without our own clip uses the vanilla clip | 18 Dec, HARD RULE | Custom troop get-out/switch clips on the UH-1Y froze players in seats. |
| Never use enfusion-mcp `wb_*` tools | *"you keep launching structures"* (26/27 Nov) | They launch a new Workbench with SHS_Structures; steals RAM and the 5776 port. |
| Every Reforger animation through the EBT | Said "over and over" (7 Dec) | Hand-encoded `.anm` were silently rejected; a whole day of test rounds lost. |
| Colliders hull-shaped, open at doors; doors/ramp/hatches have their own | 29 Nov | A box stops grenades and bullets entering an open door. |
| Vehicle textures max 2K | 4 Dec: *"Vehicle Textures Max 2k Smaller items= Lower res i dont want a 500mb helicopter most Mods for this helicopter come in around 250mb"* | Download size. |
| Each asset its own folder + own `Data` | 30 Nov | One shared Data folder is a nightmare; never group different models in one folder ("owner was furious"). |
| Turret parts and anything weapon related live in Core | 30 Nov | MRAP copies of CROWS parts meant Core fixes did not reach it. |
| Anything that belongs to a Core system lives in Core (incl. graph/asi/ast copies) | 7 Dec: *"anything related to Core need to be in the Core mod"*; *"Fastrope is a Vehicle core system"* | Core never references a vehicle mod. |
| Vehicles go in Core's catalogs | 15 Dec: *"they go in core"*; *"CORE IS THE SOURCE MOD IT CONTROLS THE VEHICLES AND THE ENTITY CATALOGS"* | Never propose removing or moving catalog entries or the empty same-GUID catalog copies in vehicle mods. |
| Each airframe its own mod | 30 Nov: *"each Airframe will have its own Mod"* | Shared airframes mod rejected. |
| `m_aAuthoredLabels + { ... }`, never a plain block | 15 Dec: *"do the same for the UH60, Mrap, Strykers and other vehicles going forward"* | A plain block dropped ENTITYTYPE_VEHICLE; versions vanished from the GM "SHS Vehicles" category. |
| Leave owner-placed parts where they are | 11 Nov: *"stop moving the back seat, leave it where I put it."* | Rebuild only the named objects; record and reapply `matrix_world`. |
| No red cross on medical markings | (memory index: green/other emblem only) | |
| Tow ropes are round steel wire, never flat | 18 Dec | |
| Gear retracts in flight | 14 Dec (S-97) | |
| Never import during play mode | 26 Nov incident | Workbench hung. |
| No desktop takeover / mouse/keyboard input | SHS-Mods `AGENTS.md`; Discord windows got closed by mistake; *"stop fucking clicking buttons"* (5 Nov, Unreal) | Use only Blender MCP, Painter MCP and the Net API. Passive capture only (`PrintWindow`). |
| No SendKeys into the game | memory `no-sendkeys-into-game` | Synthetic keys landed in the owner's chat box. |
| Owner tests each round by hand; ask before launching a game/test window | memory `test-games-owner-grabs` | The owner picks up windows you open. |
| No `.blend` texture "repacking" when not needed | 19 Dec UH-1Y: *"you dont need to repack anything"* | Fix texel density by splitting materials, not re-UVing. |
| Ground vehicles never get aircraft avionics | 18 Dec (Titan) | Use Core `SHS_GroundMfdComponent`. |
| Seat move 0.25 m aft on the UH-60 is rejected for good | 6 Dec: *"we are not using the .25 shift it was a bad shift"* | Never propose it again. |

Owner choices that are not up for re-debate: licences the owner said are settled (S-97 *"its purchased and usable"*, K-17 *"i bought it we will use it"*, UH-1Y recompiles *"they are ours"*, Typhoon creator permission); keep the unused MaxxPro gun in Core; content/naming is the owner's choice.

## Working rules (from repeated mistakes)

- **Ask for the Workbench slot** before any import or reimport; say up front that a script import shows no popup, then prove it with the log line and a read of the xob.
- **Ask before closing Workbench.** Plain script/text edits go in with Workbench open (the owner reloads/compiles). Only ask to close for things that need it (hand-edited `.anm`, prefabs/graphs open in an editor) and batch them. An install-on-close watcher (poll for the `ArmaReforgerWorkbench` process to end) saves the owner a round. Gate on `ArmaReforgerWorkbench`, not `ArmaReforger` (the owner also plays the game).
- **One heavy Blender job at a time.** Each UH-60 scene held 10–13 GB; five at once used 80% of 128 GB (*"holy fuck dude your causing blender to consume 80% of my 128gb of ram"*). At most two light jobs. Never `taskkill blender.exe`; kill only your own `-b ... -P <script>` PIDs.
- **Full Python path**, `-I`. `python3`/`py` are install-manager aliases; under `env -i` one silently installed Python 3.15. `python` alone can hang (alias).
- **Write scripts with the Write tool**; Bash heredocs with both quote kinds break. Never pipe a heredoc into `python -I -` (hung).
- **Back up before overwriting**; install scripts refuse to overwrite files they did not write (keep an `*_written.json` ownership list) and refuse in play mode.
- **Fixed GUIDs for generated files**: `sha256('<TAG>:' + relative path)[:16].upper()`; a new tag per vehicle (SHSUH60, SHSUH1Y, SHSK17, SHSINV:, ...).
- **Read vanilla before inventing.** Compare our prefab with the vanilla part doing the same job, field by field.
- **When a fix doesn't work, add a recorder, don't guess again.** Four MRAP fixes reasoned from the model failed; one recorded drive found it.
- **Act on the owner's hunch** ("it's colliding with itself" was right twice).
- **Never say "everything is installed" while a model import is outstanding.** State installed / staged / tested every time.
- **Say "unverified" when unsure.** Presenting guesses as fact (PIP optics) made the owner furious.
- **Warn before scripted detail work** on complex vehicles: scripts reach a measured blockout, not a hero asset (memory `complex-models-limit`). When the owner says "iterate", iterate one part at a time, owner picks the next worst part.
- **Look at frames, not only numbers**: odd hand shapes, clothing tears, thumbs-up thumbs get rejected. Never send a render with clothing tears.
- **Another session may edit the same mod.** Patch prefabs in place; never re-copy staged prefabs over the mod; diff the live base before a FORCE prefab rewrite.
