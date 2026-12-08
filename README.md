# MetalHeart — Kona Fields (browser game)

A single-file, browser-based open-world game (`public/game/index.html`, served at `/game/`). Kona Fields, 14, walks one continuous city called MetalHeart. The city is built from Three.js low-poly meshes with a PS2-era look: flat shading, fog, a 640x360 internal resolution scaled up with hard pixels, and scanlines. Kona uses Echo abilities against supernatural enemies, reads the people and places of the city, and gathers five memories to restore her identity at the clock tower.

The game is a single HTML file with inline module script. Three.js r160 loads through an importmap from jsDelivr. There are no image or audio assets. Everything is procedural simple shapes.

## World
One 3000 x 3000 unit city, with roads on a 200-unit grid. It is not split into rooms. The follow camera moves with Kona across every district.

| District | Character |
|---|---|
| MetalHeart Underground (centre, spawn) | Neon nightlife, the club, DJ Velvet, the central plaza |
| Educational District (north-west) | The school, the library, Old Tsuru. Its Distorted version reveals a hidden classroom |
| Residential District (west) | Apartment blocks and houses. The seam building (apartments) is here, with the corridor and the Distorted gate |
| Commercial District (east) | Arcade, cafe, Mari. Shops and neon |
| Subway & Labs (south-centre) | Subway stairs, the laboratory, Pell |
| Forest Outskirts (north-east) | Dense trees and the forest enemy mix (drift, wisp, mask) |
| Clockside Quarter (south-east) | The clock tower. It is the win goal |
| Displaced District (north-centre) | Gothic blocks. Intended as the overlap zone (see Not yet implemented) |

Districts are defined in `DISTRICTS`. Buildings are placed with a seeded RNG, so the layout is the same on every run.

### Supernatural pocket
A separate, self-contained zone at (4000, 4000), off the city map. You reach it only through the Distorted corridor's gate with E. It has its own walls, spires, a stone, and a far gate that returns you to the corridor.

## Controls
- **WASD**: move, relative to the camera (W goes away from Kona)
- **Arrow keys** or **right-drag**: orbit the camera around Kona. Up and down change pitch
- **Mouse** / **reticle**: aim at the ground point under screen centre
- **Left click** (hold): shoot shards
- **R**: Echo Pulse (area blast, 6s cooldown, 30 Echo)
- **E**: speak to a person, commune with a shrine (25s cooldown per shrine), read the stone, cross the seam or the far gate
- **F**: reach between the lines (Distorted on or off). Does nothing in the pocket
- **Enter**: start or restart

The HUD shows Heart (health), Echo (ability energy), and Self (identity), a memory counter, the realm label, a compass to the nearest memory (or the clock tower once all five are found), and a minimap. The minimap shows NPCs, memories, enemies, and Kona's facing.

## The three states of reality
The states share the same ground. They are not menu dimensions.

- **Ordinary** (`realm = 'ordinary'`): the living city. The seam building's door is solid, and its corridor is sealed by a barrier.
- **Distorted** (`realm = 'distorted'`): the veil. Kona taps in and out with F. Tapping in costs 8 Self, and the veil drains 3 Self per second. The seam building shows glyphs and a pink ghost outline. The school is ghosted, and its hidden classroom becomes walkable (`hiddenB`). The corridor opens, with a hollow double of Kona that speaks in conflicting memories. Standing near the hollow drains Self faster. NPCs answer with their Distorted lines (`alt`). The veil lets go by itself after 12 to 20 seconds, when Self runs out, or when a blow lands. Each forced exit costs Self or sets a lockout (30s after Self runs out).
- **Supernatural** (`realm = 'supernatural'`): the far side pocket. Crossing the gate costs 25 Self. The stone restores 10 Self once.
- **Self** (identity, 0 to 100) is Kona's grip on her name. Memories restore 25, shrines restore 15, the stone restores 10. A low Self makes the veil more likely to pull Kona in near the seam (ordinary world).

## Enemies and combat
- **Drift**: chaser
- **Wisp**: keeps range and fires glowing orbs
- **Mask**: slow stalk, then a fast lunge
- Enemies spawn in a ring around Kona. The forest mix leans toward wisps. The pocket mix is drift and mask.
- Health embers drop sometimes. Shrines heal and refill Echo.

## Memories and win
Five memory fragments, one per district. The Educational one only appears in the Distorted. Collecting all five starts the clock tower and then reaching the tower wins the game.

## Read-only test hook
`window.__metalheart` exposes:
- `snapshot()`: read-only state (realm, zone, identity, district, positions, landmark footprints)
- `teleport(x, y)`, `setIdentity(v)`: test setup
- `setCamera(yaw, pitch)`: aim the follow camera for screenshots
- `project(x, y, h)`: project a world point to canvas pixels, for checking what is in frame

The game does not use these itself.

## Routes
- `/game/`: the game (served directly by Cloudflare Pages via `public/game/`; excluded from the Worker in `_routes.json`)
- `/`: Hono template page (unchanged)

## Not yet implemented
- The Displaced District overlap. It is a plain gothic district today. Realities do not overlap unpredictably there yet.
- Subway and laboratory interiors. Only the stairs and lab footprints exist, and they are not walkable interiors.
- Forest Outskirts creatures beyond the shared enemy types, and forest-only phenomena.
- NPC routines (they stand still; their dialogue changes by realm).
- Distorted classroom and school content beyond the hidden room.
- Altered NPC appearances (dialogue changes only).
- Ambient experimental electronic sound. There is no audio yet.
- Save progress, leaderboards, pause menu, settings.
- Balance: the Self economy, slip chance, and enemy numbers are untuned.
- Performance: measured only in headless SwiftShader (about 2–3 fps). It has not been checked on a GPU browser.

## Next steps
- Playtest on a real GPU to measure frame rate. Trim draw calls if needed (merge static buildings per district).
- Build the Displaced District overlap: a zone where realm changes at random and layouts swap.
- Add a walkable subway and laboratory interior.
- Add NPC routines that change with the veil.
- Add ambient audio and a CRT/analog layer to the HUD.

## Development
```txt
npm install
npm run build
pm2 restart webapp   # wrangler pages dev on port 3000
```

Test with Playwright (headless Chromium with SwiftShader): load `/game/`, use `window.__metalheart`, and check the console for errors.

Deployment is not configured yet. The project can deploy to the user's own Cloudflare account or to Genspark hosting. Either deploy path needs an explicit choice first.
