# Modpack guide

## Gameplay settings: `config/abysse-common.toml`

Also editable in game with **Mods > Abysse > Config**. On a server, edit the server's file.

| Key | Default | Range | Effect |
|---|---|---|---|
| `wells.wellRarity` | 80 | 0 to 100000 | One well every N chunks on average; 0 disables natural wells. New chunks only |
| `difficulty.monsterHealth` | 1.0 | 0.1 to 10 | Health multiplier of monsters |
| `difficulty.monsterDamage` | 1.0 | 0.1 to 10 | Damage multiplier of monsters |
| `difficulty.roomMonsters` | 1.0 | 0.25 to 3 | Number of monsters in combat rooms. New descents only |
| `difficulty.bossHealth` | 1.0 | 0.1 to 10 | Health multiplier of guardians |
| `difficulty.bossDamage` | 1.0 | 0.1 to 10 | Damage multiplier of guardians |
| `difficulty.playerScaling` | true | true, false | Monsters scale with the number of players |
| `lore.voices` | true | true, false | Show the messages signed ??? |
| `lore.voiceChance` | 0.07 | 0 to 1 | Chance per cleared room, once per descent at most |
| `difficulty.gearScaling` | true | true, false | Monsters are a little stronger when players leave with Abysse gear |
| `difficulty.capOutsideGear` | true | true, false | Weakens equipment from outside in the strata |
| `difficulty.outsideArmorFactor` | 0.5 | 0 to 1 | Share of outside armor points that count |
| `difficulty.outsideArmorMax` | 8 | 0 to 30 | Most outside armor points that count |
| `difficulty.outsideProtectionMax` | 0.16 | 0 to 0.8 | Most damage protection enchantments stop |
| `difficulty.outsideHitMax` | 5.0 | 1 to 1000 | Most damage of a hit without an Abysse weapon |
| `descent.rooms` | 9 | 3 to 28 | Rooms between arrival and guardian, alone |
| `descent.extraRoomsPerPlayer` | 0.5 | 0 to 4 | Rooms added per extra player |
| `descent.roomSizePerPlayer` | 0.05 | 0 to 0.3 | Room widening per extra player, 30% at most |
| `descent.roomsPerSanctuary` | 10 | 4 to 28 | One sanctuary per this many rooms, rounded up |
| `revive.enabled` | true | true, false | A fatal blow downs a player while an ally stands |
| `revive.seconds` | 30 | 5 to 600 | Time a downed player waits for help |
| `revive.holdSeconds` | 5 | 1 to 60 | Time an ally must crouch next to them |
| `revive.health` | 6.0 | 1 to 100 | Health after being revived, in half hearts |
| `revive.perDescent` | 1 | 0 to 100 | Times each player can be downed in one descent |
| `difficulty.abysseGearBonus` | true | true, false | Bonus of Abysse weapons and outfit in the strata |

Damage multipliers add to the vanilla difficulty scaling.

## Menus: `config/abysse-ui-client.toml`

| Key | Default | Effect |
|---|---|---|
| `titleScreen` | `AUTO` | `AUTO`, `ALWAYS` or `NEVER`: Abysse title screen and main menu background |
| `titleScreenYieldsTo` | `["fancymenu"]` | In `AUTO`, if one of these mods is installed, Abysse leaves the title screen and pause menu alone and does not enable its interface pack |
| `themedPauseMenu` | `true` | Wooden panel and logo on the pause menu |
| `themedTooltips` | `true` | Abysse tooltip colours |
| `themePackInitialized` | `false` | Ship it as `true` to keep the **Abysse Interface** resource pack disabled on first launch |

With FancyMenu, the Abysse Interface pack can still be enabled by hand in **Options > Resource Packs**.

## Datapacks

| Goal | File to override |
|---|---|
| Biomes with wells | `data/abysse/neoforge/biome_modifier/add_puits.json` |
| Monster drops | `data/abysse/loot_table/entities/*.json` |
| Forge costs and new forge items (type `abysse:forge`) | `data/abysse/recipe/forge/*.json` |

The well block is `abysse:puits_ancien`: a pack can give it through a recipe or a quest reward, with `wellRarity = 0`.

## Compatibility

Tested with Abysse 0.7.1 on NeoForge 21.1.267, in a development client:

| Mod | Version | Result |
|---|---|---|
| Sodium | 0.6.13 | Camp, stratum, creatures and guardian render correctly |
| Iris, with Complementary Reimagined r5.10 | 1.8.12 | Same, shaders on |
| ImmediatelyFast | 1.6.15 | Tested together with the two above |
| FancyMenu | 3.11.0 | Abysse leaves the title screen to FancyMenu |

## License

Modpacks and videos are allowed without asking, see [LICENSE](https://github.com/TTVNaylek/Abysse-wiki/blob/main/LICENSE.md).

## Merchant and sharing (0.12.0)
- `merchant`: `regularAt`, `partnerAt`, `arrivalRooms`, `arrivalOffers`. Offers are recipes of type `abysse:troc`.
- `shareDrops` (default `false`): in Abysse dimensions only, players cannot take what another player dropped, lost on
  death or stored in a container. The item tag `abysse:interdits_en_abysse` lists items that cannot be used there.
- `beginnerDamageReduction` (default `0.15`): damage ignored in the strata without any Abysse weapon or armor.
