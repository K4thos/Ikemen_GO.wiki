
[IkemenVersion](Character-features/#def_info_ikemenversion)

### <a name="def_info_ikemenversion">IkemenVersion</a>

Similarly to how `mugenversion` works, this optional flag is used to enable engine functionality or change older behaviour, based on engine version, in order to maintain backward compatibility with legacy content. Defaults to 0.

Currently IkemenVersion affects following functionality:

- DefenceMulSet: Contrary to what the docs state, in all version of MUGEN, the value parameter for DefenceMulSet does not multiply the player's defense, but rather scales the amount of damage taken by that amount. Also mugen DefenceMulSet starts working only when character is already in hit state (typically from second hit onward). With ikemenversion > 0 the state controller works as advertised (defence is multiplied instead of divided, no delay before it kicks in), otherwise bugged mugen behaviour is replicated.
- Explod: Ikemen GO exclusive [under parameter](State-controllers/#changed_explod_under) works only for players with ikemenversion > 0
- ModifyExplod: Ikemen GO exclusive [ModifyExplod parameters](State-controllers/#changed_modifyexplod) (`anim`, `space`, `ignorehitpause`, `under`) works only for players with ikemenversion > 0
- Negative states: In MUGEN declaring negative StateDef in one file, prevents doing so in other files. For players with ikemenversion > 0 this limitation is lifted - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones. Special case are files defined under [CommonStates](Miscellaneous-Info/#CommonStates) since they don't require ikemenversion declared to work like this.

-----------------------------

launchFight
>  
>**music** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music that should be used at the start of round when facing this character. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musicalt** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music that should be used after the first round (or during deciding or final round, depending on stage DEF file settings). *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musiclife** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music that should be used when player's controlled character has (by default) less then 30% life during deciding round. Further adjustments available via stage DEF file. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  
>  
>**musicvictory** = {"*path*", *volume*, *loopstart*, *loopend*} (table)  
>Music file that should start right after character scores final round K.O. and continue throughout the victory screen. *path* string can be optionally followed by *volume*, *loopstart* and *loopend* values, separated by commas.  
>- default arcade path: music assigned as select.def parameter or default stage music  
>- default story mode: default stage music  