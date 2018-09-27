# Component: Armory

### General information
**Author:** PhILoX  
**Description:** Adds a GUI for database saved loadouts and backpacks.

### Requirements
* [MTS Main](/Component:-Main)
* [MTS Database](/Component:-Database)

### Functions
**All relevant information is in the function header**
- **[mts_armory_fnc_openArmory](../blob/release/addons/armory/functions/fnc_openArmory.sqf)** 
 
Example with action:  
```sqf  
this addAction ["Equipment: Flecktarn",{["FschJg Flecktarn", _this select 0] call mts_armory_fnc_openArmory}, nil, 1.5, true, true, "", "true", 5];
```  
- **[mts_armory_fnc_equipLoadout](../blob/release/addons/armory/functions/fnc_equipLoadout.sqf)**  
- **[mts_armory_fnc_equipBackpack](../blob/release/addons/armory/functions/fnc_equipBackpack.sqf)**  