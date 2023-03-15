## Data/A_Geb.dat

Contains x blocks of buildings.<br>
Length of one struct: 589 Bytes

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 1 | u8 | Building Type |
| 1 | 32 | ASCII | Building Name |
| 579 | 4 | u32 | Building Time |
| 583 | 1 | u8 | Building Level |
| 584 | 4 | u32 | Building Price |

## Data/A_Obj.dat

Contains x blocks of building extensions.<br>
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

## sfx/*.sbf

Contain one or multiple sounds with a specified amount of variants.

### SBF Header

Length: 324 Bytes

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 304 | ASCII | SBF Name |
| 308 | 4 | u32 | Sound Count |

### Sound Header

Length: 64 Bytes * Sound Count

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 4 | u32 | Relative Start Address |
| 4 | 48 | ASCII | Sound Name |
| 54 | 2 | u16 | Variant Count |

### Sound Data

Format: RIFF WAVE or MP3 (in case of fanfaren.sbf)<br>
Length: Can be determined by Relative Start Address or RIFF WAVE Header.<br>

Some RIFF WAVE files include a `fact` header, which probably means they are compressed.

## gfx/Gilde_add_on_german.gfx

### GFX Header

Length: 4 Bytes

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 4 | u32 | Graphics Count |

### Graphics Header

Length: 84 Bytes * Graphics Count

| Position | Length | Type | Description |
| ---- | ------ | ---- | ----------- |
| 0 | 32 | ASCII | Graphics Name |
| 48 | 4 | u32 | Relative Start Address |
| 80 | 2 | u16 | Graphics Width |
| 82 | 2 | u16 | Graphics Height |

### Graphics Data

Format: RGB<br>
Length: Width * Height * 3 Bytes<br>
> Offset?

### Resources/gamedata/saves/*.SAV

Gzip compressed archives that contain the binary savegame file.
Savegames files can be manipulated and reintroduced into the archive without breaking anything.


