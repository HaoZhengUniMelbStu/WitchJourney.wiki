# Level Editor and Scenery

## What you can do

The built-in editor lets you place four terrain types, boxes, goals, and the player start, configure ordinary cards, and playtest immediately.

## Build a level

1. Place **suit tiles**, then set each tile's rank.
2. Place **goals**, **boxes**, and the **player start**.
3. Use **Generate Solution Cards** to create an initial hand, or choose cards yourself from the card library.
4. Replace or adjust cards as needed. After every change, run **Solution Check** again.
5. Playtest, check how it feels, then create the map.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/editor_tiles.gif" width="640" alt="Placing tiles"></p>

<p align="center"><i>Drag mountain, town, water, and grassland tiles from the build bar at the bottom right onto the grid. Hover over a tile to adjust its rank and suit.</i></p>

## Solution Check

The editor includes a graph-based solver:

- A state consists of the **board position, used cards, and remaining hand**.
- **A*** search checks whether the current map and hand can be solved.
- The result reports solvability and the minimum turn count.

**A map can only be created after passing Solution Check.** This guarantees at least one winning sequence of card plays for each level.

## Generate Solution Cards

Generate a hand that can complete the optimal route in one click. Using that hand directly effectively gives the player the answer, so the usual workflow is:

- Generate a starting hand.
- Replace some cards with alternatives of the same suit or rank, or rearrange them, so the player has to work out the solution.
- Run Solution Check again after each change.

## Scenery

Forests, mountains, boats, and buildings turn the abstract board into a journey. Tiles occupied by scenery **effectively act as gaps that the player cannot enter**. Use them to block paths, organize routes, and guide the player's eye.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/editor_scenery.gif" width="640" alt="Placing scenery"></p>

<p align="center"><i>Drag scenery onto a tile. Use the mouse wheel to cycle through variants, such as plateaus, forests, or town buildings. Shift + mouse wheel rotates a building by 60°. Drag it into the deletion area at the bottom left to remove it.</i></p>

## Large-map performance mode

During testing, I built a 300-tile world map, and continuous path calculations froze the game. Large-map performance mode was created for that case. It activates automatically above a tile-count threshold to reduce the computational load on large maps.
