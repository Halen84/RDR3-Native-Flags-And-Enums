## Natives that use this enum
| Name                                 | Hash               |
|--------------------------------------|--------------------|
| PED::\_SET\_PED\_MELEE\_FLAG         | 0x57F35552E771BE9D |
| PED::\_CLEAR\_PED\_MELEE\_FLAG       | 0x7C10221CE718AA72 |
| PED::\_IS\_PED\_MELEE\_FLAG\_ENABLED | 0x0D3B1568917EBDA0 |
## Enum
```cpp
enum CActionFlags__MeleeFlag
{
	AMF_FORCE_ATTACK = 0,
	AMF_FORCE_GRAPPLE = 1,
	AMF_FORCE_BLOCKING = 2,
	AMF_FORCE_COUNTER = 3,
	AMF_FORCE_TAUNT = 4,
	AMF_FORCE_DODGE = 5,
	AMF_FORCE_PARRY = 6,
	AMF_FORCE_DISARM = 7,
	AMF_FORCE_LEAD_IN = 8,
	AMF_FORCE_INTIMIDATION_MODE = 9,
	AMF_FORCE_AUTO_GRAPPLE = 10,
	AMF_ALLOW_KNOCKOUT = 11,
	AMF_0xED17FCF0 = 12,
	AMF_UNUSED = 13,
	AMF_USE_GRAPPLE_STRAFE = 14,
	AMF_FORCE_STATIONARY_REACTIONS = 15,
};
```
