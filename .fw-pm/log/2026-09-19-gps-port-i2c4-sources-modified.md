# 2026-09-19: GPS-port I2C4 gap, sources modified and built

Board rev 2.0 routes the GPS connector I2C to PD12/PD13. On the STM32H743 that is I2C4 (net
labels and the pcb-pm plan say I2C2, which does not exist on those pins). Until today only PX4
defined the bus. Found by the independent verification; record in the vault
`50-Resources/20-Operations/2026-09-19-verification-AirBrain-AirPilot-production.md`.

| Target | Edit | Built | Where |
|---|---|---|---|
| ArduPilot | `I2C_ORDER I2C1 I2C4`, `PD12 I2C4_SCL I2C4`, `PD13 I2C4_SDA I2C4`, `HAL_I2C_INTERNAL_MASK 1`, comments | generator emits `HAL_I2C4_CONFIG` on AF4; `waf copter` for AIRBRAINH743, see result line below | `/home/a/GIT/ardupilot` branch `airbrainh743-i2c4`; vendor copy `firmware/Ardupilot/sourcecode/hwdef.dat` |
| Betaflight | `USE_I2C_DEVICE_4`, `I2C4_SCL_PIN PD12`, `I2C4_SDA_PIN PD13`, comment | `make AIRBRAINH743` exit 0 (2026.6.0-alpha tree) | `/home/a/GIT/betaflight/src/config/configs/AIRBRAINH743/`; PR branch `airbrainh743-i2c4` in `/home/a/GIT/betaflight-config` at `configs/GEUP/AIRBRAINH743/config.h`, commit `a778e41`; vendor copy `firmware/Betaflight/sourcecode/config.h` |
| INAV | `USE_I2C_DEVICE_4`, `I2C4_SCL PD12`, `I2C4_SDA PD13` | not built, no INAV tree locally | `firmware/INAV/sourcecode/target.h` |
| PX4 | none needed | | already `initI2CBusExternal(4)` |

Design notes. Onboard mag and baro stay on I2C1 in every target; the new bus is external only.
ArduPilot probes external compasses on bus 1 automatically. Betaflight has a single mag instance,
so a compass on the GPS connector needs `mag_i2c_device = 4` at the user's end. Rev 1.3 boards
leave PD12/PD13 unconnected; the scan finds nothing, which is harmless but should be confirmed
once on a field board for boot time.

Not pushed anywhere. Not upstreamed. Factory image `manufacturing/airbrain_h743.bin` still
carries the I2C1-only config; which Betaflight version the rebuilt image should track is an
owner decision. The alternative, reverting J3 to I2C1 in hardware, is also still open.

Result line (added after the build finished): `./waf configure --board AIRBRAINH743 && ./waf copter` exit 0, `build/AIRBRAINH743/bin/arducopter.apj` produced, commit `8160bdc3b0` on the branch.
