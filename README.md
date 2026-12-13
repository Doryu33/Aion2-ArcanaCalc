# Aion 2 Arcana Calculator

A small web tool to plan Arcana cards in **AION 2**:

- **Sets & Deities**: pick the set bonuses wanted (x2 / x4) and a deity priority order; the calculator finds which card should carry which set.
- **Skills (enchantment)**: pick a class and the skills wanted, each with an optional minimum and maximum level; the calculator finds the best 4 lines to aim for on each card.

Live page: https://doryu33.github.io/Aion2-ArcanaCalc/

## How it works

**Sets & Deities**
- One card of each type at most.
- A set bonus is active at 2 or 4 cards.
- Among all valid layouts, the one with the most cards of the highest-priority deity is kept, then the second deity, and so on.

**Skills**
- A +5 Unique card carries 4 distinct skills from its card pool, each starting at +1, plus 5 extra levels spread over them (+4 max per line): 9 levels per card.
- A skill's level is the sum over all cards.
- Minimum levels are met first; each skill is then raised as high as possible, in priority order, up to its maximum.

## Data files

The page reads plain text files, so the data can be updated without touching the code.

| File | Content |
|---|---|
| `ArcanaSets.txt` | Deities, deity stats, sets, set effects, and which deity/set each card can have |
| `classes/list.txt` | Classes shown in the class selector |
| `classes/<Class>.txt` | Possible skills per card for that class (`Card: all` = every skill of the file) |
| `assets/icons.json` | Skill icon paths per class |

## Running locally

The page loads its data with `fetch`, so it needs a local web server (opening `index.html` directly will not load the data):

```
python -m http.server
```

Then open http://localhost:8000.

## Disclaimer

This is an unofficial fan-made tool. It is not affiliated with, endorsed by, or sponsored by NCSOFT.

AION 2 and all related names, game data, card artwork and skill icons are trademarks and/or copyrighted material of **NCSOFT Corporation**. They are **not** covered by this repository's license and remain the property of their respective owners. They are included only to illustrate the calculator, for non-commercial purposes.

Game data may be incomplete or outdated; always check in game.

**Takedown**: if you are a rights holder and want any asset removed, please open an issue on this repository. The content will be removed, or the repository taken down, promptly.

## License

The source code (`index.html`) is released under the [MIT License](LICENSE). This license does not apply to the game assets and game data described above.
