[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/3594521674d-spec/formula-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/3594521674d-spec/formula-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)'s "Make the best spot the difference game" bounty.

# 找不同 · 公式版 — Formula Spot-the-Difference

A spot-the-difference game for people who read formulas. The screen is covered in
mathematics, physics and chemistry formulas, top and bottom, over a formula-wallpaper
background. The two panels hold almost the same formulas, but:

- the lower panel is **shuffled** — no cell sits in the same position as the top panel,
  so you must first find the matching formula, then compare it;
- a few formulas are quietly altered by **one character** — an exponent, a sign, a
  decimal digit (`E = mc²` vs `E = mc³`, `Δ = b² − 4ac` vs `Δ = b² + 4ac`).

Click a formula in either panel to mark a difference. Found pairs turn green with a ✓,
the HUD counts found / total, time, misses and score.

## Modes

- **简单 / 普通 / 地狱** — 5 / 7 / 9 differences, hints that only light a rough region
  (never the exact cell) and can be cancelled for free.
- **顶级 (extreme)** — 30 dense formulas, one-character changes only, 2-minute limit,
  3 misses and you are out, no hints.
- Endless procedurally generated levels; every round is different. No "show answer".

## Play

Open `game/index.html` in a desktop browser. It is a single static file, plays fully
offline with no network request, and works with mouse, touch and keyboard
(Tab to a formula, Enter/Space to mark it). Dragging/scrolling over a panel does not
count as a click, so a swipe never costs points.

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to
`/output` and writes `/output/dossier.json` with the vendored make.fun library in
`vendor/makefun-game.ts` (copied from the kit unchanged). Locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.

## Tips

先在另一块面板里找到同一条公式，再逐个字符对照——差异就藏在那一个字符里。
