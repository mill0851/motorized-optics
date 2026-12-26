# motorized-optics

Add-on motors for two Thorlabs kinematic mounts, the **KC1T** and the **KM100**. Printed parts and small N20 gearmotors turn two of the adjuster knobs you would normally turn by hand. The mount itself is not modified.

<table>
  <tr>
    <td align="center" width="44%"><img src="docs/images/kc1t-01-overview.png" alt="CAD model of the KC1T cage mount with a blue printed bracket holding two motors"></td>
    <td align="center" width="56%"><img src="docs/images/km100-01-overview.png" alt="CAD model of the KM100 mount with a blue printed plate holding two motors behind the knobs"></td>
  </tr>
  <tr>
    <td align="center"><b>Motorized KC1T</b><br>30 mm cage system</td>
    <td align="center"><b>Motorized KM100</b><br>post mounted</td>
  </tr>
</table>

Blue and yellow parts are 3D printed. Everything else is bought.

## Status

**This project is being actively worked on.** The CAD files and wiring are here now. The code is still being written and tested, and will be added once it has been proven on real hardware. Check back for updates. Until then, the [software setup page](docs/software.md) covers the tools the board needs.

| Part | State |
|---|---|
| CAD | Finished and checked for collisions. Not printed yet |
| Wiring | Designed. Being built on a breadboard |
| Motor control code | In development, not in this repository yet |
| Automatic alignment | Planned |

## How it works

![System overview: a computer, NodeMCU, motor driver, motors, mount and detector in two feedback loops](docs/images/system-overview.svg)

This is the plan for the finished system:

- **The NodeMCU** drives both motors to a position given in knob turns, and counts encoder pulses to know where they are.
- **The computer** reads a power meter, spectrometer or camera and decides the next move.

With a 298:1 gearbox, one encoder count is 1/8344 of a knob turn, or about 1 µrad of tilt on the KM100. That is the resolution on paper. Gear play and friction will make the real figure worse, and it has not been measured.

### KC1T

The bracket clamps to the cage rods and holds both motors in line with two of the three adjusters. A knob moves in or out as it turns, so each coupling slides on its motor shaft, and a small spring keeps its hex key seated in the adjuster.

<table>
  <tr>
    <td width="50%"><img src="docs/images/kc1t-05-section.png" alt="Section through both KC1T motors, couplings and adjusters"></td>
    <td width="50%"><img src="docs/images/kc1t-03-see-through-bracket.png" alt="KC1T assembly with the bracket drawn see-through"></td>
  </tr>
</table>

### KM100

The plate is not fixed to the mount. It hangs on the two knobs, and each knob stops the plate from spinning when the other motor turns. One adapter is fixed to its motor shaft and the other slides, so the knobs can sit at different depths.

<table>
  <tr>
    <td width="50%"><img src="docs/images/km100-05-section.png" alt="Section through both KM100 motors, adapters and adjusters"></td>
    <td width="50%"><img src="docs/images/km100-03-see-through-plate.png" alt="KM100 assembly with the printed parts drawn see-through"></td>
  </tr>
</table>

## CAD files

Every printed part comes in three formats. Use the STL to print it as is, or the STEP file to make your own STL or change the part in any CAD program.

| Part | Print | STL (print ready) | STEP (editable) | Fusion (with parameters) |
|---|---|---|---|---|
| KC1T motor bracket | 1 | [STL](hardware/kc1t/stl/kc1t-motor-bracket.stl) | [STEP](hardware/kc1t/step/kc1t-motor-bracket.step) | [F3D](hardware/kc1t/fusion/kc1t-motor-bracket.f3d) |
| KC1T motor coupling | 2 | [STL](hardware/kc1t/stl/kc1t-motor-coupling.stl) | [STEP](hardware/kc1t/step/kc1t-motor-coupling.step) | [F3D](hardware/kc1t/fusion/kc1t-motor-coupling.f3d) |
| KM100 motor plate | 1 | [STL](hardware/km100/stl/km100-motor-plate.stl) | [STEP](hardware/km100/step/km100-motor-plate.step) | [F3D](hardware/km100/fusion/km100-motor-plate.f3d) |
| KM100 knob adapter | 2 | [STL](hardware/km100/stl/km100-knob-adapter.stl) | [STEP](hardware/km100/step/km100-knob-adapter.step) | [F3D](hardware/km100/fusion/km100-knob-adapter.f3d) |

The STL files are in millimeters and already turned the right way up for printing. The Fusion files keep every clearance as a named parameter, which is the easiest way to adjust a fit.

The full assemblies are not included because they contain Thorlabs' own models. You can download those from the Thorlabs product pages.

## Build it

1. **Mechanics:** [KC1T guide](hardware/kc1t/README.md) or [KM100 guide](hardware/km100/README.md), each with a parts list.
2. **Electronics:** [wiring guide](docs/wiring.md). It is the same for both mounts.
3. **Software:** [what to install and which libraries help](docs/software.md). The project's own code is coming later.

One NodeMCU and one TB6612FNG driver run one mount.

## Folders

```
hardware/kc1t/     KC1T parts: stl, step, fusion, and the build guide
hardware/km100/    KM100 parts: stl, step, fusion, and the build guide
docs/              wiring guide, software setup and images
```

## Credits and license

The KM100 design builds on the [Motorized Kinematic Mount (MKM)](https://github.com/totesalaz/MKM) by L. J. Salazar-Serrano and co-authors, described in [How to automate a kinematic mount using a 3D printed Arduino-based system](https://arxiv.org/abs/1803.06429). The idea of one plate that carries both motors and hangs on the knobs is theirs. The motors, attachment and electronics here are different.

Copyright (c) 2026 Robert Miller. Parts of the KM100 design are based on MKM, copyright its authors.

The whole project is under the [GNU General Public License v3.0](LICENSE), the same license as MKM. You are free to use, print, change and even sell it. If you pass on your own version, it must stay under GPL-3.0, with its editable design files. It comes with no warranty.

This project is not affiliated with Thorlabs. KC1T, KM100 and CP33 are Thorlabs product names.
