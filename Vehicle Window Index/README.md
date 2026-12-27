## Natives that use this enum
| Name                              | Hash               |
|-----------------------------------|--------------------|
| VEHICLE::REMOVE_VEHICLE_WINDOW    | 0x745F15A215F2DDF1 |
| VEHICLE::IS_VEHICLE_WINDOW_INTACT | 0x0E7910A63E05B12C |
## Enum
- Note: The enum name is unofficial. 0 - 3 are named like in `CVehicleEntryPointInfo::eWindowId`, 4 - 7 after the vehicle part the game picks for them.
- Note: The game converts these values to its internal window IDs, so they are **not** the values of [eWindowId](../eWindowId).
```cpp
enum eVehicleWindowIndex
{
	FRONT_LEFT = 0,
	FRONT_RIGHT = 1,
	REAR_LEFT = 2,
	REAR_RIGHT = 3,
	MIDDLE_LEFT = 4,
	MIDDLE_RIGHT = 5,
	WINDSCREEN = 6,
	WINDSCREEN_R = 7,
};
```
