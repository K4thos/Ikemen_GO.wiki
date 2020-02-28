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

## DamageLocal

Returns the total amount of unblocked damage dealt by this character in the current round. Returned value is local to character that dealt it (including helpers).

>Format:  
>DamageLocal  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = DamageLocal > 500
```

## DamageMain

>Format:  
>DamageMain  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = DamageMain > 500
```

Returns the total amount of unblocked damage dealt by main character in the current round. Helpers increase value of the root (main) character.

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

## HelperCtrl

Returns 1 if helper has `keyctrl` flag set. Otherwise it returns 0.

>Format:  
>HelperCtrl  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !HelperCtrl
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
>int  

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
