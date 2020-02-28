
## Changes to existing sections

### [Combo]

#### Damage/percentage value

`teamX.text.text` can display following data:
* `%i`: combo count (already existed in mugen)
* `%d`: combo damage (integer value returning total combo damage up to this point)
* `%p`: combo damage percentage in relation to max life

Combo percentage value can be formatted using following new parameters:
* `format.decimal.places`: how many decimal places should the percentage damage be rounded to (0 means no decimal point will be shown at all)
* `format.decimal.separator`: what symbol should be used to separate decimal points of the value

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

### [Lifebar] *(all variants, including new ones for tag and larger teams)*

#### Lifebar changing colour depending on health

`pX.front.spr` / `pX.front.anim` can store additional value in the name e.g. pX.front90.spr, which is used to swap the current front spr / animation to this one, if player's life matches the percentage value. There can be multiple frontX spr/anim assignments (no hard limits).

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

### [Simul_3P Lifebar]

Lifebar layout for simul team mode consisting of 3 players, replacing [Simul Lifebar], if present.

### [Simul_4P Lifebar]

Lifebar layout for simul team mode consisting of 4 players, replacing [Simul Lifebar], if present.

### [Simul Powerbar]

Powerbar layout for simul team mode, replacing [Powerbar], if present.

### [Simul_3P Powerbar]

Powerbar layout for simul team mode consisting of 3 players, replacing [Simul Powerbar], if present.

### [Simul_4P Powerbar]

Powerbar layout for simul team mode consisting of 4 players, replacing [Simul Powerbar], if present.

### [Tag Face]

Face layout for tag team mode, replacing [Face], if present.

### [Tag Lifebar]

Lifebar layout for tag team mode, replacing [Lifebar], if present.

### [Tag_3P Lifebar]

Lifebar layout for tag team mode consisting of 3 players, replacing [Tag Lifebar], if present.

### [Tag_4P Lifebar]

Lifebar layout for tag team mode consisting of 4 players, replacing [Tag Lifebar], if present.

### [Tag Name]

Name layout for tag team mode, replacing [Name], if present.

### [Tag Powerbar]

Powerbar layout for tag team mode, replacing [Powerbar], if present.

### [Turns Powerbar]

Powerbar layout for turns team mode, replacing [Powerbar], if present.

### [Timer]

Controls timer element rendering (used by default in modes like Time Attack and Time Challenge). Supported parameters:

* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
  `text.text` element that adjusts the displayed string, accepts following variables:
   `%m` = minutes, `%s` = seconds, `%x` = milliseconds
