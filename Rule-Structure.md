# Fields

### name
Human-readable rule name.\
```"name": "Zombie Sword Death"```\
<sup>*Type: String*</sup>


### priority
Higher numbers evaluate first.\
```"priority": 50```\
<sup>*Type: Number*</sup>

### when
Matches the cause category.\
```"when": ["inFire", "onFire"]```\
<sup>*Type: Array of Strings*</sup>

### where 
Matches the dimension ID.\
```"where": ["minecraft:overworld"]```\
<sup>*Type: Array of Strings*</sup>

### from 
Matches attacker entity type.\
```"from": ["minecraft:zombie"]```\
<sup>*Type: Array of Strings*</sup>

### using 
Matches attacker held item, projectile item, or damage source entity.\
```"using": ["minecraft:*_sword"]```\
<sup>*Type: Array of Strings*</sup>


### penalties 
List of penalties to apply.\
```"penalties": \[ { "type": "set_food", "value": 2, "saturationValue": 0.0 } ]```\
<sup>*Type: Array*</sup>

## Note
Any matching field may be omitted or empty to match everything.