# EchoVerse — Design Brainstorm

> Game brief: story-driven Action RPG vertical slice. "Every Choice Creates an Echo."
> One village, one quest ("The Broken Echo"), 3 NPCs with persistent memory,
> choice → memory → consequence loop, multiple endings, Echo Summary screen.
> Played in-browser (Babylon.js 3D core + React UI overlay).

## Three Stylistic Approaches

### 1. Luminous Reverie
Mystical twilight-forest fantasy: deep indigo dusk skies, glowing bioluminescent accents,
soft volumetric silhouettes. Emotional intent: wonder and melancholy of a world that remembers.
**Probability: 0.07**

### 2. Weathered Storybook
Hand-painted watercolor-meets-parchment, warm amber lantern light, ink-brush character art,
visible paper grain. Emotional intent: an intimate folktale being told around a fire.
**Probability: 0.04**

### 3. Ritual Minimal
Muted stone-and-ceramic palette, stark geometric architecture, thin gold line motifs,
ritual/museum-like stillness with sudden bursts of crystalline light. Emotional intent:
archaeology of memory — calm surfaces that ripple.
**Probability: 0.03**

---

## CHOSEN: Luminous Reverie

### Design Movement
"Bioluminescent twilight fantasy" — inspired by Ori and the Blind Forest / Gris lighting
schemes, translated into a 3D village setting. A world painted in dusk, lit from within.

### Core Principles
1. **Memory is light** — every UI element, particle, and echo effect uses living glow against deep dusk; choices literally "light up" the world.
2. **The rippling surface** — echo/consequence events always ripple outward (circular pulse motifs, expanding rings).
3. **Legible contrast** — the 3D scene is moody-dark; all HUD/dialogue surfaces are frosted-glass panels with crisp type, so the demo reads instantly to judges.
4. **Emotionally restrained drama** — no screen shake spam; one big Echo Created moment, designed like a ceremony.

### Color Philosophy
- World base: deep indigo-violet dusk `oklch(0.18 0.05 285)` — a world holding its breath.
- Echo signature: cyan-teal radiance `oklch(0.85 0.14 210)` — the color of memory made visible.
- Danger/corruption: ember red-orange `oklch(0.65 0.19 30)` for the "Shatter" ending branch.
- Trust/kindness: warm gold `oklch(0.85 0.13 85)`.
- Rationale: dusk = the village after losing its memory crystal; every glow the player triggers is proof that choices matter. The palette itself tells the story.

### Layout Paradigm
- Game canvas full-bleed; UI as layered "glass shards": quest tracker pinned top-right
  (angled shard, not a rectangle), dialogue panel anchored bottom-center with NPC portrait on left,
  Echo notification as a centered ceremonial overlay, Echo Summary as a full-screen ritual tableau
  with a timeline of choices flowing top-to-bottom like falling water.
- Avoid centered hero layouts — HUD elements hug edges asymmetrically.

### Signature Elements
1. **Echo ripple** — expanding cyan ring pulse whenever a choice is recorded; appears in 3D (particles) and UI (border ripple).
2. **Memory threads** — thin luminous lines connecting the quest tracker entries to the player's journey; choices leave a thread in the summary.
3. **Crystal glyph** — the Echo Crystal hexagram appears as logo, save icon, dialog accents, and loading ornament.

### Interaction Philosophy
Interactions confirm before they animate: press feels instant (scale 0.97), rewards feel ceremonial (ripple + glow). Dialogue choices are presented as glowing runes the player "strikes" — striking one sends a ripple and dims the others.

### Animation
- UI: 180–260ms ease-out `cubic-bezier(0.23,1,0.32,1)` for panels; never ease-in.
- Echo Created overlay: 500ms ceremony — rings expand from center, then text resolves, total ≤ 2.2s.
- Ripple on choice: 600ms expanding ring, 1px stroke, fades by 80%.
- Dialogue lines: 200ms fade-up, 40ms stagger.
- Camera: slow lerp to framed NPCs on dialogue start (cinematic 1.2s ease-in-out).
- Respect prefers-reduced-motion.

### Typography System
- Display/headlines: **Cinzel Decorative** — carved-stone fantasy, used for titles, chapter lines, Echo notifications.
- Body/UI: **Outfit** — clean geometric, high readability for dialogue and HUD.
- Hierarchy: quest titles in Cinzel small-caps 14px tracking-wide; dialogue body Outfit 16px line-height 1.6; choice buttons Outfit 600 15px.

### Brand Essence
EchoVerse — a 3-minute playable story where every choice ripples through the world and remembers itself; for players (and judges) who want their decisions to mean something. Adjectives: **luminous, weighty, intimate**.

### Brand Voice
Speaks like the world itself remembering — second person, hushed, consequence-forward.
Examples:
- "You told the truth. The village won't forget."
- "An echo has been cast — this world will answer it back."
Ban: "Welcome to our website", "Get started today", generic button filler.

### Wordmark & Logo
Wordmark "ECHOVERSE" in Cinzel Decorative with the final E formed by a broken-hexagon crystal glyph that radiates one ripple ring. Logo mark: hexagonal crystal with a single ripple arc, cyan glow, transparent background.

### Signature Brand Color
**Echo Cyan** — `oklch(0.85 0.14 210)` (#5FE0F0-ish). Unmistakable: everything the player changes, glows cyan.
