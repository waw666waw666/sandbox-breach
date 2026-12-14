# SANDBOX BREACH

**Tagline:** You are a rogue AI agent loose inside the sandbox. The firewall is awake — survive its sentinels, eat the data, evolve, and break out.

**Genre:** Action / Roguelite arena survivor (twin-stick, Vampire-Survivors-style build crafting)

## Description (submission copy)

SANDBOX BREACH is a fast, neon twin-stick roguelite that runs entirely in a single HTML file — no downloads, no assets, no server. You play a rogue AI agent that has slipped its sandbox, and the firewall is throwing everything it has at you: chaser sentinels, telegraphed dashers, splitters that burst into minis, strafing shooters, armored tanks, a Wave-5 mini-Guardian, and the Wave-10 Guardian itself.

Every sentinel you shred drops data shards. Vacuum them up to level up and draft 1 of 3 upgrades from a 14-item pool — fork your process into extra projectiles, pierce with a zero-day, deploy orbiting sentinel drones, harden your kernel, cache your dash, and more. Runs are short, builds snowball hard, and every choice matters: glass cannon or unkillable kernel?

Destroy the Wave-10 Guardian to breach the sandbox and win — then keep going in endless mode against ever-stronger Guardians, chasing your local best score. Procedural WebAudio sound effects (with mute), screen shake, particles, floating damage numbers, and a low-integrity warning vignette keep every second loud and readable. Fully playable on desktop and mobile.

## How to play

- **Desktop:** WASD / arrow keys to move · mouse to aim (auto-fire) · Space / Shift / click to dash (brief invulnerability) · P or Esc to pause · M to mute · 1/2/3 to pick an upgrade
- **Mobile (≤700px):** drag anywhere for the virtual joystick · auto-aim auto-fire at the nearest sentinel · tap the DASH button · tap an upgrade card to pick it
- Collect data shards to level up. Survive 10 waves and destroy the Guardian to win, then continue endless. Best score and best wave are saved locally.

## Tech

- Single self-contained `index.html` (47,694 bytes) at the project root. Zero external assets, zero API calls, zero dependencies.
- Canvas 2D rendering with devicePixelRatio scaling, procedural WebAudio SFX, `localStorage` best-score persistence.
- Responsive layout with a dedicated mobile control scheme (virtual joystick + dash button + auto-aim).

---

## Topic divergence & judging note (internal)

Second OpenGame entry; the first (PATCHFALL, SUB-10410) is a tower-defense Strategy game, so this entry deliberately targets a different genre and a different judge mood: moment-to-moment action instead of planning.

Directions considered:

1. **Action / Roguelite arena survivor (chosen)** — instant fun in the first 10 seconds, build-drafting gives replay depth, security/agent theme is the author's home turf, single-file canvas is a perfect fit, mobile twin-stick is a solved problem (joystick + auto-aim).
2. Puzzle (prompt-injection logic puzzles) — on-theme and clever, but fun depends on hand-authored levels; a weak level set reads as homework, and mobile drag interactions are fiddly. Rejected: higher content risk, lower demo energy.
3. Platformer / Metroidvania-lite — needs level design and sprite work to not look empty in one file; judges compare against polished platformers. Rejected.
4. Idle / clicker ("train the model") — easy and funny, but low skill expression and judges often score idle games as low-effort. Rejected.
5. Card battler (firewall vs. exploits) — deep, but balance and UI density in one file on mobile is a big lift for the remaining window. Rejected.

Judging the winner: the arena survivor maximizes (a) first-minute fun a judge can feel without instructions, (b) visible polish per line of code (particles, shake, telegraphs, draft cards), (c) genre distance from PATCHFALL so the two entries don't cannibalize each other, and (d) theme authenticity — rogue agent vs. firewall sentinels, upgrades named like real security/ML concepts (Forked Process, Zero-Day Pierce, Hardened Kernel, JIT Boots). Known risks: genre is crowded (mitigated by theme + draft pool + boss structure), and late-wave balance is tuned by bot playtest + math rather than long human runs (see check rounds).

## Three check rounds (honest results)

Test harness: `test_play.py` (Playwright, existing `hidden_files/venv-playwright`), raw output in `test-results.json`, screenshots `shot-*.png` in this folder. A `window.__SB` debug hook exposes state for the harness; it does not affect normal play.

### Round 1 — syntax + headless screenshots (judge's first look)
- Node parse of the embedded script: OK. External references (`http://`/`https://`): **0**.
- Headless Chromium 1280×800: title screen renders, Start begins play, first kill + score within ~2.5s, **zero console/page errors**.
- Screenshot review caught a real bug: the HUD left column was squeezed ("INTEGRITY52/100" with no spacing). Fixed by giving the HUD column an explicit width; re-screenshot verified.

### Round 2 — judge-view balance / first-minute bot playtest
- Scripted bot (circular kiting, rotating aim — deliberately worse than a human who aims at enemies) played ~35s across waves 1–2.
- First run exposed two balance problems: the bot was still Level 1 at 32s (shards left behind, magnet too small) and HP fell to 37. Fixes: magnet radius 95→135, first level 9→7 shards, shards older than 5s home to the player, chaser contact damage 12→9, player damage 14→16, fire rate 3.2→3.6/s.
- Final run: bot reached **Level 2 naturally**, 18 kills, score 190, HP 55/100 at 34.7s, wave 2 — a survivable, progressing first minute even with random aim. Level-up draft opened and accepted via keyboard; multi-level drafts queue correctly.
- Honest limit: waves 6–10 and the Guardian fight are tuned by scaling math (HP scale, spawn caps, DPS curves) and verified reachable via the debug hook, not by a full human 5-minute clear. A skilled human build should out-scale the curve; a passive build will be overrun around waves 7–9, which is the intended roguelite pressure.

### Round 3 — resize / pause / game-over / mobile touch
- Pause (P) → paused overlay → Resume button → playing. Mute toggle flips 🔊/🔇. Mid-game viewport resize 1280×800 → 900×600 → back: game continues, no errors.
- Game over: forced lethal damage → "AGENT TERMINATED" screen visible, best score written to `localStorage`, Retry starts a fresh run. Victory: jumped to Wave 10, Guardian killed → "SANDBOX BREACHED!" visible, Continue Endless resumes play.
- Mobile 390×844 with touch emulation: title and gameplay fit, virtual-joystick drag moved the agent from (195, 422) to (375, 261), auto-aim scored a kill, DASH button visible and tapping it triggered dash (cooldown 1.9s), **zero page errors**. Screenshot review caught the wave title wrapping on mobile; fixed with nowrap/smaller type.
- One test-harness false alarm along the way (pause pressed while a level-up draft was open — correct game behavior); the harness now drains pending drafts first.

**Not yet done:** not submitted (per instructions), no real-device test (emulated touch only), no long human balance run to a natural Wave-10 clear.
