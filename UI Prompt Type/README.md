## Natives that use this enum
| Name                                                  | Hash               |
|-------------------------------------------------------|--------------------|
| HUD::\_UI\_PROMPT\_SET\_TYPE                          | 0xF4A5C4509BF923B1 |
| HUD::\_UI\_PROMPT\_ENABLE\_PROMPT\_TYPE\_THIS\_FRAME  | 0x06565032897BA861 |
| HUD::\_UI\_PROMPT\_DISABLE\_PROMPT\_TYPE\_THIS\_FRAME | 0xFC094EF26DD153FA |
## Enum
- Note: This is **not** the enum on the [ePromptType](../ePromptType) page (`PP_*`), which is used by the player UI prompt natives.
```cpp
enum ePromptType
{
	kPromptTypeFrontEnd = 0,
	kPromptTypeScenario = 1,
	kPromptTypeRansack = 2,
	kPromptTypeLooting = 3,
	kPromptTypeHerb = 4,
	kPromptTypeCarriable = 5,
	kPromptTypeCutscene = 6,
	kPromptTypeILO = 7,
	kPromptTypeDynamicScenario = 8,
	kPromptTypeInventory = 9,
	kPromptTypePlayerAction = 10,
	kPromptTypeProximity = 11,
	kPromptTypeTransport = 12,
	kPromptTypeCinematicCamera = 13,
	kPromptTypeLoading = 14,
	kPromptTypeMissionTitle = 15,
	kPromptTypeMountCoverAction = 16,
	kPromptTypePhotoMode = 17,
	kPromptTypeUI = 18,
};
```
