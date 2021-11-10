This mod's config file is named `conditionalKeepInventory.json`, located in the `config` folder in the game root directory.
It abides by the JSON structure, with the following construction:

## File structure

```json
{
  "enabled" : true,
  "doVanishingCurse" : true,
  "doBackupOnStartup" : false,
  "version": 1,
  "whitelist" : [
    ...
  ],
  "blacklist" : [
    ...
  ]
}
```

:warning: As the mod updates the config file each time the server/world stops, adding anything to the config file that don't apply to the following rules will systematically be removed.

## First rules

At the root of the config file are three boolean keys:
* `enabled` - links to the `conditionalKeepInventory` gamerule. See [gamerules#conditionalKeepInventory](../Gamerules#conditionalkeepinventory)
* `doVanishingCurse` - links to the `conditionalDoVanishing` gamerule. See [gamerules#conditionalDoVanishing](../Gamerules#conditionaldovanishing)
* `doBackupOnStartup` - links to no gamerule. It tells the mod whether it shall do a backup of the config file when the worl/server starts. See [Config File#backups](#backups)
* `version` - the config file version. :warning: Do not add, edit nor remove, it is used to handle config files made by and for another mod version. Absent before mod version 1.1.0

## Whitelist and Blacklist

Those are two lists in the config file, and the main part of it.\
  The whitelist is only used when the vanilla `keepInventory` gamerule is set to `false`: it contains the list of conditions which, if any is met on a player death, forces the Keep Inventory for this death.\
  The blacklist is the exact opposite: when the vanilla `keepInventory` gamerule is set to `true` and any of the contained conditions is met on a player death, the Keep Inventory gets disabled for this death.

## Condition structure

Any element in the _Whitelist_ or the _Blacklist_ config lists are JSON Objects, and shall be composed as follows:
  * **id** _integer_: id of the condition, must be unique for its list. _required_
  * **toggle** _boolean_: allows turning off a condition without removing it, considered as _true_ if missing.
  * **attacker** _string / list\<string>_: the ID of the entity which killed the player, in the format `"<namespace>:<entity_type>"` (if the namespace is missing, it will be considered as being `minecraft`). The namespace can be anything, and, according to how Minecraft works, the entity can be vanilla as well as from a mod. E.g. `"minecraft:zombie"`, `"horse"` (even though I don't know in which situation would a horse kill you). If left empty (`""`), the death shall not be caused by another entity.  *named `killer_entity` before version 1.1.0*
  * **source** _string / list\<string>_: the source of death. Although a full list cannot be made, I still can provide a few examples [here](#sources-examples). As a death cause cannot have no source, leaving it empty would result in the same as setting the condition's `toggle` property to _false_.
  * **projectile** _string / list\<string>_: the ID of the projectile entity which caused the death, written the same way as the `attacker` property. E.g. `"minecraft:arrow"`, `"trident"`, or `"small_fireball"` for the blazes' fireballs. It does as well handle modded projectiles. Leaving this property empty will restrain to deaths not caused by a projectile.
  * **weapon** _string / list\<string>_: the identifier of the item held by the killer entity (main hand). Can be used to get the killing weapon/item, although with no more details up to this day.  *named `held_item` before version 1.1.0*
  * **dimension** _string / list\<string>_: the ID of the dimension the player died in. As mods don't make their dimensions ID easily accessible, a [commmand option](../Command#show) is here to list them for you.
  * **head** _string / list\<string>_: the identifier of the item in the helmet slot of the player.  *absent before version 1.1.0*
  * **chest** _string / list\<string>_: the identifier of the item in the chest-plates slot of the player.  *absent before version 1.1.0*
  * **legs** _string / list\<string>_: the identifier of the item in the leggings slot of the player.  *absent before version 1.1.0*
  * **feet** _string / list\<string>_: the identifier of the item in the boots slot of the player.  *absent before version 1.1.0*
  * **hand\_1** _string / list\<string>_: the identifier of the item in selected hotbar slot of the player (main hand).  *absent before version 1.1.0*
  * **hand\_2** _string / list\<string>_: the identifier of the item on the second_hand slot of the player.  *absent before version 1.1.0*

:warning: Any of the `attacker`, `source`, `projectile`, `weapon`, `dimension`, `head`, `chest`, `legs`, `feet`, `hand_1` or `hand_2` properties can be missing from a condition. But a condition with none of them will be purely ignored by the mod (not loaded)
:warning: As of version 1.1.0, most `string` typed properties can as well be a list of options, which are iterated when checking the condition's validity. The property is validated if at least on element of the list fits the death conditions. Therefore some unwanted combination might occur if you don't take care

### Config file example

*The "_" properties are here used as comments*
```json
{
  "enabled":true,
  "doVanishingCurse":true, 
  "_":"makes the Curse of Vanishing enchant take effect if a whitelist death event gets triggered",
  "whitelist":[
    {
      "id":1,
      "toggle":true,
      "source":"drown",
      "_":"applies when the player drowns, regardless of all other elements"
    },
    {
      "id":2,
      "toggle":false,
      "_":"won't trigger no matter what",
      "attacker": "minecraft:skeleton",
      "projectile": "arrow",
      "weapon": "bow",
      "_.":"would have triggered only when the player gets shot by an arrow fired by a skeleton holding a bow it its main hand, if the toggle wasn't false"
    }
  ],
  "blacklist":[
    {
      "id":1,
      "toggle":true,
      "source":"anvil",
      "_":"applies when the player is squashed by an anvil, regardless of all other elements"
    }
  ]
}
```

### Sources examples

Here are a few examples of what you may put in the `source` property of a condition, and what does it refer to.

  * _"inFire"_ : when dying from fire.
  * _"lightningBolt"_ : when dying from a lightning bolt.
  * _"onFire"_ : when suffering from a too hot environment (too hot biomes, doesn't exist in vanilla without datapacks).
  * _"lava"_ : when the sauna's water seems a little too bright, but you still dive in.
  * _"hotFloor"_ : when dying from being on a magma block.
  * _"inWall"_ : dying of suffocation.
  * _"cramming"_ : being squished between too many entities.
  * _"drown"_ : when air lacks in your lungs.
  * _"starve"_ : you really should have spared that last piece of bread.
  * _"cactus"_ : now that's just lame... Yea, you really hugged that cactus to death... But yours.
  * _"fall"_ : you better not forget to hold that sneak button next time.
  * _"flyIntoWall"_ : why did you think humans don't have wings? You'd better have kept those elytras for yourself.
  * _"outOfWorld"_ : oh well... that one you better have on whitelist because otherwise the stuff would be kinda ruined.
  * _"magic"_ : we might guess playing with alchemy is even more dreadful than toying with food now.
  * _"wither"_ : yup, that tall skeleton really got you there... Or was it that puny little flower?
  * _"anvil"_ : someone might have done it on purpose. Anvils aren't supposed to fall from the sky!
  * _"fallingBlock"_ : when dying from a fallingBlockEntity. That works with some falling_block's nbt that isn't used by default.
  * _"dragonBreath"_ : No, you're not that Donkey, dragons don't blow you sweet words.
  * _"dryout"_ : I don't know how you could die from that, at least it wouldn't be vanilla, because that by default is for axolotls.
  * _"sweetBerryBush"_ : Those damn bushes. Again. They really are annoying, aren't they?
  * _"freeze"_ : Now you've gotten into history! ... The future one's, when they'll find you frozen in ice.
  * _"fallingStalactite"_ : so those caverns wouldn't be as safe as they might seem, apparently. Death can literally _fall_ upon you anytime.
  * _"stalagmite"_ : But it was looking so cute! Who could have guessed it would be so sharp!
  * _"mob"_ : Something just killed you, no matter what it was. But it was alive.
  * _"sting"_ : Those bees can really be deadly when you annoy them.
  * _"player"_ : Murderer! Assassin! He just killed someone!
  * _"fireworks"_ : It looks pretty, but better stay at a reasonable distance.
  * _"thorns"_ : And say you wanted to kill it... It really is worse than a cactus.

_Beware! Despite this mod being compatible with about any other mod, only affecting the keepInventory checks, these examples are only vanilla death. Some modded death might require some more complications. I therefore redirect you to the mods' authors to know how do you need to fill up the config if anything isn't working as you expected._

## Backups

This mod includes a config backup module.\
It allows to, through commands, make backups of the config file or restore them easily, without having to do it manually. This might come it pretty handy when you are OP on a server but don't have access to the files.\
All backups are stored into one folder: `config/backups/conditionalKeepInventory/`, which is created on any backup creation if it doesn't already exist. As they only are renamed rough copies of the config file from when the backup has been created, you may still be able to access their content manually, if ever you want to manually restore a backup. Just make sure you properly rename the file to `conditionalKeepInventory.json` in the `config/` folder.