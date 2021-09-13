# Mod Presentation

### Introduction

  This mod intends to let you set a configuration of possible deaths which, if validated, would either trigger the KeepInventory even though it is supposedly off, or not trigger it when it is in fact on.
  The idea was given to me by some people who wanted a mod to prevent loosing stuff in specific situations, and I pushed the idea a bit further, adding the possibility to fully customize the execution of the KeepInventory depending on your death.
  Therefore, I here introduce to you, the Conditional Keep Inventory mod. (or CDI)
  
### What it does

  The mod adds a config file to the game, named `conditionalKeepInventory.json`, which includes both a whitelist and a blacklist.
  It also includes rows for two gamerules added to the game. The first one applies at all time: it triggers about the whole mod: `conditionalKeepInventory`. The second one comes in action a bit later.
  When any player dies, if the `keepInventory` vanilla gamerule is set to _true_, and the death matches any condition set in the blacklist, the player's inventory drops anyway. If set to _false_, the mod searches for matching death into the whitelist, and if it finds any, the player gets to keep its inventory. But here comes the second gamerule, `conditionalDoVanishing`, which makes it so that, when the player gets to keep its inventory despite the vanilla `keepInventoory`, and this gamerule is set to _true_, all the items with the _Curse of Vanishing_ in their inventory still get to disappear in thin air.
  Finally, when the server stops, the mod saves the config to the config file to make sure it matches the gamerules.

### How it works

  When the server starts, the mod tries to load the config file, or (re)creates it, in order to save on cache the corresponding data.
  Also, it checks if it is set to _true_ the `doBackupOnStartup` option, in which case it automatically creates a backup, in the `config/backups/conditionalKeepInventory/` folder (which gets created if need be). Of course, if the mod cannot properly parse the config file even though it exists, it first creates a backup of the wrong one and create a new one, so that all isn't lost.
  Then, the mod listens to the damages taken by any player. That is, in order to compare it to the config data.
  Last but not least, comparing each vanilla and this mod's keepInventory gamerules, it either disables the drop, make it happen, or let the game do its default.
  In the end, as the server stops, the mod saved the config to the config file, disregarding any changes brought to any, but to ensure that the gamerules edits get saved in the file as well, so that they can be edited off-game.