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

Adds to one of the player's working maps.

>Required parameters:  
>value = *expr* (int)  
>*expr* is the value to assign to the map.  

## MapSet

Sets one of the player's working maps. This state controller can be used to change a number that has already been set via character's DEF file or to set a new map.

>Required parameters:  
>value = *expr* (int)  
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

If the player is a helper, adds to one of the parent's working maps. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>value = *expr* (int)  
>*expr* is the value to add to the map.  

## ParentMapSet

If the player is a helper, sets one of the parent's working maps. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>value = *expr* (int)  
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

If the player is a helper, adds to one of the root's working maps. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>value = *expr* (int)  
>*expr* is the value to add to the map.  

## RootMapSet

If the player is a helper, sets one of the root's working maps. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>value = *expr* (int)  
>*expr* is the value to assign to the map.  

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
>value = *add_count* (float)  
>add_count specifies the number of score points to add to the P1 current score counter.  

```ini
[State Test]
type = ScoreAdd
trigger1 = AnimElem = 21
value = 100
```

## TagIn

When you call TagIn it removes the Standby State assigned by TagOut sctrl and changes the current statedef to stateno.
>Required parameters:  
>stateno = *state* (int)  
>Determines the state number of the player.  
>  
>partnerstateno = *partner_state* (int)  
>Determines the state number of the player's partner.  

```ini
[State Test]
type = TagIn
trigger1 = AnimTime = 0
stateno = 0
partnerstateno = 0
redirectid = 2 ;optional
ignorehitpause = 0 ;optional
```

There are traces of TagIn and TagOut sctrls in mugen executable but they were never finished (crashes Mugen 1.1 when used).

## TagOut

When you call TagOut it put's the character in *Standby State level 1*. 

>Required parameters:  
>none  

```ini
[State Test]
type = TagOut 
trigger1 = AnimTime = 40
redirectid = 2 ;optional
ignorehitpause = 0 ;optional
```

Standby State Level 1:
* Disable visibility.
* CTRL always return 0.
* It disable collision check on the main char. (Helpers and projectile still work)
* The char could not be detected by EnemyNear.
* The enemies do not turn to face the char.

Standby State Level 2: (only usable by debug commands)
* It stops the animation system.
* It stops parsing CNS.

So although a character is *tagged out*, if the creator wants, it could still use CNS commands, like create a helper or launch a projectile off screen.

## TargetScoreAdd

Adds the specified amount of points to targets' current score counter.

>Required parameters:  
>value = *add_amt* (int)  
>add_amt is added toe ach target's current score counter.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  
