# Desk Robot – EMO BOT (Emo V1)

A 3D-printable desk-robot model consisting of separate STL parts for the base, body, head, hands, decorative ornament, and a PCA9685 servo-controller component. The repository contains the exported mesh files needed to prepare the individual parts for 3D printing and mechanical assembly.

## Project Overview

**EMO BOT – Emo V1** is a compact desktop robot build designed around a multi-part physical structure. The model is divided into individual components rather than being supplied as one single mesh, making it easier to orient, slice, print, and work on the parts separately.

The included files indicate the following main sections:

- **Base:** upper and lower base components.
- **Body:** front and rear body sections.
- **Head:** top and bottom head sections.
- **Hands:** a separate hand component.
- **Ornament:** a decorative external part.
- **Servo-controller component:** an STL associated with the PCA9685 servo controller.

## Repository Contents

| File / Component | Description |
|---|---|
| `...Base Bottom...STL` | Lower base component |
| `...Base Top...STL` | Upper base component |
| `...Back body...STL` | Rear body section |
| `...Front body...STL` | Front body section |
| `...Hand (1)...STL` | Hand component |
| `...Head bottom...STL` | Lower head section |
| `...Head top...STL` | Upper head section |
| `...Ornament...STL` | Decorative component |
| `...PCA9685...STL` | Servo-controller-related component for the PCA9685 |

All model files are provided in **STL format**.

## 3D Printing

The STL files can be opened in common 3D-printing slicers, such as Ultimaker Cura, PrusaSlicer, or Bambu Studio.

Suggested workflow:

1. Download or clone this repository.
2. Import the required STL files into your slicer.
3. Check each part's orientation, scale, and placement on the build plate.
4. Generate supports where required by the geometry.
5. Slice the parts using settings suitable for your printer and filament.
6. Print the components and check their fit before final assembly.

**Note:** No printer-specific settings, material requirements, tolerances, or assembly instructions are included in the supplied files. Determine these based on your printer and the intended hardware.

## Assembly

The repository provides separate mechanical parts, but it does not currently include a documented assembly sequence, fastener list, wiring diagram, or electronics firmware. Use the part geometry and your build requirements to determine the final assembly.

The PCA9685-related STL identifies a servo-controller component; the supplied files alone do not specify the complete servo configuration or control electronics.

## Software and Tools

You can use any CAD or mesh utility that supports STL files. For printing, use a compatible slicer such as:

- [Ultimaker Cura](https://ultimaker.com/software/ultimaker-cura/)
- [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/)

## Contributing

Suggestions, fit improvements, updated STL parts, and clearly documented assembly or electronics instructions are welcome. When contributing modified parts, include their purpose and note any changes in dimensions or compatibility.

## License

No license is specified in the supplied project files. Add a license to the repository if you want to define how others may use, modify, and distribute these files.

---

**Project:** EMO BOT – Emo V1  
**Repository type:** 3D-printable desk-robot model / STL files
