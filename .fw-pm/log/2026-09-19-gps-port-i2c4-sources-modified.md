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

## Addendum, same evening: is the I2C4 firmware safe on the boards already in the field?

Netlists exported at every release commit and parsed for the two MCU balls (K10 = PD12, J10 = PD13):

| Commit | Release | PD12 / PD13 |
|---|---|---|
| `92e3998` 2025-04-13 | v1.1.0 | `/I2C2_*` with J3 pins 5/6, R39/R40 pull-ups, D13 ESD: the GPS connector WAS on these pins |
| `be10013`, `8623962` 2025-06/07 | v1.2.0 | same as v1.1.0 |
| `abe0ed3` 2025-07-05 | AirBrain3 (v1.3 line) | stubs, U1 only: J3 moved to I2C1 with the onboard sensors |
| `1f53b25` 2025-10-08 | v1.3.2 | stubs, U1 only |
| `026789f` 2026-09-19 | v2.0.4 | J3 pins 5/6, R18/R19, D13: back on these pins |

Every delivered board is v1.3.x (Dekimo ledger: 289 x v1.3.2 plus 10 x v1.3.1), so in the
field PD12/PD13 are unconnected balls. Consequence per target:

- **ArduPilot**: the two I2C4 lines now carry `PULLUP`, so the STM32 internal pull-ups hold the
  bus idle-high on a v1.3 board; the external-compass probe on bus 1 gets clean NACKs and moves
  on. Without `PULLUP` the lines would float and the probe could stall on a bus that reads busy.
  ChibiOS generator confirms `PIN_PUPDR_PULLUP(12U)` and `(13U)` on port D; `waf copter` exit 0
  after the amend (commit `68415a0d24` on the branch). On v2.0 the internal pull-ups sit in
  parallel with the 5k1 on the board, harmless.
- **Betaflight**: pull-up defaults to off per bus unless the target defines `USE_I2C_PULLUP` for
  every bus (`common_defaults_post.h` line 62); not set here, and enabling it would also change
  I2C1 on shipped boards, so left alone. Betaflight only transacts on bus 4 when a device is
  assigned to it (`mag_i2c_device = 4`), which nobody sets on a v1.3 board. Floating pins with no
  traffic have no effect.
- **INAV**: same shape as Betaflight, not built.
- **v1.1.0 and v1.2.0 prototypes** (never sold): the change is correct for them, they always had
  the GPS connector on these pins.

Verdict: the firmware change is safe to ship to the existing v1.3 fleet, and it is the right
firmware for v2.0 and for the early prototypes. The PRs do not need to wait for fab; upstream
merge and release cycles are the long pole, so earlier is better. Owner decides the timing.
