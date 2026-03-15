# Whirlpool LSN1000JQ0 Timer State Table

This table represents the cam sequence and switch states for the timer (Part No. 3954584).

**Legend:**
- **X**: Switch Closed (ON)
- **-**: Switch Open (OFF)
- **Cam Steps**: 180 seconds per step.

| Step | Cycle | Machine Function | SW 14 | SW 12 | SW 10 | SW 8 | SW 6 | SW 4 | SW 2 | SW 13/48 (Spray/Agit) |
| :--: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | **HEAVY** | FILL - AGITATE HI | - | - | X | X | X | - | X | - |
| 2 | | FILL & WASH | X | - | X | X | X | - | - | - |
| 4 | | DRY AGITATE - LO | X | - | - | X | X | X | - | - |
| 6 | | DRAIN HI / SPIN HI | - | X | X | - | - | - | - | - |
| 8 | | AGITATE HI | X | - | X | X | X | - | - | - |
| 10 | | FILL & RINSE | - | - | - | - | - | - | X | X (Spray) |
| 12 | | DRAIN HI | - | X | X | - | - | - | - | - |
| 14 | | SPIN HI | - | X | X | - | - | - | - | X (Spray) |
| 16 | | OFF | - | - | - | - | - | - | - | - |
| | | | | | | | | | | |
| **18** | **REGULAR** | FILL - AGITATE HI | - | - | X | X | X | - | X | - |
| 20 | | FILL & WASH | X | - | X | X | X | - | - | - |
| 22 | | DRAIN HI | - | X | X | - | - | - | - | - |
| 24 | | SPIN HI | - | X | X | - | - | - | - | X (Spray) |
| 26 | | SPRAY | - | X | X | - | - | - | - | X (Spray) |
| 28 | | OFF | - | - | - | - | - | - | - | - |
| | | | | | | | | | | |
| **30** | **PERM PRESS** | FILL - AGITATE HI | - | - | X | X | X | - | X | - |
| 32 | | FILL - AGITATE LO | X | - | - | X | X | - | - | - |
| 34 | | 1/2 TUB DRAIN | - | X | X | - | - | - | - | - |
| 36 | | FILL - AGITATE LO | X | - | - | X | X | - | - | - |
| 38 | | DRAIN HI | - | X | X | - | - | - | - | - |
| 40 | | SPIN LO | - | X | - | - | - | - | - | X (Spray) |
| 42 | | FILL & RINSE | - | - | - | - | - | - | X | - |
| 44 | | DRAIN HI | - | X | X | - | - | - | - | - |
| 46 | | SPIN LO | - | X | - | - | - | - | - | - |
| 48 | | SPRAY | - | X | - | - | - | - | - | X (Spray) |
| 50 | | OFF | - | - | - | - | - | - | - | - |
| | | | | | | | | | | |
| **40*** | **DELICATE** | FILL - AGITATE LO | - | - | - | X | X | - | X | - |
| 42 | | INTERMITTENT AGIT | X | - | - | X | X | - | - | X (Pattern) |
| 44 | | DRAIN HI | - | X | X | - | - | - | - | - |
| 46 | | SPIN LO | - | X | - | - | - | - | - | X (Spray) |
| 48 | | SPRAY | - | X | - | - | - | - | - | X (Spray) |
| 50 | | OFF | - | - | - | - | - | - | - | - |

*\*Note: The Delicate cycle shares steps 40-50 with the end of Perm Press but with different logic (Intermittent Agitation).*

## Switch Functions (Inferred)
- **SW 14**: Agitate / Wash Logic
- **SW 12**: Drain / Spin (Tub)
- **SW 10**: Motor Speed (Closed = HI, Open = LO)
- **SW 8**: Agitate / Spin Direction Control
- **SW 6**: Agitate / Spin Direction Control
- **SW 4**: Bypass / Dry Agitate Logic
- **SW 2**: Fill (Water Valve Power)
- **SW 13/48**: Spray Rinse / Intermittent Agitation Control
