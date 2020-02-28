
## AiLevelF

In Ikemen GO the AI level can be a float value.

``AiLevel`` still returns an integer (For compatibility reasons)

``AiLevelF`` returns the full float32 number.

## GetHitVar(score)

Returns the value of the HitDef score that opponent receives for this hit.

Hint: Can be used for example to prevent default score assignment (coded in CNS/ZSS) when custom score is granted by HitDef.

```ini
trigger1 = target, GetHitVar(score) = 0
```

## TeamMode = Tag

Now TeamMode can also return "Tag".

```ini
trigger1 = TeamMode = Tag
```

## Win *(more win types support)*

Win sctrl can be now suffixed also with "Normal", "Special", "Hyper", "Cheese", "Throw", "Suicide", or "Teammate" to return true only when the round has been won by a normal / special / hyper attack, while blocking, by normal throw, by committing suicide (e.g. F1/ctrl+F1), or by being defeated by your own team partner, respectively.
