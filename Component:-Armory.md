### General information
**Author:** PhILoX  
**Description:** Adds a GUI for database saved loadouts and backpacks and your are able to equip players directly from the database. Does nothing if server hasn't loaded extdb3 (see: [Database](../wiki/Component:-Database)).

### Requirements
* [Main](../wiki/Component:-Main)
* [Database](../wiki/Component:-Database)
* [ACE3](https://github.com/acemod/ACE3/releases/latest) (interact_menu) (optional)

### Installation
* Create a MySQL/Maria database on the server and run this SQL script: [Armory Database](../blob/release/extras/armory/armory_15_03_2018.sql)
* Install extDB3 ([Installation](https://github.com/SteezCram/extDB3/wiki)) on your server and save the following extDB3 custom ini file into the sql_custom folder of extdb3: [armory.ini](../blob/release/extras/extDB3/sql_custom/armory.ini)  
The following setting in `extdb3-conf.ini` is advised: `Allow Reset = true`  
(This is only needed if you restart or switch missions in one server session.)
* Start the game and check if the RPT has following lines signaling that the database connection was succesful:  
  ```log
  [MTS] (database) INFO: Connected to database 'armory'  
  [MTS] (database) INFO: Protocol 'armory.ini' loaded
  ```
* Create your first equipment category (check the [function header](../blob/release/addons/armory/functions/fnc_equipBackpack.sqf) for more information of the parameters)
```sqf  
["enhanced", ["00000000000000000"]] call mts_armory_fnc_createEquipment;
``` 
* Use the example action on an object and change it to your needs  

Vanilla:  
```sqf  
this addAction ["Equipment: enhanced", {["enhanced", _this select 0] call mts_armory_fnc_openArmory}, nil, 1.5, true, true, "", "true", 5];
``` 
ACE3:
```sqf  
private _actionOpenArmory = [
    "ace_interact_openArmory",
    "Equipment: enhanced",
    "",
    {
        params ["_object", "", "_params"];
        _params params ["_equipmentName"];
        [_equipmentName, _object] call mts_armory_fnc_openArmory;
    },
    {true},
    {},
    ["enhanced"]
] call ace_interact_menu_fnc_createAction;
[this, 0, ["ACE_MainActions"], _actionOpenArmory] call ace_interact_menu_fnc_addActionToObject;
``` 

### Functions
**All relevant information is in the function header**
- **[mts_armory_fnc_createEquipment](../blob/release/addons/armory/functions/fnc_createEquipment.sqf)**
- **[mts_armory_fnc_openArmory](../blob/release/addons/armory/functions/fnc_openArmory.sqf)**  
- **[mts_armory_fnc_equipLoadout](../blob/release/addons/armory/functions/fnc_equipLoadout.sqf)**  
- **[mts_armory_fnc_equipBackpack](../blob/release/addons/armory/functions/fnc_equipBackpack.sqf)**  

### Info
The extDB3 connection will only be established on dedicated servers. If you want to test it on your machine, you need to check the CBA setting "DEBUG: Allow Player database connection"

### Images
<p align="center">
    <img src="https://i.imgur.com/tyDkY0L.jpg" width="1024">
</p>
<p align="center">
    <img src="https://i.imgur.com/qG9DIDA.jpg" width="1024">
</p>