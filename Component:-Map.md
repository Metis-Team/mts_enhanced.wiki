### General information
**Author:** PhILoX, Timi007  
**Description:** Adds actions for the player to place his current map on the ground for others to look into.

### Requirements
* [Main](../wiki/Component:-Main)
* ACE (ace_common, ace_interact_menu)

### Functions
**All relevant information is in the function header**
- **[mts_map_fnc_addOpenMapAction](../blob/release/addons/map/functions/fnc_addOpenMapAction.sqf)**
- **[mts_map_fnc_addPickupMapAction](../blob/release/addons/map/functions/fnc_addPickupMapAction.sqf)**
- **[mts_map_fnc_placeMapOnVehicle](../blob/release/addons/map/functions/fnc_placeMapOnVehicle.sqf)**
- **[mts_map_fnc_getPlaceMapOnVehicleParams](../blob/release/addons/map/functions/fnc_getPlaceMapOnVehicleParams.sqf)**

### Placing map on vehicles
To add an action for placing the map on a vehicle (attaching the map to the vehicle), the required parameter can be retrieved using `mts_map_fnc_getPlaceMapOnVehicleParams`. Simply place the map on the vehicle at the desired location and call `mts_map_fnc_getPlaceMapOnVehicleParams` passing the vehicle and map objects. The resulting array is the parameter for `mts_map_fnc_placeMapOnVehicle`.

If you want the action to only be visible if e.g. a door of the vehicle is open, an additional condition can be added to `mts_map_fnc_placeMapOnVehicle`.