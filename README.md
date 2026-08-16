# Ball x Pit Evolution Planner

A single-page tool for deciding what to fuse during a run. Pick a base ball and it shows every
evolution that ball can reach, grouped by how deep the chain goes, with the full build order and
base-ball shopping list for anything that needs more than one fusion.

Open `index.html` in a browser. No build step, no dependencies, works offline and from `file://`.

## What it does

- **Pick a base ball** — the left rail lists all base balls, each with a count of how many
  evolutions it can appear in.
- **First-level evolutions** — the direct combinations, with your selected ball highlighted in
  each recipe.
- **Second-level and deeper** — evolutions where at least one ingredient is itself an evolution.
  These cards show `N fusions · M base balls` up front, and expand into a numbered build order
  plus a tally of every base ball you need and how many copies.
- **Alternative recipes** — where a result can be made more than one way, the card shows the path
  that runs through your selected ball and lists the others underneath.
- **Ingredient marker** — an evolution that is itself an ingredient in a deeper recipe carries a
  `↗` in its header and a **Feeds into** row of buttons. Clicking one jumps to that recipe's card,
  opens its full build and highlights it briefly.
- **Search** — matches evolution names and ingredient names.

Levels are derived from the recipe data, not hardcoded. If a future patch adds a recipe whose
ingredients are themselves second-level evolutions, a third-level section appears on its own.

## Editing the data

Everything lives in two arrays at the top of the `<script>` block in `index.html`.

```js
const BALLS = [
  { id:'burn', name:'Burn', kind:'base', color:'#FF6B3D' },
  { id:'bomb', name:'Bomb', effect:'Explodes when hitting an enemy…' },
];

const RECIPES = [
  { result:'bomb', inputs:['burn','iron'] },
  { result:'nuclear_bomb', inputs:['bomb','poison'] },
  { result:'nosferatu', inputs:['vampire_lord','mosquito_king','spider_queen'] },
];
```

- `kind:'base'` marks a base ball; anything without it is treated as evolved.
- `color` is only needed on base balls — evolved balls take the blended colour of their ingredients.
- `inputs` can hold two ids or three; nothing in the code assumes two.
- Two recipes sharing a `result` are alternative paths to the same ball.
- Add `unconfirmed: true` to a recipe to flag it in the UI.

Levels, costs, build orders, reachability counts and colours are all recomputed from these two
arrays, so adding a recipe is the only edit needed.

## A note on the data

Ball x Pit's recipes are community-documented and change between patches. This dataset was
compiled from public guides (the Ball x Pit wikis, Steam Community evolution charts, Dexerto,
TheGamer, ScreenRant, Pro Game Guides, Stevivor) and is **not complete** — sources claim anywhere
from 42 to 95+ recipes depending on how they count, and they disagree with each other in places.
Recipes where sources conflicted are flagged `unconfirmed` in the UI.

Treat it as a planning aid and verify anything surprising against the in-game encyclopedia.
Passive/equipment fusions are not included yet.
