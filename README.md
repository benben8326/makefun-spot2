# Twin Peaks: Spot the Difference — The Grand Tour

[![make.fun](https://img.shields.io/badge/make.fun-best--spot--the--difference--game-8a2be2)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![repo](https://img.shields.io/badge/github-benben8326%2Fmakefun--spot2-181717)](https://github.com/benben8326/makefun-spot2)

A hand-painted spot-the-difference tour across six places. Each twin scene
hides more differences than the last — 5, 6, 7, 8, 9, then 10.

## Scenes

1. **Bakery Dawn** — 5 differences
2. **Harbour Noon** — 6 differences
3. **Forest Dusk** — 7 differences
4. **Night Market** — 8 differences
5. **Snow Cabin** — 9 differences
6. **Desert Oasis** — 10 differences

## How to play

- Click a difference on either the Original or the Twin picture.
- Chain finds within 6 seconds to build a **combo multiplier** (×2, ×3, …);
  a wrong click costs 25 points and breaks the combo.
- **Relaxed mode** for a stroll, or **Timed mode** with 45 seconds per scene
  and a time bonus for finishing early.
- 3 hints per tour (H), restart (R), toggle timed mode (M).
- Sound effects, particle bursts, found markers on both pictures.

## Tech

One offline file: `game/index.html` — canvas-drawn scenes, zero network
requests, no libraries. Open it in any desktop browser, or run
`node serve.ts` and visit http://localhost:8080.

Entry point `main.ts` (Node 22) copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` with the vendored make.fun library.
