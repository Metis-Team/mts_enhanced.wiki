### General information
**Author:** PhILoX, Timi007  
**Description:**  
Adds a grass and bush cutter to the players interactions allowing to remove grass and bushes ingame.

### Requirements
* [Main](../wiki/Component:-Main)
* ACE (ace_common, ace_interact_menu)

### CBA Settings/Keybinding Options
* Add grass cutter to ACE interaction menu [live-updating]
* Change size of the grass cutter [live-updating]
* Time it takes in seconds to remove grass [live-updating]
* Add bush cutter to ACE interaction menu [live-updating]
* Time it takes in seconds to remove a bush [live-updating]
* Require a designated item (saw) to remove bushes. [live-updating]

### Designated items which are able to remove bushes
If the CBA option "Require item" is enable, a player must have a designated item in their inventory to be able to cut down bushes.

By default these items can be used:
- Folding saw (`mts_cutter_folding_saw`) 
- ACE entrenching tool (`ACE_EntrenchingTool`)

Mods can add additional items by setting the property `mts_cutter_canCutBushes = 1` in the `CfgWeapons` config of the item. E.g.
```cpp
class CfgWeapons {
    class MyBaseItem;
    class MyItem: MyBaseItem {
        mts_cutter_canCutBushes = 1;
    };
};
```

