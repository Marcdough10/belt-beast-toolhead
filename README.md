# Belt Beast Toolhead

A toolhead upgrade for the **IdeaFormer IR3 V2** belt printer, by **Marcus Doughten** and **Native Research**.

![Belt Beast toolhead](images/toolhead.png)

## Build guide

**[Belt Beast Toolhead Build Guide (PDF)](Build%20Guide/Belt%20Beast%20Toolhead%20Build%20Guide.pdf)**: 21 steps, from heat-set inserts to the finished toolhead. You build it on the bench first, so the printer keeps working until the swap.

## Assembly animation

**[Watch the assembly animation](https://marcdough10.github.io/belt-beast-toolhead/Assembly%20Animation/)**: the whole build animated in 3D from the FreeCAD assembly, step by step, with the teardown photos. Drag to orbit, scroll to zoom. It runs in the browser, nothing to install.

The files are in [`Assembly Animation/`](Assembly%20Animation/). To run your own copy offline, serve that folder (it loads its model with fetch, so it won't open straight from the file):

```bash
cd "Assembly Animation" && python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Features

- **CPAP part cooling.** A remote blower feeds a duct around the nozzle, with no part fan on the toolhead.
- **Bondtech LGX Lite V2 extruder** on a bracket with a built-in D2F filament sensor.
- **Mellow Goliath air-cooled hotend** with its own 25 mm fan.
- **Mellow filament cutter**, triggered by running the toolhead into the left end block. No extra motor.
- **Ready for multicolor** with a CN3D MMX and Happy Hare.
- **Mellow Fly ALPS load cell** (optional) for automatic pressure advance with autopa.
- **Front cover** with a 2-color Sabertooth logo inlay, or plain so you can add your own design.

| Next to the stock toolhead | CPAP duct |
|---|---|
| <img src="images/build-vs-stock.jpg" width="380"> | <img src="images/build-duct.jpg" width="380"> |

## You also need

- **A CPAP blower kit and hose** for part cooling. The blower runs from the printer's part fan port. No housing is needed.
- **The right nozzle.** Use the IdeaFormer IR3 V2 nozzle (M6, 7 mm thread, 15 mm long). A standard V6 nozzle is too short.

## What's here

| Folder | Contents |
|---|---|
| `Build Guide/` | Guide as PDF and HTML |
| `Assembly Animation/` | 3D assembly animation ([live page](https://marcdough10.github.io/belt-beast-toolhead/Assembly%20Animation/)) |
| `Print/` | Print-ready 3MF files |
| `STEP/` | The same parts as STEP |
| `CAD/` | FreeCAD file of the full printer assembly |
| `Klipper/` | ALPS + autopa config and bed mesh change |
| `BOM.txt`, `BOM.csv` | Every printed and bought part, with screw sizes |

## Printing notes

- Print the carriage, CPAP duct and LGX bracket in a heat-resistant material. They sit next to the hotend.
- `Front cover v8.3mf` is a 2-color project: body = filament 1, logo = filament 2. Print it with a 0.25 mm nozzle: the logo's finest lines and gaps are 0.3 mm.
- `Carriage.3mf` is one solid, already in print orientation.

## Motor cooling

CPAP cooling for the X and Y motors is a separate, optional build: **[belt-beast-motor-cooling](https://github.com/Marcdough10/belt-beast-motor-cooling)**. Its housing can also hold the toolhead's blower.

## Credits

The carriage and CPAP duct are heavily remixed from the [Voron Lich King Toolhead](https://www.printables.com/model/1584696) by **sanakess** (CC BY-NC). Full list in [CREDITS.md](CREDITS.md).

## License

Models, CAD and docs: **[CC BY-NC-SA 4.0](LICENSE)**. Build it, remix it, share it. Please don't sell it.

Klipper configs and macros: **[GPL-3.0](Klipper/LICENSE)**.
