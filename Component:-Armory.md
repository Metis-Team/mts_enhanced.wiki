### General information
**Author:** PhILoX  
**Description:** Adds a GUI for database saved loadouts and backpacks. Does nothing if server hasn't loaded extdb3 (see: [Database](../wiki/Component:-Database)).

### Requirements
* [Main](../wiki/Component:-Main)
* [Database](../wiki/Component:-Database)

### Installation
* Create a MySQL Database with this sql script: [Armory Database](https://github.com/Metis-Team/mts_enhanced/blob/master/extras/armory/armory_15_03_2018.sql)
* Install extdb3 ([Installation](https://github.com/SteezCram/extDB3/wiki)) on your server and save this extdb3 custom ini file into the sql_custom folder of extdb3: [armory.ini](https://github.com/Metis-Team/mts_enhanced/blob/master/extras/extDB3/sql_custom/armory.ini)
* Use the example function and change it to your needs

### Functions
**All relevant information is in the function header**
- **[mts_armory_fnc_openArmory](../blob/release/addons/armory/functions/fnc_openArmory.sqf)** 
 
Example with action:  
```sqf  
this addAction ["Equipment: Flecktarn",{["FschJg Flecktarn", _this select 0] call mts_armory_fnc_openArmory}, nil, 1.5, true, true, "", "true", 5];
```  
- **[mts_armory_fnc_equipLoadout](../blob/release/addons/armory/functions/fnc_equipLoadout.sqf)**  
- **[mts_armory_fnc_equipBackpack](../blob/release/addons/armory/functions/fnc_equipBackpack.sqf)**  