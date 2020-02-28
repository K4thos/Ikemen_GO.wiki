
## [Files]

### stScore

Optional states file (CNS/ZSS) to override global score system (by default the parameter points to CommonScore path specified in config.json)

### stTag

Optional states file (CNS/ZSS) to override global tag team mode system (by default the parameter points to CommonTag path specified in config.json)

## [Info]

### LifebarName

Name of character to display on lifebar (DisplayName is used by default, if LifebarName is not specified)

### PortraitScale

Specify the display magnification of the portrait to be written to Info (Localcoord-compliant display magnification is overwritten)

## [Map]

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
* It can be recognized from the other party that it is a character

The map can be recognized by a `map` trigger and its value can be modified or set by `mapset` state controller.
