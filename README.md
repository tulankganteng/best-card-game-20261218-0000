# Lentera Duel — Festival of Cards

An original card game for the make.fun bounty
**best-card-game-20261218-0000** ("Make the best card game").

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Rank](https://make.fun/badge/best-card-game-20261218-0000/tulankganteng/best-card-game-20261218-0000/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![Reward](https://make.fun/badge/best-card-game-20261218-0000/tulankganteng/best-card-game-20261218-0000/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

## The game

One festival night, one guardian, thirty lanterns of light between you.
You are the Lantern Keeper dueling the **Penjaga Lentera**, guardian of the
thousand lanterns, with a hand of festival cards: Naga Api, Garuda Kilat,
Rusa Fajar, Kura Baja, Hantu Ilmu and eleven more original cards.

- **Real card-duel loop** — energy (✦) grows each round, a 30+ card deck,
  discard reshuffle, hand limit, shield absorption, heal caps, and an AI
  guardian that heals when hurt, shields, draws and strikes back harder
  every round.
- **Combo lanterns** — chain three cards in one turn to light a combo
  lantern for bonus damage, with rising chime pitches.
- **Three difficulties** — Santai, Festival and Gerhana change the
  guardian's light and aggression.
- **Feedback everywhere** — floating damage numbers, screen shake and hit
  flash, HP bars, shield badges, a battle log, score and round pills, and
  win/lose screens with stars and full run stats.
- **Keyboard + mouse** — click a card or press `1`–`7`, `Space` ends the
  turn, `M` toggles sound. All sound is synthesized with WebAudio; there
  are no assets and no network requests.

## Play it

Open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` for the judge.

## Screenshots

![Title screen](screenshots/1-title.jpg)
![The table](screenshots/2-play.jpg)
![Combo lantern](screenshots/3-combo.jpg)
![Victory](screenshots/4-win.jpg)
