## <a name="misc_arcs">Story Mode / Arcade Paths</a>

### <a name="misc_arcs_overview">Overview</a>

By default mugen and ikemen go offers rather simplistic classic arcade mode. While this system allows one to recreate more traditional fighting game arcade mode paths like SF2's, Mugen's flexibility isn't really reflected in this - arcade mode restricts you to either only single opponent, simul/tag teams or turn-based teams and allows very limited customization via select.def character parameters and maxmatches settings.

Story Mode / Arcade Paths feature offers similar functionality but allows one to design arcade paths (for e.g. with rival matches, Simul battles mixed alongside Single, hidden bosses, branching paths etc.) and/or story arcs (e.g. cinematic stories where author decides who the player fights as and against) with great flexibility, thanks to intuitive DEF syntax, taking advantage of Lua and even CNS/ZSS.

### <a name="misc_arcs_terminology">Terminology</a>

Arc DEF file is a collection of entities called *scenes* (nodes) that store data hierarchically (tree data structure). The first scene of the *tree* is called the *root*. If this root scene is connected by another scene, the root is then a *parent* scene and the connected scene is a *child*. Last scenes on a tree (scene without children) are called *leafs*.

### <a name="misc_arcs_basics">Basics</a>

Once you understand the basic concept of tree data structure you will be able to create both simple and more complicated, branching storylines with different story routes, endings etc. Here is an example of a simple arc that replicates default mugen arcade *maxmatches* ordering priority matches. If you're not already familiar with how arcade mode works in mugen, refer to comments in select.def distributed with the engine.

```ini
[Root]
storyboard = chars/kfm/intro.def
goto = Scene 1

[Scene 1]
fight = true

trigger = lose() or drawgame()
goto = continue

trigger = win() and matchno() < 6
goto = Scene 1

trigger = true
goto = Scene 2

[Scene 2]
enemy.order = 2
fight = true

trigger = lose() or drawgame()
goto = continue

trigger = true
goto = Scene 3

[Scene 3]
enemy.order = 3
fight = true

trigger = lose() or drawgame()
goto = continue

trigger = true
storyboard = chars/kfm/ending.def
goto = end
```

Arc DEF file must contain a [Root] group. Following groups, enclosed in brackets, declare new scenes. Arc execution starts from the root scene and than follows logic programmed with scene parameters, until it reaches leaf scene. Each scene is read from up to bottom (unless interrupted). How you choose to divide up your scenes is up to you. Only root scene has defined name, other scenes can have whatever name you want.

The simple example above has only 4 scenes. In [Root] scene we trigger intro storyboard, in [Scene 0] we're fighting against 6 enemies with `order` character parameter = 1 (which is a default value, so there is no need to set it). In [Scene 2] and [Scene 3] group we're fighting against one opponent with `order` = 2 and 3 respectively. [Scene 3] group is also a leaf scene used to display character's ending and end the arc DEF execution.


### <a name="misc_arcs_parameters">Scene parameters</a>

- goto: link used to move from one scene to another (if paramvalue contains scene name, e.g. `goto = Scene 1`); display continue screen and repeat the current scene from beginning, without randomly selecting new character and stage (if `goto = continue`), or end the story arc execution (via `goto = end`)
- trigger: lua code that can call CNS/ZSS style triggers that return data from the last match or custom lua functions. The whole line of code has to return *true*, otherwise parameters that follows it will be ignored (until the next *trigger* parameter is found and returns *true*)
- action: executes lua code specified
- fight: set to `true` to start the match with either default p2 and stage info or data set via dedicated scene parameters
- storyboard: triggers storyboard using path set in paramvalue (e.g. `storyboard = chars/kfm/intro.def`)
- teammode: assigns p2 team mode to `single`, `simul`, `tag` or `turns` (default: `single` or whichever mode has been chosen in select screen)
- charX: assigns character to p1 team at the given slot (where *X* in parameter name refers to slot number) (e.g. `char1 = kfm` or `char1 = chars/kfm/kfm.def`, default: this parameter is not reset between scenes, so last character assigned at the given slot stays by default)
- enemy.order: next match opponents will be selected from pool of characters with matching `order`(select.def character parameter) value (e.g. `enemy.order = 2`, default: 1)
- enemy.teammode: assigns p2 team mode to `single`, `simul`, `tag` or `turns` (default: `single` or whichever mode has been chosen in select screen)
- enemy.char: adds character to p2 team (e.g. `enemy.char = kfm` or `enemy.char = chars/kfm/kfm.def`, default: `randomselect` from characters pool of the current `enemy.order`, declaring the parameter multiple times also increases p2 team size)
- music: forces particular music theme to be used in the next fight. Music volume, loopstart and loopend values can follow, separated by spaces (e.g. `music = sound/song.mp3, 100, 0, 0`)
- musicalt: similar to music, refer to select.def comment for more info.
- musiclife: similar to music, refer to select.def comment for more info.
- musicvictory: similar to music, refer to select.def comment for more info.
- ai: set the value between 1 and 8 to force AI Level regardless of difficulty and AI ramping settings (e.g. `ai = 8`, default: following AI ramping settings)
- vsscreen: set to `false` to to avoid displaying versus screen in the next match (default: `true`)
- winscreen: set to `false` to to avoid displaying victory screen in the next match (default: `true`)
- rounds: overwrites amount of rounds needed to defeat the next enemy
- time: assigns custom round time for the next match (value in seconds, default: RoundTime config.json setting)

