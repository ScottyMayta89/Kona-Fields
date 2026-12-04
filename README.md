# MetalHeart — Kona Fields (browser game)

A single-screen browser game in one HTML file (`public/game/index.html`, served at `/game/`). Rendering uses a PS2-style pipeline: each of the 64 city rooms is pre-rendered once into a fixed-camera background plate, and low-poly Three.js actors, buildings occluders and effects are drawn live over it at 640x360, scaled up with hard pixels and scanlines. Kona Fields, 14, explores the surreal cyber city MetalHeart, uses Echo abilities against supernatural enemies, and gathers five memories to restore her identity at the clock tower.

## Features
- Seeded city layout: neon nightlife, gothic quarter, residential lanes, shrines, clock tower
- Enemies: Drift (chaser), Wisp (ranged orb shooter), Mask (lunge attacker)
- Shard shots (left click), Echo Pulse AoE (R), shrine healing (E)
- Five memory fragments; collect all, then reach the clock tower to win
- Game Over screen with Restart; Restart also available after winning

## Controls
- WASD / arrows: move
- Mouse: aim on the ground plane (camera is fixed per room, PS2-style camera cuts)
- Left click: shoot
- Right click (hold): walk toward cursor
- R: Echo Pulse (6s cooldown, 30 Echo)
- E: commune with a shrine (25s cooldown per shrine)
- Enter: start / restart

## Routes
- `/game/`: the game
- `/`: Hono template page (unchanged)

## Not yet implemented
- Art, audio, and sprites (currently simple shapes)
- Save progress, leaderboards
- Difficulty settings, pause menu

## Next steps
- Replace shapes with sprites and add ambient audio
- Tune enemy spawn curve and Echo economy after playtesting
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
