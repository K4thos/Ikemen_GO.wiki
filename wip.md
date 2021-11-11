
[IkemenVersion](Character-features/#def_info_ikemenversion)

### <a name="def_info_ikemenversion">IkemenVersion</a>

Similarly to how `mugenversion` works, this optional flag is used to enable engine functionality or change older behaviour, based on engine version, in order to maintain backward compatibility with legacy content. Defaults to 0.

Currently IkemenVersion affects following functionality:

- DefenceMulSet: Contrary to what the docs state, in all version of MUGEN, the value parameter for DefenceMulSet does not multiply the player's defense, but rather scales the amount of damage taken by that amount. Also mugen DefenceMulSet starts working only when character is hit (so in typical situation, from second hit onward). With ikemenversion > 0 the state controller works as advertised (defence is multiplied instead of divided, no delay before it kicks in), otherwise bugged mugen behaviour is replicated.
- Explod: Ikemen GO exclusive [under parameter](State-controllers/#changed_explod_under) works only for players with ikemenversion > 0
- ModifyExplod: Ikemen GO exclusive [ModifyExplod parameters](State-controllers/#changed_modifyexplod) (`anim`, `space`, `ignorehitpause`, `under`) works only for players with ikemenversion > 0
- Negative states: In MUGEN each character has three special states, numbered -1, -2, and -3, constantly monitored without the character having to be in them. Once declared in one file they can't be assigned again in different file. For players with ikemenversion > 0 this limitation is lifted - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones. Special case are files defined under [CommonStates](Miscellaneous-Info/#CommonStates) since they don't require ikemenversion declared to work like this.
