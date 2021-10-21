The mod provides a command (and its alias) to allow you to edit the config and interact with the config file at will.\
That command is `conditionalkeepinventory`, as the name of the mod. But for a more practical use, the `cki` command has been added, which redirects to the initial command.\
Of course, this command is restricted to OP players.

## Command options

The command arguments has the following structure:

* show
  * worlds
  * \<list>
    * \<id>
* add \<list> \<condition>
* toggle \<list> \<condition>
* remove \<list> \<id>
* config
  * reload
  * save
  * backup
    * list
  * restoreBackup \<id>
  * doStartupBackup

A `<list>` argument always is either `Blacklist` or `Whitelist`.
An `<id>` argument always is a strictly positive integer.

## show

The **`show`** subcommand is mainly present to know the content of a config element.\
With only giving a `list`, it will display the IDs of the different conditions in this list.\
With a `list` and a valid `ID`, it will display the details of the given condition, omitting the not existing ones (eg. it won't show the condition's `source` property if it doesn't have one)\
The `worlds` option has been added in order to list all the IDs of the registered worlds in the world/server, shall they be vanilla, come from a mod, or from a datapack.

## add

The **`add`** subcommand allows you to add conditions to a config list without having to manually touch the config file.\
However, the `condition` argument still has to be a JSON condition object, although the Minecraft command parser should tell you if the given argument is valid or not even before executing the command. Read the [condition documentation](https://github.com/NerjalNosk/Conditional_keep_inventory/wiki/Config-File#condition-structure) to know more about it.\
This subcommand answers you the ID of the newly created condition.

## edit

The **`edit`** subcommand enables you to edit the selected condition, assigning it new properties. It shall be done by giving a condition JSON as the `condition` argument, built the same way as for the [add](#add) subcommand.\
:warning: using this subcommand overrides the precedent properties of the condition, and doesn't only edit the entered properties. It is therefore recommended to use the [show](#show) subcommand to know the exact content of the condition you're editing.

## toggle

The **`toggle`** subcommand empowers you to toggle the wanted condition without having to use the [edit](#edit) subcommand.\
Despite not allowing you to choose what state it'll put the condition in, it tells you to what state the condition has been switched to.

## remove

The remove subcommand makes you able of removing any wanted condition. But beware! The command doesn't ask you for confirmation of any sort. So make sure to consult the condition you're about to remove with the [show](#show) subcommand beforehand, or to make a backup of the config file before saving.

## config

This subcommand is made for interacting with the config file directly from the game.\
It accepts the following arguments:
* `reload` - reloads the config directly from the file, eg. in case you made changes you made changes you don't like.
* `save` - saves the in-game config to the file, overwriting it ; you might want to give a look at the next argument before doing this recklessly.
* `backup` - creates a backup of the config file. See [Config File#backups](https://github.com/NerjalNosk/Conditional_keep_inventory/wiki/Config-File#backups) for more info.\
If it is given the `list` argument, it shall only respond with a list of all the existing backups' IDs.
* `restoreBackup` - restores the backup file with the given ID, overwriting the actual config file. But beware, it doesn't do an automatic reload from the file! Use `/cki config reload` to load the restored config file.
* `doStartupBackup` - toggles the config `doBackupOnStartup`, and tells you to which state has it been switched. However, this won't be saved to the file before the world/server stops, so you might want to save it before doing any backup.