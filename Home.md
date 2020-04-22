IKEMEN Go is a remake of the IKEMEN (open source fighting games engine that supports M.U.G.E.N resources) in Google’s Programming Language “Go”.

Features documentation
- [New state controllers](#new-state-controllers)
  * [DizzySet](#newSctrl_DizzySet)
  * [GuardBrakeSet](#guardbrakeset)
  * [GuardPowerAdd](#guardpoweradd)
  * [GuardPowerSet](#guardpowerset)
  * [LoadFile](#loadfile)
  * [MapAdd](#mapadd)
  * [MapSet](#mapset)
  * [MatchRestart](#matchrestart)
  * [ParentMapAdd](#parentmapadd)
  * [ParentMapSet](#parentmapset)
  * [PrintToConsole](#printtoconsole)
  * [RootMapAdd](#rootmapadd)
  * [RootMapSet](#rootmapset)
  * [RootVarAdd](#rootvaradd)
  * [RootVarSet](#rootvarset)
  * [RoundTimeAdd](#roundtimeadd)
  * [RoundTimeSet](#roundtimeset)
  * [SaveFile](#savefile)
  * [ScoreAdd](#scoreadd)
  * [StunPowerAdd](#stunpoweradd)
  * [StunPowerSet](#stunpowerset)
  * [TagIn](#tagin)
  * [TagOut](#tagout)
  * [TargetGuardPowerAdd](#targetguardpoweradd)
  * [TargetScoreAdd](#targetscoreadd)
  * [TargetStunPowerAdd](#targetstunpoweradd)
  * [TeamMapAdd](#teammapadd)
  * [TeamMapSet](#teammapset)
- [Changes to state controllers](#changes-to-state-controllers)
  * [All sctrls](#all-sctrls)
    + [RedirectID](#redirectid)
  * [AppendToClipboard, DisplayToClipboard](#appendtoclipboard-displaytoclipboard)
  * [AssertSpecial parameters](#assertspecial-parameters)
    + [RoundNotSkip](#roundnotskip)
  * [Helper parameters](#helper-parameters)
    + [ExtendsMap](#extendsmap)
  * [HitDef parameters](#hitdef-parameters)
    + [GuardPower](#guardpower)
    + [Score](#score)
    + [StunPower](#stunpower)
    + [TeamSide](#teamside)
  * [Projectile parameters](#projectile-parameters)
    + [Platform](#platform)
    + [PlatformWidth](#platformwidth)
    + [PlatformHeight](#platformheight)
    + [PlatformAngle](#platformangle)
    + [PlatformFence](#platformfence)
    + [ProjAngle](#projangle)
  * [SelfState parameters](#selfstate-parameters)
    + [ReadPlayerID](#readplayerid)
- [New triggers](#new-triggers)
  * [Cheated](#cheated)
  * [ComboCount](#combocount)
  * [ConsecutiveWins](#consecutivewins)
  * [CounterCount](#countercount)
  * [DamageCount](#damagecount)
  * [Dizzy](#dizzy)
  * [GuardBrake](#guardbrake)
  * [GuardPower](#guardpower)
  * [GuardPowerMax](#guardpowermax)
  * [FirstAttack](#firstattack)
  * [Float (math)](#float-math)
  * [GameMode](#gamemode)
  * [GetPlayerID](#getplayerid)
  * [MajorVersion](#majorversion)
  * [Map](#map)
  * [Max (math)](#max-math)
  * [MemberNo](#memberno)
  * [Min (math)](#min-math)
  * [NetworkPlayer](#networkplayer)
  * [P5Name, P6Name, P7Name, P8Name](#p5name-p6name-p7name-p8name)
  * [PauseTime](#pausetime)
  * [PlayerNo](#playerno)
  * [RatioLevel](#ratiolevel)
  * [ReceivedHits](#receivedhits)
  * [ReceivedDamage](#receiveddamage)
  * [Round (math)](#round-math)
  * [RoundType](#roundtype)
  * [ScoreCurrent](#scorecurrent)
  * [ScoreRound](#scoreround)
  * [ScoreTotal](#scoretotal)
  * [SelfStatenoExist](#selfstatenoexist)
  * [StageBackEdge](#stagebackedge)
  * [StageFrontEdge](#stagefrontedge)
  * [StunPower](#stunpower)
  * [StunPowerMax](#stunpowermax)
  * [Standby](#standby)
  * [TimeLeft](#timeleft)
  * [TimeRound](#timeround)
  * [TimeTotal](#timetotal)
- [Changes to triggers](#changes-to-triggers)
  * [AiLevelF](#ailevelf)
  * [Const(constants)](#constconstants)
  * [GetHitVar](#gethitvar)
    + [attr](#attr)
    + [guardpower](#guardpower)
    + [score](#score)
    + [stunpower](#stunpower)
  * [RoundState = -1](#roundstate-=-\-1)
  * [TeamMode = Tag](#teammode-=-tag)
  * [Win *(more win types support)*](#win-more-win-types-support)
- [Character features](#character-features)
  * [Character CNS](#character-cns)
    + [[Constants]](#constants)
    + [[Data]](#data)
      - [guardpower]()
      - [stunpower]()
  * [Character DEF](#character-def)
    + [[Files]](#files)
      - [stScore](#stscore)
      - [stTag](#sttag)
    + [[Info]](#info)
      - [LifebarName](#lifebarname)
      - [PortraitScale](#portraitscale)
    + [[Map]](#map)
- [Stage features](#stage-features)
  * [Background definition](#background-definition)
    + [AutoResizeParallax](#autoresizeparallax)
    + [ZoomScaleDelta](#zoomscaledelta)
    + [XBottomZoomDelta](#xbottomzoomdelta)
  * [[Info]](#info-1)
    + [AttachedChar](#attachedchar)
  * [[Music]](#music)
    + [bgmusic.alt](#bgmusicalt)
    + [bgmusic.life](#bgmusiclife)
    + [bgmusic.victory](#bgmusicvictory)
- [Lifebar features](#lifebar-features)
  * [Changes to existing sections](#changes-to-existing-sections)
    + [[Combo]](#combo)
      - [Damage and percentage value](#damage-and-percentage-value)
    + [[Face] *(all variants)*](#face-all-variants)
      - [KO overlay](#ko-overlay)
    + [[Lifebar] *(all variants)*](#lifebar-all-variants)
      - [Lifebar changing colors](#lifebar-changing-colors)
      - [Life value](#life-value)
    + [[Powerbar] *(all variants)*](#powerbar-all-variants)
      - [Powerbar changing colors](#powerbar-changing-colors)
      - [Power value](#power-value)
    + [[Round]](#round)
      - [Default sound for round start](#default-sound-for-round-start)
      - [Final round element](#final-round-element)
      - [Powerbar sound assignment for each player](#powerbar-sound-assignment-for-each-player)
      - [Win type events](#win-type-events)
    + [[Simul Face]](#simul-face)
      - [Up to 8 faces for simul mode](#up-to-8-faces-for-simul-mode)
    + [[Simul Name]](#simul-name)
      - [Up to 8 names for simul mode](#up-to-8-names-for-simul-mode)
  * [New lifebar DEF file sections](#new-lifebar-def-file-sections)
    + [[AILevel]](#ailevel)
    + [[Challenger]](#challenger)
    + [[Guardbar]](#guardbar)
    + [[Match]](#match)
    + [[Mode]](#mode)
    + [[Ratio]](#ratio)
    + [[Score]](#score)
    + [[Simul_3P Face]](#simul\_3p-face)
    + [[Simul_4P Face]](#simul\_4p-face)
    + [[Simul_3P Lifebar]](#simul\_3p-lifebar)
    + [[Simul_4P Lifebar]](#simul\_4p-lifebar)
    + [[Simul_3P Name]](#simul\_3p-name)
    + [[Simul_4P Name]](#simul\_4p-name)
    + [[Simul Powerbar]](#simul-powerbar)
    + [[Simul_3P Powerbar]](#simul\_3p-powerbar)
    + [[Simul_4P Powerbar]](#simul\_4p-powerbar)
    + [[Simul Guardbar]](#simul-guardbar)
    + [[Simul_3P Guardbar]](#simul\_3p-guardbar)
    + [[Simul_4P Guardbar]](#simul\_4p-guardbar)
    + [[Simul Stunbar]](#simul-stunbar)
    + [[Simul_3P Stunbar]](#simul\_3p-stunbar)
    + [[Simul_4P Stunbar]](#simul\_4p-stunbar)
    + [[Stunbar]](#stunbar)
    + [[Tag Face]](#tag-face)
    + [[Tag_3P Face]](#tag\_3p-face)
    + [[Tag_4P Face]](#tag\_4p-face)
    + [[Tag Lifebar]](#tag-lifebar)
    + [[Tag_3P Lifebar]](#tag\_3p-lifebar)
    + [[Tag_4P Lifebar]](#tag\_4p-lifebar)
    + [[Tag Name]](#tag-name)
    + [[Tag_3P Name]](#tag\_3p-name)
    + [[Tag_4P Name]](#tag\_4p-name)
    + [[Tag Powerbar]](#tag-powerbar)
    + [[Tag_3P Powerbar]](#tag\_3p-powerbar)
    + [[Tag_4P Powerbar]](#tag\_4p-powerbar)
    + [[Tag Guardbar]](#tag-guardbar)
    + [[Tag_3P Guardbar]](#tag\_3p-guardbar)
    + [[Tag_4P Guardbar]](#tag\_4p-guardbar)
    + [[Tag Stunbar]](#tag-stunbar)
    + [[Tag_3P Stunbar]](#tag\_3p-stunbar)
    + [[Tag_4P Stunbar]](#tag\_4p-stunbar)
    + [[Turns Powerbar]](#turns-powerbar)
    + [[Turns Guardbar]](#turns-guardbar)
    + [[Turns Stunbar]](#turns-stunbar)
    + [[Timer]](#timer)
- [Motif features](#motif-features)
  * [New parameters](#new-parameters)
  * [Disabling elements, adjusting order](#disabling-elements-adjusting-order)
  * [Grouping elements, submenus](#grouping-elements-submenus)
  * [select.def parameters and options](#selectdef-parameters-and-options)
- [Misc. Info](#misc-info)
  * [About ZoomDelta on stage](#about-zoomdelta-on-stage)
  * [About BGctrl SinY and SinX](#about-bgctrl-siny-and-sinx)
  * [About Explod XAngle and YAngle](#about-explod-xangle-and-yangle)
  * [Common files](#common-files)
  * [Dizzy mechanics](#dizzy-mechanics)
  * [Game Modes](#game-modes)
  * [Guard Break mechanics](#guard-break-mechanics)
  * [New buttons](#new-buttons)
  * [Negative states](#negative-states)
  * [Netplay](#netplay)
  * [Rank system](#rank-system)
  * [Ratio Team mode](#ratio-team-mode)
  * [Reasons for not handling BoundHigh fluctuation processing by ZoomOut](#reasons-for-not-handling-boundhigh-fluctuation-processing-by-zoomout)
  * [Tag Team mode](#tag-team-mode)
  * [Save files](#save-files)
  * [Scoring system](#scoring-system)
  * [ZSS file format](#zss-file-format)

# New state controllers

## <a name="newSctrl_DizzySet">DizzySet</a>

Sets the player's Dizzy flag. For the duration that this flag is set, combo hit counter does not reset and the combo count lifebar text will stay on screen. 

>Required parameters:  
>value = *dizzy_flag* (int)  
>Set to nonzero to add Dizzy flag, or 0 to remove it.  

## GuardBrakeSet

Sets the player's Guard Break flag.

>Required parameters:  
>value = *break_flag* (int)  
>Set to nonzero to add Guard Break flag, or 0 to remove it.  

## GuardPowerAdd

Adds the specified amount to the player's guard power.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's guard power.  

## GuardPowerSet

Sets the amount of guard power that the player has.

>Required parameters:  
>value = *pow_amt* (int)  
>*pow_amt* is the new value to set the player's guard power to.  

## LoadFile

Loads the specified data and overrides the data of the execution character. Note that all the data before reading will disappear.

>Required parameters:  
>savedata = *var_type*  
>Specify the data to be read by savedata from var, fvar, or map.  
>  
>path = *"string"*  
>Specify the path of the file to be read in path (relative to the character folder).  An error occurs if you make a mistake in the path.  

```ini
[State Test]
type = LoadFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## MapAdd

Adds value to player's map.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## MapSet

Sets value to player's map. This state controller can be used to change a number that has already been set via character's DEF file or to set a new map.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## MatchRestart

Reset the round and resume. By default has the same effect as F4 debug key. Optionally allows characters and stage reloading.

>Required parameters:  
>none  
>  
>Optional parameters:  
>pXdef = *"string"*  
>Path of the def file (relative to the character folder) to read when reloading player1 to 8 (replace X with player number)  
>  
>stagedef = *"string"*  
>Path of the stage def file (relative to the stage folder) to read when reloading.  
>  
>reload = *p1, p2, p3, p4, p5, p6, p7, p8* (int)  
>This parameter specifies whether to reload particular character. Defaults to 0 (round is reset without characters reloading)  

```ini
[State Test]
type = MatchRestart
trigger1 = time = 10
p1def = "kfm.def"
p2def = "kfm.def"
stagedef = "stage0.def"
reload = 1, 1
```

## ParentMapAdd

If the player is a helper, adds value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## ParentMapSet

If the player is a helper, sets value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## PrintToConsole

This controller is only useful for debugging. PrintToConsole prints a specified message to console (or terminal / command line, depending on operating system).

The syntax is the same as DisplayToClipboard:

>Required parameters:  
>text = *"format_string"*  
>*format_string* must be encased in double-quotes. It is a printf format string, so if you know about printf, you can skip this description. The format string contains any text you wish to display. You can also use \n to generate a line break, and \t to generate a tab character (tab width is equivalent to 4 characters). To display the value of an arithmetic expression, you can put a %d (for ints) or a %f (for floats) in the format string, then specify the expression in the params list. To display a % character, you must put %% in the format string.  
>  
>Only signed integer and floating-point format specifiers are accepted: %d, %i, %f, %F, %e, %E, %g, or %G. Format specifiers (e.g., %0.2f) are supported. Recognized escape sequences are \n, \t, \\, and \".  
>  
>Optional parameters:  
>params = *exp_1, exp_2, (...)*  
>Unlimited amount of numeric arguments can be specified in the format string. These should be listed under the params item, in order. The type of each parameter must match its format specifier. You cannot specify more or less parameters than are called for in the format string.  
>  
>If there is a type mismatch between the format specifier and the parameter actually provided, then the actual value of the parameter will be shown in an appropriate form for that type, using default formatting options.  

```ini
[State Test]
type = PrintToConsole
text = "The value of var(17) is %d, which is %f%% of 23.\n\t--Kiwi."
params = var(17):=1,var(17)/.230

; prints the following to console:
;The value of var(17) is 1, which is 4.347826% of 23.
;	--Kiwi.
```

## RootMapAdd

If the player is a helper, adds value to root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## RootMapSet

If the player is a helper, sets value root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## RootVarAdd

If the player is a helper, adds value to root's working variables. Either a float variable or an int variable can be added by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>value = *int_expr* (int)  
>*int_expr* is the value to add to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>value = *float_expr* (float)  
>*float_expr* is the value to add to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## RootVarSet

If the player is a helper, sets value root's working variables. Either a float variable or an int variable can be set by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>value = *int_expr* (int)  
>*int_expr* is the value to assign to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>value = *float_expr* (float)  
>*float_expr* is the value to assign to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## RoundTimeAdd

Add specified amount of ticks into round time.

>Required parameters:  
>value = *add_ticks* (int)  
>add_ticks specifies the number of ticks that should be added to round time.  

## RoundTimeSet

Set round time to specified amount of ticks.

>Required parameters:  
>value = *set_ticks* (int)  
>set_ticks specifies the number of ticks that should be set as a current round time.  

## SaveFile

Put specified data together and save it as binary. It uses gob, which is a serialized format for Go language, as the storage format. All characters specified by the character or helper who executed the function are stored at that time.

>Required parameters:  
>savedata = *var_type*  
>Specify the data saved by savedata as var, fvar, or map.  
>  
>path = *"string"*  
>Specify the save destination file path (execution character standard). Can use any extension (.gob is recommended)  

```ini
[State Test]
type = SaveFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## ScoreAdd

Adds the specified amount of points to P1 current score counter.

>Required parameters:  
>value = *expr* (float)  
>*expr* is the the number of score points to add to the P1 current score counter.  

```ini
[State Test]
type = ScoreAdd
trigger1 = AnimElem = 21
value = 100
```

## StunPowerAdd

Adds the specified amount to the player's stun power.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's stun power.  

## StunPowerSet

Sets the amount of stun power that the player has.

>Required parameters:  
>value = *pow_amt* (int)  
>*pow_amt* is the new value to set the player's stun power to.  

## TagIn

TODO: outdated description

## TagOut

TODO: outdated description

## TargetGuardPowerAdd

Adds the specified amount to all targets' guard power.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's guard power.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## TargetScoreAdd

Adds the specified amount of points to targets' current score counter.

>Required parameters:  
>value = *expr* (float)  
>*expr* is the the number of score points to add to the target's current score counter.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## TargetStunPowerAdd

Adds the specified amount to all targets' stun power.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's stun power.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## TeamMapAdd

Adds value to all team members maps.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## TeamMapSet
Sets value to all team members maps.

>Required parameters:  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

# Changes to state controllers

## All sctrls

### RedirectID

Can be used for all state controllers. An optional parameter that changes the executor of the statedef to a specified PlayerID character. It is possible to interfere with the target without taking the target. You can easily implement the behaviour of a so-called persistent target.

Example of a poison effect that reduces life, applied without touching the opponent:

```ini
[State -2, Poison]
type = LifeAdd
trigger1 = <Is the enemy posioned? trigger>
value = -1
kill = 0
RedirectID = <Enemy id here>
```

Example of increasing team leader's (P1 or P2) map, regardless of who is running it, if leader's map is < 10.

```ini
[State Test]
type = MapAdd
trigger1 = PlayerID(GetPlayerID(TeamSide)), Map(someMapName) < 10
value = 1
RedirectID = GetPlayerID(TeamSide)
```

The following SCTLs does not work for RedirectID because they are only active in the frame they are executed:

* PosFreeze
* Trans
* Part of AssertSpecial (ScreenBound, PlayerPush, AngleDraw)

## AppendToClipboard, DisplayToClipboard

Unlike Mugen, Ikemen GO can use unlimited amount of numeric arguments. Also ikemen supports format specifiers (e.g., %0.2f)

## AssertSpecial parameters

### RoundNotSkip

Parameter specified in the AssertSpecial flag. During execution, you can no longer skip the intro and victory pose by pressing a button.

## Helper parameters

### ExtendsMap

When set to 1, the parent map is inherited by Helper. Defaults to 0.

## HitDef parameters

### GuardPower

Specifies the amount of guard power to give P2 if this HitDef is guarded. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of Default.LifeToGuardPowerMul specified in data/common.const.

### Score

Specifies the score value added to P1 and P2 score count.

### StunPower

Specifies the amount of stun power to give P2 if this HitDef connects successfully. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of Default.LifeToStunPowerMul specified in data/common.const (0 by default).

### TeamSide

Makes the HitDef be treated as an attack from the TeamSide you specify (similar to the trigger of TeamSide).

## Projectile parameters

### Platform

TODO: ?

### PlatformWidth

TODO: ?

### PlatformHeight

TODO: ?

### PlatformAngle

TODO: ?

### PlatformFence

TODO: ?

### ProjAngle

Specifies the angle to rotate the Projectile animation.

## SelfState parameters

### ReadPlayerID

Change to the state of the character with the specified Player ID. If successful, it would take the character with the specified PlayerID to the selected state.

# New triggers

## Cheated

Returns 1 if character has been under one of the following debug key effects in the current round: instant K.O. (F1, ctrl+F1); life set to 1 (F2, ctrl+F2); maxed power bars (F3, ctrl+F3); time set to 0 (F5). Otherwise returns 0.

>Format:  
>Cheated  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !Cheated
```

## ComboCount

Returns the total number of hits done by the player's side in the currently ongoing combo. This value is valid as long as the opposite team combo count stays above 0, otherwise it returns 0 too. Returned value always matches current combo counter tracked by lifebar.

>Format:  
>ComboCount  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = ComboCount > 8
```

## ConsecutiveWins

Returns number of matches won consecutively by this team side. The counter increases for the winning team at the same time MatchOver trigger starts returning 1. Losing a round resets the counter to 0 and prevents increment for this match.

>Format:  
>ConsecutiveWins  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = ConsecutiveWins > 0
```

## CounterCount

Returns the total number of Counter Hits achieved by this character in the current round. A Counter Hit, as the name implies, is the act of countering or interrupting the startup frames of an opponent's attack with a player's own attack.

>Format:  
>CounterCount  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = CounterCount != 0
```

## DamageCount

Returns the total amount of unblocked damage dealt by this character in the current round.

>Format:  
>DamageCount  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = DamageCount > 500
```

## FirstAttack

Returns 1 if this character has landed the first attack (before any of the opponents or team partners) in the current round. Otherwise returns 0.

>Format:  
>FirstAttack  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = FirstAttack
```

## Float (math)

Converts argument evaluating to int type into float type.

>Format:  
>Float(exp)  
>  
>Arguments:  
>exp  
>Expression  
>  
>Return type:  
>float  

```ini
fvar(10) = Float(Life) / LifeMax
```

## GameMode

Returns the current game mode.

>Format:  
>GameMode [oper] "name"  
>  
>Arguments:  
>[oper]  
>=, != (other operators not valid)  
>  
>"name" (string)  
>Name to compare against. Must be in double quotes.  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = GameMode = "arcade"
```

Following game modes are detectable as of today: *arcade*, *versus*, *eamcoop*, *survival*, *survivalcoop*, *storymode*, *timeattack*, *training*, *watch*, *freebattle*, *timechallenge*, *scorechallenge*, *vs100kumite*, *bossrush*, *trials*, *randomtest*, *tournament*, *netplayversus*, *netplayteamcoop*, *netplaysurvivalcoop*, *demo* (and any other game mode added by external modules).

## GetPlayerID

Returns ID of the player with specified number. Returns 0 if the player doesn't exist.

>Format:  
>GetPlayerID(player_number)  
>  
>Arguments:  
>player_number  
>Expression evaluating to player number (int) (P1 team members use odd values starting from 1, P2 team members use even values)  
>  
>Return type:  
>int  

```ini
trigger1 = PlayerID(GetPlayerID(2)), MoveType=A
```

## GuardBrake

Returns 1 if character is under guard break effect (assigned by GuardBrakeSet sctrl).

>Format:  
>GuardBrake  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !GuardBrake
```

## GuardPower

Returns the amount of guard power the player has.

>Format:  
>GuardPower  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = GuardPower = 0
```

## GuardPowerMax

Returns the maximum amount of guard power the player can have. This is normally the same value as LifeMax (adjustable in character's CNS `[Data]` section).

>Format:  
>GuardPower  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = GuardPower < GuardPowerMax / 2
```

## MajorVersion

Returns 1 if mugenversion in the def file is 1.0 or higher.

>Format:  
>MajorVersion  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !MajorVersion
```

## Map

Use the name of the map you want to recognize in parentheses. For example, a character with the below map will return Map(age) as a value set in character DEF file or via various state controllers that can modify character's map. If nothing is set, 0 is returned.

>Format:  
>Map  
>  
>Arguments:  
>name  
>Name of the map  
>  
>Return type:  
>float  

```ini
trigger1 = Map(age) >= 18
```

## Max (math)

Takes two arguments, and returns the highest-valued number.

>Format:  
>Max(exp1,exp2)  
>  
>Arguments:  
>exp1  
>Expression 1  
>  
>exp2  
>Expression 2  
>  
>Return type:  
>float  

```ini
trigger1 = Max(var(3), 10)
```

## MemberNo

Returns character's team member position. Team leader is 1, partners recieve succesive numbers.

>Format:  
>MemberNo  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = MemberNo = 0
```

## Min (math)

Takes two arguments, and returns the lowest-valued number.

>Format:  
>Min(exp1,exp2)  
>  
>Arguments:  
>exp1  
>Expression 1  
>  
>exp2  
>Expression 2  
>  
>Return type:  
>float  

```ini
trigger1 = Min(var(3), 10)
```

## NetworkPlayer

Returns 1 if the player is host in online match, 2 if the player is client, otherwise it returns 0.

>Format:  
>NetworkPlayer  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = NetworkPlayer = 1
  ;triggers only when Player is host
```

## P5Name, P6Name, P7Name, P8Name

Same as P1Name-P4Name, except that these return the name of other team members, if present. If there is no such opponent, then it returns 0 no matter what name is specified. Similarly, P5Name != "name" will return 1 no matter what name is specified.

>Format:  
>PXName [oper] "name"  
>  
>Arguments:  
>[oper]  
>=, != (other operators not valid)  
>  
>"name" (string)  
>Name to compare against. Must be in double quotes.  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = P5Name = "Kumquat"
```

## PauseTime

Returns the time until the active Pause and/or SuperPause effect expires (whichever lasts longer). The non 0 value is returned only after movetime parameter of these sctrls expires (player can no longer move).

Normally states are not running during Pause and SuperPause, so this trigger will only work when used in a special statedef -4, which ignores these state controllers.

>Format:  
>PauseTime  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = PauseTime = 0
  ;triggers when the player's movement is not paused by Pause/SuperPause sctrls.
```

## PlayerNo

Returns character's player number. Player 1 side uses odd numbers (1, 3, 5 (...)), player 2 side even numbers.

>Format:  
>PlayerNo  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = PlayerNo < 3
```

## RatioLevel

Returns the character's ratio level: from 1 to 4, if the level is set, otherwise it returns 0.

>Format:  
>RatioLevel  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = RatioLevel > 0
```

## ReceivedHits

Returns the total number of hits done by the opposite team to this character, in the currently ongoing combo. This value is valid as long as the opposite team combo count stays above 0, otherwise it returns 0 too.

>Format:  
>ReceivedHits  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = ReceivedHits > 10
```

## ReceivedDamage

Returns the total damage dealt by the opposite team to this character, in the currently ongoing combo. This value is valid as long as the opposite team combo count stays above 0, otherwise it returns 0 too.

>Format:  
>ReceivedDamage  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = ReceivedDamage > (LifeMax / 10)
```

## Round (math)

Returns the rounded value of `val` to specified `precision` (number of digits after the decimal point). `precision` can also be negative or zero.

>Format:  
>Round(val,precision)  
>  
>Arguments:  
>val  
>Expression evaluating to the value to round.  
>  
>precision  
>Expression evaluating to the number of decimal digits to round to. If the precision is positive, the rounding will occur after the decimal point. If the precision is negative, the rounding will occur before the decimal point. If the absolute value of the precision is greater than or equal to the number of digits, the result of the rounding is equal to 0.  
>  
>Return type:  
>float  

```ini
trigger1 = Round(var(3), -2)
```

## RoundType

Returns 3 during final round (the match will be over regardless of which team win), 2 if the match will be over if the opposite team win, or 1 if the match will be over if it's won by this team. Otherwise it returns 0.

>Format:  
>RoundType  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = RoundType != 0
```

## ScoreCurrent

Returns the score points gained in this round by this character.

>Format:  
>ScoreCurrent  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = ScoreCurrent > 10000
```

## ScoreRound

Returns the score points gained in this round by all team members.

>Format:  
>ScoreRound  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = ScoreRound > 10000 + 10000 * NumPartner
```

## ScoreTotal

Returns the total score points value. Takes into account all team members, previous rounds and previous matches since the start of this game mode.

>Format:  
>ScoreTotal  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = ScoreTotal > 1000000
```

## SelfStatenoExist

Returns 1 if there is a statedef with the specified number. Otherwise it returns 0. Use the statedef number you want to recognize in parentheses.

>Format:  
>SelfStatenoExist(exprn)  
>  
>Arguments:  
>exprn  
>An expression evaluating to a state number (int).  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !SelfStatenoExist(200)
  ;Triggers if the player is missing state 200.
```

## StageBackEdge

Returns the distance to the stage edge behind you.

>Format:  
>StageBackEdge  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = StageBackEdge < 100
```

## StageFrontEdge

Returns the distance to the stage edge in front of you.

>Format:  
>StageFrontEdge  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = StageFrontEdge < 100
```

## Standby

Returns 1 if character is under standby effect (assigned by TagOut sctrl).

>Format:  
>Standby  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !Standby
```

## Dizzy

Returns 1 if character is under dizzy effect (assigned by DizzySet sctrl).

>Format:  
>Dizzy  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !Dizzy
```

## StunPower

Returns the amount of stun power the player has.

>Format:  
>StunPower  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = StunPower = 0
```

## StunPowerMax

Returns the maximum amount of stun power the player can have. This is normally the same value as LifeMax (adjustable in character's CNS `[Data]` section).

>Format:  
>StunPower  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = StunPower < StunPowerMax / 2
```

## TimeLeft

Returns the amount of clock ticks until time over. (-1 if time is disabled)

>Format:  
>TimeLeft  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TimeLeft > 600
```

## TimeRound

Returns the amount of clock ticks since the battle began. (0 if time is disabled)

>Format:  
>TimeRound  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TimeRound > 600
```

## TimeTotal

Returns the total number of clock ticks that have elapsed so far. Takes into account previous rounds and matches since the start of this game mode.

>Format:  
>TimeTotal  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TimeTotal > 5940
```

# Changes to triggers

## AiLevelF

In Ikemen GO the AI level can be a float value.

``AiLevel`` still returns an integer (For compatibility reasons)

``AiLevelF`` returns the full float32 number.

## Const(constants)

Returns the value of one of the player's constants. Additional float type constant variables can be set under character's CNS [Constants] section. The engine also comes with `data/common.const` file used to assign default constant variables for all characters.

Hint: New constant variables can be used to make your code easier to read by replacing confusing numbers (like helper ID, states etc.) with Const trigger.

```ini
trigger1 = Ishelper(Const(MyNamedHelper))
```

## GetHitVar

### attr

Returns numerical representation of the last HitDef `attr` assignment. (int)

Possible values:
* Standing Normal Attack = 65
* Crouching Normal Attack = 66
* Aerial Normal Attack = 68
* Standing Normal Throw = 129
* Crouching Normal Throw = 130
* Aerial Normal Throw = 132
* Standing Normal Projectile = 257
* Crouching Normal Projectile = 258
* Aerial Normal Projectile = 260
* Standing Superl Attack = 513
* Crouching Superl Attack = 514
* Aerial Superl Attack = 516
* Standing Superl Throw = 1025
* Crouching Superl Throw = 1026
* Aerial Superl Throw = 1028
* Standing Superl Projectile = 2049
* Crouching Superl Projectile = 2050
* Aerial Superl Projectile = 2052
* Standing Hyper Attack = 4097
* Crouching Hyper Attack = 4098
* Aerial Hyper Attack = 4100
* Standing Hyper Throw = 8193
* Crouching Hyper Throw = 8194
* Aerial Hyper Throw = 8196
* Standing Hyper Projectile = 16385
* Crouching Hyper Projectile = 16386
* Aerial Hyper Projectile = 16388

Hint: All of these values are present in `data/common.const` as constant varaiables that can be used with Const trigger.

### guardpower

Returns last HitDef `guardpower` value. (int)

### score

Returns last HitDef `score` value. (float)

### stunpower

Returns last HitDef `stunpower` value. (int)

## RoundState = -1

RoundState returns -1 during victory and continue screens.

## TeamMode = Tag

Now TeamMode can also return "Tag".

```ini
trigger1 = TeamMode = Tag
```

## Win *(more win types support)*

Win sctrl can be now suffixed also with "Normal", "Special", "Hyper", "Cheese", "Throw", "Suicide", or "Teammate" to return true only when the round has been won by a normal / special / hyper attack, while blocking, by normal throw, by committing suicide (e.g. F1/ctrl+F1), or by being defeated by your own team partner, respectively.

# Character features

## Character CNS

### [Constants]

Ikemen GO allows to set unlimited amount of new constant variables that are detectable by `Const` trigger. They can be declared in character's CNS (file referenced as `cns` in character's DEF file), under optional [Constants] section. Character's constant variables overwrite default constant variables assigned via `data/common.const` file. Constant variable names should not have spaces and brackets.

```ini
[Constants]
AnimCrouchToStand = 12
```

### [Data]

#### guardpower

Amount of Guard Power to start with (defaults to Life)

#### stunpower

Amount of Stun Power to start with (defaults to Life)

## Character DEF

### [Files]

#### stScore

Optional states file (CNS/ZSS) to override global score system (by default the parameter points to CommonScore path specified in config.json)

#### stTag

Optional states file (CNS/ZSS) to override global tag team mode system (by default the parameter points to CommonTag path specified in config.json)

### [Info]

#### LifebarName

Name of character to display on lifebar (DisplayName is used by default, if LifebarName is not specified)

#### PortraitScale

Specify the display magnification of the portrait to be written to Info (Localcoord-compliant display magnification is overwritten)

### [Map]

So-called associative array. A character string and an integer value can be linked and set for each character. In addition to being used as a variable, you can refer to the opponent, so you can set an attribute name and use it as a tag, or use it as a flag for a specific technique. Note that spaces cannot be used in map names.

As an example, a map can be set by adding the following description to the character def file.

```ini
[Map]
Ryu = 1
Streetfighter = 1
man = 1
birthyear = 1964
Japan = 1
Ansatsuken = 1
```

Set an integer value with = to the name of the key map (string). If you have this map, from top to bottom

* Is Ryu
* Is from Street fighter
* Is a man
* Was born in 1964
* Is from Japan
* Uses Ansatsuken
* It can be recognized from the other party that it is a character

The map can be recognized by a `Map` trigger and its value can be modified or set by `MapSet` and `MapAdd` state controllers.

# Stage features

## Background definition

### AutoResizeParallax

BG layer parameter. Specifies whether to automatically correct the parallax size by IKEMEN when zooming out. 1 if omitted.
By specifying ZoomDelta after setting this to 0, you can reproduce the same behavior as when parallax zoomed out with MUGEN 1.1.

### ZoomScaleDelta

BG layer parameter. ZoomDelta can be reverse-corrected. The main use is to reverse the correction of the image ratio when zooming out.
It is also possible to read two values, x and y, and omit each and apply reverse correction to only one of them.

### XBottomZoomDelta

BG layer parameter. Specifies the X scale reduction ratio of the bottom of the image when zooming out. 1 if omitted.
Does not work unless AutoResizeParallax is 1.
Measures against the phenomenon where the X scale on the bottom becomes abnormally small and freezes when it is severely zoomed out on a stage using 3D parallax.
Since this phenomenon is a correct operation in the specification, a new parameter has been added to enable countermeasures by description.

## [Info]

### AttachedChar

The character with the specified path appears as the character on the stage side.
TeamSide hits 3 and the attack hits both the 1P side and the 2P side.
The main use is to allow stages to realize functions that cannot be implemented with stage def file alone.

## [Music]

### bgmusic.alt

Like bgmusic but refers to track that should trigger after first round.  This feature can be expanded via select.def musicalt character and stage parameters.

Optional adjustments:
* `bgmtrigger.alt`: 0 = music triggers in any round other then the first one, 1 = music limited to final round
* `bgmloopstart.alt`
* `bgmloopend.alt`
* `bgmvalume.alt`

### bgmusic.life

Like bgmusic but refers to track that should trigger when the character's life reaches certain percentage value. This feature can be expanded via select.def musiclife character and stage parameters.

Optional adjustments:
* `bgmratio.life`: percentage of life that should trigger bgmusic.life track (30% by default)
* `bgmtrigger.life`: 0 = music triggers only when character is at risk of being eliminated (there won't be next round when he/she lose), 1 = music triggers in all rounds
* `bgmloopstart.life`
* `bgmloopend.life`
* `bgmvalume.life`

### bgmusic.victory

Like bgmusic but refers to track that should trigger right after the final round K.O. and continue throughout the victory screen. This feature can be expanded via select.def musicvictory character and stage parameters.

Optional adjustments:
* `bgmloopstart.victory`
* `bgmloopend.victory`
* `bgmvalume.victory`

# Lifebar features

## Changes to existing sections

### [Combo]

#### Damage and percentage value

`teamX.text.text` can display following data:
* `%i`: combo count (already existed in mugen)
* `%d`: combo damage (integer value returning total combo damage up to this point)
* `%p`: combo damage percentage in relation to max life

Combo percentage value can be formatted using following new parameters:
* `format.decimal.places`: how many decimal places should the percentage damage be rounded to (0 means no decimal point will be shown at all)
* `format.decimal.separator`: what symbol should be used to separate decimal points of the value

### [Face] *(all variants)*

#### KO overlay
`pX.ko`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

Works just like turns mode *pX.teammate.ko* (overlay rendered on top of defeated party member)

### [Lifebar] *(all variants)*

#### Lifebar changing colors

*front* element can store additional value in its name, using following format:

`front<life_percentage>`

spr / anim added like this replaces default *front* element, if life percentage is higher or equals the *<life_percentage>*. For example *pX.front90.spr* means that lifebar will use sprite/animation assigned by this element if player's health ratio is between 90-100%, otherwise default *pX.front* element is used. There can be multiple spr/anim assignments with extra value (no hard limits).

#### Life value

`pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
`pX.value.text` element that adjusts the displayed string, accepts following variables:
`%d` = life value, `%p` = percentage life value

### [Powerbar] *(all variants)*

#### Powerbar changing colors

*front* element can store additional value in its name, using following format:

`front<power_value>`

spr / anim added like this replaces default *front* element, if power value is higher or equals the *<power_value>*. For example *pX.front3000.spr* means that powerbar will use sprite/animation assigned by this element if player's power reaches level 3 (3000), otherwise default *pX.front* element is used. There can be multiple spr/anim assignments with extra value (no hard limits).

#### Power value

`pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
`pX.value.text` element that adjusts the displayed string, accepts following variables:
`%d` = power value, `%p` = percentage power value

### [Round]

#### Default sound for round start

In Mugen `round.default.snd` assignment didn't work at all. In Ikemen GO it will trigger once there are no more valid 'roundX.snd' sound assignments that match the current round number.

#### Final round element

If exists, `round.final.` assignment will trigger in the final round instead of 'roundX.' assignment.

####  Powerbar sound assignment for each player

`levelX.snd` parameter from [Powerbar] section now supports `pX.` prefix in order to optionally differentiate sounds among players (or to disable them for particular player) by assigning dummy sound entry).

####  Win type events

Following win type events are supported:
* `n`: win by normal attack
* `s`: win by special attack
* `h`: win by hyper attack
* `c`: win by cheese (defeated when blocking)
* `t`: win by time over
* `throw`: win by normal throw
* `suicide`: win by suicide
* `teammate`: being defeated by your own teammate
* `perfect`: perfect round

Use p1 or p2 prefix, depending on winning team, followed by win type event name, followed by usual parameters:
* `pos`
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
* `time`: how many ticks since KO until text/bg should be rendered
* `displaytime`: how long to render text/bg
* `snd`: sound to play
* `sndtime`: how many ticks since KO until snd should play

*Example assignments:*

```ini
p1.n.bg.offset = 160, 70
p1.perfect.text.text = Perfect!
```

### [Simul Face]

#### Up to 8 faces for simul mode

Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Face] section.

### [Simul Name]

#### Up to 8 names for simul mode

Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Name] section.

## New lifebar DEF file sections

### [AILevel]

Controls score counter element rendering (used by default in modes like Arcade, Versus, Score Challenge). Supported parameters:
* `pX.pos`
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `pX.text`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.text.text` element that adjusts the displayed string, accepts following variables:
  `%s` = AI level value (from 1 to 8), `%p`= AI level displayed as percentage of the max value

where `pX` is p1 and/or p2, depending on which side should have AI Level value rendered.

### [Challenger]

"Here Comes A New Challenger"

Controls what should happen when the current arcade match is interrupted by player 2 pressing start button. Supported parameters:
* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
* `time`: how many ticks since Challenger element is active until text/bg should be rendered
* `displaytime`: how long to render text/bg
* `snd`: sound to play
* `sndtime`: how many ticks since Challenger element is active until snd should play
* `over.pause` (ticks to wait before characters and background is paused)
* `over.time` (ticks to wait before round ends)

### [Guardbar]

Controls guard bar rendering (needs to be enabled in options to show up). Supported parameters: (refer to PowerBar comments for details)

* `pX.pos`: x, y coordinates
* `pX.bg0`, `pX.bg1`, `pX.bg2`, `pX.mid`, `pX.front`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *front* element can store additional value in its name, using following format: 
  `front<guardpower_percentage>`
spr / anim added like this replaces default *front* element, if guard power percentage is higher or equals the *<guardpower_percentage>*
* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.value.text` element that adjusts the displayed string, accepts following variables:
   `%d` = guard power value, `%p` = percantage guard power
* `pX.range.x`: range values

### [Match]

Controls match number element rendering (used by default in modes like Survival, VS 100 Kumite, Boss Rush). Supported parameters:
* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
`text.text` element that adjusts the displayed string, accepts following variables:
  `%s` = match number

### [Mode]

Allows to render lifebar element that should be unique for particular game mode. Supported parameters:
* `modeName.pos`: x, y coordinates
* `modeName.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `modeName.text`: followed by usual suffixes to control font, displayed string, and layout settings

where `modeName` is a game mode prefix - currently supported prefixes are listed below.

### [Ratio]

Controls ratio mode icons rendering (visible only when ratio team mode is selected). Supported parameters:

* `pX.pos`: x, y coordinates
* `pX.levelY`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

where: `pX` is p1 or p2 and `levelY` refers to ratio level (level1, level2, level3, level4)

### [Score]

Controls score counter element rendering (used by default in modes like Arcade, Versus, Score Challenge). Supported parameters:

* `pX.pos`: x, y coordinates
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `pX.text`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.text.text` element that adjusts the displayed string, accepts following variables:
  `%s` = score value

where `pX` is p1 and/or p2, depending on which side should have their score value rendered.

* `format.integer.pad`: integer left padding (leading zeros)
* `format.integer.separator`: what symbol should be used as thousands separator (none by default)
* `format.decimal.places`: to how many decimal places should the score be rounded to (0 means no decimal point will be shown at all, even if score is added with floating point)
* `format.decimal.separator`: what symbol should be used to separate decimal points of the value
### [Simul_3P Face]

Face layout for simul team mode consisting of 3 players, replacing [Simul Face], if present.

### [Simul_4P Face]

Face layout for simul team mode consisting of at least 4 players, replacing [Simul Face], if present.

### [Simul_3P Lifebar]

Lifebar layout for simul team mode consisting of 3 players, replacing [Simul Lifebar], if present.

### [Simul_4P Lifebar]

Lifebar layout for simul team mode consisting of at least 4 players, replacing [Simul Lifebar], if present.

### [Simul_3P Name]

Name layout for simul team mode consisting of 3 players, replacing [Simul Name], if present.

### [Simul_4P Name]

Name layout for simul team mode consisting of at least 4 players, replacing [Simul Name], if present.

### [Simul Powerbar]

Powerbar layout for simul team mode, replacing [Powerbar], if present.

### [Simul_3P Powerbar]

Powerbar layout for simul team mode consisting of 3 players, replacing [Simul Powerbar], if present.

### [Simul_4P Powerbar]

Powerbar layout for simul team mode consisting of at least 4 players, replacing [Simul Powerbar], if present.

### [Simul Guardbar]

Guardbar layout for simul team mode, replacing [Guardbar], if present.

### [Simul_3P Guardbar]

Guardbar layout for simul team mode consisting of 3 players, replacing [Simul Guardbar], if present.

### [Simul_4P Guardbar]

Guardbar layout for simul team mode consisting of at least 4 players, replacing [Simul Guardbar], if present.

### [Simul Stunbar]

Stunbar layout for simul team mode, replacing [Stunbar], if present.

### [Simul_3P Stunbar]

Stunbar layout for simul team mode consisting of 3 players, replacing [Simul Stunbar], if present.

### [Simul_4P Stunbar]

Stunbar layout for simul team mode consisting of at least 4 players, replacing [Simul Stunbar], if present.

### [Stunbar]

Controls stun bar rendering (needs to be enabled in options to show up). Supported parameters: (refer to PowerBar comments for details)

* `pX.pos`: x, y coordinates
* `pX.bg0`, `pX.bg1`, `pX.bg2`, `pX.mid`, `pX.front`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *front* element can store additional value in its name, using following format: 
  `front<stunpower_percentage>`
spr / anim added like this replaces default *front* element, if stun power percentage is higher or equals the *<stunpower_percentage>*
* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.value.text` element that adjusts the displayed string, accepts following variables:
   `%d` = stun power value, `%p` = percantage stun power
* `pX.range.x`: range values

### [Tag Face]

Face layout for tag team mode, replacing [Simul Face], if present.

### [Tag_3P Face]

Face layout for tag team mode consisting of 3 players, replacing [Simul Face], if present.

### [Tag_4P Face]

Face layout for tag team mode consisting of at least 4 players, replacing [Simul Face], if present.

### [Tag Lifebar]

Lifebar layout for tag team mode, replacing [Simul Lifebar], if present.

### [Tag_3P Lifebar]

Lifebar layout for tag team mode consisting of 3 players, replacing [Tag Lifebar], if present.

### [Tag_4P Lifebar]

Lifebar layout for tag team mode consisting of at least 4 players, replacing [Tag Lifebar], if present.

### [Tag Name]

Name layout for tag team mode, replacing [Simul Name], if present.

### [Tag_3P Name]

Name layout for tag team mode consisting of 3 players, replacing [Tag Name], if present.

### [Tag_4P Name]

Name layout for tag team mode consisting of at least 4 players, replacing [Tag Name], if present.

### [Tag Powerbar]

Powerbar layout for tag team mode, replacing [Powerbar], if present.

### [Tag_3P Powerbar]

Powerbar layout for tag team mode consisting of 3 players, replacing [Tag Powerbar], if present.

### [Tag_4P Powerbar]

Powerbar layout for tag team mode consisting of at least 4 players, replacing [Tag Powerbar], if present.

### [Tag Guardbar]

Guardbar layout for tag team mode, replacing [Guardbar], if present.

### [Tag_3P Guardbar]

Guardbar layout for tag team mode consisting of 3 players, replacing [Tag Guardbar], if present.

### [Tag_4P Guardbar]

Guardbar layout for tag team mode consisting of at least 4 players, replacing [Tag Guardbar], if present.

### [Tag Stunbar]

Stunbar layout for tag team mode, replacing [Stunbar], if present.

### [Tag_3P Stunbar]

Stunbar layout for tag team mode consisting of 3 players, replacing [Tag Stunbar], if present.

### [Tag_4P Stunbar]

Stunbar layout for tag team mode consisting of at least 4 players, replacing [Tag Stunbar], if present.

### [Turns Powerbar]

Powerbar layout for turns team mode, replacing [Powerbar], if present.

### [Turns Guardbar]

Guardbar layout for turns team mode, replacing [Guardbar], if present.

### [Turns Stunbar]

Stunbar layout for turns team mode, replacing [Stunbar], if present.

### [Timer]

Controls timer element rendering (used by default in modes like Time Attack and Time Challenge). Supported parameters:

* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
  `text.text` element that adjusts the displayed string, accepts following variables:
   `%m` = minutes, `%s` = seconds, `%x` = milliseconds

# Motif features

## New parameters

There are MANY new motif parameters, but these won't be documented until the engine stabilize feature-wise. Until then everything related to these parameter may change without notice.

## Disabling elements, adjusting order

All `itemname` elements that existed in mugen and are also enabled by default in ikemen, can be disabled by adding their respective parameter without value assignment in screenpack DEF file. Order in which menu items are displayed can be changed by adjusting itemname order in the screenpack.

All new game and team modes added by Ikemen GO use empty itemname by default (which means they won't be rendered at all, unless motif creator add their respective itemnames into screenpack DEF file).

## Grouping elements, submenus

Ikemen GO uses flexible submenu grouping system for main menu and option items (backward compatible with mugen screenpacks). General syntax looks as follows:
``` ini
menu.itemname.optional_submenus.item = "displayed text"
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
  * `guardgauge`: Guard Gauge
  * `stungauge`: Stun Gauge
  * `singlevsteamlife`: Single VS Team Life
  * `teamlifeadjustment`: Team Life Adjustment
  * `teampowershare`: Team Power Share
  * `simulloseko`: Simul Player KOed Lose
  * `tagloseko`: Tag Partner KOed Lose
  * `turnsrecoverybase`: Turns Recovery Base
  * `turnsrecoverybonus`: Turns Recovery Bonus
  * `minturns`: Min Turns Chars
  * `maxturns`: Max Turns Chars
  * `minsimul`: Min Simul Chars
  * `maxsimul`: Max Simul Chars
  * `mintag`: Min Tag Chars
  * `maxtag`: Max Tag Chars
  * `ratio1life, ratio2life, ratio3life, ratio4life`: Ratio life adjustment
  * `ratio1attack, ratio2attack, ratio3attack, ratio4attack`: Ratio damage adjustment
  * `debugkeys`: Debug Keys
  * `helpermax`: HelperMax
  * `projectilemax`: PlayerProjectileMax
  * `explodmax`: ExplodMax
  * `afterimagemax`: AfterImageMax
  * `preloadingsmall`: Small portraits preloading
  * `preloadingbig`: Select portraits preloading
  * `preloadingversus`: Versus portraits preloading
  * `preloadingstage`: Stage portraits preloading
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

# Misc. Info

## About ZoomDelta on stage

Two items of Zoomdelta are not read by MUGEN1.1, but here they are processed as Zoomdelta in the Y direction.
If omitted, the same value as 1 item is entered and the same processing as MUGEN1.1 is performed.

## About BGctrl SinY and SinX

MUGEN1.1 has a bug that BGctrl's SinY and SinX ignore the looptime of BGCtrlDef.
Therefore, in IKEMEN GO, the movement of SinY and SinX on the stage assuming MUGEN 1.1 may be strange.
This can be dealt with by combining the BGCtrlDef looptime and the SinY or SinX Value 2 items (cycle).

## About Explod XAngle and YAngle

In MUGEN1.1, if this is used, the viewing angle works slightly, so the image is arbitrarily distorted depending on the position,
but IKEMEN GO does not have this distortion because it is drawn in orthographic projection.
At the moment, we can't confirm the character that makes the effect strange by eliminating this distortion,
and I think that it is better to use this specification because I think it is easier for the producer to make it without distortion.

## Common files

Ikemen GO uses following common files, that works globally and are loaded from data directory:

* `common1.cns`: common states (already existed in mugen, but in Ikemen GO, thanks to the negative states appending feature, can have global code assign that will be used by all characters that reference this file)

* `common1.cns.zss`: the same functionality as common1.cns, but written in a ZSS language, unique to Ikemen GO (will be used by default if common1.cns is missing in data directory)

* `common.const`: common constant variable declaration (constant variables assigned via character's CNS file have priority over values assigned in this file)

* `common.snd`: common sounds (already existed in mugen, path is assigned via lifebar DEF file)

* `common.cmd`: common commands (path is adjustable via config.json)

* `common.air`: common animations using local sprites (path is adjustable via config.json)

* `fightfx.sff` and `fightfx.air`: common animations using common sprites (already existed in mugen)

* `rules.zss`, `score.zss`, `tag.zss`: global implementation of guard break, dizzy, score and tag systems

## Dizzy mechanics

Ikemen GO offers common solution for Stun Power and Dizzy mechanics, often found in commercial games.

When this feature is enabled in options, receiving damage will cause character's Stun Power to drain. Once the Stun Power reaches 0, character goes into Dizzy state (short stun period in which they are vulnerable).

Dizzy functionality can be adjusted via `data/rules.zss` file, where states related to these mechanics are coded.

Exact Stun Power drain value can be assigned directly in HitDef, via optional `stunpower` parameter. If omitted, it defaults to hit_damage (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToStunPowerMul` specified in `data/common.const` (0 in stock file since all auto damage to Stun Power calculations are done from within `data/rules.zss` file by default, taking more factors into account)

If character menages to avoid pressure (blocking and receiving damage) for a while the Stun Power will quickly recover.

Amount of Stun Power to start with can be set via `stunpower` parameter under character's cns [Data] section. If omitted, it defaults to Life parameter.

Stun Power can be optionally visualized by meter, via lifebar [StunBar] section. Being strucked increases the meter (full stun meter means that the character has no Stun Power left and is forced to Dizzy state)

## Game Modes

TODO: describe all the new game modes available by default with the engine.

## Guard Break mechanics

Ikemen GO offers common solution for Guard Power and Guard Break (Guard Crash) mechanics, often found in commercial games.

When this feature is enabled in options, blocking attacks will cause character's Guard Power to drain. Once the Guard Power reaches 0, character goes into Guard Break state (short stun period in which they are vulnerable).

Guard Break functionality can be adjusted via `data/rules.zss` file, where states related to these mechanics are coded.

Exact Guard Power drain value can be assigned directly in HitDef, via optional `guardpower` parameter. If omitted, it defaults to hit_damage (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToGuardPowerMul` specified in `data/common.const`.

If character menages to avoid pressure (blocking and receiving damage) for a while the Guard Power will slowly recover.

Amount of Guard Power to start with can be set via `guardpower` parameter under character's cns [Data] section. If omitted, it defaults to Life parameter.

Guard Power can be optionally visualized by meter, via lifebar [GuardBar] section. Blocking attacks decreases the meter (empty guard meter means that the character has no Guard Power left and is forced to Guard Break state)

## New buttons

Ikemen GO supports 2 more button assignments: `d` and `w`. By default they're declared in common.cmd file and are used by common tag  code (tag.zss) to switch tag team players.

## Negative states

In MUGEN each character has three special states, numbered -1, -2, and -3, constantly monitored without the character having to be in them. Once declared in one file they can't be assigned again in different file.

State -1 generally contains state controllers that determine state transition rules based on user input (commands). State -2 contains other state controllers that need to be checked every tick. State -3 contains state controllers which are checked every tick unless the player is temporarily using another player's state data (for instance, when the player is being thrown). If the character is a "helper" character, i.e., spawned by the Helper state controller, that character will not have the special states -3 and -2. The helper character will not have the special state -1 either, unless it has keyctrl parameter enabled.

Ikemen GO works similarly but doesn't restrict negative statedef assignment just to one file - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones (this allows for example to use common1.cns file for global code that affects all characters that reference this file). Ikemen GO also offers additional -4 statedef that works like -1, but is not halted by Pause/SuperPause and can be used by helpers without any limitations.

States in Ikemen GO are loaded in this order: `-4`, `-3`, `-2`, `-1`, `normal states`

## Netplay

TODO: write guide how to play online.

## Rank system

TODO: write documentation once rank implementation in score.zss and lifebar.go is finalized.

## Ratio Team mode

New team mode option that works exactly the same as Ratio Battle team mode in Capcom VS SNK 2:

>Ratio mode allows each team to select up to 3 characters and distribute 4 "ratio levels" amongst them, which affects character's life and damage (percentages adjustable in options). On Team selection screen, when Ratio mode is highlighted, you can hit Left or Right to switch between all the possible ratio configurations. Life regeneration between rounds uses values set for Turns and Survival modes (adjustable in options).  
>  
>Default values:  
>Ratio 1: Health: -20% Damage: -18%  
>Ratio 2: Health:  +0% Damage:  +0%  
>Ratio 3: Health: +17% Damage: +17%  
>Ratio 4: Health: +40% Damage: +30%  
>  
>Like in CVS2, arcade ratio mode works differently then standard arcade, supporting uneven team counts between fights. Refer to select.def distributed with the engine for more info.  

*TeamMode* trigger recognizes this mode as "Turns". *RatioLevel* trigger can be used to return the character's ratio level (from 1 to 4, if the ratio level is set, otherwise it returns 0).

To enable Ratio Mode option add following line to screenpack DEF file, under [Select Info]:
`teammenu.itemname.ratio = Ratio` or other name that you want to display in team selection screen

You will also need to assign icon elements for all possible ratio combinations to be displayed in the team selection screen (refer to default system.def file distributed with the engine for a reference)

If you want to display ratio level during match you will have to update the lifebar (as explained in lifebar [Ratio] section documentation)

## Reasons for not handling BoundHigh fluctuation processing by ZoomOut

In MUGEN 1.1, BoundRight and BoundLeft fluctuate depending on the value of ZoomOut, so IkemenGO also has a corresponding process.

Similarly, the BoundHigh also changes depending on the ZoomOut value. However, in the case of the BoundHigh, the correction process is not performed because the value to be corrected is not constant depending on the stage. The reason why this value to be corrected is not constant is because the ZoomDelta of the background layer that determines the BoundHigh of the stage differs depending on the stage.

In BoundRight and BoundLeft, there is almost always a background layer with a reference ZoomDelta of 1,
so the value that shifts due to the ZoomOut is constant regardless of the stage. On the other hand, BoundHigh has a ZoomDelta of the layer corresponding to the upper limit of the background that determines it 0.2 if it does not scroll so much, or 1 in the case of a single picture stage.

In this case, the correction value is smaller in the stage where the ZoomDelta is 0.2 than in the stage where the ZoomDelta is 1. And just read def to determine which layer determines the BoundHigh (ZoomDelta is not necessarily the smallest layer). Therefore, the BoundHigh gap cannot be corrected automatically.
This is not a problem in MUGEN 1.1 because there is a bug that will not reach the stage display limit unless zoomed out maximum. And since BoundHigh may be set according to this, the value to be corrected by the stage is not constant.

There are also a number of producers who ignore the 1.1 zoom-out bug and set BoundHigh.
In this case, no correction is performed as intended by the author.

## Tag Team mode

New team mode option meant to be used with CNS/ZSS code that implements Tag system. By default the engine is distributed with tag.zss file, which contains global tag code that works for all characters without patching. Individual states from this file can be overridden by adding them to character's CNS. It's also possible to completely replace the default system with local one by assigning stTag parameter.

*TeamMode* trigger recognizes this team mode as "Tag". Unlike Simul mode, AI of the characters controlled by the player side is disabled.

To enable Tag Mode option add following line to screenpack DEF file, under [Select Info]:
`teammenu.itemname.tag = Tag` ;or other name that you want to display in team selection screen

## Save files

Configuration, game stats and replays are stored in save directory.

## Scoring system

Ikemen GO has in-engine support for scores that is flexible enough to allow creating both Capcom vs SNK 2 style GP System (float values, same move affecting both attacker's and opponent's score) as well as traditional Street Fighter style scores. Values can be assigned directly in HitDef sctrl, scores are remembered between matches, lifebar def file has now [Score] section, where you can adjust how it will be rendered in-game.

By default the engine is also distributed with score.zss file, which contains global code that works for all characters without patching, implementing default score rewards (HitDef score assignment prevents default score reward for damage dealt, character may also ignore this file or use custom default score system instead by assigning stScore parameter).

The default score reward system is easy to edit (score.zss has self-explanatory code, thanks to the extensive use of dedicated triggers and named maps), follows score rewards known from classic Capcom fighting games (designed after Street Fighter Alpha 3, tracks everything that game gave score rewards for, using roughly the same values), and is tied to damage in order to give comparable results to all mugen characters.

## ZSS file format

ZSS (Zantei State Script), added in IKEMEN GO, is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the syntax is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be useful for the people who:
* Feel that the CNS format is redundant.
* Want to compress or reuse code.
* Don't like to describe complicated processes many times.
* Have programming experience.

For a reference check out default score.zss, tag.zss (containing beginners friendly code), and common1.cns.zss distributed with the engine, located in data directory.

Full ZSS documentation is available here: https://github.com/Windblade-GR01/Ikemen_GO/wiki/ZSS
