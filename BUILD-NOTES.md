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

## Phase 2 (NOT started)

Survival mechanics (hunger/health), inventory UI, checkpoints beyond the
survey marker, additional cave zones, the route to the surface. Only after
Phase 1 is verified working in a real browser.
