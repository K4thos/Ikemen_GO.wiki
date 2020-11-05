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