## Background definition

### AutoResizeParallax

BG layer parameter. Specifies whether to automatically correct the parallax size by IKEMEN when zooming out. 1 if omitted.
By specifying ZoomDelta after setting this to 0, you can reproduce the same behavior as when parallax zoomed out with MUGEN 1.1.

### ZoomScaleDelta

BG layer parameter. ZoomDelta can be reverse-corrected. The main use is to reverse the correction of the image ratio when zooming out.
It is also possible to read two values, x and y, and omit each and apply reverse correction to only one of them.

### XBottomZoomDelta

BG layer parameter. Specifies the X scale reduction ratio of the bottom of the image when zooming out. 1 if omitted.
Does not work unless AutoResizeParallax is 1.
Measures against the phenomenon where the X scale on the bottom becomes abnormally small and freezes when it is severely zoomed out on a stage using 3D parallax.
Since this phenomenon is a correct operation in the specification, a new parameter has been added to enable countermeasures by description.

## [Info]

### AttachedChar

The character with the specified path appears as the character on the stage side.
TeamSide hits 3 and the attack hits both the 1P side and the 2P side.
The main use is to allow stages to realize functions that cannot be implemented with stage def file alone.

## [Music]

### bgmusic.alt

Like bgmusic but refers to track that should trigger after first round.  This feature can be expanded via select.def musicalt character and stage parameters.

Optional adjustments:
* `bgmtrigger.alt`: 0 = music triggers in any round other then the first one, 1 = music limited to final round
* `bgmloopstart.alt`
* `bgmloopend.alt`
* `bgmvalume.alt`

### bgmusic.life

Like bgmusic but refers to track that should trigger when the character's life reaches certain percentage value. This feature can be expanded via select.def musiclife character and stage parameters.

Optional adjustments:
* `bgmratio.life`: percentage of life that should trigger bgmusic.life track (30% by default)
* `bgmtrigger.life`: 0 = music triggers only when character is at risk of being eliminated (there won't be next round when he/she lose), 1 = music triggers in all rounds
* `bgmloopstart.life`
* `bgmloopend.life`
* `bgmvalume.life`

### bgmusic.victory

Like bgmusic but refers to track that should trigger right after the final round K.O. and continue throughout the victory screen. This feature can be expanded via select.def musicvictory character and stage parameters.

Optional adjustments:
* `bgmloopstart.victory`
* `bgmloopend.victory`
* `bgmvalume.victory`
