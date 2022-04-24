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

Go into the 3DEN Editor and place the vehicle you want to place the map onto. Place the map in the position you want it to spawn.
<p align="center">
    <img src="https://i.imgur.com/F00ONbf.jpg" width="1024">
</p>
Make sure that the vehicle has no rotation. Disable the simulation of both vehicle and the map and give them a variable name.
<p align="center">
    <img src="https://i.imgur.com/uHhcsJj.jpg" width="1024">
</p>
<p align="center">
    <img src="https://i.imgur.com/5O33yhg.jpg" width="1024">
</p>

Go into the game, open the debug console and execute:
```sqf
[veh, map] call mts_map_fnc_getPlaceMapOnVehicleParams;
```
<p align="center">
    <img src="https://i.imgur.com/uxItoEk.jpg" width="1024">
</p>

Copy the return value and construct the actual action:
```sqf
["I_APC_Wheeled_03_cannon_F",[1.72229,-0.632324,-0.727155],[[0.00446303,0.99999,-1.04792e-005],[0.984858,-0.00439368,0.173307]]] call mts_map_fnc_placeMapOnVehicle;
```
This action is local and needs to be therefore executed for each player.  
You can place it into the `initLocalPlayer.sqf` of your mission.

If you want the action to only be visible if e.g. a door of the vehicle is open, an additional condition can be added to `mts_map_fnc_placeMapOnVehicle`.