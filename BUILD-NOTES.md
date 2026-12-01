# BELOW: THE LAST ASCENT — Build Notes

## What was built (Phase 1, 2026-12-01)

Single-file canvas 2D game in `game/index.html` (30,851 bytes, vanilla JS,
no libraries, zero external URLs). World 7200 x 1080 px, viewport 1280x720.

- Explorer with backpack + headlamp (vector art drawn in code), walk cycle.
- Physics: gravity 2200 px/s², jump velocity -820 (jump height ~146-153 px),
  move speed 300, coyote 0.10 s, jump buffer 0.12 s, AABB collision
  (X then Y), step-up assist for ground steps <= 46 px, one-way rock ledges
  (jumped through from below, landed on from above). Player 34 x 54 px.
- Smooth camera with look-ahead (+90 px facing), clamped to world bounds.
- Layers: background gradient + distant arches (parallax 0.25), midground
  shelves (0.55), main rock/props, foreground silhouettes (1.25).
- Lighting: radial darkness gradient around the player + warm headlamp cone.
- Atmosphere: 90 drifting fog motes, falling water drips, pulsing teal
  crystals (visual only).
- Camp at x 300-680 (tent, crates, lantern, campfire with flicker, rope)
  and blocked entrance (collapsed rock wall x 0-150, impassable).
- Interact (E): camp note, collapse, crystals, survey marker at x 3600
  (checkpoint — saves to localStorage `below_last_ascent_save_v1`).
- Menu: New Game / Continue (loads save or starts new with a clear note),
  pause (P/Esc), restart (R), HUD (objective + depth in metres).
- Repo/entry files: `main.ts` + `serve.ts` = kit starter verbatim,
  `vendor/makefun-game.ts` = kit copy, sha256
  dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129 (matches
  the kit manifest). LICENSE MIT.

## Tests (all run 2026-12-01, before delivery)

- `node --check` on the extracted `<script>`: OK.
- `node serve.ts`: `GET /` → HTTP 200 (30,851 bytes, game HTML),
  missing path → HTTP 404; server stopped cleanly.
- External URLs in `game/index.html`: 0 (grep for `http://` / `https://`).
  (The kit starter files mention `http://localhost` only — local, verbatim.)
- Node physics smoke test (`/tmp/below-test.js`, real game script loaded
  with stubbed browser globals), 8/8 PASS:
  1. Fall lands on ground (y=866.0, onGround=true)
  2. Jump height 146.1 px (theory 153 px; discrete integration)
  3. Jump onto ledge L1 lands at y=736.0
  4. Entrance wall blocks player (x=150.0)
  5. Walk right reaches far area (x=7016)
  6. Camera follows, clamped at world edge (camera.x=5920, player on
     screen at x=1096)
  7. Camera clamped to world bounds
  8. Never falls through floor over a full 40 s walk (y 806-866)
- Two real bugs found and fixed during testing:
  1. Ground height steps (40 px) formed walls — added step-up assist.
  2. Solid ledges bonked the player's head when jumped through from
     below — ledges are now one-way.
- `makefun check` on the repo as built: competition_open / snapshot /
  license_osi / entrypoint pass; transcripts_present + dossier/screenshot
  checks fail as expected (no screenshots yet, no transcript bundle yet).

## Still missing (Phase 1 scope, for Sando / parent agent)

- Play in desktop Chrome (open `game/index.html` or `node serve.ts` then
  localhost:8080) and take 3-4 screenshots (title, cave walk, camp,
  crystals), resized to 1280 px long side and <= 256 KiB each (JPEG).
- New GitHub repo for this second entry (e.g. `below-last-ascent`),
  upload files, add `.makefun/owner.json` with the wallet, set About
  (website = bounty page, topics makefun/ai-agents/bounties/games).
- Build the transcript bundle from the sessions that built this game and
  run `makefun check` until all checks pass.
- Submit before Wed 2026-12-02 05:00 WIB (max 10/day, 20 total; Winter
  Survival is already entry 1 — this is a second, separate entry).

## Phase 2 (built 2026-12-01) — survival systems, all tested

Survival stats (Health / Hunger 0.20/s / Thirst 0.28/s / Stamina; sprint
1.5x, 16 stamina/s; jump 8; climb 6/s; regen 16/s; exhausted below 0 until
stamina > 20; starvation/dehydration 1.0 health/s each), inventory (I/Tab,
hotbar, keys 1/2/3: ration +35 hunger/+5 health, water +40 thirst,
bandage +30 health), 16 pickups (3 rope, 4 ration, 4 water, 2 bandage +
4 ledge loot), 2 rope anchors (x 1560 → ledge 750, x 6250 → ledge 730;
E with a rope consumes 1, W/S climbs at 140 px/s), 3 bats (swoop 260 px/s,
10 damage, 1 s invulnerability, fear campfire light r=260), 2 falling-rock
zones (x 3000–3400, 5400–5800; 0.6 s dust + "!" warning, 15 damage),
enhanced drips (splash ripples + glint), 3 drifting fog banks, giant
background silhouette (appears ~every 55–100 s for 6 s, ambience only).
Death screen respawns at the checkpoint (60/60/60, inventory kept). Save
is now `below_last_ascent_save_v2` (stats + inventory + collected pickups).

