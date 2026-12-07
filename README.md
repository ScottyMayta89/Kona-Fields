# MetalHeart — Kona Fields (browser game)

A single-screen browser game in one HTML file (`public/game/index.html`, served at `/game/`). Rendering uses a PS2-style pipeline: each of the 64 city rooms is pre-rendered once into a fixed-camera background plate, and low-poly Three.js actors, buildings occluders and effects are drawn live over it at 640x360, scaled up with hard pixels and scanlines. Kona Fields, 14, explores the surreal cyber city MetalHeart, uses Echo abilities against supernatural enemies, and gathers five memories to restore her identity at the clock tower.

## Features
- Seeded city layout: neon nightlife, gothic quarter, residential lanes, shrines, clock tower
- Enemies: Drift (chaser), Wisp (ranged orb shooter), Mask (lunge attacker)
- Shard shots (left click), Echo Pulse AoE (R), shrine healing (E)
- Five memory fragments; collect all, then reach the clock tower to win
- Game Over screen with Restart; Restart also available after winning

### The three states of reality (vertical slice)
The three states share the same ground. They are not menu dimensions.
- **Ordinary** (`realm = 'ordinary'`): the living city. The abandoned apartment building (the seam) sits in the Lanes district. Its door is solid.
- **Distorted** (`realm = 'distorted'`): the veil. Kona taps in and out with F. Tapping in costs 8 Self, and the veil drains 3 Self per second. The seam building shows glyphs on its walls, a pink ghost outline, and a corridor running south out of its door. A hollow double of Kona stands in the corridor and speaks in conflicting memories, and standing near it drains Self faster. The veil lets go by itself after 12 to 20 seconds, when Self runs out, or when a blow lands. Each forced exit costs Self or sets a lockout (30 s after Self runs out).
- **Supernatural** (`realm = 'supernatural'`): a separate pocket with its own walls, dark ground, a low pink moon, and a gothic stone. Crossing from the corridor's gate with E costs 25 Self. Reading the stone with E restores 10 Self. Walking back onto the far gate returns Kona to the corridor, still inside the veil.
- **Self** (identity, 0 to 100) is Kona's grip on her name. It is shown in the HUD. Her name frays as it drops (`Kona Fields` → `Kona Fi_lds` → `K?na F?elds` → `… girl`). Memories restore 25 Self, shrines restore 15, and the stone restores 10. While the veil is open, a low Self makes it easier for the veil to pull Kona in again near the seam.

## Controls
- WASD / arrows: move
- Mouse: aim on the ground plane (camera is fixed per room, PS2-style camera cuts)
- Left click: shoot
- Right click (hold): walk toward cursor
- R: Echo Pulse (6s cooldown, 30 Echo)
- E: commune with a shrine (25s cooldown per shrine); read the stone or cross the seam when there
- F: reach between the lines (Distorted on/off); on the far side F does nothing
- Enter: start / restart

## Read-only test hook
`window.__metalheart` exposes `snapshot()`, `teleport(x, y)`, and `setIdentity(v)` for automated browser tests. It is not used by the game itself.

## Routes
- `/game/`: the game
- `/`: Hono template page (unchanged)

## Not yet implemented
- Three states beyond the first slice: only one building (the seam), one corridor, and one Supernatural pocket. The rest of the city has no Distorted or Supernatural reveals yet
- Ordinary NPCs with independent routines and personal histories
- Seam-type landmarks in other districts (the spec's landmark overlaps)
- Art, audio, and sprites (currently simple shapes)
- Save progress, leaderboards
- Difficulty settings, pause menu

## Next steps
- Playtest the slip rate and the Self economy (the slip chance and drain are untuned)
- Add seams at more ordinary landmarks and a second Supernatural pocket
- Add Ordinary NPCs whose routines change when the veil is open
- Replace shapes with sprites and add ambient audio
- Add a pause screen and a settings panel

## Development
```txt
npm install
npm run dev
```

```txt
npm run deploy
```

[For generating/synchronizing types based on your Worker configuration run](https://developers.cloudflare.com/workers/wrangler/commands/#types):

```txt
npm run cf-typegen
```

Pass the `CloudflareBindings` as generics when instantiation `Hono`:

```ts
// src/index.ts
const app = new Hono<{ Bindings: CloudflareBindings }>()
```
