# Belt Beast - Klipper setup

Klipper config for the Belt Beast on an IdeaFormer IR3 V2. License: **GPL-3.0** (see `LICENSE`).

## alps.cfg - Mellow FLY-ALPS + autopa

This config uses the ALPS load cell **only for pressure advance tuning** with autopa. The stock IR3 probe and leveling are left alone.

### Requirements

1. **Mellow FLY-ALPS flashed with Klipper firmware** (STM32F072), connected to the host by USB.
2. **Klipper with load cell support.** The `[load_cell]` and ADS131M02 modules come from mainline Klipper (`load_cell.py`, `ads131m0x.py`, `static_pwm_clock.py`, `bulk_sensor_v2.py`). The stock IR3 Klipper does not have them, so update Klipper or backport those files.
3. **autopa** by G0BL1N: <https://github.com/G0BL1N/autopa>

### Install

1. Copy `alps.cfg` next to your `printer.cfg`.
2. Set `serial:` under `[mcu alps]` to your ALPS's ID (run `ls /dev/serial/by-id/`).
3. Tare the load cell at rest and replace `reference_tare_counts` with your own value.
4. Add `[include alps.cfg]` to `printer.cfg` and restart Klipper.

To turn it off again, remove the `[include alps.cfg]` line.

### Use

Run `AUTOPA_FILAMENT`. A pop-up in Fluidd or KlipperScreen asks which filament is loaded (PLA, PETG, ABS, ASA, PAHT-CF or TPU). The macro then:

1. Homes X and Y if needed and parks the nozzle in free air (X125 Y50).
2. Heats to the filament's default temperature.
3. Runs the autopa sweep and applies the result.
4. Stores it as a profile and turns the hotend off.

You can also skip the pop-up:

```
AUTOPA_FILAMENT MATERIAL=PETG TEMP=240 BRAND=Sunlu VFR=12 OFF=1
```

`OFF=0` keeps the hotend hot afterwards. The macro purges up to about 400 mm of filament into the air, so keep the area under the nozzle clear. It prints the `SET_PRESSURE_ADVANCE` line to put in your slicer's start g-code.

## printer.cfg changes

**Bed mesh: keep probing out of the cutter zone.** The Mellow cutter fires when the toolhead runs into the left end block, so the mesh stops at X225:

```
[bed_mesh]
mesh_min: 0,3
mesh_max: 225,3
```

**CPAP part cooling** uses the stock `[fan]` (the IR3's `multi_pin` part fan output). Wire the CPAP kit's adapter board FAN+/FAN- to that port. No config change is needed.