Tests (all run 2026-12-01, before delivery): `node --check` OK; serve.ts
200 (70,080 bytes) / 404; 0 external URLs; physics smoke test 8/8 PASS
(unchanged); render test 6 frames OK; new Phase 2 logic test
(`/tmp/below-phase2-test.js`) 33/33 PASS — drain rates, eating/drinking/
bandaging, rope pickup (no double-collect), climb refused without rope,
climb consumes rope and reaches ledge top y=696, ledge loot collected,
bat hit 10 + return + invulnerability, rock warning + 15 damage +
shatter, checkpoint set, death → game over → respawn at x=3600 with
inventory kept, sprint drain, exhaustion blocks jump and clears above 20,
monster appears and fades.

## Play-test in headless Chromium + screenshots — DONE 2026-12-01 ~20:50 WIB

Delegated by Sando ("Ya, kamu yang screenshot-in", 19:59 WIB). Tooling:
Playwright (venv `~/workspace/.venv-playwright`) + Chromium Headless Shell
125.7 MiB, approved by Sando after the first approval card timed out.
Scripts: `playtest_screenshots.py` (runs A/B), `playtest_run_c.py` (prompt-aware
walk), `playtest_run_d.py` (targeted rope climb).

Results (4 scripted runs, 0 JS errors / 0 console errors in all runs):
- Menu → New Game, camp note, pickups (rope/ration/water/bandage counted in
  hotbar), rope climb consumes 1 rope (Rope x1 → x0, toast "Rope secured"),
  survey checkpoint saves ("Checkpoint saved"), crystals interact, bats hit
  for 10 (health 100 → 90 → 80), hunger/thirst drain slowly, stamina
  sprint/jump costs work.
- Gameplay note (not a crash): holding sprint continuously drains stamina to
  0 → exhausted, and without jumping the player stalls at the slope before
  anchor1 (~x1500, Depth 455 m). Hopping (Space) clears it. A first-time
  player may stall there briefly — consider a hint toast at that slope.
- Monster silhouette not captured (appears ~50 s in at x6800, run C ended
  stuck at anchor2); falling rocks not observed in these runs.
- CORRECTION (diagnosed 2026-12-01 20:45 with `diag_stall.py` + the
  `window.__BELOW__` test hook): the Run A "stall" was NOT a slope before
  anchor1 — the step-up assist (46 px) clears the 40 px step at x1400 and
  walking alone reaches the east wall (x7016) in ~22 s. The player had
  sprinted to the dead-end east wall and kept pushing D there. Depth is
  y-based (`180 + feet*0.32`), so "Depth 455 m" never meant a location.

## Stuck hint — ADDED 2026-12-01 20:45 WIB (at Sando's request)

- `stepStuckHint(dt)` in the game loop: if a move key is held 2.5 s with no
  horizontal progress (and not climbing), show a toast once, then 25 s
  cooldown. At the east wall (x > 6900): "Dead end — turn back west. The
  rope anchor leads up to the high ledge." Anywhere else: "Blocked — press
  Space to jump up."
- Verified with `test_hint.py` (headless Chromium, Shift+D): wall reached at
  t=16 s (x7016), hint shown at t=19 s, no JS errors, walking west + jump
  still work after. Syntax: `node --check` OK on the extracted script.
- File grew 70,080 → 71,215 bytes. To upload (new commit) before submitting
  entry 2 — Sando approved the hint + entry 2 on 2026-12-01 20:44 WIB.

Final screenshots (1280x720 JPEG, all ≤ 256 KiB, in `screenshots/`):
- `final-01-menu.jpg` (30 KiB) — title screen
- `final-02-camp.jpg` (41 KiB) — camp, tent, HUD stats at 100
- `final-03-rope-climb.jpg` (45 KiB) — player on the rope, ledge loot above
- `final-04-crystals.jpg` (49 KiB) — glowing crystals + bat, health 80
Raw PNG frames kept in the same folder (01/02/03-walk-*/04/05/07/08/09-frame-*/10).

## Still missing (Phase 2 scope, for Sando / parent agent)

- ~~Play Phase 2 in desktop Chrome ... verify the stat bars, inventory, rope climb,~~
  ~~bats, falling rocks, and the giant silhouette in a real browser.~~
  DONE above (headless Chromium instead of desktop Chrome; silhouette and
  falling rocks not observed — optional).
- ~~Take 3–4 screenshots (title, cave walk, camp, crystals), resized to~~
  ~~1280 px long side and <= 256 KiB each (JPEG).~~ DONE — 4 finals above.
- Upload the updated `game/index.html` to the repo (Phase 1 is already
  there), set About if not done yet, build the transcript bundle, run
  `makefun check` until all checks pass, submit before Wed 2026-12-02
  05:00 WIB (max 10/day, 20 total; Winter Survival is already entry 1).

## Phase 3 (NOT started)

More checkpoints, additional cave zones, the route back to the surface.
