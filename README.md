[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Supa24/makefun-lantern-market/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Supa24/makefun-lantern-market/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

# 🏮 Lantern Market — Spot the Difference

Entry for the make.fun bounty **Make the best spot the difference game**
(`best-spot-the-difference-game-20261216-0400`).

Two stalls at an Indonesian night market look identical — they aren't.
Open `game/index.html` in any browser (works offline, no build step, no assets).
`main.ts` is the make.fun hand-in program: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`.
and tap a difference on **either** picture.

## How it plays

- **5 levels, 5 → 9 differences**, procedurally seeded: lanterns, jars,
  fruit, kites, drums, baskets, fans and pots on market shelves.
- **Fair differences**: every change alters shape, size, position or
  presence as well as (sometimes) colour — never colour alone, so the
  game stays playable with colour-vision deficiency. Differences keep a
  minimum separation so found-rings never overlap.
- **Scoring**: +100 per find, speed bonus per level, wrong tap −15 points
  and +3 seconds. No lives, no game over.
- **Hints** (3 per run, −40 points) glow the quadrant, never the exact spot.
- **Daily market**: a date-seeded run — same five levels for everyone, all day.
- **Accessible**: full keyboard play (focus a picture, arrow keys move the
  ring, Enter marks), aria-live announcements, high-contrast toggle,
  reduced-motion respect, optional sound, responsive stacked layout on phones.
- Best score persists in `localStorage`; copy-result button shares your score.

## Verified

1,000 seed/level combinations tested headlessly: every level produces the
exact difference count, every difference is visibly changed, and every
difference sits inside the board.
