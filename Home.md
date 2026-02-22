# Death Penalty  Wiki

This wiki explains every available configuration option, with
examples.
 
### Table of Contents
1. [Penalty Types](Penalty-Types)
2. [Global Configuration](Global-Configuration)
3. [Rule Structure](Rule-Structure)



### Config File
```config/death_penalty.json```

### Matching System
Exact Match: minecraft:zombie

Wildcard Match: ```minecraft:*_sword``` ```mymod:boss_*```

Tag Match: #namespace:tagname

### Full Example of a config
```json
{
  "global": {
    "enabled": true,
    "onlyWithKeepInventory": true,
    "dev": false,
    "matchMode": "FIRST"
  },
  "rules": [
    {
      "name": "Death By Fire (Overworld only)",
      "priority": 0,
      "when": [
        "inFire",
        "onFire"
      ],
      "where": [
        "minecraft:overworld"
      ],
      "from": [],
      "using": [],
      "penalties": [
        {
          "type": "set_food",
          "value": 1,
          "saturationValue": 0.0
        }
      ]
    },
    {
      "name": "All zombie melee deaths hurt",
      "priority": 50,
      "from": ["minecraft:zombie"],
      "using": ["minecraft:*_sword"],
      "penalties": [
        { "type": "set_food", "value": 4, "saturationValue": 0.0 }
      ]
    }
  ],
  "defaultPenalties": [
    {
      "type": "xp_percent",
      "valueF": 0.25
    }
  ]
}
```
