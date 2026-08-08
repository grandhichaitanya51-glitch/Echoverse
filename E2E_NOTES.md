# E2E notes

- Elara +25, Kael +25, items (Village Lantern, Kael's Ruin Map) all registered. Quest stage "ruins".
- 5 Shadow Wisps render in ruins area. Clicked one wisp: count still 5 after ~3s. Wisp may need closer range or the click raycast missed. Check ShadowWisp hit handling and GameWorld handleStrike.
- Demo autopilot should be attacking via demoStep too (updateDemo does combat steps?). Check demo timer: at 15:45:51 wisps=5; demo timer waits ~6s per step.
## Update (15:49)
The stage fix works: quest now reads "Defeat the Shadow Wisps guarding the altar" (stage ruins), wisps dropped 5 -> 4 and one visible dying. Demo autopilot flows: Elara -> Kael -> ruins combat -> (next) Miren -> ending -> EchoSummary. Wait ~30s more then verify final screen. Remaining: polish (player capsule looks like popsicle — acceptable placeholder?), README.md, checkpoint, deliver.
## Update (15:52)
Combat + stage fix confirmed: wisps 1 remaining, player at ruins with "Speak with Miren" prompt, HUD correct. Issues to polish: (1) Miren's billboard portrait renders as a huge dark square floating in front of camera; (2) Echo Crystal is a plain cyan icosahedron (untextured flat color); (3) player model is a capsule popsicle — replace with textured sprite-plane character or improve model. Consider NPC billboard size/offset and crystal emissive material with glow. Miren portrait URL = ev_npc_miren.png.
## Full E2E verified (15:53)
Entire demo flow works: Elara → Kael → ruins combat (wisps die, HP contact damage works, drops to 73) → Miren "save_miren" → ending screen "The Guardian's Blessing" → Echo Summary "The Echo Ledger" with 3 echoes (Choice/Echo/Consequence) and relationship scores (+35/+35/+40) and restart button. The demo autopilot took "merciful" path by default (save_miren).

## Remaining polish
1. Miren billboard portrait too large/dark in front of camera (NPCActor plane sizing — check offset/scale; probably billboard plane size 3.0 at distance too close).
2. Echo Crystal plain cyan icosahedron (add emissive + glow or texture).
3. Player popsicle model (acceptable but could improve with portrait sprite plane like NPCs).
4. README.md + checkpoint + deliver.
## Polish verified (15:54)
New player model renders as hooded traveler: indigo cloak cylinder + sphere hood + hem flare + cyan rune ring + portrait sigil floating above (reads as spirit/traveler icon). Staff retained. World looks cohesive. Ready for README + checkpoint + delivery.
