# escape-room-game-20261222

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/leijiaoyang/escape-room-game-20261222/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/leijiaoyang/escape-room-game-20261222/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Clockmaker's Last Hour** — a complete escape room in a single frame: a clockmaker's workshop at night, three locks on the door (a moon key, a four-digit code, three sun-moon-star sign wheels), and a clue hiding in plain sight — the great clock stopped at 7:24 with its second hand on 9. Search the desk, safe, bookshelf, vent and rug, fill a five-item inventory, chain the fuse-and-violet-bulb reveal, and escape before the 12-minute midnight countdown runs out. Graduated hints, an objective tracker, a discovery log, sound effects and win ranks — one static HTML file, no libraries, no network.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Controls: mouse to inspect and use items (select an inventory item, then click where to use it); keyboard for the keypads; H for a hint; R to restart.

## Source layout

- `game/index.html` — the whole game: room rendering, puzzles, inventory, timer, hints and sound
- `main.ts` — entry program: copies `game/` and `screenshots/` out and writes the judge's dossier
- `serve.ts` — tiny static server for local play
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — real renders of the game (cover, room, keypad, escape)

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
