IKEMEN Go is a remake of the IKEMEN (open source fighting games engine that supports M.U.G.E.N resources) in Google’s Programming Language “Go”.

Features documentation
- [New state controllers](#sctrlnew)
  * [Dialogue](#sctrlnew_dialogue)
  * [DizzySet](#sctrlnew_dizzyset)
  * [DizzyPointsAdd](#sctrlnew_dizzypointsadd)
  * [DizzyPointsSet](#sctrlnew_dizzypointsset)
  * [GuardBreakSet](#sctrlnew_guardbreakset)
  * [GuardPointsAdd](#sctrlnew_guardpointsadd)
  * [GuardPointsSet](#sctrlnew_guardpointsset)
  * [HitScaleSet](#sctrlnew_hitscaleset)
  * [LifebarAction](#sctrlnew_lifebaraction)
  * [LoadFile](#sctrlnew_loadfile)
  * [MapAdd](#sctrlnew_mapadd)
  * [MapSet](#sctrlnew_mapset)
  * [MatchRestart](#sctrlnew_matchrestart)
  * [ParentMapAdd](#sctrlnew_parentmapadd)
  * [ParentMapSet](#sctrlnew_parentmapset)
  * [PrintToConsole](#sctrlnew_printtoconsole)
  * [RankAdd](#sctrlnew_rankadd)
  * [RedLifeAdd](#sctrlnew_redlifeadd)
  * [RedLifeSet](#sctrlnew_redlifeset)
  * [RemapSprite](#sctrlnew_remapsprite)
  * [RootMapAdd](#sctrlnew_rootmapadd)
  * [RootMapSet](#sctrlnew_rootmapset)
  * [RootVarAdd](#sctrlnew_rootvaradd)
  * [RootVarSet](#sctrlnew_rootvarset)
  * [RoundTimeAdd](#sctrlnew_roundtimeadd)
  * [RoundTimeSet](#sctrlnew_roundtimeset)
  * [SaveFile](#sctrlnew_savefile)
  * [ScoreAdd](#sctrlnew_scoreadd)
  * [TagIn](#sctrlnew_tagin)
  * [TagOut](#sctrlnew_tagout)
  * [TargetDizzyPointsAdd](#sctrlnew_targetdizzypointsadd)
  * [TargetGuardPointsAdd](#sctrlnew_targetguardpointsadd)
  * [TargetRedLifeAdd](#sctrlnew_targetredlifeadd)
  * [TargetScoreAdd](#sctrlnew_targetscoreadd)
  * [TeamMapAdd](#sctrlnew_teammapadd)
  * [TeamMapSet](#sctrlnew_teammapset)
- [Changes to state controllers](#sctrlchanged)
  * [All states](#sctrlchanged_all)
    + [fightfx actions](#sctrlchanged_all_fightfx)
    + [RedirectID](#sctrlchanged_all_redirectid)
  * [AppendToClipboard, DisplayToClipboard](#sctrlchanged_clipboard)
  * [AssertSpecial parameters](#sctrlchanged_assertspecial)
    + [AutoGuard](#sctrlchanged_assertspecial_autoguard)
    + [NoAirJump](#sctrlchanged_assertspecial_noairjump)
    + [NoBrake](#sctrlchanged_assertspecial_nobrake)
    + [NoCrouch](#sctrlchanged_assertspecial_nocrouch)
    + [NoFastRecoverFromLieDown](#sctrlchanged_assertspecial_nofastrecoverfromliedown)
    + [NoFallCount](#sctrlchanged_assertspecial_nofallcount)
    + [NoFallDefenceUp](#sctrlchanged_assertspecial_nofalldefenceup)
    + [NoGetUpFromLieDown](#sctrlchanged_assertspecial_nogetupfromliedown)
    + [NoHardcodedKeys](#sctrlchanged_assertspecial_nohardcodedkeys)
    + [NoInput](#sctrlchanged_assertspecial_noinput)
    + [NoJump](#sctrlchanged_assertspecial_nojump)
    + [NoKoVelocity](#sctrlchanged_assertspecial_nokovelocity)
    + [NoPowerBarDisplay](#sctrlchanged_assertspecial_nopowerbardisplay)
    + [NoStand](#sctrlchanged_assertspecial_nostand)
    + [NoTurnTarget](#sctrlchanged_assertspecial_noturntarget)
    + [RoundNotSkip](#sctrlchanged_assertspecial_roundnotskip)
  * [Explod parameters](#sctrlchanged_explod)
    + [under](#sctrlchanged_explod_under)
  * [Helper parameters](#sctrlchanged_helper)
    + [ExtendsMap](#sctrlchanged_helper_extendsmap)
    + [Immortal](#sctrlchanged_helper_immortal)
    + [InheritJuggle](#sctrlchanged_helper_inheritjuggle)
    + [keyctrl](#sctrlchanged_helper_keyctrl)
  * [HitDef parameters](#sctrlchanged_hitdef)
    + [DizzyPoints](#sctrlchanged_hitdef_dizzypoints)
    + [GuardPoints](#sctrlchanged_hitdef_guardpoints)
    + [RedLife](#sctrlchanged_hitdef_redlife)
    + [Score](#sctrlchanged_hitdef_score)
    + [TeamSide](#sctrlchanged_hitdef_teamside)
  * [ModifyExplod parameters](#sctrlchanged_modifyexplod)
    + [anim](#sctrlchanged_modifyexplod_anim)
    + [ignorehitpause](#sctrlchanged_modifyexplod_ignorehitpause)
    + [ownpal](#sctrlchanged_modifyexplod_ownpal)
    + [space](#sctrlchanged_modifyexplod_space)
  * [Projectile parameters](#sctrlchanged_projectile)
    + [Platform](#sctrlchanged_projectile_platform)
    + [PlatformWidth](#sctrlchanged_projectile_platformwidth)
    + [PlatformHeight](#sctrlchanged_projectile_platformheight)
    + [PlatformAngle](#sctrlchanged_projectile_platformangle)
    + [PlatformFence](#sctrlchanged_projectile_platformfence)
    + [ProjAngle](#sctrlchanged_projectile_projangle)
  * [SelfState parameters](#sctrlchanged_selfstate)
    + [ReadPlayerID](#sctrlchanged_selfstate_readplayerid)
- [New triggers](#triggernew)
  * [AnimElemLength](#triggernew_animelemlength)
  * [AnimLength](#triggernew_animlength)
  * [Cheated](#triggernew_cheated)
  * [ComboCount](#triggernew_combocount)
  * [ConsecutiveWins](#triggernew_consecutivewins)
  * [Dizzy](#triggernew_dizzy)
  * [DizzyPoints](#triggernew_dizzypoints)
  * [DizzyPointsMax](#triggernew_dizzypointsmax)
  * [GroundAngle](#triggernew_groundangle)
  * [GuardBreak](#triggernew_guardbreak)
  * [GuardPoints](#triggernew_guardpoints)
  * [GuardPointsMax](#triggernew_guardpointsmax)
  * [FirstAttack](#triggernew_firstattack)
  * [Float (math)](#triggernew_float)
  * [HelperName](#triggernew_helpername)
  * [HitOverridden](#triggernew_hitoverridden)
  * [GameMode](#triggernew_gamemode)
  * [GetPlayerID](#triggernew_getplayerid)
  * [InCustomState](#triggernew_incustomstate)
  * [InDialogue](#triggernew_indialogue)
  * [IsHost](#triggernew_ishost)
  * [LocalScale](#triggernew_localscale)
  * [MajorVersion](#triggernew_majorversion)
  * [Map](#triggernew_map)
  * [Max (math)](#triggernew_max)
  * [MemberNo](#triggernew_memberno)
  * [Min (math)](#triggernew_min)
  * [MoveCountered](#triggernew_movecountered)
  * [P5Name, P6Name, P7Name, P8Name](#triggernew_pxname)
  * [PauseTime](#triggernew_pausetime)
  * [Physics](#triggernew_physics)
  * [PlayerNo](#triggernew_playerno)
  * [Rand (math)](#triggernew_rand)
  * [Rank](#triggernew_rank)
  * [RatioLevel](#triggernew_ratiolevel)
  * [ReceivedHits](#triggernew_receivedhits)
  * [ReceivedDamage](#triggernew_receiveddamage)
  * [RedLife](#triggernew_redlife)
  * [Round (math)](#triggernew_round)
  * [RoundType](#triggernew_roundtype)
  * [Score](#triggernew_score)
  * [ScoreTotal](#triggernew_scoretotal)
  * [SelfStatenoExist](#triggernew_selfstatenoexist)
  * [StageConst](#triggernew_stageconst)
  * [StageBackEdge](#triggernew_stagebackedge)
  * [StageFrontEdge](#triggernew_stagefrontedge)
  * [StageTime](#triggernew_stagetime)
  * [Standby](#triggernew_standby)
  * [TeamLeader](#triggernew_teamleader)
  * [TeamSize](#triggernew_teamsize)
  * [TimeElapsed](#triggernew_timeelapsed)
  * [TimeRemaining](#triggernew_timeremaining)
  * [TimeTotal](#triggernew_timetotal)
- [Changes to triggers](#triggerchanged)
  * [AiLevelF](#triggerchanged_ailevelf)
  * [Const(constants)](#triggerchanged_const)
  * [GetHitVar](#triggerchanged_gethitvar)
    + [attr](#triggerchanged_gethitvar_attr)
    + [dizzypoints](#triggerchanged_gethitvar_dizzypoints)
    + [guardpoints](#triggerchanged_gethitvar_guardpoints)
    + [id](#triggerchanged_gethitvar_id)
    + [playerno](#triggerchanged_gethitvar_playerno)
    + [redlife](#triggerchanged_gethitvar_redlife)
    + [score](#triggerchanged_gethitvar_score)
  * [RoundState = -1](#triggerchanged_roundstate)
  * [TeamMode = Tag](#triggerchanged_teammode)
  * [Win *(more win types support)*](#triggerchanged_win)
- [Character features](#char)
  * [Character CNS](#char_cns)
    + [[Constants]](#char_cns_constants)
    + [[Data]](#char_cns_data)
      - [dizzypoints](#char_cns_data_dizzypoints)
      - [guardpoints](#char_cns_data_guardpoints)
    + [[RemapPreset]](#char_cns_remappreset)
  * [Character DEF](#char_def)
    + [[Files]](#char_def_files)
      - [Movelist](#char_def_files_movelist)
    + [[Info]](#char_def_info)
      - [LifebarName](#char_def_info_lifebarname)
      - [PortraitScale](#char_def_info_portraitscale)
    + [[Map]](#char_def_map)
- [Stage features](#stage)
  * [Background definition](#stage_background)
    + [AutoResizeParallax](#stage_background_autoresizeparallax)
    + [ZoomScaleDelta](#stage_background_zoomscaledelta)
    + [XBottomZoomDelta](#stage_background_xbottomzoomdelta)
  * [[Info]](#stage_info)
    + [AttachedChar](#stage_info_attachedchar)
    + [RoundXDef](#stage_info_roundxdef)
    + [RoundLoop](#stage_info_roundloop)
  * [[Music]](#stage_music)
    + [bgmusic.alt](#stage_music_bgmusicalt)
    + [bgmusic.life](#stage_music_bgmusiclife)
    + [bgmusic.victory](#stage_music_bgmusicvictory)
  * [[PlayerInfo]](#stage_playerinfo)
    + [p1p3dist](#stage_playerinfo_p1p3dist)
  * [[StageInfo]](#stage_stageinfo)
    + [PortraitScale](#stage_stageinfo_portraitscale)
- [Lifebar features](#lifebar)
  * [Changes to existing sections](#lifebar_existing)
    + [*(all sections)*](#lifebar_existing_all)
      - [layerno = -1](#lifebar_existing_all_layerno)
      - [PalFX](#lifebar_existing_all_palfx)
      - [Top layer](#lifebar_existing_all_top)
    + [[Combo]](#lifebar_existing_combo)
      - [Damage and percentage value](#lifebar_existing_combo_value)
      - [Unhardcoded show/hide speed](#lifebar_existing_combo_speed)
    + [[Face] *(all variants)*](#lifebar_existing_face)
      - [Draw order](#lifebar_existing_face_draworder)
      - [KO overlay](#lifebar_existing_face_ko)
    + [[Info]](#lifebar_existing_info)
      - [localcoord](#lifebar_existing_info_localcoord)
    + [[Lifebar] *(all variants)*](#lifebar_existing_lifebar)
      - [Draw order](#lifebar_existing_lifebar_draworder)
      - [Front / mid element shifting](#lifebar_existing_lifebar_shift)
      - [Life value](#lifebar_existing_lifebar_value)
      - [Multiple front elements](#lifebar_existing_lifebar_front)
      - [Red Life](#lifebar_existing_lifebar_redlife)
      - [Unhardcoded Life depleting behavior](#lifebar_existing_lifebar_depleting)
    + [[Name] *(all variants)*](#lifebar_existing_name)
      - [Draw order](#lifebar_existing_name_draworder)
    + [[Powerbar] *(all variants)*](#lifebar_existing_powerbar)
      - [Draw order](#lifebar_existing_powerbar_draworder)
      - [Front / mid element shifting](#lifebar_existing_powerbar_shift)
      - [Multiple front elements](#lifebar_existing_powerbar_front)
      - [Power value](#lifebar_existing_powerbar_value)
      - [Separate bar for each power level](#lifebar_existing_powerbar_levelbars)
    + [[Round]](#lifebar_existing_round)
      - [Default sound for round start](#lifebar_existing_round_defaultsound)
      - [Final round element](#lifebar_existing_round_final)
      - [Powerbar sound assignment for each player](#lifebar_existing_round_powerbarsound)
      - [Unhardcoded KO slowdown](#lifebar_existing_round_slowdown)
      - [Unhardcoded match fade](#lifebar_existing_round_fade)
      - [Unhardcoded time before fight is called](#lifebar_existing_round_callfight)
      - [Win type events](#lifebar_existing_round_wintype)
    + [[Simul Face]](#lifebar_existing_simulface)
      - [Up to 8 faces for simul mode](#lifebar_existing_simulface_8)
    + [[Simul Name]](#lifebar_existing_simulname)
      - [Up to 8 names for simul mode](#lifebar_existing_simulname_8)
    + [[Time]](#lifebar_existing_time)
      - [Multiple fonts](#lifebar_existing_time_fonts)
  * [New lifebar DEF file sections](#lifebar_new)
    + [[Action]](#lifebar_new_action)
    + [[AILevel]](#lifebar_new_ailevel)
    + [[Challenger]](#lifebar_new_challenger)
    + [[Guardbar]](#lifebar_new_guardbar)
    + [[Match]](#lifebar_new_match)
    + [[Mode]](#lifebar_new_mode)
    + [[Ratio]](#lifebar_new_ratio)
    + [[Score]](#lifebar_new_score)
    + [[Simul_3P Face]](#lifebar_new_simul3pface)
    + [[Simul_4P Face]](#lifebar_new_simul4pface)
    + [[Simul_3P Lifebar]](#lifebar_new_simul3plifebar)
    + [[Simul_4P Lifebar]](#lifebar_new_simul4plifebar)
    + [[Simul_3P Name]](#lifebar_new_simul3pname)
    + [[Simul_4P Name]](#lifebar_new_simul4pname)
    + [[Simul Powerbar]](#lifebar_new_simulpowerbar)
    + [[Simul_3P Powerbar]](#lifebar_new_simul3ppowerbar)
    + [[Simul_4P Powerbar]](#lifebar_new_simul4ppowerbar)
    + [[Simul Guardbar]](#lifebar_new_simulguardbar)
    + [[Simul_3P Guardbar]](#lifebar_new_simul3pguardbar)
    + [[Simul_4P Guardbar]](#lifebar_new_simul4pguardbar)
    + [[Simul Stunbar]](#lifebar_new_simulstunbar)
    + [[Simul_3P Stunbar]](#lifebar_new_simul3pstunbar)
    + [[Simul_4P Stunbar]](#lifebar_new_simul4pstunbar)
    + [[Stunbar]](#lifebar_new_stunbar)
    + [[Tag Face]](#lifebar_new_tagface)
    + [[Tag_3P Face]](#lifebar_new_tag3pface)
    + [[Tag_4P Face]](#lifebar_new_tag4pface)
    + [[Tag Lifebar]](#lifebar_new_taglifebar)
    + [[Tag_3P Lifebar]](#lifebar_new_tag3plifebar)
    + [[Tag_4P Lifebar]](#lifebar_new_tag4plifebar)
    + [[Tag Name]](#lifebar_new_tagname)
    + [[Tag_3P Name]](#lifebar_new_tag3pname)
    + [[Tag_4P Name]](#lifebar_new_tag4pname)
    + [[Tag Powerbar]](#lifebar_new_tagpowerbar)
    + [[Tag_3P Powerbar]](#lifebar_new_tag3ppowerbar)
    + [[Tag_4P Powerbar]](#lifebar_new_tag4ppowerbar)
    + [[Tag Guardbar]](#lifebar_new_tagguardbar)
    + [[Tag_3P Guardbar]](#lifebar_new_tag3pguardbar)
    + [[Tag_4P Guardbar]](#lifebar_new_tag4pguardbar)
    + [[Tag Stunbar]](#lifebar_new_tagstunbar)
    + [[Tag_3P Stunbar]](#lifebar_new_tag3pstunbar)
    + [[Tag_4P Stunbar]](#lifebar_new_tag4pstunbar)
    + [[Turns Powerbar]](#lifebar_new_turnspowerbar)
    + [[Turns Guardbar]](#lifebar_new_turnsguardbar)
    + [[Turns Stunbar]](#lifebar_new_turnsstunbar)
    + [[Timer]](#lifebar_new_timer)
- [Motif features](#motif)
  * [New parameters](#motif_parameters)
  * [Disabling elements, adjusting order](#motif_order)
  * [Grouping elements, submenus](#motif_submenus)
  * [select.def parameters and options](#motif_select)
- [Misc. Info](#misc)
  * [About ZoomDelta on stage](#misc_zoomdelta)
  * [About BGctrl SinY and SinX](#misc_sin)
  * [About Explod XAngle and YAngle](#misc_angle)
  * [Arcade Paths / Story Mode](#misc_arcs)
    + [Basics](#misc_arcs_basics)
    + [Functions](#misc_arcs_functions)
      - [launchFight](#misc_arcs_functions_launchfight)
      - [launchStoryboard](#misc_arcs_functions_launchstoryboard)
  * [Attract mode](#misc_attract)
  * [Command line arguments](#misc_cmd)
  * [Common files](#misc_common)
  * [Dizzy mechanics](#misc_dizzy)
  * [Game Modes](#misc_modes)
  * [Guard Break mechanics](#misc_guardbreak)
  * [Installing and distributing](#misc_installing)
  * [Lua](#misc_lua)
    + [General information](#misc_lua_general)
    + [Content unlocking](#misc_lua_unlock)
    + [External modules](#misc_lua_modules)
    + [Triggers](#misc_lua_triggers)
  * [Movelists](#misc_movelists)
  * [New buttons](#misc_buttons)
  * [Negative states](#misc_states)
  * [Netplay](#misc_netplay)
    + [General information](#misc_netplay_general)
    + [Hamachi LAN](#misc_netplay_hamachi)
  * [Rank system](#misc_rank)
  * [Ratio Team mode](#misc_ratio)
  * [Reasons for not handling BoundHigh fluctuation processing by ZoomOut](#misc_boundhigh)
  * [Red Life mechanics](#misc_redlife)
  * [Save files](#misc_save)
  * [Score system](#misc_score)
  * [Tag Team mode](#misc_tag)
  * [ZSS file format](#misc_zss)

# <a name="sctrlnew">New state controllers</a>

## <a name="sctrlnew_dialogue">Dialogue</a>

Assigns a dialogue data to be displayed either right before lifebar calls fight during first round (last frame of  RoundState = 1) or at the last active frame of the final round (RoundState = 4, right before screen starts fading out). If more than 1 player calls this sctrl, who will end up initiating dialogue is chosen randomly.

>Required parameters:  
>textX = "*dialogue_info*" (string)  
>String containing information needed for displaying dialogue. There can be multiple *text* parameters assigned, each suffixed with numbers in ascending order. The parameter stores both text, as well as optional tokens (enclosed in <> brackets) for controlling other aspects of dialogue (listed below).
>  
>Optional parameters:  
>hidebars = *bars_flag* (int)  
>Set to nonzero to hide lifebars as soon as the sctrl is called (by default lifebar is hidden only when actual dialogue starts).  

How the rendered dialogue will look like (positioning, default face sprites, background definition, default time between text etc.) is controlled by `[Dialogue Info]` screenpack parameters (refer to system.def distributed with engine for a working example). With appropriate screenpack parameters it's also possible to skip to the next *text* parameter during dialogue via button press, without ending it all together. If this screenpack group is missing, dialogue won't be initiated at all (`enabled` parameter defaults to 0).

**Optional text tokens**

Tokens prefixed with *pX* (where X is 1 or 2) refers to screenpack `[Dialogue Info]` parameters prefixed the same way. Some tokens accepts *redirection* argument that points to which player assets (sprite, sound, anim, state) should be used.

Following redirection are supported:
- `self`: redirects to player that called the sctrl
- `playerno(X)`: redirects to [playerno](#triggernew_playerno) X
- `enemy(X)`: redirects to enemy X of the player that called the sctrl (defaults to 0, the first enemy, if bracket is ommiteed)
- `partner(X)`: redirects to partner X of the player that called the sctrl (defaults to 0, the first partner, if bracket is ommiteed)
- `enemyname(name)`: redirects to the enemy with matching name (the internal `name` parameter specified in .DEF file)
- `partnername(name)`: redirects to the partner with matching name (the internal `name` parameter specified in .DEF file)

Token list:
- `<pX>`: changes which dialogue box side (replace X with 1 or 2) should be used to render text. Defaults to p1 side.
- `<pXname=name>`: changes pX side name displayed during dialogue to the string within quotation marks
- `<pXname=redirection>`: changes pX side name displayed during dialogue to the redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<pXface=redirection,group_no,sprite_no>`: changes pX side sprite group and index that should be used to render face portrait. Defaults to sprite numbers assigned via screenpack (also defaults to these numbers if specified ones are missing, unless *group_no* is set to -1 - in such case face rendering is completely disabled).
- `<sound=redirection,group_no,sound_no,volumscale>`: plays back a sound. *volumscale* argument is optional (defaults to 255).
- `<anim=redirection,anim_no>`: changes the action number of the player's animation
- `<state=redirection,state_no>`: changes the state number of the player
- `<displayname=redirection>`: part of the dialogue text replaced automatically with redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<wait=ticks>`: amount of ticks delay before sctrl resume further text parameter parsing

As an example, below code showcases Symphony of the Night (in)famous cutscene recreated with Dialogue sctrl, using various advanced tokens (keep in mind that in most cases, when you don't have to switch face sprites, play voiceovers or adjust timings, the only commonly used *text* token is `<pX>`)

Click on the image to watch the video corresponding to below code.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/BbUnJT9KnnU/0.jpg)](http://www.youtube.com/watch?v=BbUnJT9KnnU "Ikemen GO SotN cutscene")

```ini
[State 191, Dialogue]
type = Dialogue
trigger1 = enemy,Name="Demitri Maximoff"
hidebars = 1
text1 = "<p1><p1face=self,9100,0><p2face=enemy,9100,4><sound=self,9100,0>Die monster.<wait=60> You don't belong in this world!"
text2 = "<p2><sound=enemy,9100,0>It was not by my hand that I am once again given flesh.<wait=120> I was called here by humans, who wish to pay me tribute.<wait=170>"
text3 = "<p1><p1face=self,9100,1><sound=self,9100,1>Tribute!?!<wait=30> You steal men's souls, and make them your slaves!<wait=90>"
text4 = "<p2><p2face=enemy,9100,2><sound=enemy,9100,1>Perhaps the same could be said of all religions...<wait=30>"
text5 = "<p1><p1face=self,9100,7><sound=self,9100,2>Your words are as empty as your soul!<wait=80><p1face=self,9100,4> Mankind ill needs a savior such as you!<wait=70>"
text6 = "<p2><p2face=enemy,9100,5><sound=enemy,9100,2>What is a man?<wait=75><p1face=self,9100,2> A miserable little pile of secrets!<wait=75> But enough talk...<wait=30> Have at you!"

[State 180, Dialogue]
type = Dialogue
trigger1 = Win && enemy,Name="Demitri Maximoff"
text1 = "<p2><p1face=self,9100,6><p2face=enemy,9100,3><sound=enemy,9200,0><anim=self,0><state=enemy,5500>How?<wait=120> How is that I have been so defeated?<wait=120>"
text2 = "<p1><p1face=self,9100,3><sound=self,9200,0><displayname=enemy>, you have been doomed ever since you lost the ability to love.<wait=20>"
text3 = "<p2><p2face=enemy,9100,0><sound=enemy,9200,1>Ah...<wait=90> sarcasm.<p1face=self,9100,5><wait=40><state=self,186>"
```

## <a name="sctrlnew_dizzyset">DizzySet</a>

Sets the player's Dizzy flag. For the duration that this flag is set, combo hit counter does not reset and the combo count lifebar text will stay on screen. 

>Required parameters:  
>value = *dizzy_flag* (int)  
>Set to nonzero to add Dizzy flag, or 0 to remove it.  

## <a name="sctrlnew_dizzypointsadd">DizzyPointsAdd</a>

Adds the specified amount to the player's dizzy points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's dizzy points.  

## <a name="sctrlnew_dizzypointsset">DizzyPointsSet</a>

Sets the amount of dizzy points that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's dizzy points to.  

## <a name="sctrlnew_guardbreakset">GuardBreakSet</a>

Sets the player's Guard Break flag.

>Required parameters:  
>value = *break_flag* (int)  
>Set to nonzero to add Guard Break flag, or 0 to remove it.  

## <a name="sctrlnew_guardpointsadd">GuardPointsAdd</a>

Adds the specified amount to the player's guard points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's guard points.  

## <a name="sctrlnew_guardpointsset">GuardPointsSet</a>

Sets the amount of guard points that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's guard points to.  

## <a name="sctrlnew_hitscaleset">HitScaleSet</a>

Configures the damage scales based on the parameters provided.
The damage scale activates on hit and stacks with himself.
If there is a HitScale for a specific ID it takes priority over the default one.

The damage scale gets reset once a char leaves hit state.

**Optional Parameters:**
- **id** `int` Makes hitScale affect only the specified target.

- **affects** `string array` damage, hitTime, pauseTime

- **mul** `float` Damage multiplier. For example a **mul** of 0.5 halves the damage.
- **add** `floar` Value to add to the damage.

- **addType** `string` Specifies how **add** and **mul** interact. (Defaults to "MulFirst")
  - `"AddFirst"` Applies **add** then multiplies the damage by **mul**.
  - `"MulFirst"` Multiplies the damage by **mul** the adds **add**.

- **min** `float` Minimum damage scale. (Percentage)
- **max** `float` Maximum damage scale, takes into account both **mul** and 

- **reset** `0|1|2`
  - `0` Does nothing.
  - `1` Ignores the active scale value for the next time a target is hit.
  -  `2` Resets all the active damage scaling for your targets.

- **time**  `int` 

- **force** `bool` Apiles the damage scaling without waiting for the enemy to be hit.

## <a name="sctrlnew_lifebaraction">LifebarAction</a>

Displays text/sprites/anims synchronized with each other, using [lifebar data](#lifebar_new_action). The intended use case is implementation of messages, often found in commercial fighting games.

>Required parameters:  
>none  
>  
>Optional parameters:  
>top = *top_flag* (int)  
>Set to nonzero to move the message on top of the messages queue (by default new messages is appended as the end).  
>  
>time = *time_set* (int)  
>Specifies how long in ticks the message should be displayed. Defaults to time assigned by lifebar DEF file.  
>  
>timemul = *time_mul* (float)  
>Specifies the desired time multiplier. For instance, *time_mul* of 0.5 halves the time in which the message is displayed.
>  
>anim = *anim_no* (int)  
>Specifies the number of the animation that should be used as a message (declared in lifebar DEF file).  
>  
>spr = *group_no*, *sprite_no* (int, int)  
>Values correspond to the identifying pair assigned to sprite in the lifebar sff file.  
>  
>snd = *group_no*, *sound_no* (int, int)  
>Values correspond to the identifying pair assigned to sound in the lifebar snd file.  
>  
>text = *"message"* (string)  
>Text to be rendered as a message.  

Refer to *data/action.zss* file and default lifebar distributed with engine for a working example.

## <a name="sctrlnew_loadfile">LoadFile</a>

Loads the specified data and overrides the data of the execution character. Note that all the data before reading will disappear.

>Required parameters:  
>savedata = *var_type* (string)  
>Specifies the data type to be read (var, fvar, or map).  
>  
>path = "*save_path*" (string)  
>Specifies the path of the file to be read (relative to the character folder). An error occurs if you make a mistake in the path.  

```ini
[State Test]
type = LoadFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="sctrlnew_mapadd">MapAdd</a>

Adds value to player's map.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="sctrlnew_mapset">MapSet</a>

Sets value to player's map. This state controller can be used to change a number that has already been set via character's DEF file or to set a new map.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="sctrlnew_matchrestart">MatchRestart</a>

Reset the round or match and resume. By default (when no optional parameters are set) has the same effect as F4 debug key (round restart). Optionally allows characters and stage reloading, which also changes the state controller functionality to work like shift+F4 debug key (match restart).

>Required parameters:  
>none  
>  
>Optional parameters:  
>pXdef = "*char_path*" (string)  
>Path of the def file to read when reloading player 1-8 (replace X with player number). *char_path* is relative to the folder of character that triggered MatchRestart.  
>  
>stagedef = "*stage_path*" (string)  
>Path of the stage def file to read when reloading. *stage_path* is relative to the folder of character that triggered MatchRestart.  
>  
>reload = *p1, p2, p3, p4, p5, p6, p7, p8* (int)  
>This parameter specifies whether to reload particular character. Defaults to 0 (round is reset without characters reloading)  

```ini
[State Test]
type = MatchRestart
trigger1 = time = 10
p1def = "kfm.def"
p2def = "../suavedude/suavedude.def"
stagedef = "../../stages/stage0.def"
reload = 1, 1
```

## <a name="sctrlnew_parentmapadd">ParentMapAdd</a>

If the player is a helper, adds value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="sctrlnew_parentmapset">ParentMapSet</a>

If the player is a helper, sets value to parent's map. If the player is not a helper, this controller does nothing. Parent refers to the instance that spawned the helper.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="sctrlnew_printtoconsole">PrintToConsole</a>

This controller is only useful for debugging. PrintToConsole prints a specified message to debug mode console, as well as terminal / command line window, if it's opened.

The syntax is the same as DisplayToClipboard:

>Required parameters:  
>text = "*format_string*" (string)  
>*format_string* must be encased in double-quotes. It is a printf format string, so if you know about printf, you can skip this description. The format string contains any text you wish to display. You can also use \n to generate a line break, and \t to generate a tab character (tab width is equivalent to 4 characters). To display the value of an arithmetic expression, you can put a %d (for ints) or a %f (for floats) in the format string, then specify the expression in the params list. To display a % character, you must put %% in the format string.  
>  
>Only signed integer and floating-point format specifiers are accepted: %d, %i, %f, %F, %e, %E, %g, or %G. Format specifiers (e.g., %0.2f, %v) are supported. Recognized escape sequences are \n, \t, \\, and \".  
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

## <a name="sctrlnew_rankadd">RankAdd</a>

State controller used during match to store rank data that results in match performance being graded at the end of each round (during RoundState = 4).

>Required parameters:  
>none  
>  
>Optional parameters:  
>type = "*rank_prefix*" (string)  
>Defines rank type (group). Points gathered within group are rendered as individual bars. If omitted rank points belong to general group (only used to display overall grade). Text typed here corresponds to screenpack parameters prefixed with this string (you don't have to use default prefixes)  
>  
>value = *add_amt* (float)  
>*add_amt* is the number to add to the player's rank points. Rank points are stored independently for each *rank_prefix*  
>  
>max = *max_amt* (float)  
>Sum of already stored rank points (of matching *rank_prefix* group, if specified) and points added by *add_amt* parameter, won't exceed this value.  
>  
>icon = "*icon_prefix*" (string)  
>Assigns icon for displaying during rank screen. Text typed here corresponds to screenpack parameters prefixed with this string (you don't have to use default prefixes)  

How the rank screen will look like is controlled by `[Rank Info]` screenpack parameters (refer to system.def distributed with engine for a working example). If this screenpack group is missing, rank grade won't be displayed at all (`enabled` parameter defaults to 0). Refer to *data/rank.zss* file for example rank system state controller implementation. More information about default Ikemen GO rank system is available [here](#misc_rank).

## <a name="sctrlnew_redlifeadd">RedLifeAdd</a>

Adds the specified amount to the player's red life, scaled by the player's defense multiplier if necessary.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is the number to add to the player's red life.  
>  
>Optional parameters:  
>absolute = *abs_flag* (int)  
>If *abs_flag* is 1, then *add_amt* will not be scaled (i.e. attack and defense multipliers will be ignored). Defaults to 0.  

## <a name="sctrlnew_redlifeset">RedLifeSet</a>

Sets the amount of red life that the player has.

>Required parameters:  
>value = *set_amt* (int)  
>*set_amt* is the new value to set the player's red life to.  

## <a name="sctrlnew_remapsprite">RemapSprite</a>

Remaps one sprite with another (or does this for multiple sprites at once, based on character's CNS [RemapPreset](#char_cns_remappreset) data)

>Required parameters:  
>none  
>  
>Optional parameters:  
>reset = *reset_flag* (int)  
>Set to 1 to reset all existing sprite remaps. Defaults to 0.  
>  
>preset = "*preset_name*" (string)  
>Name of the character's CNS `RemapPreset` data.  
>  
>source = *src_spr_grp, src_spr_item* (int, int)  
>See below.  
>  
>dest = *dst_spr_grp, dst_spr_item* (int, int)  
>Any animation that references source sprite will be drawn using the dest sprite instead. Note that the dest sprite group number and item refers to an unmapped sprite numbers.  

```ini
[State Test]
type = RemapSprite
trigger1 = var(10)=1
preset = "MyTransformation"
reset = 1
```

## <a name="sctrlnew_rootmapadd">RootMapAdd</a>

If the player is a helper, adds value to root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="sctrlnew_rootmapset">RootMapSet</a>

If the player is a helper, sets value root's map. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

## <a name="sctrlnew_rootvaradd">RootVarAdd</a>

If the player is a helper, adds value to root's working variables. Either a float variable or an int variable can be added by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>  
>value = *int_expr* (int)  
>*int_expr* is the value to add to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>  
>value = *float_expr* (float)  
>*float_expr* is the value to add to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## <a name="sctrlnew_rootvarset">RootVarSet</a>

If the player is a helper, sets value root's working variables. Either a float variable or an int variable can be set by this controller. If the player is not a helper, this controller does nothing. Root refers to the main player.

>Required parameters (int version):  
>v = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 59.  
>  
>value = *int_expr* (int)  
>*int_expr* is the value to assign to the int variable indicated by var_no.  
>  
>Required parameters (float version):  
>fv = *var_no* (int)  
>*var_no* should evaluate to an integer between 0 and 39.  
>  
>value = *float_expr* (float)  
>*float_expr* is the value to assign to the float variable indicated by var_no.  
>  
>Alternate syntax:  
>var(var_no) = *int_expr* (int version)  
>fvar(var_no) = *float_expr* (float version)  

## <a name="sctrlnew_roundtimeadd">RoundTimeAdd</a>

Add specified amount of ticks into round time.

>Required parameters:  
>value = *add_ticks* (int)  
>add_ticks specifies the number of ticks that should be added to round time.  

## <a name="sctrlnew_roundtimeset">RoundTimeSet</a>

Set round time to specified amount of ticks.

>Required parameters:  
>value = *set_ticks* (int)  
>set_ticks specifies the number of ticks that should be set as a current round time.  

## <a name="sctrlnew_savefile">SaveFile</a>

Put specified data together and save it as binary. It uses gob, which is a serialized format for Go language, as the storage format. All characters specified by the character or helper who executed the function are stored at that time.

>Required parameters:  
>savedata = *var_type*  
>Specifies the data type saved by savedata (var, fvar, or map).  
>  
>path = "*save_path*" (string)  
>Specifies the save destination file path (relative to the character folder). Can use any extension (.gob is recommended)  

```ini
[State Test]
type = SaveFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="sctrlnew_scoreadd">ScoreAdd</a>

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

## <a name="sctrlnew_tagin">TagIn</a>

Makes the P1 and/or the specified partner exit Standby state. If no parameters are given it affects the player that called it. (Also affects helpers)

>Required parameters:  
>none  
>  
>Optional parameters:  
*All [TagOut](#sctrlnew_tagout) parameters work with some extra ones specified bellow*  
>ctrl = "*ctrl_flag*" (int)  
>Sets the P1 control flag.  
>  
>leader = *leader_playerno* (int)  
>Sets the player who is considered a [team leader](#triggernew_teamleader) to the specified [playerno](#triggernew_playerno).  
>  
>partnerctrl = *partnerctrl_flag* (int)  
>Sets the *partner_no* control flag.  

**Example:**
```ini
[State]
type = TagIn
trigger1 = Time = 0
leader = PlayerNo
stateno = 5600
```

## <a name="sctrlnew_tagout">TagOut</a>

Makes the P1 and/or the specified partner enter Standby state. If no parameters are given it affects the player that called it. (Also affects helpers)

>Required parameters:  
>none  
>  
>Optional parameters:  
>self = *self_flag* (int)  
>Set to 0 to not affect P1. Defaults to 1.  
>  
>partner = *partner_no* (int)  
>Specifies what teammate is afected.  
>  
>stateno = *state_no* (int)  
>The number of the state to change P1 to.  
>  
>partnerstateno = *partnerstate_no* (int)  
>The number of the state to change *partner_no* to.  

**Example:**
```ini
[State]
type = TagOut
trigger1 = Time = 0
```

## <a name="sctrlnew_targetdizzypointsadd">TargetDizzyPointsAdd</a>

Adds the specified amount to all targets' dizzy points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's dizzy points.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="sctrlnew_targetguardpointsadd">TargetGuardPointsAdd</a>

Adds the specified amount to all targets' guard points.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's guard points.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="sctrlnew_targetredlifeadd">TargetRedLifeAdd</a>

Adds the specified amount to all targets' red life, scaled by the targets' defense multipliers if necessary.

>Required parameters:  
>value = *add_amt* (int)  
>*add_amt* is added to each target's red life.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  
>  
>absolute = *abs_flag* (int)  
>If *abs_flag* is 1, then *add_amt* will not be scaled (i.e. attack and defense multipliers will be ignored). Defaults to 0.  


## <a name="sctrlnew_targetscoreadd">TargetScoreAdd</a>

Adds the specified amount of points to targets' current score counter.

>Required parameters:  
>value = *expr* (float)  
>*expr* is the the number of score points to add to the target's current score counter.  
>  
>Optional parameters:  
>ID = *target_id* (int)  
>Specifies the desired target ID to affect. Only targets with this target ID will be affected. Defaults to -1 (affects all targets.)  

## <a name="sctrlnew_teammapadd">TeamMapAdd</a>

Adds value to all team members maps.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we add value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to add to the map.  

## <a name="sctrlnew_teammapset">TeamMapSet</a>

Sets value to all team members maps.

>Required parameters:  
>map = "*map_name*" (string)  
>Specifies a name of the map that we assign value to.  
>  
>value = *expr* (int or float)  
>*expr* is the value to assign to the map.  

# <a name="sctrlchanged">Changes to state controllers</a>

## <a name="sctrlchanged_all">All states</a>

### <a name="sctrlchanged_all_fightfx">fightfx actions</a>

All the remaining CNS parameters used to assign character's actions, that didn't support `F` prefix (*[Statedef]*, *ChangeState*, *SelfState*, *ChangeAnim*, *ChangeAnim2*, *Projectile*) have access to loading animations from fightfx.air (same implementation as *Explod* anim parameter).

### <a name="sctrlchanged_all_redirectid">RedirectID</a>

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

## <a name="sctrlchanged_clipboard">AppendToClipboard, DisplayToClipboard</a>

Unlike Mugen, Ikemen GO can use unlimited amount of numeric arguments. Also it supports format specifiers, e.g. %0.2f (prints float value truncated to 2 digits), %v (prints the value in a default format and optimal formatting, regardless if it's int, float or string).

## <a name="sctrlchanged_assertspecial">AssertSpecial parameters</a>

### <a name="sctrlchanged_assertspecial_autoguard">AutoGuard</a>

While asserted, makes the player guard automatically, without need to press back direction

### <a name="sctrlchanged_assertspecial_noairjump">NoAirJump</a>

Disables the hard-coded state transitions to State 45 when `Ctrl=1 && StateType=A && Command="holdup"` and `AirJump.Num` allows

### <a name="sctrlchanged_assertspecial_nobrake">NoBrake</a>

Disables the hard-coded state transitions to State 0 when `StateNo=20 && Command!="holdfwd" && Command!="holdback"`

### <a name="sctrlchanged_assertspecial_nocrouch">NoCrouch</a>

Disables the hard-coded state transitions to State 10 when `Ctrl=1 && StateType=S && Command="holddown"`

### <a name="sctrlchanged_assertspecial_nofastrecoverfromliedown">NoFastRecoverFromLieDown</a>

Disables the hard-coded faster recover from lie down on key input mashing when `StateType=L && GetHitVar(RecoverTime)>0`

### <a name="sctrlchanged_assertspecial_nofallcount">NoFallCount</a>

Disables the hard-coded FallCount increment when `StateNo=5070 || StateNo=5100`

### <a name="sctrlchanged_assertspecial_nofalldefenceup">NoFallDefenceUp</a>

Disables the hard-coded defence-up when `StateNo=5070 || StateNo=5100`

### <a name="sctrlchanged_assertspecial_nogetupfromliedown">NoGetUpFromLieDown</a>

Disables the hard-coded state transitions to State 5120 when `StateNo=5110 && GetHitVar(RecoverTime)=0`

### <a name="sctrlchanged_assertspecial_nohardcodedkeys">NoHardcodedKeys</a>

Disables the hard-coded state transitions when pressing directional keys (combination of `NoJump`, `NoAirJump`, `NoCrouch`, `NoStand`, `NoWalk`, `NoBrake`, `NoGuard`, `NoAirGuard`)

### <a name="sctrlchanged_assertspecial_noinput">NoInput</a>

While asserted, makes the player ignore any player/cpu inputs

### <a name="sctrlchanged_assertspecial_nojump">NoJump</a>

Disables the hard-coded state transitions to State 40 when `Ctrl=1 && StateType=S && Command="holdup"`

### <a name="sctrlchanged_assertspecial_nokovelocity">NoKoVelocity</a>

While asserted, keeps engine from applying HitDef velocity adjustments upon KO

### <a name="sctrlchanged_assertspecial_nopowerbardisplay">NoPowerBarDisplay</a>

While asserted, disables displaying powerbars by this playerno (with team power share option enabled and/or lifebar design with only 1 powerbar per side, the flag has to be asserted on team leader to disable powerbar rendering for whole team)

### <a name="sctrlchanged_assertspecial_nostand">NoStand</a>

Disables the hard-coded state transitions to State 12 when `StateType=C && Command!="holddown"`

### <a name="sctrlchanged_assertspecial_noturntarget">NoTurnTarget</a>

While asserted, keeps the opponent from automatically turning to face the player

### <a name="sctrlchanged_assertspecial_roundnotskip">RoundNotSkip</a>

Disables intro and victory pose skipping via button press

## <a name="sctrlchanged_explod">Explod parameters</a>

### <a name="sctrlchanged_explod_under">under</a>

If set to 1, the explod will be drawn under lifebar. This parameter is overwritten by `ontop` parameter, if also assigned. Defaults to 0.

## <a name="sctrlchanged_helper">Helper parameters</a>

### <a name="sctrlchanged_helper_extendsmap">ExtendsMap</a>

If set to 1, the parent map is inherited by helper. Defaults to 0.

### <a name="sctrlchanged_helper_immortal">Immortal</a>

If set to 1, the helper's life can't be reduced to 0. Defaults to 0.

### <a name="sctrlchanged_helper_inheritjuggle">InheritJuggle</a>

If set to 1, helper's attacks also update parent's target list and add to the parent's juggle points. Also, the helper will inherit its parent's juggle points against attacked enemy. Setting it to 2 does the same thing but for root instead of parent. Defaults to 0.

### <a name="sctrlchanged_helper_keyctrl">keyctrl</a>

In mugen this parameter accepts a single bollean int value that makes the helper being able to read command input and inherit its root's State -1. In Ikemen GO, on top of this functionality, the parameter optionally accepts more values that enable additional root's negative state inheritage (2 means that helper inherit its root's State -2 and so forth). 

```ini
keyctrl = 1, 3
```

## <a name="sctrlchanged_hitdef">HitDef parameters</a>

### <a name="sctrlchanged_hitdef_dizzypoints">DizzyPoints</a>

Specifies the amount of dizzy points to give P2 if this HitDef connects successfully. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToDizzyPointsMul` specified in data/common.const (0 by default), scaled by the targets' defense multipliers if necessary.

### <a name="sctrlchanged_hitdef_guardpoints">GuardPoints</a>

Specifies the amount of guard points to give P2 if this HitDef is guarded. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToGuardPointsMul` specified in data/common.const, scaled by the targets' defense multipliers if necessary.

### <a name="sctrlchanged_hitdef_redlife">RedLife</a>

Specifies the amount of red life to give P2 if this HitDef connects successfully. If omitted, it defaults to hit_damage (from "damage" parameter) multiplied by the value of `Default.LifeToRedLifeMul` specified in data/common.const (0 by default), scaled by the targets' defense multipliers if necessary.

### <a name="sctrlchanged_hitdef_score">Score</a>

Specifies the score value added to P1 and P2 score count.

### <a name="sctrlchanged_hitdef_teamside">TeamSide</a>

Makes the HitDef be treated as an attack from the TeamSide you specify (similar to the trigger of TeamSide).

## <a name="sctrlchanged_modifyexplod">ModifyExplod parameters</a>

### <a name="sctrlchanged_modifyexplod_anim">anim</a>

Modifies the `anim` parameter of an existing Explod.

### <a name="sctrlchanged_modifyexplod_ignorehitpause">ignorehitpause</a>

Modifies the `ignorehitpause` parameter of an existing Explod.

### <a name="sctrlchanged_modifyexplod_ownpal">ownpal</a>

Modifies the `ownpal` parameter of an existing Explod.

### <a name="sctrlchanged_modifyexplod_space">space</a>

Modifies the `space` parameter of an existing Explod.

## <a name="sctrlchanged_projectile">Projectile parameters</a>

### <a name="sctrlchanged_projectile_platform">Platform</a>

TODO: ?

### <a name="sctrlchanged_projectile_platformwidth">PlatformWidth</a>

TODO: ?

### <a name="sctrlchanged_projectile_platformheight">PlatformHeight</a>

TODO: ?

### <a name="sctrlchanged_projectile_platformangle">PlatformAngle</a>

TODO: ?

### <a name="sctrlchanged_projectile_platformfence">PlatformFence</a>

TODO: ?

### <a name="sctrlchanged_projectile_projangle">ProjAngle</a>

Specifies the angle to rotate the Projectile animation.

## <a name="sctrlchanged_selfstate">SelfState parameters</a>

### <a name="sctrlchanged_selfstate_readplayerid">ReadPlayerID</a>

Change to the state of the character with the specified Player ID. If successful, it would take the character with the specified PlayerID to the selected state.

# <a name="triggernew">New triggers</a>

## <a name="triggernew_animelemlength">AnimElemLength</a>

Returns total length of the P1 current animation element.

>Format:  
>AnimElemLength  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = Time = AnimElemLength
```

## <a name="triggernew_animlength">AnimLength</a>

Returns total length of the P1 current animation.

>Format:  
>AnimLength  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = Time = AnimTime - AnimLength
trigger1 = Time = GetHitVar(hittime) - AnimLength
```

## <a name="triggernew_cheated">Cheated</a>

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

## <a name="triggernew_combocount">ComboCount</a>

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

## <a name="triggernew_consecutivewins">ConsecutiveWins</a>

Returns number of matches won consecutively by this team side. The counter increases for the winning team at the same time MatchOver trigger starts returning 1. Losing a round resets the counter to 0 and prevents increment for this match. Debug keys usage also resets the counter to 0 (updated post-match).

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

## <a name="triggernew_dizzy">Dizzy</a>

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

## <a name="triggernew_dizzypoints">DizzyPoints</a>

Returns the amount of dizzy points the player has.

>Format:  
>DizzyPoints  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = DizzyPoints = 0
```

## <a name="triggernew_dizzypointsmax">DizzyPointsMax</a>

Returns the maximum amount of dizzy points the player can have. This is normally the same value as LifeMax (adjustable in character's CNS `[Data]` section).

>Format:  
>DizzyPointsMax  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = DizzyPoints < DizzyPointsMax / 2
```

## <a name="triggernew_firstattack">FirstAttack</a>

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

## <a name="triggernew_float">Float (math)</a>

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

## <a name="triggernew_helpername">HelperName</a>

Returns the helper's name (assigned via helper's name parameter, defaults to "\<parent\>'s helper" if unique name is not assigned).

>Format:  
>HelperName [oper] "name"  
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
trigger1 = HelperName = "Parry Detection"
```

## <a name="triggernew_hitoverridden">HitOverridden</a>

Returns 1 during frame in which player has overridden default gethit behavior via HitOverride state controller. Otherwise returns 0.

>Format:  
>HitOverridden  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = HitOverridden
```

## <a name="triggernew_gamemode">GameMode</a>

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

Following game modes are detectable by default: *arcade*, *bonus*, *bossrush*, *demo*, *freebattle*, *netplaysurvivalcoop*, *netplayteamcoop*, *netplayversus*, *randomtest*, *scorechallenge*, *survival*, *survivalcoop*, *teamcoop*, *timeattack*, *timechallenge*, *training*, *versus*, *versuscoop*, *vs100kumite*, *watch*. The trigger can be also used to detect [story mode arcs](#misc_arcs) and modes added via [external modules](#misc_lua_modules).

## <a name="triggernew_getplayerid">GetPlayerID</a>

Returns ID of the player with specified [playerno](#triggernew_playerno). Returns 0 if the player doesn't exist.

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

## <a name="triggernew_groundangle">GroundAngle</a>

TODO: ? Related to undocumented [PlatformAngle](#sctrlchanged_projectile_platformangle) projectile parameter.

>Format:  
>GroundAngle  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = GroundAngle != 0
```

## <a name="triggernew_guardbreak">GuardBreak</a>

Returns 1 if character is under guard break effect (assigned by GuardBreakSet sctrl).

>Format:  
>GuardBreak  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = !GuardBreak
```

## <a name="triggernew_guardpoints">GuardPoints</a>

Returns the amount of guard points the player has.

>Format:  
>GuardPoints  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = GuardPoints = 0
```

## <a name="triggernew_guardpointsmax">GuardPointsMax</a>

Returns the maximum amount of guard points the player can have. This is normally the same value as LifeMax (adjustable in character's CNS `[Data]` section).

>Format:  
>GuardPointsMax  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = GuardPoints < GuardPointsMax / 2
```

## <a name="triggernew_incustomstate">InCustomState</a>

Returns 1 if character is in custom state (character forced into his opponent's statedef).

>Format:  
>InCustomState  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = InCustomState
```

## <a name="triggernew_indialogue">InDialogue</a>

Returns 1 during ongoing dialogue initiated by [Dialogue](#sctrlnew_dialogue) state controller.

>Format:  
>InDialogue  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = InDialogue
```

## <a name="triggernew_ishost">IsHost</a>

Returns if the player is host in online match.

>Format:  
>IsHost  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = IsHost
```

## <a name="triggernew_localscale">LocalScale</a>

Scale ratio between 240p coordinate space and state owner's coordinate space. The scale ratio between coordinate spaces is the ratio of their widths e.g. for character with 1280x720 localcoord LocalScale = 0.25.

>Format:  
>LocalScale  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

Hint: Can be used for calculating custom ConstXp values or the other way around - converting the value from the player's coordinate space to different coordinate space.

```ini
trigger1 = BackEdgeDist * LocalScale >= Map(_iksys_tagSwitchDist)
```

## <a name="triggernew_majorversion">MajorVersion</a>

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

## <a name="triggernew_map">Map</a>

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

## <a name="triggernew_max">Max (math)</a>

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

## <a name="triggernew_memberno">MemberNo</a>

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

## <a name="triggernew_min">Min (math)</a>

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

## <a name="triggernew_movecountered">MoveCountered</a>

This trigger is valid only when the player is in an attack state. MoveCountered returns 1 on attack contact, at the exact frame that p1 interrupts p2 attack (true for 1 frame, even if both P1 and P2 countered each other's moves). After contact, MoveCountered's return value will increase by 1 for each game tick that P1 is not paused. It gives 0 otherwise. See Details section of vanilla MoveContact trigger for more information.

>Format:  
>CounterCount  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = MoveCountered = 1
```

## <a name="triggernew_pxname">P5Name, P6Name, P7Name, P8Name</a>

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

## <a name="triggernew_pausetime">PauseTime</a>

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

## <a name="triggernew_physics">Physics</a>

Returns the player's physics-type. Refer to the section on StateDef in the CNS documentation for more details on physics.

>Format:  
>Physics [oper] physics_type  
>  
>Arguments:  
>[oper]  
>=, != (other operators not valid)  
>  
>physics_type (string)  
>S, C, A, N *(stand, crouch, air, none)*  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = Physics != A
```

## <a name="triggernew_playerno">PlayerNo</a>

Returns character's player number. Player 1 side uses odd numbers (1, 3, 5 (...)), player 2 side even numbers. Stage [AttachedChar](#stage_info_attachedchar) uses number outside maximum player range (65).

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

## <a name="triggernew_rand">Rand (math)</a>

Generates pseudo-random numbers uniformly distributed between given range. Its functionality depricates the `VarRandom` state controller.

>Format:  
>Rand(lower,upper)  
>  
>Arguments:  
>lower  
>Lower range (inclusive)  
>  
>upper  
>Upper range (inclusive)  
>  
>Return type:  
>int  

```ini
trigger1 = Rand(var(3), 666) > 100
```

## <a name="triggernew_rank">Rank</a>

Returns sum of rank points collected by team in the current round (rank points are granted via [RankAdd](#sctrlnew_rankadd) state controller)

>Format:  
>Rank  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = Rank > 100
```

## <a name="triggernew_ratiolevel">RatioLevel</a>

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

## <a name="triggernew_receivedhits">ReceivedHits</a>

Returns the total number of hits done by the opposite team to this character, in the currently ongoing combo. Unlike GetHitVar(hitcount), it takes into account all hits, including those applied by HitAdd. This value is valid as long as the opposite team combo count stays above 0, otherwise it returns 0 too.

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

## <a name="triggernew_receiveddamage">ReceivedDamage</a>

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

## <a name="triggernew_redlife">RedLife</a>

Returns the amount of red life the player has.

>Format:  
>RedLife  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = RedLife = 0
```

## <a name="triggernew_round">Round (math)</a>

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
trigger1 = Round(var(3), -2) > 100
```

## <a name="triggernew_roundtype">RoundType</a>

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

## <a name="triggernew_score">Score</a>

Returns the score points gained in this round by all team members.

>Format:  
>Score  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = Score > 10000
```

## <a name="triggernew_scoretotal">ScoreTotal</a>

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

## <a name="triggernew_selfstatenoexist">SelfStatenoExist</a>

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

## <a name="triggernew_stageconst">StageConst</a>

Returns the value of one of the stage's constants. Stage constant variables can be set under stage's DEF [Constants] section.

>Format:  
>StageConst(param_name)  
>  
>Arguments:  
>param_name  
>The name of the constant to check (string).  
>  
>Return type:  
>float  

```ini
trigger1 = StageConst(WaterGround) = 1
```

## <a name="triggernew_stagebackedge">StageBackEdge</a>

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

## <a name="triggernew_stagefrontedge">StageFrontEdge</a>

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

## <a name="triggernew_stagetime">StageTime</a>

Returns the amount of ticks since the last stage background reset. Value returned by this trigger corresponds directly to amount of times stage backgrounds have been updated (taking into account pause, super pause, as well as `resetbg` stage parameter), which allows to reliably synchronize [attachedchar](#stage_info_attachedchar) actions to what's currently displayed by stage.

>Format:  
>StageTime  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = StageTime > 600
```

## <a name="triggernew_standby">Standby</a>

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

## <a name="triggernew_teamleader">TeamLeader</a>

Returns [playerno](#triggernew_playerno) of the character that is considered a team leader. In modes where only one player is controlled in particular round (*single*, *turns* and *ratio*) it will be either 1 or 2, depending on team side. In *simul* and *tag* modes, team leader is the first party member (again 1 or 2) by default, but who is considered a leader can be also dynamicaly adjusted via optional [TagIn](#sctrlnew_tagin) sctrl *leader* parameter.

Manually swapping leader changes lifebar elements assignment - leader always uses P1 lifebar elements, remaining players positions are moved accordingly, in ascending players order.

>Format:  
>TeamLeader  
>  
>Arguments:  
>none  
>  
>Return type:  
>boolean int (1 or 0)  

```ini
trigger1 = TeamLeader = PlayerNo
```

## <a name="triggernew_teamsize">TeamSize</a>

Returns character's team size (for *turns* mode it returns information that was previously not obtainable, for other team modes the returned value is equivalent to using `NumPartner + 1`)

>Format:  
>TeamSize  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TeamSize = 4
```

## <a name="triggernew_timeelapsed">TimeElapsed</a>

Returns the amount of clock ticks since the battle began (0 if time is disabled). Value returned by this trigger corresponds to lifebar timer (only ticks during RoundState = 2)

>Format:  
>TimeElapsed  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TimeElapsed > 600
```

## <a name="triggernew_timeremaining">TimeRemaining</a>

Returns the amount of clock ticks until time over (-1 if time is disabled). Value returned by this trigger corresponds to lifebar timer (only ticks during RoundState = 2)

>Format:  
>TimeRemaining  
>  
>Arguments:  
>none  
>  
>Return type:  
>int  

```ini
trigger1 = TimeRemaining > 600
```

## <a name="triggernew_timetotal">TimeTotal</a>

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

# <a name="triggerchanged">Changes to triggers</a>

## <a name="triggerchanged_ailevelf">AiLevelF</a>

In Ikemen GO the AI level assigned by AI Ramping can be a float value.

``AiLevel`` still returns an integer (for compatibility reasons)

``AiLevelF`` returns the full float32 number

## <a name="triggerchanged_const">Const(constants)</a>

Returns the value of one of the player's constants. Additional float type constant variables can be set under character's CNS [Constants] section. The engine also comes with `data/common.const` file used to assign default constant variables for all characters.

Hint: New constant variables can be used to make your code easier to read by replacing confusing numbers (like helper ID, states etc.) with Const trigger.

```ini
trigger1 = Ishelper(Const(MyNamedHelper))
```

## <a name="triggerchanged_gethitvar">GetHitVar</a>

### <a name="triggerchanged_gethitvar_attr">attr</a>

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
* Standing Super Attack = 513
* Crouching Super Attack = 514
* Aerial Super Attack = 516
* Standing Super Throw = 1025
* Crouching Super Throw = 1026
* Aerial Super Throw = 1028
* Standing Super Projectile = 2049
* Crouching Super Projectile = 2050
* Aerial Super Projectile = 2052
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

### <a name="triggerchanged_gethitvar_dizzypoints">dizzypoints</a>

Returns last HitDef `dizzypoints` value. (int)

### <a name="triggerchanged_gethitvar_guardpoints">guardpoints</a>

Returns last HitDef `guardpoints` value. (int)

### <a name="triggerchanged_gethitvar_id">id</a>

Returns ID of the last attacker that applied HitDef. (int)

### <a name="triggerchanged_gethitvar_playerno">playerno</a>

Returns [PlayerNo](#triggernew_playerno) of the last attacker that applied HitDef. (int)

### <a name="triggerchanged_gethitvar_redlife">redlife</a>

Returns last HitDef `redlife` value. (int)

### <a name="triggerchanged_gethitvar_score">score</a>

Returns last HitDef `score` value. (float)

## <a name="triggerchanged_roundstate">RoundState = -1</a>

RoundState returns -1 during victory and continue screens.

## <a name="triggerchanged_teammode">TeamMode = Tag</a>

Now TeamMode can also return "Tag".

```ini
trigger1 = TeamMode = Tag
```

## <a name="triggerchanged_win">Win *(more win types support)*</a>

Win sctrl can be now suffixed also with "Special" and "Hyper" to return true only when the round has been won by a special or hyper attack, respectively.

# <a name="char">Character features</a>

## <a name="char_cns">Character CNS</a>

### <a name="char_cns_constants">[Constants]</a>

Ikemen GO allows to set unlimited amount of new constant variables that are detectable by `Const` trigger. They can be declared in character's CNS (file referenced as `cns` in character's DEF file), under optional [Constants] section. Character's constant variables overwrite default constant variables assigned via `data/common.const` file. Constant variable names should not have spaces and brackets.

```ini
[Constants]
AnimCrouchToStand = 12
```

### <a name="char_cns_data">[Data]</a>

#### <a name="char_cns_data_dizzypoints">dizzypoints</a>

Amount of Dizzy Points to start with (defaults to Life)

#### <a name="char_cns_data_guardpoints">guardpoints</a>

Amount of Guard Points to start with (defaults to Life)

### <a name="char_cns_remappreset">[RemapPreset X]</a>

Ikemen GO allows remapping player's sprites via [RemapSprite](#sctrlnew_remapsprite) state controller. *[RemapPreset X]* sections, declared in character's CNS (file referenced as `cns` in character's DEF file), alongside other constant groups, can be used to prepare multiple sprite remaps beforehand and use them all at once. There can be multiple *[RemapPreset X]* sections in cns file, `X` is the name of the preset.

Remap declaration uses the following syntax: `src_spr_grp,src_spr_item = dst_spr_grp, dst_spr_item`
Notice the lack of whitespace between *src_spr_grp* and *src_spr_item*.

```ini
[RemapPreset Claw]
5000,0 = 5000,100
5071,10 = 5071,110
5071,20 = 5071,120

[RemapPreset ClawAndMask]
5000,0 = 5000,200
5071,10 = 5071,210
5071,20 = 5071,220
```

## <a name="char_def">Character DEF</a>

### <a name="char_def_files">[Files]</a>

#### <a name="char_def_files_movelist">Movelist</a>

Ikemen GO Pause menu allows viewing [character's commands](#misc_movelists) during the game. The command data has to be assigned via character's DEF file, under *[Files]* section, using new `movelist` file type (recommended file extension: `dat`).

### <a name="char_def_info">[Info]</a>

#### <a name="char_def_info_lifebarname">LifebarName</a>

Name of character to display on lifebar (DisplayName is used by default, if LifebarName is not specified)

#### <a name="char_def_info_portraitscale">PortraitScale</a>

Specify the display magnification of the portrait for screenpack rendering (overwrittes localcoord-compliant display magnification)

### <a name="char_def_map">[Map]</a>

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

The map can be recognized by a `Map` trigger and its value can be modified or set by `MapSet` and `MapAdd` state controllers.

# <a name="stage">Stage features</a>

## <a name="stage_background">Background definition</a>

### <a name="stage_background_autoresizeparallax">AutoResizeParallax</a>

BG layer parameter. Specifies whether to automatically correct the parallax size by IKEMEN when zooming out. 1 if omitted.
By specifying ZoomDelta after setting this to 0, you can reproduce the same behavior as when parallax zoomed out with MUGEN 1.1.

### <a name="stage_background_zoomscaledelta">ZoomScaleDelta</a>

BG layer parameter. ZoomDelta can be reverse-corrected. The main use is to reverse the correction of the image ratio when zooming out.
It is also possible to read two values, x and y, and omit each and apply reverse correction to only one of them.

### <a name="stage_background_xbottomzoomdelta">XBottomZoomDelta</a>

BG layer parameter. Specifies the X scale reduction ratio of the bottom of the image when zooming out. 1 if omitted.
Does not work unless AutoResizeParallax is 1.
Measures against the phenomenon where the X scale on the bottom becomes abnormally small and freezes when it is severely zoomed out on a stage using 3D parallax.
Since this phenomenon is a correct operation in the specification, a new parameter has been added to enable countermeasures by description.

## <a name="stage_info">[Info]</a>

### <a name="stage_info_attachedchar">AttachedChar</a>

The character with the specified path appears as the character on the stage side. The main use is to allow stages to realize functions that cannot be implemented with stage DEF file alone.

This extra character is not taken into account for anything match related (not rendering lifebar, doesn't have to be beaten to finish the round, is not killable, is not part of P1 or P2 team). `TeamSide` trigger returns 0 for this character.

Hint: Use `AssertSpecial` sctrl in order to turn the attached character invisible and/or make it not affecting the camera/pushboxes.

### <a name="stage_info_roundxdef">RoundXDef</a>

`RoundXDef` parameters can be used to preload more than 1 stage before match and swap to it at particular round. *X* in parameter name refers to round number and the parameter points to stage DEF file. Data read from `RoundXDef`, `AttachedChar` and music parameters is not read again by stages preloaded via `RoundXDef` parameter - they use parameter values from the main stage instead. Last loaded stage remains if next round doesn't have `RoundXDef` parameter assigned.

Hint: The main stage itself can be either normal stage (in such case assigning `round1def` parameter doesn't make much sense) or a shell for example only with *[Info]* and *[Music]* sections, if it's meant to be used just to load particular `RoundXDef` parameters combination.

*Example:*

```ini
round1def = stages/kfm.def
round2def = stages/kfm_evenning.def
round3def = stages/kfm_night.def
```

### <a name="stage_info_roundloop">RoundLoop</a>

If set to 1, main stage, as well as stages loaded via [RoundXDef](#stage_info_roundxdef) parameters, will show up in ascending order (regardless of round numbers assigned in `RoundXDef` parameters), looped over if needed.

## <a name="stage_music">[Music]</a>

### <a name="stage_music_bgmusicalt">bgmusic.alt</a>

Like bgmusic but refers to track that should trigger after first round.  This feature can be expanded via select.def musicalt character and stage parameters.

Optional adjustments:
* `bgmtrigger.alt`: 0 = music triggers in any round other then the first one, 1 = music limited to final round
* `bgmloopstart.alt`
* `bgmloopend.alt`
* `bgmvalume.alt`

### <a name="stage_music_bgmusiclife">bgmusic.life</a>

Like bgmusic but refers to track that should trigger when the character's life reaches certain percentage value. This feature can be expanded via select.def musiclife character and stage parameters.

Optional adjustments:
* `bgmratio.life`: percentage of life that should trigger bgmusic.life track (30% by default)
* `bgmtrigger.life`: 0 = music triggers only when character is at risk of being eliminated (there won't be next round when he/she lose), 1 = music triggers in all rounds
* `bgmloopstart.life`
* `bgmloopend.life`
* `bgmvalume.life`

### <a name="stage_music_bgmusicvictory">bgmusic.victory</a>

Like bgmusic but refers to track that should trigger right after the final round K.O. and continue throughout the victory screen. This feature can be expanded via select.def musicvictory character and stage parameters.

Optional adjustments:
* `bgmloopstart.victory`
* `bgmloopend.victory`
* `bgmvalume.victory`

## <a name="stage_playerinfo">[PlayerInfo]</a>

### <a name="stage_playerinfo_p1p3dist">p1p3dist</a>

* `p1p3dist`: specifies amount of pixels between team members at the round start (the value automatically takes stage localcoord into account) (default: 25)

## <a name="stage_stageinfo">[StageInfo]</a>

### <a name="stage_stageinfo_portraitscale">PortraitScale</a>

Specify the display magnification of the portrait for screenpack rendering (overwrittes localcoord-compliant display magnification)

# <a name="lifebar">Lifebar features</a>

## <a name="lifebar_existing">Changes to existing sections</a>

### <a name="lifebar_existing_all">*(all sections)*</a>

#### <a name="lifebar_existing_all_layerno">layerno = -1</a>

`layerno` is element that lets you set the layer to which the display element will be drawn on. 0 is in front of the background, but behind the players. 1 is in front of the players, but behind the foreground. 2 is in front of the foreground. The default is 0 in most cases.

Ikemen GO adds support for additional layerno = -1, which works just like layerno = 0, but is rendered before it. With proper usage of this layer you should be able to change rendering order of various lifebar groups and elements (for example rendering faces below life gauge), without affecting how the lifebar is drawn in relation to players.

#### <a name="lifebar_existing_all_palfx">PalFX</a>

Similarly to [PalFX state controller](http://www.elecbyte.com/mugendocs/sctrls.html#palfx) lifebar `anim` and `spr` elements can have temporary or permanent effects applied to their palettes via `palfx` element types:
* `palfx.time`: *duration*: specifies the number of ticks that the palette effects should last (default: -1 - infinite)
* `palfx.add`: *add_r*, *add_g*, *add_b*: see below
* `palfx.mul`: *mul_r*, *mul_g*, *mul_b*: each add component is added to the appropriate component of the palette, and the result is multiplied by the appropriate mul component divided by 256 (default: no change, i.e. add = 0,0,0 and mul = 256,256,256)
* `palfx.sinadd`: *ampl_r*, *ampl_g*, *ampl_b*, *period*: creates an additional sine-wave palette addition effect (period specifies the period of the sine wave in game ticks, and the amplitude parameters control the amplitude of the sine wave for the respective components)
* `palfx.invertall`: if non-zero, then the colors in the palette will be inverted (applied before effects of add and mul), creating a "film negative" effect (default: 0)
* `palfx.color`: this affects the color level of the palette (applied before invertall, add and mul) - if value is 0, the palette will be greyscale; if value is 256, there is no change in palette; values in between will have an intermediate effect (default: 256, range 0 to 256)

Hint: When it comes to lifebars the main use case of palfx is adjusting palette without need to duplicate sprites to do so.

*Example:*

```ini
p1.front90.palfx.mul = 250,224,120
```

#### <a name="lifebar_existing_all_top">Top layer</a>

All sections that have access to background elements rendering (`bg`, `bg0` etc.) also support additional `top` layer rendered on top of other elements from the same layerno.

### <a name="lifebar_existing_combo">[Combo]</a>

#### <a name="lifebar_existing_combo_value">Damage and percentage value</a>

`teamX.text.text` can display following data:
* `%i`: combo count (already existed in mugen)
* `%d`: combo damage (integer value returning total combo damage up to this point)
* `%p`: combo damage percentage in relation to max life

Combo percentage value can be formatted using following new parameters:
* `format.decimal.places`: how many decimal places should the percentage damage be rounded to (0 means no decimal point will be shown at all)
* `format.decimal.separator`: what symbol should be used to separate decimal points of the value

#### <a name="lifebar_existing_combo_speed">Unhardcoded show/hide speed</a>

* `teamX.showspeed`: text showing up speed (1 = instant)
* `teamX.hidespeed`: text hiding speed (the larger value, the faster speed)

### <a name="lifebar_existing_face">[Face] *(all variants)*</a>

#### <a name="lifebar_existing_face_draworder">Draw order</a>

`pX.draworder`: order in which pX elements are rendered (1-8)

#### <a name="lifebar_existing_face_ko">KO overlay</a>

`pX.ko`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

Works just like turns mode *pX.teammate.ko* (overlay rendered on top of defeated party member)

### <a name="lifebar_existing_info">[Info]</a>

#### <a name="lifebar_existing_info_localcoord">localcoord</a>

`localcoord`: local coordinate space width and height (default: same as screenpack localcoord)

### <a name="lifebar_existing_lifebar">[Lifebar] *(all variants)*</a>

#### <a name="lifebar_existing_lifebar_draworder">Draw order</a>

`pX.draworder`: order in which pX elements are rendered (1-8)

#### <a name="lifebar_existing_lifebar_shift">Front / mid element shifting</a>

Parameters used for shifting from one spr/anim (*front* and *mid* element) into another spr/anim (*shift* element), depending on amount of life (done by automatically adjusting trans addalpha values of *shift* element rendered on top of *front* and *mid* element)

* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `mid.shift`: set to 1 to make the shift element also affect mid element (default: 0)

#### <a name="lifebar_existing_lifebar_value">Life value</a>

* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
* `pX.value.text` element that adjusts the displayed string, accepts following variables:
`%d` = life value, `%p` = percentage life value

#### <a name="lifebar_existing_lifebar_front">Multiple front elements</a>

*front* element can store additional value in its name, using following format:

`front<life_percentage>`

spr / anim added like this replaces default *front* element, if life percentage is higher or equals the *\<life_percentage\>*. For example *pX.front90.spr* means that lifebar will use sprite/animation assigned by this element if player's health ratio is between 90-100%, otherwise default *pX.front* element is used. There can be multiple spr/anim assignments with extra value (no hard limits).

#### <a name="lifebar_existing_lifebar_redlife">Red Life</a>

`pX.red`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

Controls Red Life bar visuals. If enabled, the bar is rendered at the bottom (below `mid` and `front` elements)

*red* element can store additional value in its name, using following format:

`red<redlife_value>`

spr / anim added like this replaces default *red* element, if red life value is higher or equals the *\<redlife_value\>*. For example *pX.red100.spr* means that red life will use sprite/animation assigned by this element if player's red life reaches 100, otherwise default *pX.red* element is used. There can be multiple spr/anim assignments with extra value (no hard limits).

#### <a name="lifebar_existing_lifebar_depleting">Unhardcoded Life depleting behavior</a>

* `mid.freeze`: 0 disables mid element wait during gethit/combo (default: 1)
* `mid.delay` frames before mid element starts decreasing (default: 30)
* `mid.mult` moving relation between mid value and life (default: 1.0)
* `mid.steps` mid value decreasing steps (default: 8)

### <a name="lifebar_existing_name">[Name] *(all variants)*</a>

#### <a name="lifebar_existing_name_draworder">Draw order</a>

`pX.draworder`: order in which pX elements are rendered (1-8)

### <a name="lifebar_existing_powerbar">[Powerbar] *(all variants)*</a>

#### <a name="lifebar_existing_powerbar_draworder">Draw order</a>

`pX.draworder`: order in which pX elements are rendered (1-8)

#### <a name="lifebar_existing_powerbar_shift">Front / mid element shifting</a>

Parameters used for shifting from one spr/anim (*front* and *mid* element) into another spr/anim (*shift* element), depending on amount of power (done by automatically adjusting trans addalpha values of *shift* element rendered on top of *front* and *mid* element)

* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `mid.shift`: set to 1 to make the shift element also affect mid element (default: 0)

#### <a name="lifebar_existing_powerbar_front">Multiple front elements</a>

*front* element can store additional value in its name, using following format:

`front<power_value>`

spr / anim added like this replaces default *front* element, if power value is higher or equals the *\<power_value\>*. For example *pX.front3000.spr* means that powerbar will use sprite/animation assigned by this element if player's power reaches level 3 (3000), otherwise default *pX.front* element is used. There can be multiple spr/anim assignments with extra value (no hard limits).

#### <a name="lifebar_existing_powerbar_value">Power value</a>

* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
* `pX.value.text` element that adjusts the displayed string, accepts following variables:
`%d` = power value, `%p` = percentage power value

#### <a name="lifebar_existing_powerbar_levelbars">Separate bar for each power level</a>

* `pX.levelbars`: 1 changes single bar design into separate bars for each power level (default: 0)

### <a name="lifebar_existing_round">[Round]</a>

#### <a name="lifebar_existing_round_defaultsound">Default sound for round start</a>

In Mugen `round.default.snd` assignment didn't work at all. In Ikemen GO it will trigger once there are no more valid 'roundX.snd' sound assignments that match the current round number.

#### <a name="lifebar_existing_round_final">Final round element</a>

If exists, `round.final.` assignment will trigger in the final round instead of 'roundX.' assignment.

#### <a name="lifebar_existing_round_powerbarsound"> Powerbar sound assignment for each player</a>

`levelX.snd` parameter from [Powerbar] section now supports `pX.` prefix in order to optionally differentiate sounds among players (or to disable them for particular player) by assigning dummy sound entry).

#### <a name="lifebar_existing_round_slowdown">Unhardcoded KO slowdown</a>

* `slow.fadetime`: KO slowdown fade length (default: 75% of `slow.time`)
* `slow.speed`: KO slowdown game speed adjustment (default: 0.25)

Example:

```ini
slow.time = 60
slow.speed = 0.25
slow.fadetime = 45
```
It works as follows: KO slowdown starts as soon as the opponent team is defeated. Total KO slowdown duation is equal *slow.time* amount of frames (60). The game speed is multiplied by *slow.speed* value (25%), which in this example lasts for 15 frames (with default speed affected by *slow.speed* it ends up being 1s), and than is linearly restored to 100% of the original speed in the duration of *slow.fadetime* (45 frames).

#### <a name="lifebar_existing_round_fade">Unhardcoded match fade</a>

* `fadein.time`: round start fade time (default: 30)
* `fadein.col`: round start fade color (default: 0,0,0)
* `fadeout.time`: round end fade time (default: 30, extends `over.time` if `fadeout.time` is longer)
* `fadeout.col`: round end fade color (default: 0,0,0)
* `shutter.time`: skip intro fade time (default: 15, whole anim is twice as long)
* `shutter.col`: skip intro fade color (default: 0,0,0)

#### <a name="lifebar_existing_round_callfight">Unhardcoded time before fight is called</a>

In mugen time between `round` element is triggered and the `fight` is called is hardcoded to 60 frames. In Ikemen GO this value can be adjusted viafollowing parameter:
* `callfight.time`: time to wait before starting fight (default: 60)

#### <a name="lifebar_existing_round_wintype">Win type events</a>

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

### <a name="lifebar_existing_simulface">[Simul Face]</a>

#### <a name="lifebar_existing_simulface_8">Up to 8 faces for simul mode</a>

Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Face] section.

### <a name="lifebar_existing_simulname">[Simul Name]</a>

#### <a name="lifebar_existing_simulname_8">Up to 8 names for simul mode</a>

Support for `p5`, `p6`, `p7`, `p8` parameters assignment in existing [Simul Name] section.

### <a name="lifebar_existing_time">[Time]</a>

#### <a name="lifebar_existing_time_fonts">Multiple fonts</a>

*counter.font* element can store additional value in its name, using following format:

`counter<time_value>.font`

font assigned like this replaces default *counter.font* element, if round time is higher or equals the *\<time_value\>*. For example *counter10.font* means that counter element will use this font if round time is equal or less than 10s, otherwise default *counter.font* element is used. There can be multiple font assignments with extra value (no hard limits). Use *counter-1.font* to assign font to display when round time is disabled.

## <a name="lifebar_new">New lifebar DEF file sections</a>

### <a name="lifebar_new_action">[Action]</a>

Definition parameters for displaying text/sprites/anims messages called by [LifebarAction](#sctrlnew_lifebaraction) state controller.

Supported parameters: (in all cases *teamX* refers to team side - *team1* / *team2*)
* `teamX.pos`: coords to show
* `teamX.spacing`: spacing between messages
* `teamX.start.x`: starting x-coords
* `teamX.bg`: message background element spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `teamX.front.offset`: front element (image called via sctrl) offset
* `teamX.front.scale`: front element scale
* `teamX.text`: followed by usual suffixes to control font and layout settings
* `teamX.displaytime`: time to show text
* `teamX.showspeed`: message showing up speed (1 = instant)
* `teamX.hidespeed`: message hiding speed (the larger value, the faster speed)

Refer to *data/fight.def* file for a working example.

### <a name="lifebar_new_ailevel">[AILevel]</a>

Controls score counter element rendering (used by default in modes like Arcade, Versus, Score Challenge). Supported parameters:
* `pX.pos`
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `pX.text`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.text.text` element that adjusts the displayed string, accepts following variables:
  `%s` = AI level value (from 1 to 8), `%p`= AI level displayed as percentage of the max value
* `format.decimal.places`: to how many decimal places should the AI level be rounded to (0 means no decimal point will be shown at all)
* `format.decimal.separator`: what symbol should be used to separate decimal points of the value

where `pX` is p1 and/or p2, depending on which side should have AI Level value rendered.

### <a name="lifebar_new_challenger">[Challenger]</a>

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

### <a name="lifebar_new_guardbar">[Guardbar]</a>

Controls guard bar rendering (needs to be enabled in options to show up). Supported parameters: (refer to PowerBar comments for details)

* `pX.draworder`: order in which pX elements are rendered (1-8)
* `pX.pos`: x, y coordinates
* `pX.bg0`, `pX.bg1`, `pX.bg2`, `pX.mid`, `pX.front`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *front* element can store additional value in its name, using following format: 
  `front<guardpoints_percentage>`
spr / anim added like this replaces default *front* element, if guard points percentage is higher or equals the *\<guardpoints_percentage\>*
* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.value.text` element that adjusts the displayed string, accepts following variables:
   `%d` = guard points value, `%p` = percantage guard points
* `pX.range.x`: range values
* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *pX.shift* parameter is used for shifting from one spr/anim (*front* element) into another spr/anim (*shift* element), depending on amount of guard points (done by automatically adjusting trans addalpha values of *shift* element rendered on top of *front* element)

### <a name="lifebar_new_match">[Match]</a>

Controls match number element rendering (used by default in modes like Survival, VS 100 Kumite, Boss Rush). Supported parameters:
* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
`text.text` element that adjusts the displayed string, accepts following variables:
  `%s` = match number

### <a name="lifebar_new_mode">[Mode]</a>

Allows to render lifebar element that should be unique for particular game mode. Supported parameters:
* `modeName.pos`: x, y coordinates
* `modeName.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `modeName.text`: followed by usual suffixes to control font, displayed string, and layout settings

where `modeName` is a game mode prefix - currently supported prefixes are listed below.

### <a name="lifebar_new_ratio">[Ratio]</a>

Controls ratio mode icons rendering (visible only when ratio team mode is selected). Supported parameters:

* `pX.pos`: x, y coordinates
* `pX.levelY`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)

where: `pX` is p1 or p2 and `levelY` refers to ratio level (level1, level2, level3, level4)

### <a name="lifebar_new_score">[Score]</a>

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
### <a name="lifebar_new_simul3pface">[Simul_3P Face]</a>

Face layout for simul team mode consisting of 3 players, replacing [Simul Face], if present.

### <a name="lifebar_new_simul4pface">[Simul_4P Face]</a>

Face layout for simul team mode consisting of at least 4 players, replacing [Simul Face], if present.

### <a name="lifebar_new_simul3plifebar">[Simul_3P Lifebar]</a>

Lifebar layout for simul team mode consisting of 3 players, replacing [Simul Lifebar], if present.

### <a name="lifebar_new_simul4plifebar">[Simul_4P Lifebar]</a>

Lifebar layout for simul team mode consisting of at least 4 players, replacing [Simul Lifebar], if present.

### <a name="lifebar_new_simul3pname">[Simul_3P Name]</a>

Name layout for simul team mode consisting of 3 players, replacing [Simul Name], if present.

### <a name="lifebar_new_simul4pname">[Simul_4P Name]</a>

Name layout for simul team mode consisting of at least 4 players, replacing [Simul Name], if present.

### <a name="lifebar_new_simulpowerbar">[Simul Powerbar]</a>

Powerbar layout for simul team mode, replacing [Powerbar], if present.

### <a name="lifebar_new_simul3ppowerbar">[Simul_3P Powerbar]</a>

Powerbar layout for simul team mode consisting of 3 players, replacing [Simul Powerbar], if present.

### <a name="lifebar_new_simul4ppowerbar">[Simul_4P Powerbar]</a>

Powerbar layout for simul team mode consisting of at least 4 players, replacing [Simul Powerbar], if present.

### <a name="lifebar_new_simulguardbar">[Simul Guardbar]</a>

Guardbar layout for simul team mode, replacing [Guardbar], if present.

### <a name="lifebar_new_simul3pguardbar">[Simul_3P Guardbar]</a>

Guardbar layout for simul team mode consisting of 3 players, replacing [Simul Guardbar], if present.

### <a name="lifebar_new_simul4pguardbar">[Simul_4P Guardbar]</a>

Guardbar layout for simul team mode consisting of at least 4 players, replacing [Simul Guardbar], if present.

### <a name="lifebar_new_simulstunbar">[Simul Stunbar]</a>

Stunbar layout for simul team mode, replacing [Stunbar], if present.

### <a name="lifebar_new_simul3pstunbar">[Simul_3P Stunbar]</a>

Stunbar layout for simul team mode consisting of 3 players, replacing [Simul Stunbar], if present.

### <a name="lifebar_new_simul4pstunbar">[Simul_4P Stunbar]</a>

Stunbar layout for simul team mode consisting of at least 4 players, replacing [Simul Stunbar], if present.

### <a name="lifebar_new_stunbar">[Stunbar]</a>

Controls stun bar rendering (needs to be enabled in options to show up). Supported parameters: (refer to PowerBar comments for details)

* `pX.draworder`: order in which pX elements are rendered (1-8)
* `pX.pos`: x, y coordinates
* `pX.bg0`, `pX.bg1`, `pX.bg2`, `pX.mid`, `pX.front`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *front* element can store additional value in its name, using following format: 
  `front<dizzypoints_percentage>`
spr / anim added like this replaces default *front* element, if dizzy points percentage is higher or equals the *\<dizzypoints_percentage\>*
* `pX.value`: followed by usual suffixes to control font, displayed string, and layout settings
  `pX.value.text` element that adjusts the displayed string, accepts following variables:
   `%d` = dizzy points value, `%p` = percantage dizzy points
* `pX.range.x`: range values
* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
  *pX.shift* parameter is used for shifting from one spr/anim (*front* element) into another spr/anim (*shift* element), depending on amount of dizzy points (done by automatically adjusting trans addalpha values of *shift* element rendered on top of *front* element)

### <a name="lifebar_new_tagface">[Tag Face]</a>

Face layout for tag team mode, replacing [Simul Face], if present.

### <a name="lifebar_new_tag3pface">[Tag_3P Face]</a>

Face layout for tag team mode consisting of 3 players, replacing [Simul Face], if present.

### <a name="lifebar_new_tag4pface">[Tag_4P Face]</a>

Face layout for tag team mode consisting of at least 4 players, replacing [Simul Face], if present.

### <a name="lifebar_new_taglifebar">[Tag Lifebar]</a>

Lifebar layout for tag team mode, replacing [Simul Lifebar], if present.

### <a name="lifebar_new_tag3plifebar">[Tag_3P Lifebar]</a>

Lifebar layout for tag team mode consisting of 3 players, replacing [Tag Lifebar], if present.

### <a name="lifebar_new_tag4plifebar">[Tag_4P Lifebar]</a>

Lifebar layout for tag team mode consisting of at least 4 players, replacing [Tag Lifebar], if present.

### <a name="lifebar_new_tagname">[Tag Name]</a>

Name layout for tag team mode, replacing [Simul Name], if present.

### <a name="lifebar_new_tag3pname">[Tag_3P Name]</a>

Name layout for tag team mode consisting of 3 players, replacing [Tag Name], if present.

### <a name="lifebar_new_tag4pname">[Tag_4P Name]</a>

Name layout for tag team mode consisting of at least 4 players, replacing [Tag Name], if present.

### <a name="lifebar_new_tagpowerbar">[Tag Powerbar]</a>

Powerbar layout for tag team mode, replacing [Powerbar], if present.

### <a name="lifebar_new_tag3ppowerbar">[Tag_3P Powerbar]</a>

Powerbar layout for tag team mode consisting of 3 players, replacing [Tag Powerbar], if present.

### <a name="lifebar_new_tag4ppowerbar">[Tag_4P Powerbar]</a>

Powerbar layout for tag team mode consisting of at least 4 players, replacing [Tag Powerbar], if present.

### <a name="lifebar_new_tagguardbar">[Tag Guardbar]</a>

Guardbar layout for tag team mode, replacing [Guardbar], if present.

### <a name="lifebar_new_tag3pguardbar">[Tag_3P Guardbar]</a>

Guardbar layout for tag team mode consisting of 3 players, replacing [Tag Guardbar], if present.

### <a name="lifebar_new_tag4pguardbar">[Tag_4P Guardbar]</a>

Guardbar layout for tag team mode consisting of at least 4 players, replacing [Tag Guardbar], if present.

### <a name="lifebar_new_tagstunbar">[Tag Stunbar]</a>

Stunbar layout for tag team mode, replacing [Stunbar], if present.

### <a name="lifebar_new_tag3pstunbar">[Tag_3P Stunbar]</a>

Stunbar layout for tag team mode consisting of 3 players, replacing [Tag Stunbar], if present.

### <a name="lifebar_new_tag4pstunbar">[Tag_4P Stunbar]</a>

Stunbar layout for tag team mode consisting of at least 4 players, replacing [Tag Stunbar], if present.

### <a name="lifebar_new_turnspowerbar">[Turns Powerbar]</a>

Powerbar layout for turns team mode, replacing [Powerbar], if present.

### <a name="lifebar_new_turnsguardbar">[Turns Guardbar]</a>

Guardbar layout for turns team mode, replacing [Guardbar], if present.

### <a name="lifebar_new_turnsstunbar">[Turns Stunbar]</a>

Stunbar layout for turns team mode, replacing [Stunbar], if present.

### <a name="lifebar_new_timer">[Timer]</a>

Controls timer element rendering (used by default in modes like Time Attack and Time Challenge). Supported parameters:

* `pos`: x, y coordinates
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, layerno, scale)
* `text`: followed by usual suffixes to control font, displayed string, and layout settings
  `text.text` element that adjusts the displayed string, accepts following variables:
   `%m` = minutes, `%s` = seconds, `%x` = milliseconds

# <a name="motif">Motif features</a>

## <a name="motif_parameters">New parameters</a>

There are MANY new motif parameters, but these won't be documented until the engine stabilize feature-wise. Until then everything related to these parameter may change without notice.

## <a name="motif_order">Disabling elements, adjusting order</a>

All `itemname` elements that existed in mugen and are also enabled by default in ikemen, can be disabled by adding their respective parameter without value assignment in screenpack DEF file. Order in which menu items are displayed can be changed by adjusting itemname order in the screenpack.

All new game and team modes added by Ikemen GO use empty itemname by default (which means they won't be rendered at all, unless motif creator add their respective itemnames into screenpack DEF file).

## <a name="motif_submenus">Grouping elements, submenus</a>

Ikemen GO uses flexible submenu grouping system for main menu and option items (backward compatible with mugen screenpacks). General syntax looks as follows:
``` ini
menu.itemname.optional_submenus.item = "displayed text"
```
where:
* `optional_submenus`: combination of 1 or more strings, separated by dots, where each of them refers to additional level of nested menus. For example *menu.itemname.menuextras = "EXTRAS"* means we're displaying EXTRAS option on the screen (in this case right on the main menu) that opens up additional submenu with items using *menuextras* as a prefix, e.g. *menu.itemname.menuextras.freebattle*

* `item`: strings used to start modes, change settings and control menus. Below list contains all item names that are reserved by the engine.
  
  **Main Menu**
  
  * `arcade`: Arcade Mode
  * `teamarcade`: Team Arcade
  * `teamcoop`: Team Cooperative
  * `versus`: Versus Mode  
  * `teamversus`: Team Versus
  * `versuscoop`: Versus Cooperative
  * `freebattle`: Quick Match
  * `storymode`: Story Mode
  * `serverhost`: Host Game
  * `serverjoin`: Join Game (reserved submenu)
  * `server`: opened automatically by serverhost/serverjoin (reserved submenu)
  * `joinadd`: New IP Address
  * `netplayversus`: Online Versus
  * `netplayteamcoop`: Online Cooperative
  * `netplaysurvivalcoop`: Online Survival
  * `tournament`: Tournament Mode (reserved, not implemented yet)
  * `training`: Training Mode
  * `trials`: Trials Mode (reserved, not implemented yet)
  * `timeattack`: Time Attack
  * `survival`: Survival
  * `survivalcoop`: Survival Cooperative
  * `bossrush`: Boss Rush
  * `vs100kumite`: VS 100 Kumite
  * `timechallenge`: Time Challenge
  * `scorechallenge`: Score Challenge
  * `bonusgames`: Bonus Games (reserved submenu)
  * `watch`: Watch Mode
  * `randomtest`: Endless Watch
  * `replay`: Replay
  * `options`: Options
  * `back`: Back to previous menu
  * `exit`: Exit the game
  * `bonus`: used internally (reserved)
  * `connect`: used internally (reserved)

  **Options**
  
  * `difficulty`: Difficulty Level
  * `roundtime`: Time Limit
  * `lifemul`: Life
  * `singlevsteamlife`: Single VS Team Life
  * `gamespeed`: Game Speed
  * `roundsnumsingle`: Rounds to Win (Single)
  * `maxdrawgames`: Max Draw Games
  * `credits`: Credits
  * `aipalette`: AI Palette
  * `airamping`: AI Ramping
  * `quickcontinue`: Quick Continue
  * `autoguard`: Auto-Guard
  * `stunbar`: Dizzy
  * `guardbar`: Guard Break
  * `redlifebar`: Red Life
  * `teamduplicates`: Team Duplicates
  * `teamlifeshare`: Team Life Share
  * `teampowershare`: Team Power Share
  * `roundsnumtag`: Rounds to Win (Tag)
  * `losekotag`: Partner KOed Lose
  * `mintag`: Min Tag Chars
  * `maxtag`: Max Tag Chars
  * `roundsnumsimul`: Rounds to Win (Simul)
  * `losekosimul`: Player KOed Lose
  * `minsimul`: Min Simul Chars
  * `maxsimul`: Max Simul Chars
  * `turnsrecoverybase`: Turns Recovery Base
  * `turnsrecoverybonus`: Turns Recovery Bonus
  * `minturns`: Min Turns Chars
  * `maxturns`: Max Turns Chars
  * `ratiorecoverybase`: Ratio Recovery Base
  * `ratiorecoverybonus`: Ratio Recovery Bonus
  * `ratio1life, ratio2life, ratio3life, ratio4life`: Ratio life adjustment
  * `ratio1attack, ratio2attack, ratio3attack, ratio4attack`: Ratio damage adjustment
  * `resolution`: Resolution (reserved submenu)
  * `resolution.WxH`: Resolution is assigned based on values used in itemname suffix (e.g. 320x240)
  * `resolution.customres`: Allows to set custom resolution by typing in values
  * `fullscreen`: Fullscreen
  * `vretrace`: VSync
  * `msaa`: MSAA
  * `shaders`: Shaders (reserved submenu, this list is populated automatically with shaders existing in *external/shaders* directory)
  * `noshader`: Disables selected shader
  * `mastervolume`: Master Volume
  * `bgmvolume`: BGM Volume
  * `sfxvolume`: SFX Volume
  * `audioducking`: Audio Ducking
  * `keyboard`: Key Config
  * `gamepad`: Joystick Config
  * `players`: Max Players
  * `inputdefault`: Resets Key/Joystick settings
  * `debugkeys`: Debug Keys
  * `helpermax`: HelperMax
  * `projectilemax`: PlayerProjectileMax
  * `explodmax`: ExplodMax
  * `afterimagemax`: AfterImageMax
  * `portchange`: Port Change
  * `default`: Default Values
  * `empty`: empty line (additional space between options)
  * `back`: Back to previous menu
  * `savereturn`: Save and Return
  * `return`: Return Without Saving

  **Pause menu**

  * `keyboard`: Key Config
  * `gamepad`: Joystick Config
  * `inputdefault`: Resets Key/Joystick settings
  * `commandlist`: Movelists
  * `reset`: Round Reset
  * `reload`: Rematch
  * `characterchange`: Back to select screen
  * `exit`: Back to main menu
  * `back`: Back to previous menu

You can mix and move items into different submenus (including nested ones) without any limitations. Order in which menu items will show up on the screen depends on their order in screenpack DEF file. Submenus should be declared before parameters referring to items grouped inside those menus. For Main Menu, if there is only 1 valid option in submenu (*back* item doesn't count) then that option will be triggered, skipping the submenu display. Itemnames added via external modules also work with this system.

Refer to default system.def file distributed with engine for example how to use submenus in your screenpack.

## <a name="motif_select">select.def parameters and options</a>

Refer to default select.def file distributed with engine for details and guides regarding new character and stage parameters, as well as new modes options that can be set via select.def.

# <a name="misc">Misc. Info</a>

## <a name="misc_zoomdelta">About ZoomDelta on stage</a>

Two items of Zoomdelta are not read by MUGEN1.1, but here they are processed as Zoomdelta in the Y direction.
If omitted, the same value as 1 item is entered and the same processing as MUGEN1.1 is performed.

## <a name="misc_sin">About BGctrl SinY and SinX</a>

MUGEN1.1 has a bug that BGctrl's SinY and SinX ignore the looptime of BGCtrlDef.
Therefore, in IKEMEN GO, the movement of SinY and SinX on the stage assuming MUGEN 1.1 may be strange.
This can be dealt with by combining the BGCtrlDef looptime and the SinY or SinX Value 2 items (cycle).

## <a name="misc_angle">About Explod XAngle and YAngle</a>

In MUGEN1.1, if this is used, the viewing angle works slightly, so the image is arbitrarily distorted depending on the position,
but IKEMEN GO does not have this distortion because it is drawn in orthographic projection.
At the moment, we can't confirm the character that makes the effect strange by eliminating this distortion,
and I think that it is better to use this specification because I think it is easier for the producer to make it without distortion.

## <a name="misc_arcs">Arcade Paths / Story Mode</a>

By default mugen and ikemen go offers rather simplistic classic arcade mode. While this system allows one to recreate more traditional fighting game arcade mode paths like SF2's, Mugen's flexibility isn't really reflected in this - arcade mode restricts you to either only single opponent, simul/tag teams or turn-based teams and allows very limited customization via select.def character parameters and maxmatches settings.

This feature offers similar functionality but with much greater flexibility, thanks to premade Lua [functions](#misc_arcs_functions) and access to Lua version of CNS/ZSS style [triggers](#misc_lua_triggers). This section explains how to implement:
- custom Arcade Paths (for e.g. with rival matches, Simul battles mixed alongside Single, hidden bosses, branching paths etc.)
- Story Mode Arcs (selectable from main menu as part of Story Mode, e.g. cinematic stories where author decides exactly who the player fights as in each match, against who, with multiple storyboards displayed along the way) 

Examples below discuss designing custom arcade paths, but the only practical difference between arcade paths and story mode arcs is the fact that the latter doesn't use select screen (so there is no default p1 character, team mode, team size and swapping character after continue - which means you need to assign `launchFight` arguments for p1 side, just like you do for p2, without relying on default values).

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
launchStoryboard('chars/kfm/intro.def')
for i = 1, 6 do
	if not launchFight{} then return end
end
if not launchFight{order = 2} then return end
if not launchFight{order = 3} then return end
launchStoryboard('chars/kfm/ending.def')
```

The example above works as follows. First we're starting intro storyboard via premade function called `launchStoryboard`, than we're fighting against 6 enemies with default settings (random selection from  characters pool with order 1, random stage and so forth), followed by matches against opponents with order = 2 and order = 3. The custom arcade path is concluded with ending storyboard.

Let's say we want the final fight to be against secret boss, but only if player has not lose any round along the way (match against order = 3 character otherwise). In such case the code can look for example like this:
```lua
if consecutivewins() == 7 then
	if not launchFight{p2char = {"SuaveDude"}} then return end
else
	if not launchFight{order = 3} then return end
end
```

For more complicated conditions that can't be easily read post-match (like amount of perfect rounds etc.), you may need to either save this data during game to character variables/maps (so that it can be later read via `var` / `fvar` / `map` triggers) or run actual lua code during fight to dynamically store everything you need (see `lua` argument of launchFight function below).

Above example implementation, while functional, still needs few more additions to make it work reliably in all situations.
1. Let's say SuaveDude has the same order number as the rest of characters (which makes him valid for random selection like any other character with this order). Usually we don't want rival character to be a possible random opponent. This can be solved by using launchFight function `exclude = {list of characters to exclude}` argument.
2. Another problem is a situation when character can be changed on continue (at the same time swapping current Lua arcade path with another one). Additional `matchno()` trigger precautions are needed to ensure that we won't display the intro storyboard or fights that we've cleared already, when the new Lua file associated with particular character is read from the beginning.
3. `return` can be used at any point of the script execution, which ends the current script run. In order to mark that there are no more matches left (so that the mode should be considered "cleared") add `setMatchNo(-1)` call before returning (usually at the end of your script, since that's the natural place where basic path without branching is concluded). Only doing so will trigger end credits display as well as hiscores appending.

As a reference here is an example of code that recreates Street Fighter Alpha 3 arcade path, where Karin fights against random enemies (that are not bosses or her rivals), 2 rival matches in fifth and ninth fight, forced simul match against 2 characters at the same time, and final battle against defined boss. It will work correctly regardless of what team mode we've selected for p1 and p2 at the start and we can continue arcade progress even if the previous character has been switched to Karin at the middle of arcade run. Rival stages are not assigned in this example since we're assuming that they are already associated with particular characters via select.def parameters.
```lua
if matchno() == 1 and not continue() then
	launchStoryboard('chars/Karin/intro.def')
end

for i = matchno(), 4 do
    if not launchFight{exclude = {"Blanka", "Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 5 then
	if not launchFight{p2char = {"Blanka"}} then return end
end

for i = matchno(), 8 do
    if not launchFight{exclude = {"Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchno() == 9 then
	local ok = launchFight{
		p2char = {"Sakura"},
		exclude = {"Juni", "Juli", "Final Bison"}, --since we're not forcing single mode
	}
	if not ok then return end
end

if matchno() == 10 then
	local ok = launchFight{
		p2char = {"Juni", "Juli"}
		p2numchars = 2, --prevents appending additional chars in case of larger default team size
		p2teammode = "simul",
	}
	if not ok then return end
end

local ok = launchFight{
	p2char = {"Final Bison"},
	p2teammode = "single",
}
if not ok then return end

launchStoryboard('chars/Karin/ending.def')

setMatchNo(-1)
```

While this may seem overwhelming at first, keep in mind that usually your code can be reused among different characters with very little changes. For example adopting above Karin arcade path to [every other SFA3 character](https://streetfighter.fandom.com/wiki/List_of_rival_battles#Street_Fighter_Alpha_3) is a matter of changing rival names and in some cases removing or swapping Juni/Juli fight with Balrog (so it's not much work at all)

Once you familiarize yourself with pre-made lua functions, as well as basic Lua syntax (at least read how to declare [variables](https://www.tutorialspoint.com/lua/lua_variables.htm), use [if statements](https://www.tutorialspoint.com/lua/if_statement_in_lua.htm), [loops](https://www.tutorialspoint.com/lua/lua_loops.htm), [arrays](https://www.tutorialspoint.com/lua/lua_arrays.htm), [tables](https://www.tutorialspoint.com/lua/lua_tables.htm) and [functions](https://www.tutorialspoint.com/lua/lua_functions.htm)) you should be able to create both simple and more complicated, branching storylines with different story routes, secret bosses, multiple endings etc.

### <a name="misc_arcs_functions">Functions</a>

#### <a name="misc_arcs_functions_launchfight">launchFight</a>

>Format:  
>launchFight{args}  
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
>Lua code that will be executed each frame during match (e.g. call your custom function to store extra match data gathered via Lua version of CNS/ZSS style [triggers](#misc_lua_triggers))  

```ini
launchFight{
	p2char = {"Juni", "Juli"},
	p2numchars = 2,
	p2teammode = "simul",
	p2rounds = 1,
	roundtime = 60,
	stage = "stages/dolls.def",
}
```

#### <a name="misc_arcs_functions_launchstoryboard">launchStoryboard</a>

>Format:  
>launchStoryboard(path)  
>  
>Return:  
>*bool*  
>Returns *false* if storyboard doesn't exist, otherwise *true*  
>  
>Required arguments:  
>path of the storyboard to execute  

```ini
launchStoryboard('chars/kfm/intro.def')
```

## <a name="misc_attract">Attract mode</a>

Ikemen GO can be setup for use in coin-operated arcade cabinets. When the attract mode is enabled in screenpack, the engine goes into following loop until credit is detected:

* Logo storyboard (using *logo.storyboard* parameter from *[Files]* group)
* Intro storyboard (using *intro.storyboard* parameter from *[Files]* group)
* Demo match (defined via *[Demo Mode]* group)
* Hiscores screen (defined via *[Hiscore Info]* group)
* Start screen (defined using parameters with *start.* prefix from *[Attract Mode]* group)
* Demo match (defined via *[Demo Mode]* group)
* Hiscores screen (defined via *[Hiscore Info]* group)

Receiving credit during any of these screens (credit key is adjustable in *[Attract Mode]* group) moves us to Start screen, in which player has to press start button to exit it. At this step additional storyboard may be displayed, if it's defined under *[Attract Mode]* group (this storyboard can be used for example to display "How to play" presentation). *[Attract Mode]* group also supports all *[Title Info]* menu related parameters, which optionally allows to define more than one mode for selection. The menu screen uses the same backgrounds as start screen and is skipped if there is only 1 [menu itemname](#motif_submenus) assigned for attract mode (*arcade* by default). After these steps player can select the character in standard select screen. During match second player may interrupt the fight (parameters defined via *[Challenger Info]* group). After game over screen (either by finishing the mode or not having enough credits to continue) the engine goes back into main attract mode loop. Esc key in attract mode loop skips between screens and resets credits, instead of exiting the program.

Refer to screenpack distributed with engine for a working example of fully functional attract mode.

## <a name="misc_cmd">Command line arguments</a>

Ikemen GO accepts optional command line parameters for Quick-VS mode.

The format is (optional parameters are enclosed in square brackets):

```ini
  ./Ikemen_GO [player1 player2 [-s stage]]
```

For example, to start quick versus between players named *kfm* and *suave*, you can type:

```ini
  ./Ikemen_GO kfm suave
```

To play the same two characters in a stage named *temple*, type:


```ini
  ./Ikemen_GO kfm suave -s temple
```

You can specify exact .def files paths for both players and stage:

```ini
  ./Ikemen_GO kfm/newkfm.def suave -s stages/temple.def
```

Here is a list of all supported command line options:

Quick VS Options:
* `-p<n> <playername>`: Loads player n, eg. -p3 kfm (if missing players are loaded in order ascending)
* `-p<n>.ai <level>`: Sets player n's AI to *\<level\>*, eg. -p1.ai 8
* `-p<n>.color <col>` / `-p<n>.pal <col>`: Sets player n's palette to *\<col\>*
* `-p<n>.power <power>`: Sets player n's power to *\<power\>*
* `-p<n>.life <life>`: Sets player n's life to *\<life\>*
* `-p<n>.lifeMax <lifeMax>`: Sets player n's max life to *\<lifeMax\>*
* `-p<n>.lifeRatio <lifeRatio>`: Sets player n's [life ratio](#misc_ratio) to *\<lifeRatio\>*
* `-p<n>.attackRatio <attackRatio>`: Sets player n's [attack ratio](#misc_ratio) to *\<attackRatio\>*
* `-p<n>.dizzyPoints <dizzyPoints>`: Sets player n's [dizzy points](#misc_dizzy) to *\<dizzyPoints\>*
* `-p<n>.guardPoints <guardPoints>`: Sets player n's [guard points](#misc_guardbreak) to *\<guardPoints\>*
* `-p<n>.input <pn>`: Sets player n's controls to use *\<pn\>*'s input settings
* `-tmode1 <tmode>`: Sets p1 team mode to *\<tmode\>*
* `-tmode2 <tmode>`: Sets p2 team mode to *\<tmode\>*
* `-time <num>`: Round time (-1 to disable)
* `-rounds <num>`: Plays for *\<num\>* rounds, and then quits
* `-s <stagename>`: Loads stage *\<stagename\>*. eg. -s stages/stage0.def
* `-loadmotif`: Quick-VS started without skipping motif, chars and stage loading

General/Debug Options:
* `-h` / `-?`: Displays help screen listing some of these parameters
* `-log <logfile>`: Records match data to *\<logfile\>*
* `-r <path>` / `-rubric <path>`: Loads motif *\<path\>*. eg. -r motifdir or -r motifdir/system.def
* `-lifebar <path>`: Loads lifebar *\<path\>*. eg. -lifebar data/fight.def
* `-storyboard <path>`: Loads storyboard *\<path\>*. eg. -storyboard chars/kfm/intro.def
* `-config <path>`: Loads *\<path\>* config file. eg. -config save/config2.json
* `-stats <path>`: Loads *\<path\>* stats file. eg. -stats save/stats2.json
* `-debug`: Start the match with debug mode already enabled
* `-nojoy`: Disables joysticks
* `-nomusic`: Disables music
* `-nosound`: Disables all sound effects and music
* `-togglelifebars`: Disables display of the Life and Power bars
* `-maxpowermode`: Enables auto-refill of Power bars
* `-ailevel <level>`: Changes game difficulty setting to *\<level\>* (1-8)
* `-speed <speed>`: Changes game speed setting to *\<speed\>* (10%-200%)
* `-stresstest <frameskip>`: Stability test (AI matches at speed increased by *\<frameskip\>*)
* `-speedtest`: Speed test (match speed x100)

## <a name="misc_common">Common files</a>

Ikemen GO uses following common files, that works globally and are loaded from data directory:

* `common1.cns`: common states (already existed in mugen, but in Ikemen GO, thanks to the negative states appending feature, can have global code assign that will be used by all characters that reference this file)

* `common1.cns.zss`: the same functionality as common1.cns, but written in a ZSS language, unique to Ikemen GO (will be used by default if common1.cns is missing in data directory)

* `common.const`: common constant variable declaration (constant variables assigned via character's CNS file have priority over values assigned in this file)

* `common.snd`: common sounds (already existed in mugen, path is assigned via lifebar DEF file)

* `common.cmd`: common commands (path is adjustable via *save/config.json*)

* `common.air`: common animations using local sprites (path is adjustable via *save/config.json*)

* `fightfx.sff` and `fightfx.air`: common animations using common sprites (already existed in mugen, but here working [without limitations](#sctrlchanged_all_fightfx))

* any cns/zss file referenced in *save/config.json* `CommonStates` array: by default the engine is distributed with `action.zss`, `dizzy.zss`, `guardbreak.zss`, `rank.zss`, `score.zss`, `tag.zss` files containing global implementations of mechanics.

## <a name="misc_dizzy">Dizzy mechanics</a>

Ikemen GO offers common solution for Dizzy mechanics, often found in commercial games.

When this feature is enabled in options, character looses Dizzy Points by receiving damage. Once there are no Dizzy Points left, character goes into Dizzy state (short stun period in which they are vulnerable).

Dizzy functionality can be adjusted via `data/dizzy.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Dizzy` to 0 in character's `cns` file under [[Constants]](#char_cns_constants) section.

Exact Dizzy Points damage value can be assigned directly in HitDef, via optional `dizzypoints` parameter. If omitted, it defaults to hit_damage (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToDizzyPointsMul` specified in `data/common.const` (0 in stock file since all auto damage to Dizzy Points calculations are done from within `data/dizzy.zss` file by default, taking more factors into account)

Dizzy Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Dizzy Points to start with can be set via `dizzypoints` parameter under character's cns [Data] section. If omitted, it defaults to Life parameter.

Dizzy Points can be optionally visualized by meter, via lifebar [StunBar] section. Being strucked increases the meter (full stun meter means that the character has no Dizzy Points left and is forced to Dizzy state)

## <a name="misc_modes">Game Modes</a>

By default Ikemen GO supports following game modes:

* **Arcade Mode** (`arcade`) fight against AI-controlled opponents in a customizable arcade ladder
* **Team Arcade** (`teamarcade`) team of fighters fights against AI-controlled opponents in a customizable arcade ladder
* **Team Cooperative** (`teamcoop`) team up with other player(s) against AI-controlled opponents in a customizable arcade ladder
* **Versus Mode** (`versus`) choose a fighter to defeat a player controlled opponent
* **Team Versus** (`teamversus`) choose a team of fighters to defeat team of player controlled opponents
* **Versus Cooperative** (`versuscoop`) team up with other player(s) to defeat co-op team of player controlled opponents
* **Quick Match** (`freebattle`) practice your skills against AI controlled CPU character(s) of your choice
* **Story Mode** (`storymode`) follow story mode arcs designed for this mugen game (for this mode to show up in main menu at least 1 arc needs to be assigned under [StoryMode] group in select.def)
* **Online Versus** (`netplayversus`) choose fighter(s) to defeat online player controlled opponent(s)
* **Online Cooperative** (`netplayteamcoop`) team up with online player against AI-controlled opponents in a customizable arcade ladder
* **Online Survival** (`netplaysurvivalcoop`) defeat as many opponents as you can in a row with an online player controlled teammate
* **Training Mode** (`training`) practice special attacks and combos with training KFM by stupa
* **Time Attack** (`timeattack`) fight against AI-controlled opponents in a customizable arcade ladder, beating previous time records
* **Survival** (`survival`) defeat as many opponents as you can on a single Health Meter
* **Survival Cooperative** (`survivalcoop`) defeat as many opponents as you can with a player controlled teammate, on a single Health Meter
* **Boss Rush** (`bossrush`) defeat all bosses in a row (for this mode to show up in main menu at least 1 character needs `boss = 1` parameter set in select.def)
* **VS 100 Kumite** (`vs100kumite`) defeat as many opponents as you can in 100 successive matches
* **Time Challenge** (`timechallenge`) defeat selected opponent beating previous time record
* **Score Challenge** (`scorechallenge`) defeat selected opponent beating previous score record
* **Bonus Games** (`bonusgames`) - defeat selected bonus character (for this mode to show up in main menu at least 1 character needs `bonus = 1` parameter set in select.def)
* **Watch Mode** (`watch`) watch CPU controlled match of your choice
* **Endless Watch** (`randomtest`) watch endless CPU controlled matches (unlike demo that triggers in main menu, this mode is not completely random, matches results are saved to *save/autolevel.save* file, which grades characters AI based on how they performed against each other)
* **Replay** (`replay`) watch saved replays of your online matches
* **Options** (`options`) adjust game settings

Which modes are selectable in-game and how they are orginized is [adjustable](#motif_submenus) via screenpack.

## <a name="misc_installing">Installing and distributing</a>

**Installing the engine**

Latest Ikemen GO release is available for download at [this location](https://ci.appveyor.com/project/Windblade-GR01/ikemen-go), under `Artifacts` tab. The engine comes with sample content, so it's ready to use right after extracting it.

**Installing character and stages**

Extract downloaded characters into `chars` directory and stages into `stages` directory. Character and stages also have to be added into *select.def* file (by default located in `data/select.def`, but the path can be changed by custom motifs, read below for more information)

Refer to default *select.def* file distributed with engine for detailed information how to add character and stages.

**Using motifs**

A motif is a custom configuration of the graphics and sounds used in the game's interface, as well as other things such as the character roster. The base motif is found in the *data/* directory. Custom motifs are placed as subdirectories under *data/*. For example, the "kfm" motif is placed in *data/kfm/* directory and can be assigned as `motif` in *save/config.json* or called via `-r` [command line argument](#misc_cmd).

Here's what a motif covers (and which files each is in):
- character roster and stage list, character and stage parameters, basic modes settings (select.def)
- screenpack definition file with parameters that control graphics, sounds and music interface, customization options (system.def)
- storyboard files
- lifebar definition file with parameters that control fight screen graphics and sounds (fight.def)

To set the default motif, edit *save/config.json* file (equivalent to Mugen's *data/mugen.cfg*) with a text editor, and change "motif" setting to your motif path, e.g. *data/kfm/system.def*.

To install a downloaded motif, first extract the file into a new directory. Open that directory to see if there are files in it; if so, move that directory into Ikemen's *data/* directory. If there is a single directory instead, move that bottom-level directory into the *data/* directory.

**Customizing and distributing motifs**

First things first, let's quote mugen system.def file:

***DO NOT MODIFY OR OVERWRITE MOTIF FILES***

Information like this is also present in mugen read me file. And yet most players and content creators ignore it and install / distributes content overwriting vanilla files. While not enforced, following this advice is even more important in Ikemen Go than it used to be in mugen, due to how often this engine is updated and how base files are meant to be used as a working example of new features. Keeping the content portable makes migration between versions much easier.

To make your own motif, create a subdirectory under *data/* with the name of your motif, and copy system.def into the new directory. If you'd like to edit any other files besides system.def, make copies of them in your motif directory and change them there. Any data file that doesn't exist in your motif directory will default to the one in the *data/* directory, so if you did not copy *select.def* over, *data/select.def* will be used when you run with your motif selected.

Fonts are search in directories in the following order:
- motif subdirectory
- *data/* directory (not recommended to keep custom fonts here)
- *font/* directory (not recommended to keep custom fonts here)

In other words the recommended place for custom fonts is inside your motif subdirectory, alongside all the other motif files (use relative paths to reference subdirectory, E.g. *font/myFont.def* referenced in *data/kfm/system.def* file will first check if the font is present in *data/kfm/font/myFont.def* path, before looking anywhere else)

Unless you're making a fullgame/compilation, do NOT distribute your motif with Ikemen GO executable or files that are not related to motif. The engine is available on different operating systems, so for many users convince of having an executable included in the package is meaningless. Files unrelated to motif makes migration between engine version harder for people that want to install your motif.

**Updating to new engine version**

If you (and content creators) followed above guidance, updating to new version should be a matter of moving over your motif subdirectory, *chars*, *sound*, *stage* folders and setting correct path in *save/config.json* `motif` setting. Less than a minute of work total.

## <a name="misc_guardbreak">Guard Break mechanics</a>

Ikemen GO offers common solution for Guard Break (Guard Crush) mechanics, often found in commercial games.

When this feature is enabled in options, character looses Guard Points by blocking attacks. Once there are no Guard Points left, character goes into Guard Break state (short stun period in which they are vulnerable).

Guard Break functionality can be adjusted via `data/guardbreak.zss` file. Individual states listed there can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.GuardBreak` to 0 in character's `cns` file under [[Constants]](#char_cns_constants) section.

Exact Guard Points damage value can be assigned directly in HitDef, via optional `guardpoints` parameter. If omitted, it defaults to hit_damage (from HitDef `damage` parameter) multiplied by the value of `Default.LifeToGuardPointsMul` specified in `data/common.const`.

Guard Points will start to recover, if character menages to avoid pressure (blocking and receiving damage) for a while.

Amount of Guard Points to start with can be set via `guardpoints` parameter under character's cns [Data] section. If omitted, it defaults to Life parameter.

Guard Points can be optionally visualized by meter, via lifebar [GuardBar] section. Blocking attacks decreases the meter (empty guard meter means that the character has no Guard Points left and is forced to Guard Break state)

## <a name="misc_lua">Lua</a>

### <a name="misc_lua_general">General information</a>

Ikemen GO engine is written in [golang](#https://golang.org/) programming language. On top of it the engine uses [Lua](#https://www.lua.org/) as an embedded scripting language, allowing the application functionality to be adjusted after it has been [built](#https://en.wikipedia.org/wiki/Software_build).

Lua code takes control of stuff that happens between matches. Among others, scripts are responsible for following tasks:
- Logic behind everything that is displayed outside fight (including screenpack parser, which parameters are used for interface rendering)
- Features expanding match functionality: Stuff like continue screen, pause menu etc. are all coded in Lua too)
- Game modes logic: The engine is responsible for fighting. Who will enter the match and what to do with the match result is handled by external Lua scripts.
- Game configuration

Default Lua scripts are available within `external/script` directory. Due to the fact that scripts are often updated and expanded between versions, any changes made to them locally may not be forward compatible with future engine releases (at least until the engine stabilizes feature wise). For this reason editing scrips directly is not recommended for normal players that use the engine as a Mugen replacement, but for full game makers who decide to branch off to tailor the scripts to work exactly as they need (or don't mind extra work in case of code conflicts).

Following sections briefly showcase some of the features that use Lua and at the same time don't require editing default Lua scripts directly. Article dedicated to [Arcade Paths / Story Mode arcs](#misc_arcs) also brings up the topic of external Lua scripts.

Explanation how Lua language works or how to edit default scripts to your liking is outside scope of this article - refer to [dedicated sites](https://www.tutorialspoint.com/lua/) that specialize in teaching programming languages.

### <a name="misc_lua_unlock">Content unlocking</a>

Current iteration of Lua scripts support in-game unlocking of characters, stages and game modes via optional *select.def* and screenpack parameters.

**Character unlocking**

Characters locked via *select.def* `hidden` parameter can be unlocked using `unlock` parameter assigned in the same line. Everything that follows *unlock* parameter is treated as pure Lua code (which means it has to be very last parameter in line). Lua code condition is executed each time the mode is initiated and upon returning to main menu. It should return boolean data type. If the code evaluates to boolean *true* the character locked via select.def *hidden* parameter becomes selectable. If the character has been unlocked, but later on the condition returns *false*, such character becomes locked again.

***example 1***

Below is an example of unlocking SuaveDude character based on data gathered during matches (by default used for generating hiscores).

When the game is started, data present within *saves/stats.json* file is read into a Lua [table](https://www.tutorialspoint.com/lua/lua_tables.htm) called `stats` (table structure is the same as in json file). Let's say you want to unlock the character only if player has finished arcade mode (made it to the end defeating final boss) at least once. In such case unlocking condition (pasted right after `unlock =` parameter in *select.def* line that adds hidden character) can look for example as follows:

```lua
stats.modes ~= nil and stats.modes.arcade ~= nil and stats.modes.arcade.clear >= 1
```
Above code will return *true* if condition is met, unlocking SuaveDude as a result, or *false* if player has not finished arcade mode at least once or deleted old *stats.json* file. Appropriate table existence checks are needed before reading the value - otherwise script execution would crash if the subtable is missing)

***example 2***

Let's say we want to make SuaveDude available in all modes, but not in "Boss Rush". In such case the unlock condition can look like this (using one of the [listed functions](#misc_lua_triggers) that returns the same data as [GameMode](#triggernew_gamemode) trigger)
```lua
gamemode() ~= "bossrush"
```

***example 3***

Due to how [online play](#misc_netplay_general) works (only inputs being sent over, which means both players essentially need the same game, including exactly the same looking and behaving select screens), having additional condition that ensures that characters and stages are unlocked during netplay is recommended. `network()` function returns *true* only in online modes, so it can be used for this purpose, for example like this:
```lua
(--[[here goes normal condition for unlocking, like in example 1 and 2]]) or network()
```

***example 4***

As explained in *select.def*, character parameters are defined in the same line as the character itself, which limits complexity of code that can be written there. For this reason, for more complicated conditions, it's worth to prepare Lua [function](https://www.tutorialspoint.com/lua/lua_functions.htm) (loaded via [external modules](#misc_lua_modules) functionality) and call it instead.

```lua
--function declared via external module
function myFunction(myArgument)
  --any Lua code goes here. The function should return boolean data type (true or false)
end
```

**Stage unlocking**

As above but the select.def `unlock` parameter is assigned as stage parameter.

**Game Mode unlocking**

Game Modes can be locked in screenpack DEF file, under *[Title Info]* section, by using special `menu.unlock.<itemname>` parameter (where *\<itemname\>* should replaced with [itemname](#motif_submenus) parameter associated with particular mode in main menu). Text assigned to this parameter is read as a pure Lua code and works in similar fashion to character and stages unlocking (mode will be visible only if the parameter is missing or if it returns true, otherwise the mode is hidden). Unlike characters and stages, game modes unlocking is runtime permanent (as soon as the mode is unlocked, the condition won't be checked again, until the game is restarted).

### <a name="misc_lua_modules">External modules</a>

External lua scripts (let's call them *modules*) are meant to implement features coded in Lua without directly modifying scripts distributed with engine.

They are loaded after all default scripts in following order:
- any file with `lua` extension placed in `external/mods` directory will be loaded automatically (alphabetical order)
- paths to lua files can be added into *save/config.json* `Modules` table (in the same way as files are added to config.json `CommonStates`)
- screenpack can be distributed with its own lua file, referenced in DEF file, under `[Files]` section, via `module = path_to_lua_file` parameter

Keep in mind that despite external modules making your script changes portable (easy to share and not being overwritten by the engine itself upon update), we can't promise that these files will be always compatible with future engine iterations. For example functions overwritten by a module may be changed in a way that your code is not ready for. Ikemen GO Lua code itself could also benefit from a major refactoring effort, so if anyone will ever bother to do it, it could lead to major changes to the scripts flow and logic.

In most cases using modules requires good understanding of scripts distributed with the engine (you need to know how something has been implemented in order to override how it works or expand its current functionality). As an example here is an external module code that adds completely new game mode, without need to edit any of the existing Lua scripts.

```lua
-- main.t_itemname is a table that stores game mode initialization functions. Each key of this table corresponds to itemname used in screenpack DEF file.
-- The table can be appended like any other Lua table. After doing so your new mode will work correctly with screenpack menu system.
-- Refer to external/script/main.lua to familiarize yourself with how this table looks like (selecting one of the existing modes as a base may be a good idea).
-- Check main.f_default() function that lists pre-made game mode flags that makes mode configuration easier (by default almost all flags that control pre-made functionalities within start.lua are set to false, so they have to be enabled here, if you want to use them).
-- Below code is just an example, not something that is meant to be used as it is.
main.t_itemname.mynewmode = function()
	main.f_playerInput(main.playerInput, 1) --keep this in all single player modes
	main.t_pIn[2] = 1 --keep it like this if you want p1 to have control over p2 side team menu selection
	main.charparam = {ai = true, music = true, single = true, stage = true, time = true} --which select.def charparam should be used
	main.lifebar = {match = true, p2ai = true} --which lifebar elements should be rendered
	main.matchWins = {draw = {0, 0}, simul = {1, 1}, single = {1, 1}, tag = {1, 1}} --amount of rounds to win for each team side and team mode
	main.storyboard = {credits = true, gameover = true} --which storyboards should be active
	main.teamMenu = {
		{ratio = true, simul = true, single = true, tag = true, turns = true}, --which team modes should be selectable by P1 side
		{ratio = true, simul = true, single = true, tag = true, turns = true}, --which team modes should be selectable by P2 side
	}
	main.versusScreen = true --if versus screen should be shown
	main.txt_mainSelect:update({text = 'Select screen title text'})
	setGameMode('awesomemode') --change it to string that you want GameMode CNS trigger to return
	main.luaPath = 'data/myscreenpack/awesomemode.lua' --path to script executed by start.f_selectMode() function. Refer to this article for information how to write script like this: https://github.com/K4thos/Ikemen_GO/wiki/wip#misc_arcs
	return start.f_selectMode --assigns which function should be called after mode initialization (same functions is used by all default modes but it can be overriden, if you prefer to write your own code)
end
```

This is enough to make your external mode functional within engine. Don't forget to also add it to your screenpack DEF file, as explained in [this article](#motif_submenus).

Since external modules code is loaded after default lua scripts, while having access to everything initiated before it, it's also possible to overwrite any function or table present in default script, without touching the file directly. The more intrusive the change is the higher chance that it won't be forward compatible though.

### <a name="misc_lua_triggers">Lua "triggers"</a>

Full list of functions externalized by engine into Lua is not documented at this point (you will have to dive into existing scripts to learn their names and how to use them for now). Instead the below list is limited only to Lua functions that works pretty much the same way as CNS/ZSS triggers (useful for implementing more advanced [Arcade Paths / Story Mode arcs](#misc_arcs)). Functions without additional comment either work like CNS/ZSS trigger equivalents or are self explanatory. Triggers that in CNS return so called *boolean int* here returns *true* or *false* instead of 1 or 0. All functions are case sensitive. They work from within Lua both in-match and after match.

**Trigger Redirection**

Redirection returns *true* if it successfully finds *n-th* player, or *false* otherwise. Lua code that follows after redirection will be executed via matched player/helper. If no redirection has been used, triggers are executed via Player 1.

- `player(n)`
- `parent(n)`
- `root(n)`
- `helper(n)`
- `target(n)`
- `partner(n)`
- `enemy(n)`
- `enemynear(n)`
- `playerid(n)`

**Trigger with CNS equivalents**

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
- `fvar()`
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
- `hitoverridden()`
- `hitpausetime()`
- `hitshakeover()`
- `hitvelX()`
- `hitvelY()`
- `id()`
- `incustomstate()`
- `indialogue()`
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
- `name(optional_playerno)`
- `numenemy()`
- `numexplod(optional_id)`
- `numhelper(optional_id)`
- `numpartner()`
- `numproj()`
- `numprojid(id)`
- `numtarget(id)`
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
- `rank()`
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
- `score()`
- `scoretotal()`
- `screenheight()`
- `screenposX()`
- `screenposY()`
- `screenwidth()`
- `selfanimexist(anim_no)`
- `selfstatenoexist(state_no)`
- `stagebackedge()`
- `stageconst()`
- `stagefrontedge()`
- `stagetime()`
- `stagevar("param_name")`
- `standby()`
- `stateno()`
- `statetype()`
- `sysfvar(var_no)`
- `sysvar(var_no)`
- `teamleader()`
- `teammode()`
- `teamside()`
- `teamsize()`
- `tickspersecond()`
- `time()`
- `timeelapsed()`
- `timemod(value)`
- `timeremaining()`
- `timetotal`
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

**Lua/debug only triggers**

- `animelemcount()`
- `animelemtimesum()`
- `animtimesum()`
- `animowner()`
- `attack()`
- `continue()`
- `defence()`
- `displayname()`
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

## <a name="misc_movelists">Movelists</a>

Ikemen GO Pause menu allows viewing character's commands during the game. The command data has to be assigned via character's DEF file, under *[Files]* section, using new [movelist](#char_def_files_movelist) file type.

The implementation is similar to [command.dat](http://www.progettosnaps.net/command/) functionality known from MAME (the same concept, just with additional align and colors syntax, and more intuitive glyph naming conventions).

Here is an example movelist declaration:
```
<#f0f000>:Throws:</>
Seoi Nage				[_B/_F]_+[^MP/^HP]
Tsukami Nage				[_B/_F]_+[^MK/^HK]

<#f0f000>:Air Throw:</>
Izuna Otoshi				_AIR[_B/_F]_+[^MP/^HP]

<#f0f000>:Command Moves:</>
Hiji Otoshi				_AIR_D_+^MP
Kubi Kudaki				_F_+^MP
Kamaitachi				_DF_+^HK
Sankaku Tobi				_AIRcorner_F

<#f0f000>:Special Moves:</>
Forward Leap				_D_DF_F_+^P
_!Bushin Izuna Otoshi			_)^P
_!Izuna No Hiji Otoshi			_(^P
Houzantou				_D_DB_B_+^P
```
which with default screenpack and art resources distributed with engine is automatically converted to look like this in game:
![movelist](https://user-images.githubusercontent.com/8928195/97225259-b8724680-17d2-11eb-833d-0111c3bdce42.png)

As you can see movelist file is a normal text file in which text can be mixed with image references (let's call them *glyphs*). Declared glyphs (by default prefixed with `_` and `^`, followed by uppercase letters or symbols) are swapped with appropriate images scaled to match font height. Enclosing portion of text between `<#hex_rgba></>` (where `hex_rgba` is HTML style RGBA hex color declaration) changes text color. Text alignment can be adjusted in each line via TAB key (none = left align, 1 TAB = text centered, 2 or more = right align). Other than this the file is rendered exactly as it is.

Refer to *chars/kfm/movelist.dat* for anather example of movelist declaration.

Expected glyph sprite offset in SFF file: x = 0, y = sprite height. Recommended sprite resolution: 64x64. New glyphs can be added into `data/glyphs.sff` file and declared via screenpack DEF file under `[Glyphs]` section, using following format:
`glyphTextRef = spriteGoup, spriteIndex`

Example:

```ini
[Glyphs]
^3P = 64, 0
_QCF = 109, 0
```

Refer to `[Menu]` section in screenpack DEF file distributed with the engine (*data/system.def*) for list of parameters that can be used to adjust fonts, scale, positioning etc.

List of all glyphs assigned by default
<table class="tftable" border="1">
<tr><th>Image</th><th>Glyph</th><th>Sprite</th><th>Comment</th></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097003-7202d780-166c-11eb-8768-0972490f29ca.png"</td><td>^A</td><td>1, 0</td><td>A</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097004-7202d780-166c-11eb-87c7-f4dd92160120.png"</td><td>^B</td><td>2, 0</td><td>B</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097005-729b6e00-166c-11eb-8c4e-8ac7eb3c4d98.png"</td><td>^C</td><td>3, 0</td><td>C</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097006-73340480-166c-11eb-91aa-4228e3bcd74e.png"</td><td>^D</td><td>4, 0</td><td>D</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097019-76c78b80-166c-11eb-9f2c-34f209f10a0d.png"</td><td>^W</td><td>23, 0</td><td>W</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097020-77602200-166c-11eb-94c5-7685fc8d08a9.png"</td><td>^X</td><td>24, 0</td><td>X</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097021-77f8b880-166c-11eb-9588-7fd5f7287d99.png"</td><td>^Y</td><td>25, 0</td><td>Y</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097022-77f8b880-166c-11eb-937b-7f71baafc0f1.png"</td><td>^Z</td><td>26, 0</td><td>Z</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097031-7af3a900-166c-11eb-86d3-4b11a8c20379.png"</td><td>_+</td><td>39, 0</td><td>+ (press at the same time as previous button)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097302-53521000-166f-11eb-927f-f89fcd488aca.png"</td><td>_.</td><td>40, 0</td><td>...</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097036-7cbd6c80-166c-11eb-8d37-edd2eeb83e25.png"</td><td>_DB</td><td>41, 0</td><td>Down-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097035-7c24d600-166c-11eb-9dd6-1f5db50e4fc5.png"</td><td>_D</td><td>42, 0</td><td>Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097037-7d560300-166c-11eb-91e9-40bfc0727e09.png"</td><td>_DF</td><td>43, 0</td><td>Down-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097034-7c24d600-166c-11eb-81ea-aec07d11d990.png"</td><td>_B</td><td>44, 0</td><td>Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097041-7e873000-166c-11eb-8738-24e20db460fc.png"</td><td>_F</td><td>46, 0</td><td>Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097063-85ae3e00-166c-11eb-8df7-fa58976da5e4.png"</td><td>_UB</td><td>47, 0</td><td>Up-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097585-23583c00-1672-11eb-920b-1f65b4361c62.png"</td><td>_U</td><td>48, 0</td><td>Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097064-8646d480-166c-11eb-91b4-84f97dd1e226.png"</td><td>_UF</td><td>49, 0</td><td>Up-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097017-76c78b80-166c-11eb-99ef-e6689994cb30.png"</td><td>^S</td><td>51, 0</td><td>Start</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097013-74fdc800-166c-11eb-9eb9-53470dbe3448.png"</td><td>^M</td><td>52, 0</td><td>Menu (Select/Back)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097016-762ef500-166c-11eb-9f00-b58d61473da5.png"</td><td>^P</td><td>53, 0</td><td>Any Punch (X / Y / Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097009-73cc9b00-166c-11eb-9583-cc8caa7b964c.png"</td><td>^K</td><td>54, 0</td><td>Any Kick (A / B / C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097011-74fdc800-166c-11eb-8787-75df8fc166a2.png"</td><td>^LP</td><td>57, 0</td><td>Light Punch (X)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097015-762ef500-166c-11eb-9716-6d2a318d3985.png"</td><td>^MP</td><td>58, 0</td><td>Medium Punch (Y)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097008-73cc9b00-166c-11eb-8ed4-f59679cdadac.png"</td><td>^HP</td><td>59, 0</td><td>Heavy Punch (Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097010-74653180-166c-11eb-9e91-51568216562e.png"</td><td>^LK</td><td>60, 0</td><td>Light Kick (A)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097014-75965e80-166c-11eb-8f37-696c96616300.png"</td><td>^MK</td><td>61, 0</td><td>Medium Kick (B)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097007-73340480-166c-11eb-935b-4fe646fe61ad.png"</td><td>^HK</td><td>62, 0</td><td>Heavy Kick (C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097001-716a4100-166c-11eb-8040-f04da052e7cc.png"</td><td>^3K</td><td>63, 0</td><td>3 Kick (A+B+C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097002-716a4100-166c-11eb-970b-16ed162c2498.png"</td><td>^3P</td><td>64, 0</td><td>3 Punch (X+Y+Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97096999-70391400-166c-11eb-8b90-8cde7a47b33d.png"</td><td>^2K</td><td>65, 0</td><td>2 Kick (A+B / B+C / A+C)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097000-70d1aa80-166c-11eb-80c5-b8aa9dc74d97.png"</td><td>^2P</td><td>66, 0</td><td>2 Punch (X+Y / Y+Z / X+Z)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097028-79c27c00-166c-11eb-9923-f3a1bc5e066a.png"</td><td>_-</td><td>90, 0</td><td>Arrow (tap following Button immediately - use in combos)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097023-78914f00-166c-11eb-84ae-816c96958721.png"</td><td>_!</td><td>91, 0</td><td>Continue Arrow (follow with this move)</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097069-88109800-166c-11eb-8a2b-ac1536b012a9.png"</td><td>~DB</td><td>92, 0</td><td>hold Down-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097068-87780180-166c-11eb-8d59-b7a1a88c72d6.png"</td><td>~D</td><td>93, 0</td><td>hold Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097070-88a92e80-166c-11eb-82f8-b9eccb962ac4.png"</td><td>~DF</td><td>94, 0</td><td>hold Down-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097067-87780180-166c-11eb-8143-504f42175bdb.png"</td><td>~B</td><td>95, 0</td><td>hold Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097071-88a92e80-166c-11eb-8049-b7e30e158b81.png"</td><td>~F</td><td>96, 0</td><td>hold Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097073-89da5b80-166c-11eb-8342-395db1f30619.png"</td><td>~UB</td><td>97, 0</td><td>hold Up-Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097072-8941c500-166c-11eb-8f3a-e1d722047173.png"</td><td>~U</td><td>98, 0</td><td>hold Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097075-89da5b80-166c-11eb-92cc-b6c6055c5ebb.png"</td><td>~UF</td><td>99, 0</td><td>hold Up-Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097047-8050f380-166c-11eb-8ce1-2a23591f6659.png"</td><td>_HCB</td><td>100, 0</td><td>1/2 Circle Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097050-81822080-166c-11eb-88d2-12acef0071f3.png"</td><td>_HUF</td><td>101, 0</td><td>1/2 Circle Forward Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097048-80e98a00-166c-11eb-89d2-3afe589b057b.png"</td><td>_HCF</td><td>102, 0</td><td>1/2 Circle Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097049-80e98a00-166c-11eb-899c-a96b326f9c82.png"</td><td>_HUB</td><td>103, 0</td><td>1/2 Circle Back Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097057-83e47a80-166c-11eb-882b-b3901aa7dd87.png"</td><td>_QFD</td><td>104, 0</td><td>1/4 Circle Forward Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097055-834be400-166c-11eb-8eb1-396f2b5dd305.png"</td><td>_QDB / _QCB</td><td>105, 0</td><td>1/4 Circle Down Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097054-82b34d80-166c-11eb-9aac-14eebe3d4389.png"</td><td>_QBU</td><td>106, 0</td><td>1/4 Circle Back Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097060-847d1100-166c-11eb-84ec-2ba41972a01a.png"</td><td>_QUF</td><td>107, 0</td><td>1/4 Circle Up Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097053-821ab700-166c-11eb-9cab-1c80c62ea663.png"</td><td>_QBD</td><td>108, 0</td><td>1/4 Circle Back Down</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097056-834be400-166c-11eb-857e-1b758aeb3a67.png"</td><td>_QDF / _QCF</td><td>109, 0</td><td>1/4 Circle Down Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097058-83e47a80-166c-11eb-9d18-484d3dd50add.png"</td><td>_QFU</td><td>110, 0</td><td>1/4 Circle Forward Up</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097059-847d1100-166c-11eb-8f9f-d8d6ffa2dac1.png"</td><td>_QUB</td><td>111, 0</td><td>1/4 Circle Up Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097044-7f1fc680-166c-11eb-83cf-d5239cf5d6c2.png"</td><td>_FDF</td><td>112, 0</td><td>Full Clock Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097045-7fb85d00-166c-11eb-95df-92ec09598052.png"</td><td>_FUB</td><td>113, 0</td><td>Full Clock Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097046-7fb85d00-166c-11eb-8144-025b1f7bf7a2.png"</td><td>_FUF</td><td>114, 0</td><td>Full Count Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097043-7f1fc680-166c-11eb-9f20-6fd1e428e6e3.png"</td><td>_FDB</td><td>115, 0</td><td>Full Count Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097066-86df6b00-166c-11eb-9a1f-8a37001430cf.png"</td><td>_XFF</td><td>116, 0</td><td>2x Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097065-8646d480-166c-11eb-8ebb-02fe4f5a01e7.png"</td><td>_XBB</td><td>117, 0</td><td>2x Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097039-7dee9980-166c-11eb-81e9-84194546e8e0.png"</td><td>_DSF</td><td>118, 0</td><td>Dragon Screw Forward</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097038-7d560300-166c-11eb-8d25-a45723c2c586.png"</td><td>_DSB</td><td>119, 0</td><td>Dragon Screw Back</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097033-7b8c3f80-166c-11eb-922b-cfa08f69ef26.png"</td><td>_AIR</td><td>121, 0</td><td>AIR</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097061-8515a780-166c-11eb-9e5f-0d9d54fc7865.png"</td><td>_TAP</td><td>122, 0</td><td>TAP</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097051-81822080-166c-11eb-8d91-42e296e1b99c.png"</td><td>_MAX</td><td>123, 0</td><td>MAX</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097040-7dee9980-166c-11eb-8790-8a02f686610f.png"</td><td>_EX</td><td>124, 0</td><td>EX</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097029-7a5b1280-166c-11eb-870e-c25120381cbd.png"</td><td>_^</td><td>127, 0</td><td>Air</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097032-7b8c3f80-166c-11eb-8215-c48b07d055c4.png"</td><td>_=</td><td>128, 0</td><td>Squatting</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097026-7929e580-166c-11eb-8e2c-47ca07b7a5e3.png"</td><td>_)</td><td>129, 0</td><td>Close</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097025-7929e580-166c-11eb-8b58-2bbdf717be18.png"</td><td>_(</td><td>130, 0</td><td>Away</td></tr>
	<tr><td><img src="https://user-images.githubusercontent.com/8928195/97097030-7af3a900-166c-11eb-80d2-7ed42184f666.png"</td><td>_`</td><td>135, 0</td><td>Small Dot</td></tr>
</table>

## <a name="misc_buttons">New buttons</a>

Ikemen GO supports 2 more button assignments: `d` and `w`. By default they're declared in common.cmd file and are used by common tag  code (tag.zss) to switch tag team players.

## <a name="misc_states">Negative states</a>

In MUGEN each character has three special states, numbered -1, -2, and -3, constantly monitored without the character having to be in them. Once declared in one file they can't be assigned again in different file.

State -1 generally contains state controllers that determine state transition rules based on user input (commands). State -2 contains other state controllers that need to be checked every tick. State -3 contains state controllers which are checked every tick unless the player is temporarily using another player's state data (for instance, when the player is being thrown). If the character is a "helper" character, i.e., spawned by the Helper state controller, that character will not have the special states -3 and -2. The helper character will not have the special state -1 either, unless it has keyctrl parameter enabled.

Ikemen GO works similarly but doesn't restrict negative statedef assignment just to one file - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones (this allows for example to use common1.cns file for global code that affects all characters that reference this file). Ikemen GO also offers additional -4 statedef that works like -1, but is not halted by Pause/SuperPause and can be used by helpers without any limitations (even if keyctrl is set to 0). [keyctrl](#sctrlchanged_helper_keyctrl) parameter can be used to enable helper to inherit other root's negative states.

States in Ikemen GO are loaded in this order: `-4`, `-3`, `-2`, `-1`, `normal states`

## <a name="misc_netplay">Netplay</a>

### <a name="misc_netplay_general">General information</a>

In Ikemen Go there are no dedicated servers, one player hosts and the other connects. Ikemen's netcode is your typical delay-based netcode. Because of how peer-to-peer netplay works (the engine only sends inputs and waits to the other player to receive them), both players essentially need the same game and configuration (at least those options that can affect the gameplay, e.g. speed, life, time, gameplay settings etc.)

The host never has to enter anything in the IP window when attempting netplay; the peer, however, needs to enter the host's public IP. By default, simply doing that won't work, even with Ikemen Go being allowed through the firewall.

A common solution is for the host to forward port 7500 (or whatever port they want to use, most people leave it at the default of 7500) through their router settings; doing so allows the peer to enter the host's public IP when connecting and all should be good. Be aware that the peer does not need to port forward, just the host.

The process can be streamlined by using VLAN/LANbridgers/tunneling software like Hamachi and Radmin. Both players will need to install the same software and occupy the same room/lobby/whatever, with the peer entering the host's IP address as assigned by the software (instead of sharing their public IP).

If this has all been done correctly and you're still not able to connect, make sure Ikemen GO and the VLAN are allowed through your firewall. Also try swapping who's hosting, as sometimes people aren't able to host, but can connect just fine.

### <a name="misc_netplay_hamachi">Hamachi LAN</a>

You can setup a [Hamachi LAN](https://www.vpn.net) which allows people in your Hamachi network to connect to your LAN server via Hamachi connection.

**Setup**
1. Get your friends to join your Hamachi network. (Network>Join an existing network...)

**Host**
1. Set the Hamachi options and open the LAN network.
2. Distribute the virtual IPv4 (IP) address in the 25.x.x.x range to the other players; this can be done over Hamachi's chat window or another chat method.
3. Start IKEMEN and go to "Network".
4. Press "Host Game" and wait for your opponent to join.

**Other Players**
1. Start IKEMEN and go to "Network".
2. Press "Join Game" and "New Address" (if it's the first time you're connecting to this opponent)
3. Enter the opponent name into IKEMEN. Press Enter.
4. Type in virtual IPv4 (IP) address that you've received from your oppoent. Press Enter. You are now done adding in your opponent to your list of names to connect to.
5. The network game will start after selecting the player's name that is currently hosting a game.

## <a name="misc_rank">Rank system</a>

Ikemen GO offers common solution for Rank mechanics, often found in commercial games. The core of it is [RankAdd](#sctrlnew_rankadd) state controller used for gathering rank data during match. Default system distributed with engine has been adopted from add004 mechanics designed by Shiyo Kakuge (refer to *data/rank.zss* file for example rank system state controller implementation).

Rank screen look is defined via screenpack `[Rank Info]` section (refer to system.def distributed with engine for a working example). If this screenpack group is missing, rank grade won't be displayed at all (enabled parameter defaults to 0).

Different types of rank points (by default belonging to following groups: `tech`, `guard`, `attack`, `life`) can be displayed alongside overall grade as individual gauges showcasing ratio of points gathered in those groups. Rank screen can also display icons assigned by RankAdd sctrl and [score points](#misc_score) collected during match (score points are independent from rank points).

Your overall performance during match is graded at the end of each round with one of 14 different rank grades (by default), calculated as follows:

`Grade = RankScore / 8`

RankScore is a sum of rank points gathered in different rank groups. Result value is floored and the corresponding grade art is displayed (as specified under screenpack `[Rank Info]` section). If you need to adjust this formula or other aspects of rank rendering that can't be changed by editing screenpack parameters, check out functions that starts with `f_rank` prefix in *external/script/start.lua* file.

## <a name="misc_ratio">Ratio Team mode</a>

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

In order to display ratio level during match lifebar needs to be updated, as explained in lifebar [[Ratio]](#lifebar_new_ratio) section documentation.

## <a name="misc_boundhigh">Reasons for not handling BoundHigh fluctuation processing by ZoomOut</a>

In MUGEN 1.1, BoundRight and BoundLeft fluctuate depending on the value of ZoomOut, so IkemenGO also has a corresponding process.

Similarly, the BoundHigh also changes depending on the ZoomOut value. However, in the case of the BoundHigh, the correction process is not performed because the value to be corrected is not constant depending on the stage. The reason why this value to be corrected is not constant is because the ZoomDelta of the background layer that determines the BoundHigh of the stage differs depending on the stage.

In BoundRight and BoundLeft, there is almost always a background layer with a reference ZoomDelta of 1,
so the value that shifts due to the ZoomOut is constant regardless of the stage. On the other hand, BoundHigh has a ZoomDelta of the layer corresponding to the upper limit of the background that determines it 0.2 if it does not scroll so much, or 1 in the case of a single picture stage.

In this case, the correction value is smaller in the stage where the ZoomDelta is 0.2 than in the stage where the ZoomDelta is 1. And just read def to determine which layer determines the BoundHigh (ZoomDelta is not necessarily the smallest layer). Therefore, the BoundHigh gap cannot be corrected automatically.
This is not a problem in MUGEN 1.1 because there is a bug that will not reach the stage display limit unless zoomed out maximum. And since BoundHigh may be set according to this, the value to be corrected by the stage is not constant.

There are also a number of producers who ignore the 1.1 zoom-out bug and set BoundHigh.
In this case, no correction is performed as intended by the author.

## <a name="misc_redlife">Red Life mechanics</a>

Ikemen GO offers common solution for Red Life mechanics, often found in commercial games with Tag mode.

When this feature is enabled in options, percentage of the amount of damage character receives from a hit adds into Red Life value.

Exact Red Life value can be assigned directly in HitDef, via optional [redlife](#sctrlchanged_hitdef_redlife) parameter. If omitted, it defaults to hit_damage (from HitDef damage parameter) multiplied by the value of `Default.LifeToRedLifeMul` specified in `data/common.const`. TargetLifeAdd damage also adds into Red Life and is multiplied by this constant.

Red Life will start to recover, if character is tagged out (has `Standby` flag assigned by `TagOut` sctrl). Character's normal Life is recovered alongside Red Life. Life regeneration implementation can be adjusted via `data/tag.zss` file.

Dedicated state controllers can be used to manually control red life value: [TargetRedLifeAdd](#sctrlnew_targetredlifeadd), [RedLifeAdd](#sctrlnew_redlifeadd), [RedLifeSet](#sctrlnew_redlifeset).

Red Life can be optionally visualized under [LifeBar] section, via [pX.red](#lifebar_existing_lifebar_redlife) element. Since life recovery happens (by default) only when character is tagged out, visualizing Red Life only makes sense for [Tag LifeBar] section and its variants.

## <a name="misc_save">Save files</a>

Configuration, game stats and replays are stored in save directory.

## <a name="misc_score">Score system</a>

Ikemen GO has in-engine support for scores that is flexible enough to allow creating both Capcom vs SNK 2 style GP System (float values, same move affecting both attacker's and opponent's score) as well as traditional Street Fighter style scores. Values can be assigned directly in HitDef sctrl, scores are remembered between matches, lifebar def file has now [Score] section, where you can adjust how it will be rendered in-game.

By default the engine is also distributed with score.zss file, which contains global code that works for all characters without patching, implementing default score rewards (HitDef score assignment prevents default score reward for damage dealt).

The default score reward system is easy to edit (score.zss has self-explanatory code, thanks to the extensive use of dedicated triggers and named maps), follows score rewards known from classic Capcom fighting games (designed after Street Fighter Alpha 3, tracks everything that game gave score rewards for, using roughly the same values), and is tied to damage in order to give comparable results to all mugen characters.

## <a name="misc_tag">Tag Team mode</a>

New team mode option meant to be used with CNS/ZSS code that implements Tag system. By default the engine is distributed with zss file file, which contains global tag code that works for all characters without patching. Individual states from this file can be overridden by adding them to character's own code, and the negative states can be disabled on a per-character basis, by setting `Default.Enable.Tag` to 0 in character's `cns` file under [[Constants]](#char_cns_constants) section.

*TeamMode* trigger recognizes this team mode as "Tag". Unlike Simul mode, AI of the characters controlled by the player side is disabled.

To enable Tag Mode option add following line to screenpack DEF file, under [Select Info]:
`teammenu.itemname.tag = Tag` ;or other name that you want to display in team selection screen

**Default tag implementation**

`data/tag.zss` code contains default Ikemen GO tag system, inspired by [Marvel vs. Capcom: Infinite mechanics](https://www.youtube.com/watch?v=T4OxxLvUKKg). This implementation essentially lets players create their own manual assists, swapping in partners to continue combos, stringing together combinations of special attacks, or even perform team hyper attacks, while being in control of all actions, instead of relaying on a few pre-made options.

The system consists of two core mechanics:
- Active Switch: Tagging can be done any time in the middle of any move, giving you control of the entering character, while your current character exits the stage after finishing any move animations they may be performing. You can tag multiple times in one combo. The only limit to tagging is the amount of time it takes for a character that has been switched to leave the screen. Your character can be hit during tagging out, if not defended by your new point character.
- Counter Switch: By pressing the tag button while being comboed by the opponent, you can spent 1000 power to call in your partner and attempt to escape the combo. You gain intimidate control over entering character, which gives you an opportunity to attack the opponent to prevent further damage on your teammate. Often the safest option for the opponent in such situation is switching too in an attempt to stop the upcoming player from harming the attacker (at the same time dropping ongoing combo).

If not interrupted (by either registered input, being hit, or facing nearest enemy), entering character travels half the standard screen size by default, or further, up to the coordinates where active character has been switched out. Inputs are being regained as soon as the character crosses the place where switch was initiated (at that point you can interrupt further tag-in movement), or right away, in case of a Counter Switch. If point character dies teammate jumps in as soon as the defeated character touches ground (having control right away).

The system may be refined in future based on feedback.

In data directory there is also a second zss file named `tag_base.zss` with more basic tag mechanics that is meant to be used as a base for more traditional tag implementations.

## <a name="misc_zss">ZSS file format</a>

ZSS (Zantei State Script), added in IKEMEN GO, is a state description format that can be used instead of CNS. The basic structure is the same as CNS, but the syntax is significantly different.

Almost all CNS descriptions can be replaced with ZSS, and local variables and functions can be used as features that are not available in CNS. ZSS could be useful for the people who:
* Feel that the CNS format is redundant.
* Want to compress or reuse code.
* Don't like to describe complicated processes many times.
* Have programming experience.

For a reference check out default score.zss, tag.zss (containing beginners friendly code), and common1.cns.zss distributed with the engine, located in data directory.

Full ZSS documentation is available here: https://github.com/Windblade-GR01/Ikemen_GO/wiki/ZSS
