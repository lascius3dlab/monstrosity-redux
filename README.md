# Monstrosity Redux

A toolhead for the Trianglelab CHC XL hotend with dual 5015 part cooling. It is a continuation of the original Monstrosity toolhead, and every part is included as an editable STEP.

> **Status: printed and running** with an Orbiter 2.5 extruder and an Orbitool O2S board.

<img src="images/monstrosity_redux.png" alt="CAD view of the assembled Monstrosity Redux toolhead" width="500">

## In action

<img src="images/printing.gif" alt="Monstrosity Redux printing small yellow parts" width="300">

Shown with an Orbiter 2.5 and an Orbitool O2S board. [Full video](images/printing.mp4)

## Features

- Dual 5015 part cooling with separate left and right ducts
- Split cowl: main body plus bolt-on ducts
- Carriage mounts for MGN12H and MGN9H
- Top mount for an Orbiter 2 or 2.5 extruder
- Cartographer probe mount

## Printed parts

![Printed parts](images/parts_overview.png)

| Part | Qty | Notes |
|---|---|---|
| `Core` | 1 | |
| `Cowl_Body` | 1 | |
| `Duct_Left` | 1 | |
| `Duct_Right` | 1 | |
| `Orbiter_Top_Mount` | 1 | For Orbiter 2 / 2.5 |
| `Carriage_Mount_MGN12H` or `Carriage_Mount_MGN9H` | 1 | Print the one that matches your rail |
| `Cartographer_Mount` | 1 | Only if you use a Cartographer |

STL orientation is only a starting point. Check it in your slicer, especially for the cowl and ducts.

## Hardware

This list is incomplete. Fasteners and heat-set inserts still need to be added.

| Item | Qty |
|---|---|
| Trianglelab CHC XL hotend | 1 |
| 5015 blower fan (part cooling) | 2 |
| 3010 axial fan (hotend, front) | 1 |
| Orbiter 2 or 2.5 extruder (2.5 tested) | 1 |
| Orbitool O2S toolhead board | 1 |
| MGN12H or MGN9H carriage | 1 |
| Cartographer probe (optional) | 1 |

## Files

- `STL/`: printable parts
- `STEP/`: one editable STEP per part
- `STEP/Monstrosity_Redux_Assembly.step`: full assembly. It contains both carriage mounts in the same position, so hide the one you are not using. The Orbiter top mount is not in the assembly.

## Toolchanger version

For a 2-tool toolchanger built around this toolhead, see [Monstrosity Redux TC](https://github.com/lascius3dlab/monstrosity-redux-tc).

## Support

If you're feeling generous: [buymeacoffee.com/lascius3d](https://buymeacoffee.com/lascius3d)

## License

Monstrosity Redux by lascius3dlab is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may print, share and remix it with credit, under the same license. **Commercial use, including selling the files or printed parts, is not allowed.** See `LICENSE`.
