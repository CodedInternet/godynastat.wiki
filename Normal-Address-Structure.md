This document serves as a guide for the correct addressing of motors such it should be possible to guess what the appropriate address is.
Having a standard structure also helps reduce the possibility of conflicts.
# Motors
|  | Left | Right |
|---|---|---|
| Size | 0x10 | 0x20 |
| Rearfoot Frontal | 0x11 | 0x21 |
| Rearfoot Inclination | 0x12 | 0x22 |
| Forefoot Frontal | 0x13 | 0x23 |
| First ray | 0x14 | 0x24 |

## Control Switches
MCU: 0x20

Pin numbers are important. This order must match.

|  | Left | Right |
|---|---|---|
| Size | 2 | 1 |
| Rearfoot Frontal | 5 | 3 |
| Rearfoot Inclination | 6 | 4 |
| Forefoot Frontal | 9 | 7 |
| First ray | 10 | 8 |

# Sensors
|  | Left | Right |
|---|---|---|
| Rear | 0x15 | 0x25 |
| Front | 0x16 | 0x26 |