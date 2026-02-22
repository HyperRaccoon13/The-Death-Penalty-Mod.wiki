# Fields

### name
Human-readable rule name.

```"name": "Zombie Sword Death"```

string

### priority
Higher numbers evaluate first.

```"priority": 50```

number

### when
Matches the cause category.

```"when": ["inFire", "onFire"]```

(array of strings)

### where 
Matches the dimension ID.

```"where": ["minecraft:overworld"]```

(array of strings)

### from 
Matches attacker entity type.

```"from": ["minecraft:zombie"]```

(array of strings)

### using 
Matches attacker held item, projectile item, or damage source entity.

```"using": ["minecraft:*_sword"]```

(array of strings) 


### penalties 
List of penalties to apply.

```"penalties": \[ { "type": "set_food", "value": 2, "saturationValue": 0.0 } ]```

(array)
### Note
Any matching field may be omitted or empty to match everything.