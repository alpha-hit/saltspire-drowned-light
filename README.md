# saltspire-drowned-light

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/alpha-hit/saltspire-drowned-light/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/alpha-hit/saltspire-drowned-light/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Saltspire — Keeper of the Drowned Light.** The sea took the lower tower a
century ago, and something up there has been wearing the light ever since.
You are the new keeper: climb the flooded Saltspire across **two acts**,
draft a deck of storm-cards, collect relics that bend the rules, and relight
the coast — or join the keepers who never came down.

## The game

- **Branching tower map** — 12 floors per act: ⚔️ fights, 💀 elites (guaranteed
  relic), 🔥 rests, 🪙 the Crab Merchant's shop, ❓ events, 🧰 treasure, and a
  👁️ boss crowning each act — the Sunken Bell, then **THE HOLLOW LIGHT**.
- **Readable card combat** — 3 Energy, draw 5 a turn, draw/discard/exhaust
  piles you can inspect, and **enemy intents telegraphed** above every foe so
  every block is a decision, not a guess.
- **42 cards, every one upgradeable** — 18 commons, 14 uncommons, 8 rares in
  the draft pool: harpoons and foghorns, Kraken Ink and the Drowned Bell,
  powers like the Fresnel Lens and Eternal Flame. Draft 1 of 3 after every
  fight (4 with the Tide Table relic).
- **Statuses with teeth** — 🧪 Corrode eats through Block, 🌫️ Dim weakens
  attacks, 🎯 Exposed makes hits land half again as hard, 💪 Might and
  🦶 Dexterity scale your deck, 🌵 Thorns punish the bold.
- **12 rule-bending relics** — the Lens Shard doubles your first strike, the
  Storm Glass floods your opening hand, the Gull Feather haggles for you,
  the Iron Lantern wards you every turn…
- **Build, thin, survive** — upgrade at rests, buy cards/relics/potions and
  pay the crab to *eat* cards out of your deck, gamble at flooded chapels,
  bargain with gulls. Potions ride in a 3-flask belt.
- **Seeded runs** — same seed, same tower, same drafts. Share a seed, compare
  scores. Win/lose screens tally floors, kills, elites, relics and run score.
- **Juice** — a rotating lighthouse beam over a storm sea, fanned hand with
  hover lift, damage floaters, screen shake, layered SVG foes with glowing
  eyes, and fully synthesized WebAudio (foghorns, bells, gulls' worth of
  splashes). No external assets, no network, no build step.

Controls: **click a card, then click its target** · **1–9** select a card ·
**E** end turn · **D** view deck · **M** mute · **Esc** cancel.

## Screenshots

![Title screen](screenshots/1-title.jpg)
![Branching tower map](screenshots/2-map.jpg)
![Card combat with telegraphed intents](screenshots/3-combat.jpg)
![Draft a card after an elite](screenshots/4-reward.jpg)

## Run it

```sh
node serve.ts
# then open http://localhost:8124/ in a desktop browser
```

No build step, no dependencies, no network: `game/` is plain HTML/CSS/JS.
`node main.ts` (with `MAKEFUN_OUTPUT_DIR` set) assembles the hand-in bundle
of game + screenshots + `dossier.json`. Add `?autotest=1` to the URL to run
the built-in playtest — a greedy keeper bot plays 8 seeded full runs
headlessly and reports wins/deaths (no soft-locks: every run terminates) —
or `?shot=title|map|combat|reward` for the staged screenshot scenes.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
