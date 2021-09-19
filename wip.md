- [Order Select](Miscellaneous-Info/#orderselect)

# <a name="orderselect">Order Select</a>

Ikemen GO expands Mugen versus screen order switching system with a more advanced implementation inspired by commercial games, such as King of Fighters and Capcom vs SNK 2.

To maintain backward compatibility with Mugen screenpacks, by default the new system visually doesn't differ from normal versus screen, with all action buttons being set to confirm currently selected order. To enable full order select functionality, appropriate parameters needs to be added into your screenpack *system.def* file. Refer to *data/system.base.def* `[VS Info]` section for a full list of available order parameters.

After assembling your team (all team modes are valid), you can change your team order before each match start loading. The order switching is achieved by pressing buttons associated with particular team position (for example A, B, C, D), until you select all fighters in your team (with last team member being selected automatically). For CPU controlled side, order selection is randomized.

You can press skip button (Start by default) at any time to stop changing the order. In such case your remaining team slots will be filled in the order the characters were originally selected. Optionally additional timer can be implemented to limit amount of time player has for making the order decision.

Screenpack can be set to display visual feedback how many team members still needs to be selected, but the exact order position fighters occupy is revealed only when both sides confirm their order (which results in characters portraits and icons changing to optional *done* variant, with portraits and names positioning adjusted in order of selected team members).

By default Order Select system is enabled in following [game modes](Miscellaneous-Info/#modes): *arcade*, *bossrush*, *netplayversus*, *survival*, *timeattack*, *versus*, *vs100kumite*. Order Select can be also disabled on per team side basis - if team consist of only a single character, or if it's disabled by appropriate [launchFight](Miscellaneous-Info/#arcs_functions_launchfight) function argument.