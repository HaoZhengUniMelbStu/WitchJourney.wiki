# Design Notes

## The starting point: can Sokoban offer something new?

The initial idea came from playing *Chen Xing Zhi Xu*. It made me reconsider Sokoban: a square grid only offers four directions for approaching boxes, limiting the combinations of approaches and routes available for varied, interesting levels. Could changing the board shape help?

## Why hexagons?

Only three regular polygons can tile a plane on their own: squares, equilateral triangles, and regular hexagons.

- **Equilateral triangles** have no parallel opposite edges. After a box enters the next tile, continuing a straight push becomes awkward. Requiring the player to change sides loses the clean feeling of pushing forward and introduces awkward angles.
- **Regular hexagons** have a parallel opposite edge for each side, allowing straight pushes in six directions. Increasing the approaches from four to six immediately creates more routes.

## Two new problems

**Controls.** WASD does not naturally fit six directions. The earliest demo used mouse clicks, which worked on small maps. On larger maps, the tightly packed tiles led to frequent misclicks and undoing moves, making the controls feel clumsy.

**Gameplay depth.** Sokoban is fundamentally a graph problem: once the right route is found, the level is solved. More complex maps alone did not provide the variety and challenge I wanted.

One design eventually addressed both problems.

## Why playing cards?

The other half of the idea came from *Sequence*, a board game I encountered in a tournament for the University of Melbourne's **AI Planning** course. Each space corresponds to a playing card. Players play cards to place pieces on matching spaces, aiming to make a row of five.

I liked how the ranks and suits in your hand determine where you can go. Choosing what to play first turns a simple five-in-a-row objective into a game of both chance and planning. I combined it with Sokoban:

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/prototype.png" width="600" alt="Early prototype"></p>

<p align="center"><i>The earliest prototype: hexagonal tiles display suits and ranks, with cards along the bottom. Play a matching card to step onto an adjacent tile.</i></p>

> **Every tile has a suit and a rank. To enter it, play a card that matches either.**

This is the game's central rule.

- **Gameplay** changes from finding a route to finding a route and deciding which card to spend at every step.
- **Controls** change from clicking tiles to dragging cards onto adjacent tiles, also helping resolve misclicks.

## The balance between suits and ranks

There are four suits but ten ranks, from 1 to 10. A randomly chosen card is much more likely to match a suit.

- This encourages **the right method for the terrain**: a compass for grassland, a boat for water.
- Rank matching is a narrower alternative that lets Elaina improvise and gives each card play another trade-off.

The rule suits her character, too. Elaina is a mischievous, resourceful witch who always has a clever shortcut beyond the obvious route. Travel narration turns four suits × four terrain types, or 16 combinations, into diary entries recording her improvised solutions.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/narration.png" width="560" alt="Travel narration"></p>

## Limited cards and guaranteed solutions

Each level's cards are fixed and used up as you play. The challenge is not just how to push boxes, but **when to spend each card**. Early on, cards and open routes are plentiful; later, you may discover that the card you need was casually spent much earlier. This is the heart of the game's route planning.

For that challenge to be fair, every level must have a solution. I built Solution Check and Generate Solution Cards into the editor. The solver runs A* search over board position, used cards, and remaining hand, and only confirmed-solvable maps can be created. The same solver supports H hints and step-based ratings.

## The role of skill cards

As the box count increased in my playtests, the planning demands rose sharply. A few days into development I found it too difficult and added H hints. Even with that help, I still often spent a card early that was needed for the final step.

I added J, Q, and K skill cards, with guided dealing based on the optimal route. They are **optional help to reduce difficulty**, not a requirement for winning: every level can be solved with ordinary cards alone. Their price is reflected in step costs. Players decide whether convenience is worth sacrificing a better rating.

## Performance

During testing, I built a 300-tile world map. Continuous path calculations froze the game, so I added large-map performance mode. It activates automatically above a tile-count threshold to reduce the computational load on large maps.
