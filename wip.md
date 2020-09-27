## <a name="misc_arcs">Story Mode Arcs / Arcade Paths</a>

### <a name="misc_arcs_overview">Overview</a>

By default mugen and ikemen go offers rather simplistic classic arcade mode. While this system allows one to recreate more traditional fighting game arcade mode paths like SF2's, Mugen's flexibility isn't really reflected in this - arcade mode restricts you to either only single opponent, simul/tag teams or turn-based teams and allows very limited customization via select.def character parameters and maxmatches settings.

This feature offers similar functionality but with much greater flexibility, thanks to premade Lua functions and access to CNS/ZSS style trigger functions. This section explains how to implement:
- custom Arcade Paths (for e.g. with rival matches, Simul battles mixed alongside Single, hidden bosses, branching paths etc.)
- Story Mode Arcs (selectable from main menu as part of Story Mode, e.g. cinematic stories where author decides exactly who the player fights as in each match, against who, with multiple storyboards displayed along the way) 

Examples below discuss designing custom arcade paths, but the only practical difference between arcade paths and story mode arcs is the fact that the latter doesn't use select screen (so there is no default p1 character, team mode, team size and swapping character after continue - which means you need to assign `LaunchFight` arguments for p1 side, just like you do for p2, without relying on default values).

In-game functionality wise, this feature makes front ends like [Mugen Story Mode](https://mugen.fandom.com/wiki/Mugen_Story_Mode) obsolete.

### <a name="misc_arcs_basics">Basics</a>

Custom arcade paths can be assigned via character's DEF file [Arcade] section and/or as select.def character's parameter, using this format:
```ini
arcadepath = path_to_lua_file
ratiopath = path_to_lua_file
```
Path to lua file is relative to the folder of character. `ratiopath` parameter is assigned if p2 team mode has been set to *ratio* (select.def *arcade.ratiomatches* settings, if not set), for other p2 team modes `arcadepath` parameter is used instead (or select.def *arcade.maxmatches* / *team.maxmatches* settings, if parameter is not set).

Story mode arcs can be assigned via select.def, under *[StoryMode]* section. Refer to select.def distributed with engine for more information.

Let's start with a simple arcade path that replicates default mugen arcade *maxmatches* ordering priority system. If you're not already familiar with how arcade mode works in mugen, refer to comments in select.def distributed with the engine.

```lua
LaunchStoryboard('chars/kfm/intro.def')
for i = 1, 6 do
	if not LaunchFight{} then return end
end
if not LaunchFight{order = 2} then return end
if not LaunchFight{order = 3} then return end
LaunchStoryboard('chars/kfm/ending.def')
```

The example above works as follows. First we're starting intro storyboard via premade function called `LaunchStoryboard`, than we're fighting against 6 enemies with default settings (random selection from  characters pool with order 1, random stage and so forth), followed by matches against opponents with order = 2 and order = 3. The custom arcade path is concluded with ending storyboard.

Let's say we want the final fight to be against secret boss, but only if player has not lose any round along the way (match against order = 3 character otherwise). In such case the code can look for example like this:
```lua
if consecutivewins() == 7 then
	if not LaunchFight{p2char = {"SuaveDude"}} then return end
else
	if not LaunchFight{order = 3} then return end
end
```

For more complicated conditions that can't be easily read post-match (like amount of perfect rounds etc.), you may need to either save this data during game to character variables/maps (so that it can be later read via `var` / `fvar` / `map` triggers) or run actual lua code during fight to dynamically store everything you need (see `lua` argument of LaunchFight function below).

Above example implementation, while functional, still needs few more additions to make it work reliably in all situations.
1. Let's say SuaveDude has the same order number as the rest of characters (which makes him valid for random selection like any other character with this order). Usually we don't want rival character to be a possible random opponent. This can be solved by using LaunchFight function `exclude = {list of characters to exclude}` argument.
2. Another problem is a situation when character can be changed on continue (at the same time swapping current Lua arcade path with another one). Additional `matchno()` trigger precautions are needed to ensure that we won't display the intro storyboard or fights that we've cleared already, when the new Lua file associated with particular character is read from the beginning.
3. `return` can be used at any point of the script execution, which ends the current script run. In order to mark that there are no more matches left (so that the mode should be considered "cleared") add `setMatchNo(-1)` call before returning (usually at the end of your script, since that's the natural place where basic path without branching is concluded). Only doing so will trigger end credits display as well as hiscores appending.

As a reference here is an example of code that recreates Street Fighter Alpha 3 arcade path, where Karin fights against random enemies (that are not bosses or her rivals), 2 rival matches in fifth and ninth fight, forced simul match against 2 characters at the same time, and final battle against defined boss. It will work correctly regardless of what team mode we've selected for p1 and p2 at the start and we can continue arcade progress even if the previous character has been switched to Karin at the middle of arcade run. Rival stages are not assigned in this example since we're assuming that they are already associated with particular characters via select.def parameters.
```lua
if matchno() == 1 and not continue() then
	LaunchStoryboard('chars/Karin/intro.def')
end

for i = matchno(), 4 do
    if not LaunchFight{exclude = {"Blanka", "Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 5 then
	if not LaunchFight{p2char = {"Blanka"}} then return end
end

for i = matchno(), 8 do
    if not LaunchFight{exclude = {"Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 9 then
	local ok = LaunchFight{
		p2char = {"Sakura"},
		exclude = {"Juni", "Juli", "Final Bison"}, --since we're not forcing single mode
	}
	if not ok then return end
end

if matchno() == 10 then
	local ok = LaunchFight{
		p2char = {"Juni", "Juli"}
		p2numchars = 2, --prevents appending additional chars in case of larger default team size
		p2teammode = "simul",
	}
	if not ok then return end
end

local ok = LaunchFight{
	p2char = {"Final Bison"},
	p2teammode = "single",
}
if not ok then return end

LaunchStoryboard('chars/Karin/ending.def')

setMatchNo(-1)
```

While this may seem overwhelming at first, keep in mind that usually your code can be reused among different characters with very little changes. For example adopting above Karin arcade path to [every other SFA3 character](https://streetfighter.fandom.com/wiki/List_of_rival_battles#Street_Fighter_Alpha_3) is a matter of changing rival names and in some cases removing or swapping Juni/Juli fight with Balrog (so it's not much work at all)

Once you familiarize yourself with pre-made lua functions, as well as basic Lua syntax (at least read how to declare [variables](https://www.tutorialspoint.com/lua/lua_variables.htm), use [if statements](https://www.tutorialspoint.com/lua/if_statement_in_lua.htm), [loops](https://www.tutorialspoint.com/lua/lua_loops.htm), [arrays](https://www.tutorialspoint.com/lua/lua_arrays.htm), [tables](https://www.tutorialspoint.com/lua/lua_tables.htm) and [functions](https://www.tutorialspoint.com/lua/lua_functions.htm)) you should be able to create both simple and more complicated, branching storylines with different story routes, secret bosses, multiple endings etc.

### <a name="misc_arcs_execute">Execute Functions</a>

#### <a name="misc_arcs_execute_launchstoryboard">LaunchStoryboard</a>

>Format:  
>LaunchStoryboard(path)  
>  
>Return:  
>*bool*  
>Returns *false* if storyboard doesn't exist, otherwise *true*  
>  
>Required arguments:  
>path of the storyboard to execute  

```ini
LaunchStoryboard('chars/kfm/intro.def')
```

#### <a name="misc_arcs_execute_launchfight">LaunchFight</a>

>Format:  
>LaunchFight{args}  
>  
>Required arguments:  
>none  
>  
>Return:  
>*bool*  
>Returns *false* if further lua script execution should be stopped (based on function parameter and match result), otherwise *true*  
>  
>Optional arguments:  
>continue = *bool* (true or false)  
>Decides if character is allowed to continue and rematch lost or draw fight (default: true). If *false* the continue screen won't show up but the lua script execution continues (this can be useful for example for branching storyline on defeat)  
>  
>quickcontinue = *bool* (true or false)  
>Decides if player is allowed to select new character after continue screen. If *false* the rematch is done with the same character (default: value heritage from options)  
>  
>order = *num* (int)  
>Random selection limited to characters with this order (default: 1)  
>  
>orderskip = *bool* (true or false)  
>Decides if match should be skipped if there is at least 1 character of particular order, but not enough to form unique team. If *false* remaining team members will be chosen randomly from the available pool of characters with this order (default: true)  
>  
>p1char = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to assign to p1 team side (default: previously assigned chars). To overwrite a single slot you can also use *p1char[slotNum]* syntax.    
>  
>p1numchars = "*num*" (int)  
>Forces particular team size (default: team size chosen during select screen in arcade, or *1* in story mode, but not less than p1char count).  
>  
>p1numratio = "*num*" (int)  
>Forces particular ratio setting (1-4) if turns team mode is selected (default: same as the ratio chosen during select screen in arcade, if selected, 0 otherwise).  
>  
>p1teammode = "*mode*" (string)  
>Assigns p1 team mode to `single`, `simul`, `tag` or `turns` (default: team mode chosen during select screen in arcade, or *single* in story mode).  
>  
>p1rounds = *num* (int)  
>Number of rounds p1 has to lose to be considered defeated (default: value heritage from options).  
>  
>p2char = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to assign to p2 team side (default: random characters with the particular order, up to the team size chosen in the select screen in arcade or at least 1 in story mode)    
>  
>p2numchars = "*num*" (int)  
>Forces particular team size (default: team size chosen during select screen in arcade, or *1* in story mode, but not less than p2char count).  
>  
>p2numratio = "*num*" (int)  
>Forces particular ratio setting (1-4) if turns team mode is selected (default: follows *arcade.ratiomatches* select.def settings in arcade, if selected, 0 otherwise).  
>  
>p2teammode = "*mode*" (string)  
>Assigns p2 team mode to `single`, `simul`, `tag` or `turns` (default: team mode chosen during select screen in arcade, or *single* in story mode).  
>  
>p2rounds = *num* (int)  
>Number of rounds p2 has to lose to be considered defeated (default: assigned as character parameter or value heritage from options).  
>  
>exclude = {*list*} (table)  
>List of characters (names/paths enclosed in quotation, separated by commas) to exclude from random selection (affects only this match, characters are still available during next function call). Characters that we've already fight against in the current aracde run with this character are automatically excluded (default: empty list)  
>  
>music = "*path*" (string)  
>Path to the music theme to be used in this match (default: music assigned as select.def parameter or default stage music)  
>  
>stage = "*path*" (string)  
>Path to the stage to be used in this match (default: stage assigned as select.def parameter or randomized)  
>  
>ai = *ailevel* (int)  
>Set the value between 1 and 8 to force AI Level regardless of difficulty and AI ramping settings (default: following AI ramping settings in arcade or value heritage from options)  
>  
>roundtime = *num* (int)  
>Overwrites round time (in seconds) for this match (default: value heritage from options, adjusted by tag team size)  
>  
>lua = "*code*" (string)  
>Lua code that will be executed each frame during match (e.g. call your custom function to store extra match data gathered via trigger functions)  

```ini
LaunchFight{
	p2char = {"Juni", "Juli"},
	p2numchars = 2,
	p2teammode = "simul",
	p2rounds = 1,
	roundtime = 60,
	stage = "stages/dolls.def",
}
```

### <a name="misc_arcs_trigger">Trigger Functions</a>

This section contains list of function-type triggers that return match data and can be used directly in lua code. Triggers without additional comment either work like CNS/ZSS trigger equivalents or are self explentaory. Triggers that in CNS return so called *boolean int* here returns *true* or *false* instead of 1 or 0. All triggers are case sensitive. Triggers work from within Lua both in-match and after match.

#### <a name="misc_arcs_trigger_redirection">Trigger Redirection</a>

Redirection returns *true* if it succesfully finds *n-th* player, or *false* otherwise. Lua code that follows after redirection will be executed via matched player/helper. If no redirection has been used, triggers are executed via Player 1.

- `player(n)`
- `parent(n)`
- `root(n)`
- `helper(n)`
- `target(n)`
- `partner(n)`
- `enemy(n)`
- `enemynear(n)`
- `playerid(n)`

#### <a name="misc_arcs_triggers_cns">Trigger with CNS equivalents</a>

- `ailevel()`
- `alive()`
- `anim()`
- `animelemlength()`
- `animelemno(time_offset)`
- `animelemtime(element)`
- `animexist(animNo)`
- `animlength()`
- `animtime()`
- `attack()`
- `authorname()`
- `backedge()`
- `backedgebodydist()`
- `backedgedist()`
- `bottomedge()`
- `cameraposX()`
- `cameraposY()`
- `camerazoom()`
- `canrecover()`
- `cheated()`
- `combocount()`
- `command("command_name")`
- `consecutivewins()`
- `const("param_name")`
- `const240p(value)`
- `const480p(value)`
- `const720p(value)`
- `ctrl()`
- `defence()`
- `dizzy()`
- `dizzypoints()`
- `dizzypointsmax()`
- `drawgame()`
- `facing()`
- `firstattack()`
- `frontedge()`
- `frontedgebodydist()`
- `frontedgedist()`
- `fvar(var_no)`
- `gameheight()`
- `gamemode()`
- `gametime()`
- `gamewidth()`
- `gethitvar("param_name")`
- `getplayerid(player_no)`
- `guardbreak()`
- `guardpoints()`
- `guardpointsmax()`
- `hitcount()`
- `hitdefattr()`: returns string starting with S, C or A, followed by hitdef attributes separated by commas e.g. *hitdefattr() == "S, HT"*
- `hitfall()`
- `hitover()`
- `hitpausetime()`
- `hitshakeover()`
- `hitvelX()`
- `hitvelY()`
- `id()`
- `incustomstate()`
- `inguarddist()`
- `ishelper(optional_id)`
- `ishometeam()`
- `ishost()`
- `leftedge()`
- `life()`
- `lifemax()`
- `localscale()`
- `lose()`
- `loseko()`
- `losetime()`
- `majorversion()`
- `map("map_name")`
- `matchno()`
- `matchover()`
- `memberno()`
- `movecontact()`
- `movecountered()`
- `moveguarded()`
- `movehit()`
- `movereversed()`
- `movetype()`
- `name()`
- `numenemy()`
- `numexplod(optional_id)`
- `numhelper(optional_id)`
- `numpartner()`
- `numproj()`
- `numprojid(id)`
- `numtarget(id)`
- `p1name()`
- `p2name()`
- `p3name()`
- `p4name()`
- `p5name()`
- `p6name()`
- `p7name()`
- `p8name()`
- `p2bodydistX()`
- `p2bodydistY()`
- `p2distX()`
- `p2distY()`
- `p2life()`
- `p2movetype()`
- `p2stateno()`
- `p2statetype()`
- `palno()`
- `parentdistX()`
- `parentdistY()`
- `pausetime()`
- `physics()`
- `playeridexist(id)`
- `playerno()`
- `posX()`
- `posY()`
- `power()`
- `powermax()`
- `prevstateno()`
- `projcanceltime(id)`
- `projcontacttime(id)`
- `projguardedtime(id)`
- `projhittime(id)`
- `ratiolevel()`
- `receiveddamage()`
- `receivedhits()`
- `redlife()`
- `rightedge()`
- `rootdistX()`
- `rootdistY()`
- `roundno()`
- `roundsexisted()`
- `roundstate()`
- `roundtype()`
- `scorecurrent()`
- `scoreround()`
- `scoretotal()`
- `screenheight()`
- `screenposX()`
- `screenposY()`
- `screenwidth()`
- `selfanimexist(anim_no)`
- `selfstatenoexist(state_no)`
- `stagebackedge()`
- `stagefrontedge()`
- `stagevar("param_name")`
- `standby()`
- `stateno()`
- `statetype()`
- `sysfvar(var_no)`
- `sysvar(var_no)`
- `teammode()`
- `teamside()`
- `teamsize()`
- `tickspersecond()`
- `time()`
- `timeleft()`
- `timemod(value)`
- `timeround()`
- `timetotal()`
- `topedge()`
- `uniqhitcount()`
- `var(var_no)`
- `velX()`
- `velY()`
- `win()`
- `winhyper()`
- `winko()`
- `winperfect()`
- `winspecial()`
- `wintime()`

#### <a name="misc_arcs_trigger_debug">Lua/debug only triggers</a>

- `animelemcount()`
- `animelemtimesum()`
- `animtimesum()`
- `animowner()`
- `continue()`
- `gameend()`
- `gamespeed()`
- `localcoord()`
- `matchtime()`
- `network()`
- `paused()`
- `roundover()`
- `roundstart()`
- `selectno()`
- `spritegroup()`
- `spritenumber()`
- `stateowner()`
- `stateownerid()`
- `stateownername()`
- `tickcount()`
- `vsync()`
- `winnerteam()`