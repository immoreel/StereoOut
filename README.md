# Stereo Out

A 4 HP Eurorack output module: two mono inputs to a stereo line output and a headphone output. Revision A.

> **Not verified on hardware:** the design checks pass and the output levels are simulated, not measured. The panel fit has not been tested either. Order a small test batch first.

## Features

- 2 independent mono inputs (no normalling between them)
- Unbalanced stereo line output (3.5 mm TRS)
- Stereo headphone output (3.5 mm TRS)
- 2 dual 10 kΩ audio-taper pots
- All through-hole: 1 × TL072 and 4 × RC4580
- Main board 82 × 100 mm, 2 layers; panel 20 × 128.5 mm

**Before plugging in headphones**, test the output with a load resistor and an oscilloscope. There is no protection relay, so a pulse can get through when switching on or off.

## Files

| Path | Contents |
|---|---|
| `StereoOut/` | KiCad 10 project with local libraries |
| `StereoOut-4HP-Gerbers.zip` | Gerbers for ordering the main board |
| `Stuklijst.csv` | Parts list |
| `schema.pdf` | Schematic |
| `Bouwblad.pdf` | Build sheet; start here |
| `Panel/` | Front panel as AI, SVG and DXF |
| `Simulatie/` | SPICE model and results |
| `Controle/` | Check reports |

Detailed notes are in [LEESMIJ.txt](LEESMIJ.txt). The documentation is in Dutch.

## License

[WTFPL](LICENSE), version 2. Do what the fuck you want to. Copyright © 2026 immoreel.

Provided as is, without any warranty. Building and using it is at your own risk.

The footprints in `StereoOut/AudioV4.pretty` that come from the KiCad libraries, some of them modified, remain under [CC BY-SA 4.0 with the KiCad exception](https://www.kicad.org/libraries/license/).
