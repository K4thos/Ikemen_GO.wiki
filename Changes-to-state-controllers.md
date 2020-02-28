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

### Score

```ini
score = p1score, p2score (float, float)
```

This optional HitDef parameter determines the score value added to p1 and p2 score count.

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
