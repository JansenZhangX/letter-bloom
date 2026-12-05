[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/JansenZhangX/letter-bloom/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/JansenZhangX/letter-bloom/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# Letter Bloom 🌸

A small word game about gardens and chains. Grow words from the letters of a
seed word, link them into chains, and make each garden bloom.

## How to play

- You visit **5 gardens** — PLANET, GARDEN, MASTER, ORANGE and BRIDGE — with
  **75 seconds** in each.
- **Tap the letter tiles or type** to build a word of **3 or more letters**
  from the seed word's letters (each tile is usable as many times as its
  letter appears in the seed). Press **Enter** or **Submit** to plant it.
- Scoring by length: 3 letters = **10**, 4 = **20**, 5 = **35**, 6 = **60**.
- **Chain Combo (the twist):** a word that starts with the **same letter** as
  your previous word grows the chain, and every link adds **+10 bonus
  points**. A different starting letter resets the chain.
- **BLOOM:** spell the garden's whole seed word for **+50 points** and
  **+5 bonus seconds** carried into the next garden, and the garden blooms.
- **Hint** costs 15 points and reveals a word still hiding in the garden.
  **Shuffle** is free.
- When time runs out you move to the next garden; after the fifth, the
  game-over screen counts your harvest garden by garden.

## Running it

The game is a single self-contained page — no build step, no network:

- open `game/index.html` in a desktop browser, or
- serve the folder with `node serve.ts` (from the kit starter) and visit
  http://localhost:8080.

## Layout

- `game/index.html` — the whole game (markup, styles and logic in one file)
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored library
- `vendor/makefun-game.ts` — the make.fun dossier library, unchanged
- `screenshots/` — real screenshots taken by playing the game in a browser

## License

MIT — see `LICENSE`.