### <a name="misc_arcs_triggers">Triggers</a>

This is an index of function-type triggers that can be used via `trigger` and `action` parameters. Unless otherwise specified, we will use P1 to represent the player who is evaluating the trigger, and P2 to represent his opponent (usually the closest opponent when in team mode). If trigger does not have additional comment it means that it works like CNS/ZSS trigger equivalent or is self explentaory. Triggers that in CNS return so called *boolean int* here returns *true* or *false* instead of 1 or 0. Many of these triggers are not really usefull post match. All triggers are case sensitive.

### <a name="misc_arcs_triggers_redirection">Redirection</a>

All redirections returns *true* if they were able to match existing player/helper, or *false* otherwise. Lua code that follows after redirection will be executed by matched player/helper (default: `player(1)`). Example: `trigger = win() or (player(2) and lose())`

- player(X)
- parent(X)
- root(X)
- helper(X)
- target(X)
- partner(X)
- enemy(X)
- enemynear(X)
- playerid(X)

### <a name="misc_arcs_triggers_vanilla">Vanilla triggers</a>

- ailevel()
- alive()
- anim()
- animelemno()
- animelemtime()
- animexist()
- animtime()
- authorname()
- backedge()
- backedgebodydist()
- backedgedist()
- bottomedge()
- cameraposX()
- cameraposY()
- camerazoom()
- canrecover()
- const("param_name"): works like CNS version, just need to enclose param_name in quotes (e.g. `const("data.life") > 1000`)
- ctrl()
- drawgame()
- facing()
- frontedge()
- frontedgebodydist()
- frontedgedist()
- fvar(var_num)
- gameheight()
- gametime()
- gamewidth()
- gethitvar("param_name"): works like CNS version, just need to enclose param_name in quotes (e.g. `gethitvar("attr") == const("AttrAerialHyperProjectile")`)
- hitcount()
- hitdefattr(): returns string starting with S, C or A, followed by all hitdef attributes separated by commas (e.g. `hitdefattr() == "C, SP"`, `hitdefattr():match(", HT")`)
- hitfall()
- hitover()
- hitpausetime()
- hitshakeover()
- hitvelX()
- hitvelY()
- id()
- inguarddist()
- ishelper()
- ishometeam()
- leftedge()
- life()
- lifemax()
- lose()
- loseko()
- losetime()
- matchno()
- matchover()
- movecontact()
- moveguarded()
- movehit()
- movetype()
- movereversed()
- name()
- numenemy()
- numexplod()
- numhelper()
- numpartner()
- numproj()
- numprojid()
- numtarget()
- p2bodydistX()
- p2bodydistY()
- p2distX()
- p2distY()
- palno()
- parentdistX()
- parentdistY()
- posX()
- posY()
- power()
- powermax()
- playeridexist()
- prevstateno()
- projcanceltime()
- projcontacttime()
- projguardedtime()
- projhittime()
- rightedge()
- rootdistX()
- rootdistY()
- roundno()
- roundsexisted()
- roundstate()
- screenheight()
- screenposX()
- screenposY()
- screenwidth()
- selfanimexist()
- stateno()
- statetype()
- stagevar("param_name"): works like CNS version, just need to enclose param_name in quotes (e.g. `stagevar("info.name") == "Kung Fu Temple"`)
- sysfvar(var_num)
- sysvar(var_num)
- teammode()
- teamside()
- tickspersecond()
- time()
- topedge()
- uniqhitcount()
- var(var_num)
- velX()
- velY()
- win()
- winko()
- wintime()
- winperfect()
- winnormal()
- winspecial()
- winhyper()
- wincheese()
- winthrow()
- winsuicide()
- winteammate()

### <a name="misc_arcs_triggers_extra">Ikemen GO extra triggers</a>

- animelemlength()
- animlength()
- attack()
- cheated()
- combocount()
- consecutivewins()
- damagecount()
- defence()
- dizzy()
- dizzypoints()
- dizzypointsmax()
- firstattack()
- gamemode()
- getplayerid()
- guardbreak()
- guardpoints()
- guardpointsmax()
- incustomstate()
- localscale()
- majorversion()
- map("map_name"): works like CNS version, just need to enclose param_name in quotes (e.g. `map("some_map_name") > 0`)
- memberno()
- movecountered()
- networkplayer()
- pausetime()
- physics()
- playerno()
- ratiolevel()
- receivedhits()
- receiveddamage()
- redlife()
- roundtype()
- scorecurrent()
- scoreround()
- scoretotal()
- selfstatenoexist()
- stagebackedge()
- stagefrontedge()
- standby()
- timeleft()
- timeround()
- timetotal()

### <a name="misc_arcs_triggers_debug">Lua/debug only triggers</a>

- animelemcount()
- animelemtimesum()
- animtimesum()
- animowner()
- gameend()
- gamespeed()
- localcoord()
- matchtime()
- paused()
- roundover()
- roundstart()
- selectno()
- spritegroup()
- spritenumber()
- stateowner()
- stateownerid()
- stateownername()
- tickcount()
- vsync()
- winnerteam()