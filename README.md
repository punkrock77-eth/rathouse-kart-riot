# rathouse-kart-riot

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/punkrock77-eth/rathouse-kart-riot/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/punkrock77-eth/rathouse-kart-riot/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Rathouse Kart Riot — Rooftop Grand Prix** is a complete kart racer that runs in the browser from static files. Eight rat racers, three laps of a moonlit rooftop circuit — Lantern Bend, the Chimney Sweep, the Pigeon Loft Hairpin, the Rat Run esses and the Plunge — under a harvest moon, past neon signs and chimney smoke.

## Play it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server 8000 --directory game
# then visit http://localhost:8000
```

`←` `→` steer, `↑` gas, `↓` brake, `SHIFT` drift (hold it through a bend to charge a mini-turbo, release to fire it), `SPACE` / `E` use your item, `P` pause, `R` restart, `M` mute. Touch buttons appear on phones, portrait included.

## The race

- **8 racers on a grid**, you start 4th: Vera Vermin, Capt. Crumb, Mochi, Baron Brie, Sable, Old Whisker and Pip all drive their own lines, dodge soap, pull out to pass and use items on you.
- **Items from glowing crates**: Chili Boost, Soap Slick, Bubble Shield, Coin Magnet and a Homing Pigeon that ruins the afternoon of the nearest rival ahead. Crates favour whoever is losing.
- **Coins** scattered on the racing line, **boost pads** on bend exits, off-road drag on the rooftop apron, kart-to-kart shoves with sparks.
- **HUD**: live position tower, lap counter, race clock, best lap, item box with roulette, coin count, speedometer with drift-charge arc, and a minimap traced from the track's own curves.
- **Finish**: podium with the top three karts, full classification, your time, best lap and coin haul.
- Every sound — engine putter, countdown beeps, pickups, boost whoosh, pigeon coo, podium fanfare — is synthesised live with WebAudio. No audio files, no network requests, no libraries: one HTML file.

## How it is built

- `game/index.html` — the whole game: a segment-ribbon pseudo-3D renderer (hills, bends, fog, parallax rooftops), vector-drawn karts with flapping rat ears, AI lane craft with gentle rubber-banding, items, particles and HUD.
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` out and writes `dossier.json` with the kit's `buildDossier`.
- `?auto=1` lets an autopilot drive a full race for headless playtesting; `?shot=race|title|boost|finish` stages deterministic scenes for screenshots — real renders of this exact code.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2pr0k7k1&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
