# Rules and Controls

## The board

- The board consists of regular hexagonal tiles. Each move takes the player one tile in one of **six directions**.
- Each tile displays a **suit** (♠ ♥ ♣ ♦) and a **rank** (A, 2–10).
- The four suits correspond to four terrain types; see [The four ordinary cards](#the-four-ordinary-cards).

## The four ordinary cards

Each suit represents a terrain type and one of Elaina's ways of traveling. Every card has both a suit and a rank. Matching **either** lets you enter the corresponding tile.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/card_spade.png" width="640" alt="Spades: Campfire"></p>

### ♠ Spades · Campfire

- **Terrain**: mountains
- **Effect**: move one tile

> Elaina's camping equipment. Mountain roads are long and cold. She lights a campfire in a cave to rest, warm up, and recover her strength before continuing through the mountains.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/card_heart.png" width="640" alt="Hearts: Compass"></p>

### ♥ Hearts · Compass

- **Terrain**: grasslands and forests
- **Effect**: move one tile

> Elaina can lose her way in grasslands and forests. A compass helps her find a path through them.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/card_club.png" width="640" alt="Clubs: Bribe the Guards"></p>

### ♣ Clubs · Bribe the Guards

- **Terrain**: towns
- **Effect**: move one tile

> Entry to town requires a witch's brooch, but Elaina's has been stolen. Paying off the guards helps her get inside.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/card_diamond.png" width="640" alt="Diamonds: Sailboat"></p>

### ♦ Diamonds · Sailboat

- **Terrain**: water
- **Effect**: move one tile

> These waters cannot be crossed by flying. Taking a sailboat lets Elaina cross large stretches of water.

## Playing a card means moving

- To enter an adjacent tile, drag a card onto it. The card must **match its suit or rank**.
- **Match the suit for a straightforward route**: the five of hearts can enter a grassland (♥) tile of any rank.
- **Match the rank to improvise**: the five of hearts can also enter a five of diamonds water tile. The compass has not become a boat; Elaina trades it for a ticket.
- Only the **destination tile** needs to match. Your current tile has no matching requirement.
- An illegal move, such as entering a gap or trying to push a blocked box, **does not consume a card**.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/same_suit.gif" width="640" alt="Moving with a matching suit"></p>

<p align="center"><i>Matching suit: play a heart card, Compass, to guide Elaina across grassland.</i></p>

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/same_rank.gif" width="640" alt="Improvising with a matching rank"></p>

<p align="center"><i>Matching rank: use the six of clubs, Bribe the Guards, to enter a six of diamonds water tile. The narration records: "Elaina bought a boat ticket in town and crossed the water."</i></p>

With four suits but ten ranks, a randomly chosen card is much more likely to match a suit. The game encourages the right method for the terrain, while rank matching gives Elaina another way to improvise.

## Pushing boxes

- Moving toward a box pushes it one tile in the same direction.
- Match the card on **the tile the box currently occupies**. The box's destination does not require a card.
- A box cannot be pushed if there is no tile ahead, or if another box occupies that tile.

## Your hand

- Each level provides a **fixed set of cards** chosen by its designer. Played cards are used up.
- Every level **guarantees at least one winning card sequence**; see [Level Editor and Scenery](Level-Editor-and-Scenery).
- Early on, you have plenty of cards and open routes. As the hand shrinks, you may discover that a necessary move requires a card spent much earlier.

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/hand_runs_out.gif" width="640" alt="The card you need has already been used"></p>

<p align="center"><i>Level 4: the first few moves go smoothly. At the last box push, only the six of hearts remains, but the box's tile requires a diamond or an ace. The necessary card has already been used.</i></p>

> An open route does not mean you have the cards to follow it. A full hand does not mean every card is useful.

## Winning and losing

- **Win**: every box is on a goal tile.
- **Lose**: no remaining card allows a move. Press `Z` to undo or `R` to restart.

## Controls

| Action | Input |
|---|---|
| Play a card | Left-drag a card from your hand onto the destination tile |
| View a card description | Hover over the card |
| Undo | `Z` |
| Restart | `R` |
| Hint (normal levels) | `H` |
| Pause | `Esc` |
| Pan the camera | Right-drag |
| Zoom | Mouse wheel |

The level is complete when every box is on a goal tile.

## Travel narration

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/narration.png" width="560" alt="Travel narration"></p>

Every card played adds a short travel entry on the right. Four suits × four terrain types give 16 combinations, each with its own text. Matching the suit describes a straightforward journey; matching the rank records Elaina's clever workarounds.
