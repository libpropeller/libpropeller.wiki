This page details that status of each class in libpropeller. Since libpropeller changes very fast it's intended to give a quick overview of what works, what doesn't, and so. Options for each class are:

Status | Description
-------|------------
Gold | Gold objects have been used extensively, have complete documentation, testing, and features, and are not expected to change significantly.
Silver | Silver objects have documentation, testing, and have been used in the field. Silver objects may undergo major overhauls.
Bronze | Bronze objects are new, with incomplete unit tests, documentation, or use in the field. Bronze objects are tested for basic functionality, but may still have bugs.
Deprecated | Deprecated objects have been decommissioned for one reason or another, and are unsupported.

Any of the above categories may be modified with a + or -. A + indicates that it is close to one level above while a - indicates that it is close to one level below.

Class | Status | Notes
------|--------|------
EEPROM | Silver |
Elum | Deprecated | See Pin for most of the same functionality.
FullDulpexSerial | Deprecated | See Serial for a better object.
GPSParser | Silver |
I2C | Silver+ |
I2CBase | Silver+ |
L3GD20 | Silver |
LSM303DLHC | Silver |
MAX17048 | Silver |
MCP3208 | Silver |
MS5611 | Silver- |
MTK3339 | Bronze+ | Good code, but no unit testing available
Numbers | Silver |
PCF8523 | Silver |
Pin | Silver+ |
PulseWidthReader | Bronze |
PWM2 | Bronze |
PWM32 | Bronze |
QuadratureEncoder | Bronze |
Scheduler | Silver- |
SD | Silver- | Works fine, but FAT32 things are messy
SDSafeSPI | Silver- |  Works fine, but FAT32 things are messy
Serial | Silver+ |
Stopwatch | Silver |
VNH2SP30 | Bronze |

