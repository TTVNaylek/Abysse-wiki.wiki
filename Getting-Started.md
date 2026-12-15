# Getting started

## 1. Find an ancient well

Wells generate in overworld biomes, on solid ground: a small mossy stone enclosure with four lanterns and a blue flame
in the middle. By default there is about one well every 80 chunks. The well cannot be broken and has no crafting recipe.

Right-click it to travel to the **base camp**.

## 2. The base camp

![The base camp](images/camp.png)

The camp is a group of islands in a great cavern, linked by bridges: the campfire and the well in the middle, the sleeping
bags, the tent and the sanctuary around them. Falling off an island brings you back to the fire.

Four dwarves live here: Durgan the blacksmith, Fennik the alchemist, Orrin the cartographer and Tobbin the merchant.
Durgan runs [the forge](The-Forge), Tobbin and Fennik [trade and brew](The-Merchant), and Orrin the cartographer gives the
main quests: right-click him to see the current one. Before your first descent, choose a [path](Paths) at the Board of
Paths.

At the camp's well:

| Action | Where you go |
|---|---|
| Right-click | Down into a new stratum, or the well screen when others are in camp (see [playing together](#playing-together)) |
| Sneak + right-click | Back to the overworld, next to the well you came from |

## 3. Descend

![A stratum](images/stratum.png)

Each descent builds new rooms: the entrance, combat rooms, a sanctuary, an elite room and the **Stump Heart** where the
guardian sleeps. You are given a bow if you have none, and your arrows are topped up to 32.

- The **map** in the top right corner shows the rooms. Visited rooms take a colour, cleared rooms turn leaf green.
- **Food matters**: there is little healing down there. The sanctuary of a stratum has golden apples, bread and the **Sap Spring**: right-click it to refill your health and part of your food, once per descent.
- Each cleared combat or elite room offers you a [relic](Relics).
- The **elite room** holds an Ancient Mossling and a personal chest: every player takes their own share, once. The
  first one holds a Roots weapon, the next ones materials, healing and bread, sometimes a piece of the outfit.
- **Secret rooms** hide behind curtains of brittle roots.
- Blocks cannot be mined or blown up in Abysse, except brittle roots.
- **Run summary**: back at the camp, or after respawning, a screen lists your time, cleared rooms, kills, damage, the loot you brought back or lost, and the relics you carried.

**Dying is costly**: you only keep [forged gear](The-Forge) and the guardian's relic. The camp warns you before your
first descent.

## 4. Come back up

The well of the stratum is **sealed while any creature of the descent is alive**. Clear every room, then right-click a
well of the stratum to return to the camp.

**Going deeper.** Once the guardian of the Roots is beaten, the well of the stratum leads on to the **Dead Forge**,
stratum 2, and you keep your relics; sneak + right-click to go back to the camp instead.

![The run summary](images/summary.png)

## Playing together

Your companions' health shows in the bottom left corner. With more than four of them, only the nearest one is listed,
followed by the number of the others.

**The well screen.** When other players are in the camp, right-clicking the well opens the well screen: go alone, create
a team, or join an open team. The creator starts the descent; anyone can leave the team. Alone in the camp, you leave at
once.

![The well screen](images/team.png)

**Group descent.** When the creator starts, a 5 second countdown begins. Everyone within 8 blocks of the well when it
ends goes into the same descent; the others stay at the camp.

![The group descent countdown](images/group.png)

**A longer way down.** A descent has 9 rooms between the arrival and the guardian, with one sanctuary for every 10 rooms. Groups get longer descents (one more
room for every two extra players) and wider rooms.

**Joining.** A countdown starts when someone uses the well while others are in camp. Standing by the well, you are
ready; from anywhere else in camp, press **G** (rebindable) to join, or again to stay. Everyone ready leaves together,
sooner if the whole camp is ready.

**Reviving.** In the strata, while another player still stands, a fatal blow puts you down instead. An ally crouching
next to you for 5 seconds gets you back up with 3 hearts. Without help you die after 30 seconds. This happens once per
player and per descent; alone, there is no second chance. Pack makers can [tune it](Modpack-Guide).

**Rewards.** Each living player of the descent gets their own copy of what a creature drops, and only they can pick it
up. Barrels hold one share per player who left together: split them between you.

**No friendly fire.** Players cannot hurt each other in Abysse dimensions.

## Monsters and gear

Monsters are set when a descent starts:

| They grow with | Effect |
|---|---|
| Players leaving together (up to 8) | More health, a little more damage, more creatures in combat rooms; tougher guardian |
| The stratum | More health and damage the deeper you go |
| Abysse gear taken along | A little more health and damage, up to +30% and +20% with a weapon and the full outfit |

**The abyss interferes with surface equipment.** The camp warns you before your first descent with it. In the strata:

| From outside | What still counts |
|---|---|
| Armor | Half of its points, 8 at most, without toughness |
| Protection enchantments | Up to 16% of the damage |
| Hits without an Abysse weapon, arrows included | 5 damage at most |

Your items are not changed, and everything works as usual outside. Pack makers can
[tune or disable this](Modpack-Guide).

**Abysse gear is at home there.** In the strata:

| Equipment | Advantage |
|---|---|
| Abysse weapons | 25% more damage |
| Roots outfit | 5% less damage taken per piece, 30% with all four (a broken piece does not count) |

A secret room you discover appears in purple on the map.

## Arrange your HUD

Press **F7** in game (rebindable) to open the HUD editor.

- Every element starts in the **roots** style.
- Click an element to select it, drag it or use the arrow keys.
- In the side panel: change its style (health, hunger and map have several), resize, hide or reset it.
- **Save** keeps your layout in `config/proscenium/hud/abysse.json`.

## Dark inventories

The **Abysse Interface** resource pack, enabled by default, also gives inventories, chests, furnaces and the other game
screens a dark wood look. Disable it in **Options > Resource Packs** to get the usual screens back.
