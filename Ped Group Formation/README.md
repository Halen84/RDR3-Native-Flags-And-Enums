## Natives that use this enum
| Name                         | Hash               |
|------------------------------|--------------------|
| PED::SET\_GROUP\_FORMATION   | 0xCE2F5FC3AF7E8C1E |
| PED::\_GET\_GROUP\_FORMATION | 0x13A1B061007C906B |
## Enum
- Note: Only 0 - 3 are the same for these natives. They accept 0 - 10, but 4 - 10 are converted to other internal types, so the names below **do not apply** to those values.
```cpp
enum CPedFormationTypes__Name
{
	FORMATION_LOOSE = 0,
	FORMATION_SURROUND_FACING_INWARDS = 1,
	FORMATION_SURROUND_FACING_AHEAD = 2,
	FORMATION_LINE_ABREAST = 3,
	FORMATION_ARROWHEAD = 4,
	FORMATION_V = 5,
	FORMATION_FOLLOW_IN_LINE = 6,
	FORMATION_SINGLE = 7,
	FORMATION_CUSTOM = 8,
	FORMATION_COMPANIONAI = 9,
	FORMATION_COMPANIONAI_FLANK = 10,
	FORMATION_COORDINATED_FIRING = 11,
	FORMATION_TWO_BY_TWO = 12,
};
```
