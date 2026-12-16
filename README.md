# 星月小镇 · 找不同 (Moonlit Town: Spot the Difference)

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/lei901469-netizen/spot-the-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/lei901469-netizen/spot-the-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)


An original, complete spot-the-difference game that runs offline in a desktop
browser from static files. No network requests, no external assets — every
scene is drawn in code on `<canvas>`, and sounds are synthesized with WebAudio.

## Play

Open `game/index.html` in Chrome (or any modern desktop browser).

- 6 hand-built levels: 海边小镇 (seaside town), 森林营地 (forest camp),
  夜市灯会 (night market), 雪山小屋 (snow cabin), 春日花园 (spring garden),
  星空天台 (starry rooftop)
- 7 differences per level; click either picture to mark one
- Found differences get a red ring + ✓ on both pictures; HUD shows how many
  remain, elapsed time, score and misses
- 3 hints per level (yellow dashed ring), wrong clicks cost points
- Star rating and bonus on completion; level select with ✓ for cleared levels
- Keyboard: `H` hint, `R` restart, `1`–`6` switch level
- Sound on/off toggle

## Layout

- `game/index.html` — the whole game (single static file)
- `screenshots/` — real renders of the game running
- `main.ts`, `vendor/makefun-game.ts` — make.fun kit entry (added at submission)

## License

MIT
