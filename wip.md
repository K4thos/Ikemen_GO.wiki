
[IkemenVersion](Character-features/#def_info_ikemenversion)

### <a name="def_info_ikemenversion">IkemenVersion</a>

Similarly to how `mugenversion` works, this optional flag is used to enable engine functionality or change older behaviour, based on engine version, in order to maintain backward compatibility with legacy content. Defaults to 0.

Currently IkemenVersion affects following functionality:

- DefenceMulSet: Contrary to what the docs state, in all version of MUGEN, the value parameter for DefenceMulSet does not multiply the player's defense, but rather scales the amount of damage taken by that amount. For example, a value of 2.0 will cause the player to receive double damage, not half. With ikemenversion > 0 the state controller works as advertised (defence is multiplied instead of divided)
- ModifyExplod: Ikemen GO exclusive [ModifyExplod parameters](State-controllers/#changed_modifyexplod) (`anim`, `space`, `ignorehitpause`) works only for players with ikemenversion > 0
- Negative states: In MUGEN each character has three special states, numbered -1, -2, and -3, constantly monitored without the character having to be in them. Once declared in one file they can't be assigned again in different file. For players with ikemenversion > 0 this limitation is lifted - if statedef declaration is found in multiple files, extra states will be appended on top of existing ones. Special case are files defined under [CommonStates](Miscellaneous-Info/#CommonStates) since they don't require ikemenversion declared to work like this.

[IkemenVersion](Triggers/#new_ikemenversion)

## <a name="new_ikemenversion">IkemenVersion</a>

Returns float number made of 2 first semantic versioning digits [defined](Character-features/#def_info_ikemenversion) in character's DEF file, representing version of Ikemen GO that this character was made for.

>Format:  
>IkemenVersion  
>  
>Arguments:  
>none  
>  
>Return type:  
>float  

```ini
trigger1 = IkemenVersion >= 0.98
```
