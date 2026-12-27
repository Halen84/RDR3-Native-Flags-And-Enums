## Natives that use this enum
| Name                                              | Hash               |
|---------------------------------------------------|--------------------|
| INVENTORY::\_SET\_PED\_OBJECT\_INTERACTION\_FLAGS | 0x9E58207B194488AC |
## Enum
```cpp
enum eObjectInteractionFlags
{
	OBJECT_INTERACTION_ENABLE_BUY = (1 << 0),
	OBJECT_INTERACTION_ENABLE_STEAL = (1 << 1),
	OBJECT_INTERACTION_ENABLE_INSPECT = (1 << 2),
	OBJECT_INTERACTION_DISABLE_LOOTING = (1 << 3),
	OBJECT_INTERACTION_DISABLE_PICKUP_INTERACTIONS = (1 << 4),
};
```
