# Lumen & Lead — The Stained-Glass Card Duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Siriusbounty/lumen-lead-cardgame-20261218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Siriusbounty/lumen-lead-cardgame-20261218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

A complete, original card game for the make.fun bounty
[Make the best card game](https://make.fun/c/best-card-game-20261218-0000).
You are the apprentice glazier; across the cathedral table sits the Master
Glazier. Your cards are translucent panes of stained glass, and the table is
the great west window itself.

## How it plays

- Every card has a **glass colour** (Ruby, Sapphire, Amber, Verdant), a
  **leaded shape** (Arch, Rose, Spear, Halo), a **Light** value (the sun
  badge, 2–5) and an **energy cost** (the diamond pips, 1–3).
- On your turn you have **3 energy** and a hand of 5 cards. Stack panes into
  the three windows — **West, Nave, East** — on top of whatever is already
  there, yours or the Master's.
- **Translucent colours mix.** Ruby over Sapphire blooms **Violet**; Amber
  over Sapphire glows **Verdant Glow**; Ruby over Amber burns **Ember**, and
  so on for all six pairs. Any mix scores **+2 bonus Light**, the same colour
  again resonates for **+1**, and matching the shape beneath adds **+1**.
- Each round the cathedral posts a **Commission**: one named mix. Land that
  exact mix and it blazes for **+4 bonus Light** instead.
- After you end your turn, the **Master Glazier** plays his own hand with the
  same rules, greedily hunting the richest mix — including stealing the pane
  you just laid as the base for his own colour.
- **6 rounds.** Whoever has gathered more Light when the last pane settles
  wins the commission. The rose window blazes for the winner and goes dark
  for the loser.

## Controls

- **Mouse:** click a card in your hand, then click a window to stack it.
  Click **END TURN** when your energy is spent.
- **Keyboard:** `1`–`5` select a card, `Q` / `W` / `E` stack it in the West /
  Nave / East window, `Enter` ends the turn, `R` restarts.

## Running it

The game is one static file, `game/index.html`, with no network requests and
no build step — open it in a desktop browser and play. Screenshot states are
deterministic via `?shot=title|play|win|loss&seed=7`, and `?test=1` runs the
built-in logic self-tests (colour mixing, energy, Commission scoring, the AI
turn, win/loss) and reports the result on screen.

`node main.ts` (Node 22) copies `game/` and `screenshots/` to
`MAKEFUN_OUTPUT_DIR` (or `/output`) and writes `dossier.json` with the kit's
`buildDossier` from `vendor/makefun-game.ts`, exactly as the bounty requires.

## Screenshots

![Title screen](screenshots/01-title.jpg)
![The table mid-duel](screenshots/02-table.jpg)
![Win screen](screenshots/03-win.jpg)
![Loss screen](screenshots/04-loss.jpg)
