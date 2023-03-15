# File Specifications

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


