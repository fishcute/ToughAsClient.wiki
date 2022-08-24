# Status Effects

Tough as Client includes a few client side status effect. Status effects will either give the player some sort of disadvantage, or a way to counter a disadvantage. These are all of the current status effects:
- [Darkness](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#darkness)
- [Dehydration](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#dehydration)
- [Drenched](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#drenched)
- [Dysentery](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#dysentery)
- [Hypernatremia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypernatremia)
- [Hyperthermia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hyperthermia)
- [Hypothermia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypothermia)
- [Insanity](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#insanity)
- [Refreshed](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#refreshed)

***

# Dehydration

![thirst](https://user-images.githubusercontent.com/47741160/140670044-57824ba1-36c6-4f4b-93fa-f5859a194293.png)

Dehydration prevents the player from sprinting, and also prevents the player from eating [dry foods](https://github.com/fishcute/ToughAsClient/wiki/Stats#water-altering-foods) (With a water value of 4 or less).

This effect will be applied when the player's [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst) is lower than 15

***

# Darkness

![darkness](https://user-images.githubusercontent.com/47741160/140668809-9090182c-ad3d-4ac3-aca7-ae071fd5e32a.png)

Darkness will temporarily darken the player's brightness. Inspired by the 1.19 version of darkness.

This effect can be given when the player has [insanity](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#insanity)

*The darkness effect*

![darkness](https://i.imgur.com/MkY3lG3.gif)

***

# Drenched

![drenched](https://user-images.githubusercontent.com/47741160/140668884-1e1c6b00-508f-4231-9047-860c6e9f88d4.png)

Drenched will decrease the player's [temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#temperature).

This effect can be given if the player is being rained on without an [umbrella](https://github.com/fishcute/ToughAsClient/wiki/Items#umbrellas), or if the player is touching water.

***

# Dysentery

![dysentery](https://user-images.githubusercontent.com/47741160/140668984-3428b13c-dd06-4e1c-8263-d519e8f88c31.png)

Dysentery will drop the player's [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst) faster. The player will also occasionally throw up, putting the player into sneak position. Your water bar will turn greenish-blue when this effect is active.

This effect can be acquired by drinking unsanitary water ([Water types](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#water-types))

*The player not having a good time*

![2021-11-07_19 55 25](https://user-images.githubusercontent.com/47741160/140669107-68cb30cf-742d-4644-a97b-b5ed1e1c5559.png)

***

# Hypernatremia

![hypernatremia](https://user-images.githubusercontent.com/47741160/140669256-8f6f6ff3-eef2-40f3-9049-6bc35a9ee785.png)

Hypernatremia will rapidly drop the player's [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst). Your water bar will turn whitish-yellow when this effect is active.

This effect can be acquired by drinking ocean/beach water ([Water types](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#water-types))

***

# Hyperthermia

![hyperthermia](https://user-images.githubusercontent.com/47741160/140736185-8aecb44d-a91a-4fda-a752-4827e3488991.png)

Hyperthermia will force the player to drop their items if they hold them for too long. A [status message](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#status-message) will be sent to the player.

This effect will be applied when the player's [temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#temperature) goes above 74°. If the player's temperature goes below 60° and 40°, the remaining time will go down faster.

*The player dropping an item*

![2021-11-08_06 51 03](https://user-images.githubusercontent.com/47741160/140737279-a15b3620-27b5-48f2-8d21-d8b86d3ed22d.png)

***

# Hypothermia

![hypothermia](https://user-images.githubusercontent.com/47741160/140736953-4c3e2863-9197-4ea3-b0c3-9777f8e1be41.png)

Hypothermia will randomly stop the player from moving hotbar slots. When an item is "frozen" to the player's hand, a [status message](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#status-message) will be sent to the player. When active, the player's FOV will decrease.

This effect will be applied when the player's [temperature](https://github.com/fishcute/ToughAsClient/wiki/Stats#temperature) goes below 8°. If the player's temperature goes above 22° and 42°, the remaining time will go down faster.

*The player's hand being frozen to an item*

![2021-11-08_06 58 56](https://user-images.githubusercontent.com/47741160/140738267-c2fe1755-503e-4492-af0f-e086c73952db.png)

***

# Insanity

![insanity](https://user-images.githubusercontent.com/47741160/140669411-65c66040-32b0-452f-a86e-9954d777a4e9.png)

Insanity is a very complicated effect. It has a maximum amplifier of 4, and each amplifier level will progressively get worse for the player. Each amplifier will have effects from previous amplifiers.

While active, this effect will do various things.

**Insanity I**
- Player will receive random [status messages](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#status-message).
- Player will hear random sounds.

**Insanity II**
- Player will have the [darkness](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#darkness) effect applied randomly (10 seconds).

**Insanity III**
- Player will occasionally move around uncontrollably.
- Player's health, hunger, and [stats](https://github.com/fishcute/ToughAsClient/wiki/Stats) will be hidden.
- Player will have the [darkness](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#darkness) effect applied randomly (18 seconds).

**Insanity IV**
- Player's selected hotbar slot will randomly change.
- Player will have the [darkness](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#darkness) effect applied randomly (25 seconds).
- Something will be communicating with the player.

When insanity is active, the player will be unable to place light sources.

Most visual effects (darkness, dark vignette, watching) can be stopped using [clearsight spectacles](https://github.com/fishcute/ToughAsClient/wiki/Armor#clearsight-spectacles)

This effect will be applied when the player's [sanity](https://github.com/fishcute/ToughAsClient/wiki/Stats#sanity) is below 40, but will get worse as sanity continues to drop.

- Insanity I is applied at sanity level 40
- Insanity II is applied at sanity level 30
- Insanity III is applied at sanity level 20
- Insanity IV is applied at sanity level 10

*The player's stats display when Insanity III+ is applied*

![2022-07-14_16 11 30](https://user-images.githubusercontent.com/47741160/179074809-2086808d-547b-4281-9a55-4f2b2cd6b3ab.png)

*Something is watching...*

![2022-07-14_16 15 55](https://user-images.githubusercontent.com/47741160/179075415-ba4c7101-02b2-460b-a7ad-8696dfceab0c.png)

***

# Refreshed

![refreshed](https://user-images.githubusercontent.com/47741160/140738456-77270339-3aac-47c4-8af6-7700755cfac5.png)

When active, refreshed will stop the player's [thirst](https://github.com/fishcute/ToughAsClient/wiki/Stats#thirst) from going down, even if they have [dysentery](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#dysentery) or [hypernatremia](https://github.com/fishcute/ToughAsClient/wiki/Status-Effects#hypernatremia)

Refreshed can be acquired by drinking a potion or [cleaned water](https://github.com/fishcute/ToughAsClient/wiki/Miscellaneous#cleaned-water)


