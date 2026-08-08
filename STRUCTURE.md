# EchoVerse

## Runtime

- Babylon.js 9.x (`@babylonjs/core`, `@babylonjs/loaders`)
- TypeScript + Vite + React 19 (WebDev static template)
- Browser URL: `http://127.0.0.1:5173`
- Dimension: 3D (third-person) with React DOM overlay UI

## App Entry

- `client/index.html` -> `client/src/main.tsx`
- `client/src/main.tsx` -> renders `App`
- `client/src/App.tsx` -> `/` route renders `GameCanvas` ONLY
- `client/src/components/GameCanvas.tsx` -> Babylon engine lifecycle (init once, dispose on unmount, resize)

## Game Entry

- `client/src/game/scene.ts` -> `createGameScene(engine, canvas): Promise<GameHandle>` — wires World + systems
- `client/src/game/assets.ts` -> generated asset URL manifest (`/manus-storage/...`)

## Game Modules (`client/src/game/`)

Framework-agnostic plain TS classes; React knows nothing about gameplay rules.

- `world/GameWorld.ts` — scene ownership, actor list, update loop, `?demo` AutoPilot
- `world/Player.ts` — movement, collision with world bounds, interaction raycasting
- `world/CameraController.ts` — third-person follow + cinematic framing lerp for dialogue
- `world/NPCActor.ts` — billboard portrait plane, idle bob, name tag, interaction zone
- `world/ShadowWisp.ts` — combat enemy, HP, hover motion, hit feedback
- `systems/EchoSystem.ts` — records choices as data-driven Echo entries; mutates world flags; data-driven via `echoDefs.ts`
- `systems/RelationshipSystem.ts` — per-NPC relationship score, thresholds (distrust/neutral/trust/ally)
- `systems/QuestSystem.ts` — stage machine for "The Broken Echo" (stages + flags); branches via world flags set by EchoSystem
- `systems/NPCMemorySystem.ts` — per-NPC memories (max 3), retrieval by relevance to current context
- `systems/SaveSystem.ts` — localStorage persist/restore (echoes, relationships, memories, quest stage, inventory, ending flags)
- `systems/AudioSystem.ts` — WebAudio synth SFX + ambient drone; `play(kind)` API
- `services/GeminiService.ts` — contextual NPC reply generation via built-in LLM proxy
  (env-injected key; never hardcoded), structured context prompt, timeout + typed-fallback.
  The GAME decides dialogue tree/choices; AI only flavors NPC reactive lines.
- `services/UIBridge.ts` — tiny event-bus-style singleton React subscribes to
  (dialogue open/close, hud state, echo notification, inventory, pause) via `subscribe(listener)`.
- `data/echoDefs.ts` — data-driven choice/echo definitions (id, flag mutations, relationship deltas, quest effects)
- `data/npcs.ts` — NPC personality/voice data + authored fallback dialogue tree
- `data/story.ts` — story beats, quest stages, endings metadata

## React UI (`client/src/components/game-ui/`)

- `GameUI.tsx` — root overlay; subscribes to UIBridge; renders current phase (menu / hud / dialogue / echo / summary / pause)
- `MainMenu.tsx`, `DialoguePanel.tsx`, `EchoNotification.tsx`, `EchoSummary.tsx`,
  `Hud.tsx` (health, quest shard, interaction prompt, inventory drawer), `PauseMenu.tsx`

## UI Bridge Contract (game -> React)

Game calls `UIBridge.emit(kind, payload)`. React re-renders overlay accordingly.
Game pauses player input while dialogue/summary overlays are active (input gate in Player).

## Assets

- Generated textures/portraits uploaded via `manus-upload-file --webdev`, URLs in `client/src/game/assets.ts`
- Audio: WebAudio synthesis (no files)
- Favicon: generated crystal glyph

## Verification

- `pnpm check`
- `pnpm dev` + `webdev_take_screenshot`
- `?demo=1` deterministic autopilot: enters village, talks Elara, investigates Kael, fights wisps, makes the pivotal choice, sees Echo Created, reaches ending summary
