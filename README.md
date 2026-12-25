# MK3.5 / MK3.5S firmware for E3D Revo HF 60W (unofficial)

Based on Prusa Firmware Buddy v9.2.0. Not supported or endorsed by Prusa or E3D.

**Use at your own risk.** This changes heater self-test behaviour.

## Changes
- New hotend option "E3D Revo HF 60W"
- Separate nozzle self-test window: 205 to 275 °C after 45 s

## Tested on
- MK3.5S, Revo HF 60W HeaterCore
- Self-test result: FILL IN
- Heater cold resistance / peak current: FILL IN
- Print hours: FILL IN

## Requirements
- Flashing needs the xBuddy appendix broken (irreversible, affects warranty)
- The hardware overcurrent trip is about 2.8 A; a heater below about 8.2 Ω may trip it
- PID is not retuned: run M303 and watch the first heat-ups

## Install
Download the .bbf from Releases, copy to USB, reset the printer and flash.
To revert, flash the official Prusa firmware.
