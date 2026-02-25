# Default Penalties
If no rule matches, defaultPenalties apply.

Example:

```"defaultPenalties": [{ "type": "xp_percent", "valueF": 0.5 }]```

# Custom Penalties

## set_health

```{ "type": "set_health", "value": 6.0 }```

Sets the player's health directly.

## set_food

```{ "type": "set_food", "value": 4, "saturationValue": 0.0 }```

Sets hunger and saturation.

## xp_percent

```{ "type": "xp_percent", "valueF": 0.25 }```

Keeps a percentage of total XP. Value must be between 0.0 and 1.0.

## effect

``{ "type": "effect", "effect": "minecraft:slowness", "duration": 200,
"amplifier": 1, "ambient": false, "showParticles": true, "showIcon":
true }``

Applies a status effect in ticks.

## item_drop

```{ "type": "item_drop", "valueF": 0.25 }```

Vanishes all Curse of Vanishing items, and removes a configurable percentage of an items count (rounded up) if that item is in the tag ```#death_penalty:item_drop_penalty_items```