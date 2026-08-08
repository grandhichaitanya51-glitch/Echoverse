# EchoVerse — Memory & Debug State

## Status: Game is FUNCTIONAL
- Real browser shows full 3D village, textured ground, player, HUD, demo autopilot works.
- Earlier blank screenshots were a screenshot-tool artifact (WebGL frame not captured in headless screenshot), NOT a bug.
- Dual render loop fixed: single loop in GameCanvas does world.update + scene.render; scene.ts loop removed.
- TypeScript clean, vitest passes (npcChat.test.ts 3 tests + auth.logout 1 test).
- Fullstack upgrade done: db/server/user features, npcChat.react tRPC via invokeLLM (BUILT_IN_FORGE LLM proxy), GeminiService rewritten with createTRPCUntypedClient + httpBatchLink, fallback lines always work.
- demo=1 query param on GameCanvas via Home.tsx.

## E2E test state (browser playtest, 15:45)
- Demo autopilot works end-to-end: Elara dialogue completed (Elara +25, Carried Echoes: Village Lantern), quest advanced to "Investigate Kael near the village well".
- Kael dialogue open: portrait renders, NPC speech shows, two choice buttons render with tone subtext, Echo Notification shows (Choice: Shared Elara's secret with Kael; Echo: Trust Given Freely; Consequence: Kael opens up — reveals the ruins path). Camera frames NPC cinematically.
- Next: keep watching demo until ending + Echo Summary screen, then polish + README + deliver checkpoint d82711da.

## Remaining work
- Verify demo end-to-end through dialogue choices + combat + ending (browser).
- Polish pass, README.md, checkpoint, deliver (user publishes via UI button).

## ASSETS
- All art uploaded via manus-upload-file --webdev; URLs in client/src/game/assets.ts as /manus-storage/ev_*.png
- Local originals in /home/ubuntu/webdev-static-assets/

## Key files
- client/src/game/world/GameWorld.ts — orchestrator, demo autopilot updateDemo() lines ~718-760
- client/src/game/data/npcs.ts — dialogue trees, elara/kael/miren
- client/src/game/systems/{EchoSystem,QuestSystem,SaveSystem,AudioSystem,UIBridge}.ts
- client/src/game/services/GeminiService.ts — calls trpc npcChat.react
- server/routers/npcChat.ts + server/routers.ts
- client/src/components/game-ui/*.tsx — MainMenu, Hud, DialoguePanel, EchoNotification, PauseMenu, EndingScreen, EchoSummary
- client/src/pages/Home.tsx — GameCanvas + GameUI overlay
- client/src/components/GameCanvas.tsx — Babylon engine + single render loop

## Quirks learned
- Babylon 9: Texture from Materials/Textures/texture; uScale/vScale on Texture; cast diffuseTexture null check.
- StrictMode double-mount guard in GameCanvas (startedRef).
- UIBridge uses queueMicrotask events; React subscribes useEffect.
- vitest test mocking server/_core/llm invokeLLM/listLLMModels.
- @trpc/client v11: TRPCClient is typed procedure record; use createTRPCUntypedClient from "@trpc/client" with mutation(path, input, opts).
- webdev_take_screenshot may capture stale/black WebGL frames; verify with browser tool for WebGL scenes.
## Final polish state (15:54)
Full E2E verified: demo autopilot (Elara → Kael → ruins combat → Miren save_miren → "The Guardian's Blessing" ending → Echo Summary ledger with 3 echoes + relationship scores + restart) works. Bugs fixed: quest stage investigate→ruins on entering ruins; demo step 7 chases nearest wisp while attacking.

Done so far in polish pass: Player popsicle replaced with hooded cloak (cylinder+sphere hood+hem flare+portrait sigil plane at y=2.05, emissive white). Crystal already has point light + emissive cyan — good. NPC portrait sizing (1.5x2.0 y=1.35) appears normal at dialogue distance; frameNPC offset (2.2,2.2,3.4).

Remaining: verify player sigil renders OK in browser; write README.md; run pnpm test; save checkpoint; deliver result message (user publishes via UI button).

Checkpoints: d82711da (fullstack+AI chat). ASSETS: /manus-storage/ev_hero_main_cc30315a.png etc (see client/src/game/assets.ts).
