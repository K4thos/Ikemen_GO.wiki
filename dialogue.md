## <a name="sctrlnew_dialogue">Dialogue</a>

Assigns a dialogue data to be displayed either right before lifebar calls fight during first round (last frame of  RoundState = 1) or at the last active frame of the final round (RoundState = 4, right before screen starts fading out). If more than 1 player calls this sctrl, who will end up initiating dialogue is chosen randomly.

>Required parameters:  
>textX = "*dialogue_info*" (string)  
>String containing information needed for displaying dialogue. There can be multiple *text* parameters assigned, each suffixed with numbers in ascending order. The parameter stores both text, as well as optional tokens (enclosed in <> brackets) for controlling other aspects of dialogue (listed below).
>  
>Optional parameters:  
>hidebars = *bars_flag* (int)  
>Set to nonzero to hide lifebars as soon as the sctrl is called (by default lifebar is hidden only when actual dialogue starts).  

How the rendered dialogue will look like (positioning, default face sprites, background definition, default time between text etc.) is controlled by `[Dialogue Info]` screenpack parameters (refer to system.def distributed with engine for a working example). With appropriate screenpack parameters it's also possible to skip to the next *text* parameter during dialogue via button press, without ending it all together. If this screenpack group is missing, dialogue won't be initiated at all (since `enabled` parameter defaults to 0).

**Optional text tokens**

Tokens prefixed with *pX* (where X is 1 or 2) refers to screenpack `[Dialogue Info]` parameters prefixed the same way. Some tokens accepts *redirection* argument that points to which player assets (sprite, sound, anim, state) should be used.

Following redirection are supported:
- `self`: redirects to player that called the sctrl
- `partner(X)`: redirects to partner X of the player that called the sctrl (defaults to 0, the first partner, if bracket is ommiteed)
- `enemy(X)`: redirects to enemy X of the player that called the sctrl (defaults to 0, the first enemy, if bracket is ommiteed)
- `playerID(ID)`: redirects to the player with unique ID equal to ID
- `name("charname")`: redirects to the player with particular name (the internal name specified in the .DEF file, which may not be the same as the displayed name) that matches string

Token list:
- `<pX>`: changes which dialogue box side (replace X with 1 or 2) should be used to render text. Defaults to p1 side.
- `<displayname=redirection>`: part of the dialogue text and will be replaced with redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<pXname="name">`: changes pX side name displayed during dialogue to the string within quotation marks
- `<pXname=redirection>`: changes pX side name displayed during dialogue to the redirected player displayname (as specified in displayname parameter within the .DEF file)
- `<pXface=redirection,group_no,sprite_no>`: changes pX side sprite group and index that should be used to render face portrait. Defaults to sprite numbers assigned via screenpack (also defaults to these numbers if specified ones are missing, unless *group_no* is set to -1 - in such case face rendering is completely disabled).
- `<sound=redirection,group_no,sound_no,volumscale>`: plays back a sound. *volumscale* argument is optional (defaults to 255).
- `<anim=redirection,anim_no>`: changes the action number of the player's animation
- `<state=redirection,state_no>`: changes the state number of the player
- `<wait=ticks>`: amount of ticks delay before sctrl resume further text parameter parsing

As an example, below code showcases Symphony of the Night intro recreated with Dialogue sctrl. Keep in mind that this is quite advanced usage of this sctrl. In most cases the only token that you have to use is `<pX>` for assigning which box should render the text (and even this one is optional if all your dialogue is meant to be rendered in a single box).

Click on the image to watch the video corresponding to below code on youtube.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/BbUnJT9KnnU/0.jpg)](http://www.youtube.com/watch?v=BbUnJT9KnnU "Ikemen GO SotN intro")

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
text3 = "<p2><p2face=enemy,9100,0><sound=enemy,9200,1>Ah...<wait=90> sarcasm.<p1face=self,9100,5><wait=40><p1state=186>"
```