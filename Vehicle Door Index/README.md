## Natives that use this enum
| Name                                         | Hash               |
|----------------------------------------------|--------------------|
| VEHICLE::SET_VEHICLE_DOOR_CONTROL            | 0xD57F10EBBA814ECF |
| VEHICLE::SET_VEHICLE_DOOR_LATCHED            | 0x06F8A202EB312A3C |
| VEHICLE::SET_VEHICLE_DOOR_OPEN               | 0x550CE392A4672412 |
| VEHICLE::SET_VEHICLE_DOOR_SHUT               | 0x6A3C24B91FD0EA09 |
| VEHICLE::SET_VEHICLE_DOOR_BROKEN             | 0x9666CF20A1C6D780 |
| VEHICLE::SET_DOOR_ALLOWED_TO_BE_BROKEN_OFF   | 0x081FB9D6422F804C |
| VEHICLE::IS_VEHICLE_DOOR_FULLY_OPEN          | 0x7AE191143C7A9107 |
| VEHICLE::_IS_VEHICLE_DOOR_BROKEN             | 0xE979BB5602AD3402 |
| VEHICLE::SET_VEHICLE_INDIVIDUAL_DOORS_LOCKED | 0xA9F1D75195CC40F6 |
## Enum
- Note: The enum name is unofficial. The value names are the ones the script `net_fetch` uses for these numbers.
- Note: The game converts these values to its internal door IDs, so they are **not** the values of [eDoorId](../eDoorId).
```cpp
enum eVehicleDoorIndex
{
	FRONT_LEFT = 0,
	REAR_LEFT = 1,
	FRONT_RIGHT = 2,
	REAR_RIGHT = 3,
	BONNET = 4,
	BOOT = 5,
	MIDDLE_LEFT = 6,
	MIDDLE1_LEFT = 7,
	MIDDLE2_LEFT = 8,
	MIDDLE_RIGHT = 9,
	MIDDLE1_RIGHT = 10,
	MIDDLE2_RIGHT = 11,
};
```
