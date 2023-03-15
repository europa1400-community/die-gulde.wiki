## Data/A_Geb.dat

Contains x blocks of buildings.
Length of one struct: 589 Bytes

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 1 | u8 | Building Type |
| 1 | 32 | ASCII | Building Name |
| 579 | 4 | u32 | Building Time |
| 583 | 1 | u8 | Building Level |
| 584 | 4 | u32 | Building Price |

## Data/A_Obj.dat

Contains x blocks of building extensions.
Length of one struct: 65 Bytes

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 1 | u8 | Object Type |
| 1 | 32 | ASCII | Object Name |
| 33 | 1 | u8 | Object Level |
| 34 | 4 | u32 | Object Time |
| 38 | 8 | u16[4] | ? |
| 46 | 8 | u16[4] | ? |
| 54 | 2 | u16 | ? |
| 56 | 2 | u16 | Object Price |
| 60 | 2 | u16 | ? |

