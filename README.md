# Zombie Tsunami

A canvas-based, horde-building side-scroller. You start as a single zombie, bite pedestrians to grow your horde, and crash through cars, trucks, and bombs while dodging holes — built as a single-file HTML5 game for the [Farcade](https://farcade.ai) platform.

## Gameplay

You lead a zombie horde down a continuously scrolling road. Bite humans to convert them and grow your numbers; jump over holes; smash cars (need 4+ zombies) and trucks (need 8+); destroy bombs (need 4+ zombies, or any count if **Sword** is active). The run ends the moment your last zombie dies — fall into a hole or eat a bomb without enough horde or a Sword and it's over.

**Score sources**

| Action | Points |
|---|---|
| Bite a human | +100 |
| Pick up a power-up | +200 |
| Destroy a bomb (with Sword) | +300 |
| Smash a car (needs 4 zombies) | +500 |
| Smash a truck (needs 8 zombies) | +800 |

The HUD tracks current horde count, total Zombies Created, distance in meters, and live score.

## Controls

- **Jump** — `Space` / click / tap (hold longer for a higher jump)

Inputs are debounced via a `jumpCooldown` so rapid taps don't double-fire.

## Power-ups

Power-ups alternate-spawn roughly every 1200 frames:

| Power-up | Duration | Effect |
|---|---|---|
| Giant Mode | 420 frames | All zombies grow 1.5× and trample obstacles |
| Sword | 420 frames | Solo-destroy bombs and vehicles |
| UFO | Instant | Converts every unbitten human on-screen and clears obstacles |

## Obstacles

- **Holes** — instant death to any zombie that falls in
- **Bombs** — kill the first zombie hit; destroyable with 4+ zombies or any Sword carrier
- **Cars** — smash with 4+ zombies (+500)
- **Trucks** — smash with 8+ zombies (+800)

## Tech

- **Rendering** — `<canvas id="gameCanvas" width="1200" height="600">` with a 2D context driven by `requestAnimationFrame`
- **Pixel art** — `image-rendering: pixelated` (plus `-moz-crisp-edges` / `crisp-edges`) for crisp upscaling
- **Font** — system `Courier New` (no Google Fonts)
- **Assets** — Sprites and audio (bite, explosion, power-up, looping BGM) hosted on Vercel Blob storage
- **Viewport** — `width=device-width, initial-scale=1.0`
- **Dependencies** — Farcade Game SDK only; no build step

## Farcade SDK integration

Loaded via:

```html
<script src="https://cdn.jsdelivr.net/npm/@farcade/game-sdk@0.3.0/dist/index.min.js"></script>
```

| SDK call | When |
|---|---|
| `singlePlayer.actions.ready()` | After initial asset load |
| `singlePlayer.actions.gameOver({ score })` | When the last zombie dies |
| `singlePlayer.actions.hapticFeedback()` | On jumps, power-up pickups, and bomb/vehicle smashes |
| `on("play_again", …)` | Calls `resetGame()` to restart the run |
| `on("toggle_mute", data)` | Applies `data.isMuted` to audio |

All calls are guarded so the game still runs standalone.

## Run it locally

No build step. Either:

```bash
start main.html
# or
python -m http.server 8000
```

## Project layout

```
.
├── main.html   # Entire game — HTML, CSS, JS inline
└── README.md
```
