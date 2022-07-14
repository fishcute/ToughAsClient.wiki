# Stats

Tough as Client comes with a few different stats. Stats are something that can increase or decrease over time, or depending on the environment and player action. If not maintained, stats will come with a downside. Below is a list of all stats:
- [Immediate Temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#immediate-temperature)
- [Sanity](https://github.com/fishcute/ToughAsClient/wiki/Stats#sanity)
- [Stamina](https://github.com/fishcute/ToughAsClient/wiki/Stats#stamina)
- [Temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#temperature)
- [Thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst)

The maximum number any stat can be is 82, and the minimum number any stat can be is 0.

***

# Immediate Temperature

Immediate temperature is the value that the player's temperature will eventually reach.

For example, if the player is freezing in a tundra, then immediately enter a desert, the player's temperature will still be freezing, but the player's immediate temperature will be warm. Immediate temperature can be determined with a [thermometer](https://github.com/fishcute/ToughAsClient/wiki/Items#thermometer)

***

# Sanity

Sanity will decrease and increase depending on the environment or the conditions of the player.
When the player's sanity goes below 40, the player will be unable to sleep.

There are a few ways to decrease sanity:
- Staying underground
- Being above ground during a new moon
- Being in light level less than 3
- Being too cold or too hot
- Having health below 10
- Having hunger below 10
- Having [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst) below 22
- Holding a [cursed lantern](https://github.com/fishcute/ToughAsClient/wiki/Items#cursed-lantern)

And a few ways to increase sanity:
- Being above ground
- Being near a [comforting entity](https://github.com/fishcute/ToughAsClient/wiki/Stats#comforting-entities)
- Being in a light level above 5

[Insanity](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#insanity) will be applied when sanity goes below 40, but will get worse as sanity continues to drop.

Insanity I is applied at sanity level 40
Insanity II is applied at sanity level 30
Insanity III is applied at sanity level 20
Insanity IV is applied at sanity level 10

### The Sanity Bar

The sanity bar will display your current sanity. Unlike [stamina](https://github.com/fishcute/ToughAsClient/wiki/Stats#stamina), [temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#temperature), and [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst), the sanity bar is not always displayed. Sanity will not go down if the bar is not displayed.
Conditions to display sanity bar:
- Sanity is below 82
- Player's y level is below 30
- Player is underground
- Current moon phase is new moon during the night

*The sanity bar, in the bottom left of the screen*

![2021-11-08_14 40 34](https://user-images.githubusercontent.com/47741160/140811358-6c25b717-9e32-4794-ab62-0647540df833.png)

### Comforting Entities
Comforting entities are entity types that will increase the player's sanity if the player is near the entity type, and can see the entity type.
These entities consists of:
- Wolves
- Cats
- Foxes
- Villagers
- Wandering traders
- Iron golems
- Players

*Comfort particles around a wolf*

![2021-11-08_14 54 43](https://user-images.githubusercontent.com/47741160/140808809-7d35d5ab-106e-4516-b241-f6adc1976069.png)

***

# Stamina

Stamina will go down as the player does various actions, and can limit the player's actions when low. Stamina naturally regenerates without player action.

There are a few ways to decrease stamina:
- Sprinting
- Jumping
- Breaking blocks
- Using a crossbow/bow
- Using a trident
- Blocking with a shield
- Swinging your hand

Stamina will regenerate over time without the requirement of player action. Holding shift will regenerate stamina faster. Having the strength effect will make the player regenerate stamina even faster. If the player has the speed effect applied, the player will not lose stamina by sprinting.

When the player reaches the [last stage](https://github.com/fishcute/ToughAsClient/blob/main/Tutorial/Stats/Stamina.md#stages), the player will receive a [status message](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#status-message) informing them they are too tired to continue running.

### Stages

There are three different stages in the stamina bar, as seen below:

![bar](https://user-images.githubusercontent.com/47741160/140820216-b091ba0d-a8aa-4140-8829-8683e374f8ba.png)

The first stage, or the rightmost/yellow stage, has the fastest regeneration of all stages, and is the largest of all stages. In this stage, the player does not receive any debuffs. This stage makes up 68% of the bar.

The second stage, or the middle/orange stage, has slower regeneration than the first stage. In this stage, the player cannot sprint. The player's FOV will also decrease. This stage makes up for 19% of the bar.

The third/last stage, or the leftmost/red stage, has the slowest regeneration of all the stages, and is the smallest of all stages. In this stage, the player is forced into sneaking, slowing the player down. The player's FOV will decrease by a larger amount. This stage makes up for 13% of the bar.

*The stamina bar in the middle of the three primary bars by default, located to the right bottom of the screen*

![2021-11-08_16 11 48](https://user-images.githubusercontent.com/47741160/140820056-e3c0c8f3-23c2-472c-a428-6ae55778cf1b.png)

***

# Temperature

Temperature is calculated by various variables, such as environmental temperature, and light level.

Some environmental factors that affects temperature:
- Biome temperature
- Daylight
- Light level
- If the player is in water/rain
- If the player is standing on ice/snow
- If the player is standing near a [heating block](https://github.com/fishcute/ToughAsClient/wiki/Stats#heating-blocks)

Some physical factors that affects temperature:
- The player's armor
- If the player has [hypothermia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypothermia) effect
- If the player is [drenched](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#drenched)

As the sun goes down, temperature will likely decrease. During the night, if a biome has a low humidity, temperatures will often plummet to freezing. Some biomes that show this behavior are deserts and savannahs. If a biome has a high humidity, the temperature at night will not drop too much.

Unlike other stats, temperature has a goal value, called [immediate temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#immediate-temperature). This is the value the player's temperature will eventually reach.

When the player's temperature goes above 74°, the player will receive the [hyperthermia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hyperthermia) effect unless the player has fire resistance applied.
Along with if the player's temperature goes below 8°, the player will receive [hypothermia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypothermia)

### Heating blocks

Heating blocks will increase the player's temperature depending on how far away they are from the source. The closer the player is to the source, the warmer they will be.
Heating blocks consist of:
- Campfires
- Soul Campfires
- Lava
- Fire
- Soul Fire
- Magma Blocks

*The temperature bar on the bottom of the three primary bars, located to the bottom right of the screen*

![2021-11-08_16 11 48](https://user-images.githubusercontent.com/47741160/140834521-c6aaf823-b24e-492c-9e2b-28d13a0b01ea.png)

***

# Thirst

A typical in all survival mods, thirst naturally decreases overtime.

Water can be regenerated by:
- Drinking water sources
- Drinking potions
- Eating [foods that give water](https://github.com/fishcute/ToughAsClient/wiki/Stats#water-altering-foods)

Having the [refreshed](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#refreshed) effect will temporarily stop the player's natural loss of water.

When the player's thirst goes below 15, the player will receive the [dehydration](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#dehydration) effect.

Some effects that will decrease the player's thirst are [dysentery](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#dysentery) and [hypernatremia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypernatremia).

### Water altering foods
Some foods that alter the player's water level are:
- All stews/soups (+50)
- Melon slices (+5)
- Honey bottles (+2)
- Sweet berries (+2)
- Apples (+2)
- Dried kelp (-2)
- Golden carrots (-2)
- Rotten flesh (-5)
- Spider eyes (-5)
- Poisonous potatoes (-5)

*The thirst bar on the top of the three primary bars, located to the bottom right of the screen*

![2021-11-08_16 11 48](https://user-images.githubusercontent.com/47741160/140835868-0a36f6f7-2049-4d73-a936-4710c166b02d.png)

