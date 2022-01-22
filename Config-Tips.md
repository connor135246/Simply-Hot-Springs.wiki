## Whitelist Tips
On the tooltip for the `Biome Name Whitelist` and the `Biome Type Whitelist`, it says:  
_"If empty, all biomes/biome types are allowed. The Biome Type Whitelist and Biome Name Whitelist are not both required to be satisfied. You can use a period as a dummy entry."_  
What exactly does that mean? I'll explain here.  

If both OR only one of the `Biome Name Whitelist` and the `Biome Type Whitelist` are empty, all non-blacklisted biomes will be allowed.  

If you want Hot Springs to only generate in biomes in the `Biome Name Whitelist`, you have to put something in the `Biome Type Whitelist` so that it isn't empty. The opposite is also true: If you want Hot Springs to only generate in biomes in the `Biome Type Whitelist`, you have to put something in the `Biome Name Whitelist` so that it isn't empty.  

You can put whatever you want in the other whitelist to make sure it isn't empty, even if it isn't a real biome/biome type. However, you'll get a warning in the console every time you load the config that your entry was invalid. This can be a little annoying. So a single period was designated as a special entry that ensures the whitelist isn't empty, but won't put a warning in the console.  

That's what it means. If you're interested in the reason why it works like this, you can keep reading. But this next bit is mainly just a reminder for myself.
### Reasoning
The reason it's like this is because whitelists can be used for different reasons.  
Sometimes you might want to use the whitelists as a way to ensure certain biomes that would otherwise be excluded via blacklist are included anyway.  
Other times you might want to use whitelists as a way to ensure that only whitelisted biomes are allowed.  

**Here are some examples of only using one whitelist.**  
If you want Hot Springs to generate only in _minecraft:birch_forest_, you might try this:  
* `Biome Name Blacklist`: [ ]
* `Biome Name Whitelist`: [ _minecraft:birch_forest_ ]
* `Biome Type Blacklist`: [ ]
* `Biome Type Whitelist`: [ ]

If you want Hot Springs to generate in any biome that's a _FOREST_ (unless that biome is the _minecraft:birch_forest_ biome, in which case Hot Springs can't generate there), you might try this:  
* `Biome Name Blacklist`: [ _minecraft:birch_forest_ ]  
* `Biome Name Whitelist`: [ ]
* `Biome Type Blacklist`: [ ]
* `Biome Type Whitelist`: [ _FOREST_ ]

The opposite of the previous example. If you want Hot Springs to generate everywhere except in any biome that's a _FOREST_ (unless that biome is the _minecraft:birch_forest_ biome, in which case Hot Springs can generate there), you might try this:  
* `Biome Name Blacklist`: [ ]  
* `Biome Name Whitelist`: [ _minecraft:birch_forest_ ]
* `Biome Type Blacklist`: [ _FOREST_ ]
* `Biome Type Whitelist`: [ ]

With the current rule of _"If empty, all biomes/biome types are allowed. The Biome Type Whitelist and Biome Name Whitelist are not both required to be satisfied."_:  
* The first example actually allows every single biome to have Hot Springs. 
* The second example actually allows every single biome except _minecraft:birch_forest_ to have Hot Springs.  

It might seem like the obvious solution is to change the rule to _"If the Biome Type Whitelist and Biome Name Whitelist are BOTH empty, all biomes are allowed."_. However, if we do that:
* The third example actually allows only _minecraft:birch_forest_ to have Hot Springs.

It's kind of hard to figure out the user's intentions. That's why it's easier to have the user tell us their intentions.  

**The corrected first and second examples:**  
If you want Hot Springs to generate only in _minecraft:birch_forest_:  
* `Biome Name Blacklist`: [ ]
* `Biome Name Whitelist`: [ _minecraft:birch_forest_ ]
* `Biome Type Blacklist`: [ ]
* `Biome Type Whitelist`: [ _._ ]

If you want Hot Springs to generate in any biome that's a _FOREST_ (unless that biome is the _minecraft:birch_forest_ biome, in which case Hot Springs can't generate there):  
* `Biome Name Blacklist`: [ _minecraft:birch_forest_ ]  
* `Biome Name Whitelist`: [ _._ ]
* `Biome Type Blacklist`: [ ]
* `Biome Type Whitelist`: [ _FOREST_ ]
