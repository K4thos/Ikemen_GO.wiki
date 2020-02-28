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

* `common.snd`: common sounds (already existed in mugen, path is assigned via lifebar DEF file)

* `common.cmd`: common commands (path is adjustable via config.json)

* `common.air`: common animations using local sprites (path is adjustable via config.json)

* `fightfx.sff` and `fightfx.air`: common animations using common sprites (already existed in mugen, but in Ikemen GO `f` animation prefix* also works with Statedef, path is assigned via lifebar DEF file)

  \* Letter `f` in front of animation number informs engine to find the resource in the fight.fx file

## Game Modes

TODO: describe all the new game modes available by default with the engine.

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

New team mode option meant to be used with CNS/ZSS code that implements Tag system. By default the engine is distributed with tag.zss file, which contains global code that works for all characters without patching (character may ignore this file or use custom tag system by assigning stTag parameter).

*TeamMode* trigger recognizes this team mode as "Tag". There are 2 sctrls that are useful in tag mode: *TagIn*, *TagOut*. Unlike Simul mode, AI of the characters controlled by the player side is disabled.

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
