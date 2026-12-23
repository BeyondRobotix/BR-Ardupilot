# BR-Ardupilot

Beyond Robotix fork of [ArduPilot](https://github.com/ArduPilot/ardupilot).

This default branch contains only this README. The firmware source lives on the
branches listed below. Pick the branch for your board and clone it directly:

```sh
git clone --recurse-submodules -b <branch> https://github.com/BeyondRobotix/BR-Ardupilot.git
```

Build instructions are the same as upstream ArduPilot, see
[BUILD.md](https://github.com/ArduPilot/ardupilot/blob/master/BUILD.md). For example:

```sh
./waf configure --board BR_Core
./waf plane
```

## Branches

### Upstream

| Branch | Description |
|---|---|
| `master` | Mirror of ArduPilot `master`. Contains no Beyond Robotix changes; base for upstream contributions. |

### Flight controllers

All BR Core boards are on one branch, `BR-Core-4.7.3`, based on ArduPilot 4.7.3
(Plane-4.7.3 tag). Pick the board that matches your hardware:

| Board (hwdef) | Hardware | Description |
|---|---|---|
| `BR_Core` | **V1.6/V1.7** | Board ID `AP_HW_BR_CORE` (1700). |
| `BR_Core-PWM-ADC` | **V1.6/V1.7** | `BR_Core` with PWM 10 (PB0, J13.10 / J15.30) and PWM 15 (PA0, J13.15 / J15.45) turned into 3.3 V analog inputs, analog pins 10 and 15 (use them in e.g. `RSSI_ANA_PIN` or `BATTx_VOLT_PIN`). Those two PWM outputs are gone; the other outputs keep their numbers. Same board ID and bootloader as `BR_Core`. |
| `BR_Core-V1.5` | **V1.5** (boards in the field) | Board ID `AP_HW_MATEKH743` (1013), matching the MatekH743 bootloader V1.5 boards ship with. PWM 11 on PB1 (TIM3), PWM 17 on PH12. |

**`BR-Core-4.7.3` has not been tested on hardware yet.**

It replaces these branches, which were retired. Their last commits are kept as
tags, where the board is always called `BR_Core`:

| Tag | Replaced by |
|---|---|
| `archive/BR_CORE_V1.7` (4.7.3) | `BR_Core` |
| `archive/BR_CORE_V1.7_PWM_ADC` (4.7.3) | `BR_Core-PWM-ADC` |
| `archive/BR_CORE_HW_DEF_2-4.7.0` (4.7.0) | `BR_Core-V1.5` |

The uploader checks the board ID, so V1.6/V1.7 firmware won't load through the
MatekH743 (1013) bootloader on V1.5 boards, and V1.5 firmware drives PWM 11 on
the wrong pin on V1.6/V1.7 boards.

`BR_Core-PWM-ADC` and `BR_Core-V1.5` include the `BR_Core` hwdef and list only
their differences, so a fix to `BR_Core` reaches all three. When a new stable
release lands, start a new `BR-Core-<version>` branch from its tag and
cherry-pick the board commits across.

### CAN / DroneCAN peripherals (AP_Periph)

The CAN node boards are built on the **latest stable ArduPilot release**,
currently `AP_Periph-4.7.3` (`d9c5097c3d`, the commit upstream's
`AP_Periph-stable` tag points to). Each branch is that tag plus our board
commits and any fixes they need, so they share one baseline. When a new stable release lands,
start a new `-<version>` branch from its tag and cherry-pick the board
commits across, rather than rebasing the old branch.

| Branch | Board (hwdef) | Baseline | Description |
|---|---|---|---|
| `Micro-Node-Periph-4.7.3` | `BeyondRobotixM-Periph` | `AP_Periph-4.7.3` | Micro Node (STM32L431) AP_Periph firmware. Also runs on the CAN Node and the Node Development Board. |
| `CAN-Node-Plus-Periph-4.7.3` | `BR_CANNodePlus` | `AP_Periph-4.7.3` | CAN Node Plus (STM32H723) AP_Periph firmware. |
| `GNSS-Compass-Periph-4.7.3` | `BR_GNSS_MAG` | `AP_Periph-4.7.3` | GNSS + Compass Node (STM32L431): u-blox DAN-F10N GNSS, RM3100 compass and optional IIM-42652 IMU. Board ID 4601. |
| `Power-Module-Periph-4.7.3` | `BR_Core_PowerModule` | `AP_Periph-4.7.3` | BR Core Power Module (STM32L431): INA238 battery monitor with a 0.2 mOhm shunt. Board ID 4602. |

The older branches `Micro-Node-hwdef-2` and `CAN-Node-Plus-Periph` were
retired. Their last commits are kept as the tags `archive/Micro-Node-hwdef-2`
and `archive/CAN-Node-Plus-Periph`.

The Micro Node, CAN Node and CAN Node Plus ship with
[BR_bootloader](https://github.com/BeyondRobotix/BR_bootloader), whether the node runs AP_Periph or Arduino DroneCAN, so either firmware can be
loaded over CAN. Their hwdefs set `AP_BOOTLOADER_FLASHING_ENABLED 0`: AP_Periph
carries no ArduPilot bootloader and `FLASH_BOOTLOADER` can't overwrite ours.
A build gives `AP_Periph.bin` only. The factory `.hex` is BR_bootloader at
`0x08000000` plus that `.bin` at the app address (`0x0800A000` on the L431,
`0x08020000` on the H723); see
[BR-Flash-Test](https://github.com/BeyondRobotix/BR-Flash-Test) for the
merge script.

`BR_GNSS_MAG` and `BR_Core_PowerModule` use ArduPilot's AP_Bootloader instead,
built from each board's `hwdef-bl.dat` and stored in `Tools/bootloaders/`.
The app starts at `0x0800A000`.

Other peripherals:

| Branch | Board (hwdef) | Description |
|---|---|---|
| `BR_GNSS_DAN_F10N` | `BR_GNSS_DAN_F10N`, `BR_Mag_RM3100` | u-blox DAN-F10N GNSS node, on 4.7.0-dev. |
| `BR_MAG_RM3100` | `BR_Mag_RM3100` | RM3100 magnetometer node, on 4.7.0-dev. |
| `ArduinoDroneCAN-Bootloader` | `BeyondRobotixM` | **Obsolete.** Modified AP_Bootloader for the Arduino DroneCAN (Micro Node) board, May 2025. Replaced by BR_bootloader. Don't use. |

### Features

| Branch | Description |
|---|---|
| `dronecan-indicated-airspeed` | DroneCAN `IndicatedAirspeed` / `TrueAirspeed` support in AP_Airspeed, with autotest. Intended for upstream. |
| `AUAV-Add-All` | Additional AUAV airspeed sensor support (`MatekL431-AUAV`). |

### Personal / experimental

| Branch | Description |
|---|---|
| `dev/harvey` | Development branch based on 4.6.3. |
| `anon` | Experimental Micro Node work. |

## Contributing upstream

Changes that are useful to the wider ArduPilot community should be submitted to
[ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) from a branch based
on `master`, following the
[ArduPilot contributing guidelines](https://github.com/ArduPilot/ardupilot/blob/master/.github/CONTRIBUTING.md).

## License

ArduPilot is licensed under the
[GNU General Public License v3](https://github.com/ArduPilot/ardupilot/blob/master/COPYING.txt).
All branches in this repository are distributed under the same license.
