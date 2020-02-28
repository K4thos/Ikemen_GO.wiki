## New parameters

There are MANY new motif parameters, but these won't be documented until the engine stabilize feature-wise. Until then everything related to these parameter may change without notice.

## Disabling elements, adjusting order

All `itemname` elements that existed in mugen and are also enabled by default in ikemen, can be disabled by adding their respective parameter without value assignment in screenpack DEF file. Order in which menu items are displayed can be changed by adjusting itemname order in the screenpack.

All new game and team modes added by Ikemen GO use empty itemname by default (which means they won't be rendered at all, unless motif creator add their respective itemnames into screenpack DEF file).

## Grouping elements, submenus

Ikemen GO uses flexible submenu grouping system for main menu and option items (backward compatible with mugen screenpacks). General syntax looks as follows:
``` ini
menu.itemname.optional_submenus.item = "displayed text"`
```
where:
* `optional_submenus`: combination of 1 or more strings, separated by dots, where each of them refers to additional level of nested menus. For example *menu.itemname.menuextras = "EXTRAS"* means we're displaying EXTRAS option on the screen (in this case right on the main menu) that opens up additional submenu with items using *menuextras* as a prefix, e.g. *menu.itemname.menuextras.freebattle*

* `item`: strings used to start modes, change settings and control menus. Below list contains all item names that are reserved by the engine.
  
  **Main Menu**
  
  * `arcade`: Arcade Mode
  * `versus`: Versus Mode
  * `teamarcade`: Team Arcade
  * `teamversus`: Team Versus
  * `teamcoop`: Team Cooperative
  * `survival`: Survival
  * `survivalcoop`: Survival Cooperative
  * `storymode`: Story Mode (reserved, not implemented yet)
  * `timeattack`: Time Attack
  * `training`: Training Mode
  * `watch`: Watch Mode
  * `options`: Options
  * `exit`: Exit the game
  * `back`: Back to previous menu
  * `freebattle`: Free Battle (Quick Match)
  * `timechallenge`: Time Challenge (reserved, not implemented yet)
  * `scorechallenge`: Score Challenge (reserved, not implemented yet)
  * `vs100kumite`: VS 100 Kumite
  * `bossrush`: Boss Rush
  * `trials`: Trials Mode (reserved, not implemented yet)
  * `records`: Overall score records (reserved, not implemented yet)
  * `ranking`: Rankings/leaderboards data (reserved, not implemented yet)
  * `replay`: Replay
  * `randomtest`: Random AI Battles
  * `tournament32`: Tournament Mode starting from round of 32 (reserved)
  * `tournament16`: Tournament Mode starting from round of 16 (reserved)
  * `tournament8`: Tournament Mode starting from quarterfinals (reserved)
  * `joinadd`: New IP Address
  * `serverhost`: Host Game
  * `serverjoin`: Join Game (reserved submenu)
  * `connect`: start items appended to serverjoin submenu (with 'ip_' prefix)
  * `server`: special submenu, opened automatically by serverhost/serverjoin 
  * `netplayversus`: Online Versus
  * `netplayteamcoop`: Online Cooperative
  * `netplaysurvivalcoop`: Online Survival
  * `bonusgames`: Bonus Games (reserved submenu)
  * `bonus`: start items appended to bonusgames submenu (with 'bonus_' prefix)

  **Options**
  
  * `roundtime`: Time Limit
  * `roundsnumsingle`: Rounds to Win Single
  * `roundsnumteam`: Rounds to Win Simul/Tag
  * `maxdrawgames`: Max Draw Games
  * `difficulty`: Difficulty Level
  * `credits`: Credits
  * `quickcontinue`: Quick Continue
  * `airamping`: AI Ramping
  * `aipalette`: AI Palette
  * `resolution`: Resolution (reserved submenu)
  * `resolution.WxH`: Resolution is assigned based on values used in itemname suffix (e.g. 320x240)
  * `resolution.customres`: Allows to set custom resolution by typing in values
  * `fullscreen`: Fullscreen
  * `msaa`: MSAA
  * `shaders`: Shaders (reserved submenu, this list is populated automatically with shaders existing in *external/shaders* directory)
  * `noshader`: Disables selected shader
  * `mastervolume`: Master Volume
  * `bgmvolume`: BGM Volume
  * `sfxvolume`: SFX Volume
  * `audioducking`: Audio Ducking
  * `keyboard`: Key Config
  * `gamepad`: Joystick Config
  * `inputdefault`: resets Key/Joystick settings
  * `lifemul`: Life
  * `gamespeed`: Game Speed
  * `autoguard`: Auto-Guard
  * `team1vs2life`: 1P Vs Team Life
  * `turnsrecoverybase`: Turns Recovery Base
  * `turnsrecoverybonus`: Turns Recovery Bonus
  * `simulloseko`: Simul Player KOed Lose
  * `tagloseko`: Tag Partner KOed Lose
  * `teamlifeshare`: Team Life Share
  * `teampowershare`: Team Power Share
  * `ratio1life, ratio2life, ratio3life, ratio4life`: Ratio life adjustment
  * `ratio1attack, ratio2attack, ratio3attack, ratio4attack`: Ratio damage adjustment
  * `attackpowermul`: Attack.LifeToPowerMul
  * `gethitpowermul`: GetHit.LifeToPowerMul
  * `superdefencemul`: Super.TargetDefenceMul
  * `minturns`: Min Turns Chars
  * `maxturns`: Max Turns Chars
  * `minsimul`: Min Simul Chars
  * `maxsimul`: Max Simul Chars
  * `mintag`: Min Tag Chars
  * `maxtag`: Max Tag Chars
  * `debugkeys`: Debug Keys
  * `quicklaunch`: Quick Launch
  * `lifebarfontscale`: Lifebar Font Scale
  * `helpermax`: HelperMax
  * `projectilemax`: PlayerProjectileMax
  * `explodmax`: ExplodMax
  * `afterimagemax`: AfterImageMax
  * `zoomactive`: Zoom Active
  * `maxzoomout`: Default Max Zoom Out
  * `maxzoomin`: Default Max Zoom In
  * `zoomspeed`: Default Zoom Speed
  * `portchange`: Port Change
  * `default`: Default Values
  * `empty`: empty line (additional space between options)
  * `back`: Back to previous menu
  * `savereturn`: Save and Return
  * `return`: Return Without Saving

You can mix and move items into different submenus (including nested ones) without any limitations. Order in which menu items will show up on the screen depends on their order in screenpack DEF file. Submenus should be declared before parameters referring to items grouped inside those menus. For Main Menu, if there is only 1 valid option in submenu (*back* item doesn't count) then that option will be triggered, skipping the submenu display. Itemnames added via external modules also work with this system.

Refer to default system.def file distributed with engine for example how to use submenus in your screenpack.

## select.def parameters and options

Refer to default select.def file distributed with engine for details and guides regarding new character and stage parameters, as well as new modes options that can be set via select.def.
