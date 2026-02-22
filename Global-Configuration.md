# Options

### enabled
Enables or disables the entire mod.\
<sup>*Type: Boolean*</sup>

### onlyWithKeepInventory
If true, penalties only apply when the keepInventory gamerule is enabled.\
<sup>*Type: Boolean*</sup>

### dev
Enables debug logging in console and chat. Highly
recommended while building rules.\
<sup>*Type: Boolean*</sup>

### matchMode 
FIRST -> Only the highest-priority matching rule applies.\
ALL -> Every matching rule applies (stacking penalties).\
<sup>*Type: String*</sup>


## Example
```json
  "global": {
    "enabled": true,
    "onlyWithKeepInventory": true,
    "dev": false,
    "matchMode": "FIRST"
  },
```
