# EchoVerse — Every Choice Creates an Echo

EchoVerse is a browser-based, story-driven 3D adventure built with Babylon.js, React, and a tRPC backend. You play a traveler arriving at **Echoroot**, a twilight village whose crystal has been shattered by a forgotten betrayal. Every conversation you have, every trust you give or break, and every act of mercy or cruelty is written into the village's memory — an **Echo** — and the world remembers.

## The Core Loop

The game revolves around one idea from the original design brief: **choices persist**. The village's three inhabitants — Elder Elara, the exiled mapmaker Kael, and the cursed keeper Miren — each carry their own memories and grudges. When you make a choice, the **Echo System** records it, the **Relationship System** updates how each NPC feels about you (and whether they trust you next time you speak), and the **Quest System** branches the story "The Broken Echo" accordingly.

| Choice moment | Branches | Consequence |
|---|---|---|
| Speak with Elara | Promise help / Refuse | The village opens its doors to you — or distrusts you |
| Trust Kael with the secret | Tell the truth / Hide it / Betray Elara | Kael reveals the ruins path, warns you off, or alerts Elara |
| Shadow Wisp combat | Fight your way to the altar | Survive with scars, or be driven back |
| Judge Miren at the altar | Purify / Destroy / Abandon | The Guardian's Blessing, the Keeper's Curse, or a hollow victory |

At the end of the story, the **Echo Ledger** summarizes every choice you made, the echo it produced, and the consequence it created — plus how Echoroot remembers you numerically (relationship scores). Replaying with different choices produces a different ledger, demonstrating the memory mechanic.

## Game Systems (vertical slice of the requested design)

The implementation delivers the four pillars from the original Unity design doc, translated to a web stack:

1. **Echo System (`client/src/game/systems/EchoSystem.ts`)** — records `Choice → Echo → Consequence` triples and persists them; drives the Echo Notification overlays and the final Echo Summary.
2. **Relationship / NPC Memory (`RelationshipSystem.ts` + authored dialogue)** — each NPC tracks a numeric bond and a set of remembered events; dialogue nodes gate on memories, so a betrayed NPC will reference your betrayal next time you talk.
3. **Quest System (`QuestSystem.ts`)** — the five-stage quest "The Broken Echo" (arrive → investigate → ruins → judgment → resolution), with stages set by your choices.
4. **AI Dialogue (`server/routers/npcChat.ts` + `client/src/game/services/GeminiService.ts`)** — NPCs can generate contextual free-form replies through the built-in LLM API, receiving the full conversation context, current relationship state, and remembered echoes; falls back to authored dialogue trees when the AI is unavailable or fails.

## Architecture

The project is a fullstack Vite + React + Express + tRPC app. Babylon.js runs in a full-screen `<canvas>`; React renders the overlay UI (HUD, dialogue panel, menus) on top, connected through a thin `UIBridge` event bus. The render loop updates world simulation and camera in a single `engine.runRenderLoop` per `GameCanvas` mount.

```
client/src/game/
  data/        types, NPCs, story constants
  systems/     EchoSystem, RelationshipSystem, QuestSystem, SaveSystem, AudioSystem, UIBridge
  services/    GeminiService (AI dialogue over tRPC)
  world/       GameWorld, Player, NPCActor, ShadowWisp, CameraController
  scene.ts     Babylon scene entry (createGameScene)
server/routers/npcChat.ts   invokeLLM-based AI reply procedure
```

Static art (hero, portraits, textures, sprites) lives in webdev storage and is referenced via the `/manus-storage/...` URLs in `client/src/game/assets.ts`.

## How to Play

| Control | Action |
|---|---|
| WASD / arrows | Move |
| E / Space | Interact with NPCs and the altar |
| J / left click | Strike (during combat) |
| Esc | Pause menu (save, load, restart) |

Walk the village at dusk, talk to the three NPCs, and decide what kind of echo you want to leave. The game auto-saves on every choice; the pause menu supports manual save/load slots in localStorage.

## Development

```bash
pnpm install   # dependencies
pnpm dev       # dev server (Babylon scene on :3000 preview)
pnpm test      # vitest (auth + npcChat router specs)
pnpm check     # tsc --noEmit
```

Append `?demo=1` to the URL for an automated playthrough (useful for screenshots and testing the full pipeline).

## Notes

- The game requires no login; auth was upgraded to fullstack solely to power the server-side LLM calls securely.
- AI dialogue replies are rate-limited and fall back silently to authored content, so the game is fully playable offline-style even when the LLM is unavailable.
- Customer/UGC content policy was respected: no fabricated reviews or testimonials appear anywhere in the game.
