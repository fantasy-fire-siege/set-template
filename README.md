# set-template — make your own Fantasy Fire Siege card set

One folder, self-contained: the card data, the artwork, the printed
faces and the design pipeline. The game plays it by being handed the
folder — no registry, no package manager, no access to the game's own
repository needed. Fork this, rename, make it yours, and your set runs
in your own game — and, if you list it, in anyone's.

## Make it yours (five minutes)

1. **Fork this repository** (or "Use this template"), then clone it.
2. **Rename the set**: in `set.json` set `code` (lowercase letters,
   digits, dashes — it is the set's id everywhere) and `name`; rename the
   `name` field in `package.json` too.
3. **Install**: Node 22+, then `npm install`.

```bash
npm run render    # prints every face into print/
npm run check     # the whole set through the gate
npm run design -- --card "A New Card" --dry-run   # the model proposes
```

## What a set is

| Path | What it holds |
|---|---|
| `set.json` | The manifest: `code`, `name`, `blurb` (the game's set picker prints it), `scriptVersion`, licence |
| `cards.json` | Every card: guid, name, faction, type, cost, stats, rarity, rules text, flavour, artist + artwork credit |
| `art/<guid>.webp` | The artwork of each card (800 px wide is comfortable) |
| `print/<code>/` | The rendered faces — generated, committed |
| `backdrops/` | The parchment behind cut-out artwork, one per faction (copied from the game) |
| `game.ts` | The card-pipeline definition: the face, the design gate, the brief |
| `.github/workflows/ci.yml` | Every push: the gate, a re-render, a Pages preview of the faces |

When your set is LISTED in the network, it also ships its preview — the
cover, the grid-page pictures (`docs/pages/`), the print-ready PDF
(`docs/<code>.pdf`) and a `CARDS.md` index — built by the game's
`scripts/build-set-preview.mjs` (docs/SET-REPOS.md, "Publish a set").

## The rules of the game

- **A card's rules text is written in the card script** — a small, strict
  vocabulary the engine executes literally. One ability per line, exact
  wordings, numbers to taste. The full vocabulary and how each line
  reads: the game's `docs/feat/card-script.md`. The gate (`npm run
  check`) reads every card with the same reader the game plays and fails
  on anything the script cannot parse — a card that passes the gate
  plays exactly as it reads.
- **Data only.** A set carries cards and artwork; it cannot change the
  rules. A NEW mechanic (a keyword, an effect shape that does not exist
  yet) is a change to the engine, not to your set: propose it to the
  game, and once it ships there, your set declares its `scriptVersion`.
- **Five factions, one character each**: The Empire — disciplined
  soldiers, defends with walls and precise damage; Dark Legion — undead,
  destroys and weakens; Gaian — big bodies, growth, snares; House of
  Nobles — mana, freeze (parley), the river's tricks; Red Banner —
  aggression, castle damage, fire. Every faction needs answers for its
  defending weeks, and rares stay scarce.
- **Credit every artwork** (`artist`, `artworkLicensor` in cards.json) —
  the face prints it, and a set that does not credit is not listed.

## Play it in the game

In a checkout of the game (or any game built on the same card base),
add your repository to `sets.json` and run `pnpm vendor:sets` — the set
appears in the setup wizard and the practice room, its images served
from its own folder. Or simply copy your set folder into the game's
`sets/` directory. docs/SET-REPOS.md in the game repository holds the
whole story: the format, the listing, and how sets join the network.

## Licence

The template's own files are CC BY-SA 4.0 for content (your cards join
the network under it) and MIT for the tooling glue (`game.ts` uses
[card-pipeline](https://github.com/addiinnocent/card-pipeline) and
[ffs-rules](https://github.com/fantasy-fire-siege/ffs-rules), both MIT).
