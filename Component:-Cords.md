### General information
**Author:** PhILoX, Timi007  
**Description:** 
Adds cords for PBW uniforms (BW Kleiderkammer) if PBW is loaded. Also adds the major rank.

### Requirements
* [Main](../wiki/Component:-Main)
* [Common](../wiki/Component:-Common)
* [PBW](https://steamcommunity.com/sharedfiles/filedetails/?id=835394852) (optional)
* ACE (ace_interact_menu)

### CBA Settings/Keybinding Options
* Add cords to ACE interaction menu [Requires mission restart!]
* List of player UIDs who are allowed to use the major rank. Format: ["01234","56789"] (No Spaces between commas!)

### Functions
**All relevant information is in the function header**
- **[mts_cords_fnc_placeCordOnUniform](../blob/release/addons/cords/functions/fnc_placeCordOnUniform.sqf)**

### Texture paths
```sqf
//Inf FA/OA Fleck
_path = "z\mts_enhanced\addons\cords\data\cords\inf\fleck\mts_cords_inf_fleck_fa_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\inf\fleck\mts_cords_inf_fleck_oa_co.paa";

//Inf FA/OA Tropen
_path = "z\mts_enhanced\addons\cordss\data\cords\inf\tropen\mts_cords_inf_tropen_fa_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\inf\tropen\mts_cords_inf_tropen_oa_co.paa";

//Pz FA/OA Fleck
_path = "z\mts_enhanced\addons\cords\data\cords\pz\fleck\mts_cords_pz_fleck_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\pz\fleck\mts_cords_pz_fleck_fa_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\pz\fleck\mts_cords_pz_fleck_oa_co.paa";

//Pz FA/OA Tropen
_path = "z\mts_enhanced\addons\cords\data\cords\pz\tropen\mts_cords_pz_tropen_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\pz\tropen\mts_cords_pz_tropen_fa_co.paa";
_path = "z\mts_enhanced\addons\cords\data\cords\pz\tropen\mts_cords_pz_tropen_oa_co.paa";

//command for placing texture
unit setObjectTextureGlobal [2, _path];
```