# Skill Cards and Draws

## Why skill cards exist

With just one box, the game is fairly manageable. As more boxes are added, deeper thinking and long-term planning become much more demanding. Even with H hints, it is easy to spend a card early that you need for the final step, then reach Game Over.

Skill cards are there to **make the game easier**, giving you room to change course and try unexpected solutions.

## How to earn them

When an ordinary card **matches both the suit and rank** of the destination tile, such as playing the five of hearts onto a five of hearts grassland tile, a successful move awards a skill card in the lower-right corner.

The choice is not purely random. The system considers the suits and ranks still needed on your optimal route and tries to deal the card most likely to help.

## The three skill cards

Like ordinary cards, skill cards have suits. They **only affect tiles of the same suit**, and each has its own conditions.

| | J · Wind Blade | Q · Teleportation | K · Swift Flight |
|---|:---:|:---:|:---:|
| **Target** | Adjacent matching-suit tile with a box | Any empty matching-suit tile on the map | Empty matching-suit tile in a straight line |
| **Effect** | Launch a box without moving | Teleport to a matching suit | Fly in a straight line without pushing boxes |
| **Step cost** | 4 steps | 6 steps | 2 steps |

### J · Wind Blade

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/skill_j.png" width="220" alt="Wind Blade"></p>

- **Target terrain**: an adjacent matching-suit tile with a box
- **Requirements**: the tile matches the card's suit (♥ in the illustration), and at least one empty space lies directly ahead of the target box
- **Effect**: launch the box without moving; costs **4 steps**

> Elaina stays in place and casts Wind Blade at an adjacent box.

- With two unobstructed tiles ahead, the box advances **two tiles**.
- The impulse transfers through boxes that touch or are separated by one tile. Each movable box advances one tile.
- Blocked boxes stay in place without stopping the boxes behind them from moving.
- The skill cannot be used if there is no empty space immediately ahead of the target box.

### Q · Teleportation

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/skill_q.png" width="220" alt="Teleportation"></p>

- **Target terrain**: any empty matching-suit tile on the map
- **Requirements**: the tile matches the card's suit (♣ in the illustration), contains no box, and is not the tile under your feet
- **Effect**: teleport to a matching suit; costs **6 steps**

> Elaina's teleportation magic uses a matching-suit magic circle to reach a distant place instantly, saving travel distance and time.

- Distance, gaps, and intervening boxes do not matter. Any empty matching-suit tile can be reached directly.
- This has the highest step cost of the three skills and is useful for escaping a dead end.

### K · Swift Flight

<p align="center"><img src="https://raw.githubusercontent.com/HaoZhengUniMelbStu/WitchJourney/main/Docs/Images/skill_k.png" width="220" alt="Swift Flight"></p>

- **Target terrain**: an empty matching-suit tile in a straight line
- **Requirements**: the tile matches the card's suit (♥ in the illustration), the path is clear, and the destination contains no box
- **Effect**: fly in a straight line without pushing boxes; costs **2 steps**

> Elaina flies swiftly in one of six directions to a matching-suit tile with no box on it.

- The path cannot cross gaps or boxes.
- Flight never pushes boxes.
- This has the lowest step cost and is useful for quickly covering a straight route you have already planned.

More skill cards are planned for the future.

## Step costs

Skill cards contribute fixed costs to your **step-based rating**. They can get you out of a dead end, at the price of a worse score. Whether a Q is worth using to skip a long detour is up to you.

## You can win without skill cards

All levels are designed to be **solvable with ordinary cards alone**. If you trust your planning, try a run without any skill cards.
