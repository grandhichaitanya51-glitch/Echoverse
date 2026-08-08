# EchoVerse — Build Plan

> "Every Choice Creates an Echo." A 3–5 minute playable story-driven Action RPG vertical
> slice in Babylon.js + React. One village, one quest ("The Broken Echo"), 3 NPCs,
> meaningful choices with persistent memory and real consequences, multiple outcomes,
> AI NPC dialogue (Gemini) with offline fallback, Echo Summary ending screen.

## Risk Slices (build first, verify visually)

### R1 — Babylon 3D village scene + character controller
- Procedural village: ground, houses (textured boxes), trees, crystal pedestal, ruins, fog/dusk lighting.
- Third-person follow camera, WASD movement, shift sprint, interaction proximity check (E).
- NPC sprites (billboard planes with generated portraits) placed in world.
- Verification: screenshot shows player in village with NPCs visible; `?demo` autopilot walks around.

### R2 — Echo/Consequence + Memory + Quest state machine
- Pure-TS game state: EchoSystem (records choices → world state flags), RelationshipSystem,
  QuestSystem (stage machine for "The Broken Echo" with branching paths), NPC memory (2–3 stored memories max per NPC), SaveSystem (localStorage).
- Verification: choosing to trust/deceive changes later dialogue flags, quest stages,
  and the Echo Summary content; reload restores state.

### R3 — Combat/challenge mechanic
- Lightweight: Shadow Wisps spawn at the Ruins when quest requires it; click-to-strike or
  approach-to-strike mechanic with HP, hit feedback, particle burst. Fail → retry, no death loop.
- Verification: screenshot of wisp combat with HUD health.

### R4 — Dialogue UI + AI integration
- React dialogue panel (frosted glass), cinematic camera framing on talk, typing effect,
  choice buttons as "runes". GeminiService: contextual NPC reply generator via built-in
  LLM proxy (from BUILT_IN_FORGE env), structured context (personality, relationship, memories, quest),
  graceful fallback to authored lines. AI never controls quest logic.
- Verification: NPC conversation flows with contextual replies; with AI unavailable, authored fallback text renders.

## Main Build (post-risk)
- M1 GameCanvas mount + full-screen canvas contract (StrictMode guard) — React shell only.
- M2 Main menu (generated hero art, wordmark, Play/Continue), loading screen.
- M3 HUD: health, inventory/reward panel, quest tracker (top-right shard), interaction prompt,
  Echo Created notification (ceremonial), pause menu (Esc).
- M4 Story flow: tutorial onboarding → meet Elara (elder) → investigate Kael (suspicious) →
  discover Miren (the keeper) → decision → Echo Created → consequence reactions → multiple endings
  (Restore / Shatter / Absorb variants) → Echo Summary screen.
- M5 Audio: WebAudio synth SFX (whoosh, chime, ripple, strike, ambience drone) — no external files needed; structured for asset swap.
- M6 Echo Summary ending screen: timeline of choices (CHOICE → ECHO → CONSEQUENCE).

## Verification Criteria
- `pnpm check` passes; no runtime errors in .manus-logs/browserConsole.log.
- `?demo` deterministic autopilot completes the demo flow for screenshot capture.
- Every major choice path demonstrable: trust Elara / deceive, help Kael / expose, take or leave crystal.
- Save/load: localStorage persists echoes, relationships, quest stage, items.
- Echo notification fires visibly when the pivotal choice is made; NPCs react differently afterward.
- Final deliverable via WebDev Publish (not temporary links).

## Time Budget
Demo must be completable in ~4–5 minutes; onboarding teaches the Echo mechanic in first 30s;
first meaningful choice at ~1 minute.
