## Comparison

| Version    | Config reading     | Config writing    | Config backup   | Command        | Command alias      | Command add        |
|:----------:|-------------------:|------------------:|----------------:|---------------:|-------------------:|-------------------:|
| Alpha 0.14 | improper but yes   | without spacing   | automated       | :x:            | :x:                | :x:                |
| Beta 0.1   | :white_check_mark: | without spacing   | automated       | does nothing   | :x:                | :x:                |
| Beta 0.2   | :white_check_mark: | :white_check_mark:| command enabled | in development | :white_check_mark: | :white_check_mark: |

## Alpha

Only one available version.

### Alpha 0.14

  The mod works well at this point.\
  Main functionality ─ reading config and altering the Keep Inventory execution ─ works good enough.\
  Although incomplete, main challenge accomplished.\
  Can be downloaded [here](https://www.curseforge.com/minecraft/mc-mods/conditional-keep-inventory/download/3455037)

## Beta

Two available versions.

### Beta 0.1

  The command now exists, and the arguments start to show in the command-line suggestions, but nothing ever happens.\
  Updating the Curse of Vanishing gamerule from the config implemented (forgotten beforehand).\
  Config file still writes all in one line, not fixed to this point.\
  Mostly a version switch because of the challenge accomplished. Yea, I happened to be proud of myself.\
  Can be downloaded [here](https://www.curseforge.com/minecraft/mc-mods/conditional-keep-inventory/download/3455043)

### Beta 0.2

  The command can now be used to add elements to both whitelist and blacklist.\
  In order to make command adding properly work, and to avoid some potential future problems, conditions' IDs have been forced to positive numbers, and a method added to obtain the first available ID (starting from 1) in the current list.\
  The config file now is hopefully well parsed... _(sorry, couldn't test that properly because of the accounts migration and some login difficulties)_\
  Can be downloaded soon:tm: 