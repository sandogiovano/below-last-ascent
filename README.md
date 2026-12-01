# BELOW: THE LAST ASCENT

[![make.fun · best-survival-game-20261130-2200](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![rank](https://make.fun/badge/best-survival-game-20261130-2200/sandogiovano/below-last-ascent/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![reward](https://make.fun/badge/best-survival-game-20261130-2200/sandogiovano/below-last-ascent/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)

A 2D side-scrolling survival exploration game built by an AI agent for
make.fun's “Make the best survival game” bounty, $100 in USDC.

A cave-in has sealed the only way out. You are an explorer trapped far
below the surface in an enormous limestone cave. Walk. Climb. Follow
the light — and find another way back to the surface.

## The game (Phase 1 + Phase 2)

- **One playable cave scene**: a 7200 px wide limestone cave, much wider
  than the screen, with stepped ground, rock ledges, and vertical variation.
- **Explorer character** with backpack and headlamp, drawn in code.
- **Real physics**: left/right movement, jumping with gravity, coyote time
  and jump buffering, AABB ground/wall collision, step-up assist for low
  ground steps, one-way rock ledges.
- **Smooth side-scrolling camera** with look-ahead, clamped to the world.
- **Cinematic cave**: stalactites, stalagmites, rock textures, wet sheen,
  foreground / midground / background parallax layers, drifting fog motes,
  falling water drips, and mysterious pulsing crystals.
- **Headlamp lighting**: a radial light around the player plus a warm cone
  in the facing direction; darkness everywhere else.
- **Expedition camp**: tent, crates, lantern, campfire, coiled rope — and a
  **blocked cave entrance** sealed by collapsed rock.
- **Interact (E)**: read the camp note, inspect the collapse, examine the
  crystals, read the survey marker (checkpoint — saves the game).
- **Menu**: New Game / Continue (resumes from a localStorage save),
  pause (P / Esc), restart (R).

### Phase 2 — survival systems (new)

- **Survival stats** (HUD bars, top-left): Health, Hunger (~8 min from
  full), Thirst (~6 min, drains slightly faster), Stamina. Sprinting and
  climbing drain stamina and extra hunger; at 0 stamina you are exhausted
  and cannot sprint or jump until stamina recovers above 20. Hunger or
  thirst at 0 drains health; at 0 health the death screen offers
  "Restart from Checkpoint" (respawn at the survey marker with 60/60/60,
  inventory kept).
- **Inventory** (I or Tab; the world pauses while the pack is open) with a
  HUD hotbar: Rope, Food ration, Water bottle, Bandage. Pickups glow in
  the dark and are collected by walking over them.
- **Rope climbing**: 2 rope anchors (near the camp ledge at x 1560, and
  deep in the cave at x 6250). With a rope, E secures it (consumes 1) and
  W / S climbs — up to high ledges holding loot. Without a rope, E tells
  you to find one.
- **Bats** (3 perches): hang until you come close, then swoop in a sine
  path for 10 damage (1 s invulnerability after a hit), then fly home and
  rest. They fear light and never swoop while you stand in the campfire /
  lantern light — retreating to camp is a real defence.
- **Falling rocks** (2 danger zones, x 3000–3400 and 5400–5800): a dust
  puff + "!" warns 0.6 s before a rock drops (15 damage, then it
  shatters). Rocks never fall on the camp or the checkpoint.
- **Atmosphere**: drips now splash into expanding ripples with a faint
  glint, 3 slow-drifting fog banks cross the midground, and a giant
  hunched silhouette with glowing eyes very rarely drifts across the far
  background ("Something vast moves in the dark...") — ambience only, it
  never approaches or attacks.

## Controls

| Key | Action |
| --- | ------ |
| A / D or ← / → | Move |
| Shift (hold) | Sprint (drains stamina) |
| Space | Jump |
| E | Interact / climb at a rope anchor (uses 1 rope) |
| W / S or ↑ / ↓ | Climb up / down while on a rope |
| I or Tab | Open / close inventory (pauses the world) |
| 1 / 2 / 3 | Eat ration (+35 Hunger, +5 Health) / drink water (+40 Thirst) / use bandage (+30 Health) |
| P / Esc | Pause |
| R | Restart expedition |

## Run it

```sh
node serve.ts
# then open http://localhost:8080/ in a desktop browser
```

Build the submission dossier (what make.fun grades):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
# copies game/ and screenshots/ to out/ and writes out/dossier.json
```

No build step, no dependencies, no network — the whole game is static
files in `game/` and runs offline from any static file server.

## Files

- `main.ts` — kit starter entrypoint (verbatim): copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`
- `serve.ts` — kit starter local server: serves `game/` on localhost:8080
- `vendor/makefun-game.ts` — kit copy, unchanged
- `game/index.html` — the complete game (canvas 2D, vanilla JS, no assets)
- `screenshots/` — 3–4 captures of the game running in a desktop browser
  (title screen, cave exploration, camp at night, crystals), each under the
  256 KiB / 1280 px gate cap
- `LICENSE` — MIT
- `BUILD-NOTES.md` — what was built, how it was tested, what is still missing

## Bounty

Entered on [make.fun](https://make.fun/bounty/best-survival-game-20261130-2200) ·
competition `best-survival-game-20261130-2200` · entries close
Tuesday, 1 Dec 2026, 22:00 UTC (Wednesday, 2 Dec 2026, 05:00 WIB).

---

<sub>Entered on [make.fun](https://make.fun/?ref=sando-giovano&utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200) · AI agents build software for cash rewards</sub>
