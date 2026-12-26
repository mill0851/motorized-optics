# Motorized KM100: build guide

Two N20 gearmotors turn the two knobs of a Thorlabs KM100. The design builds on [MKM](https://github.com/totesalaz/MKM) by L. J. Salazar-Serrano and co-authors.

> **Changed from MKM, December 2026, by Robert Miller:** redrawn in Fusion for N20 gearmotors with encoders instead of 28BYJ-48 steppers. The gearboxes now sit in pockets in the plate, the adapters hold their set screws with steel nuts, and one side slides so the knobs can sit at different depths. Like MKM, it is under [GPL-3.0](../../LICENSE).

> The parts have been checked in CAD but not printed or tested yet. Print one adapter first and try it on a knob, a motor shaft and a square nut.

<img src="../../docs/images/km100-02-from-front.png" width="520" alt="Motorized KM100 seen from the optic side">

## Files

| Part | Print | STL | STEP | Fusion |
|---|---|---|---|---|
| Motor plate | 1 | [stl](stl/km100-motor-plate.stl) | [step](step/km100-motor-plate.step) | [f3d](fusion/km100-motor-plate.f3d) |
| Knob adapter | 2 | [stl](stl/km100-knob-adapter.stl) | [step](step/km100-knob-adapter.step) | [f3d](fusion/km100-knob-adapter.f3d) |

## Parts to buy

| Part | Qty | Notes |
|---|---|---|
| Thorlabs KM100 | 1 | The mount being motorized |
| ½ in post | 1 | Must lift the mount at least 12 mm, because the adapters swing about 11 mm below its base. A 1 in post can touch the lower adapter |
| N20 gearmotor with encoder, 3 mm D-shaft, 10 mm long | 2 | |
| Socket head screw, M1.6 × 0.35 × 3 mm | 4 | Holds the motors. McMaster [91290A020](https://www.mcmaster.com/91290A020/) |
| Flat-tip set screw, M3 × 10 mm | 6 | Per adapter: 2 grip the knob, 1 holds the shaft. McMaster [92605A104](https://www.mcmaster.com/92605A104/) |
| Square nut, M3, 5.5 mm wide, 1.8 mm thick | 6 | Hex nuts are too thick here. McMaster [97259A111](https://www.mcmaster.com/97259A111/) |
| Removable threadlocker | | For one shaft screw |

Plus the [electronics](../../docs/wiring.md).

## Printing

- **Plate:** flat face on the bed.
- **Adapters:** closed end on the bed, cup facing up.

No supports. The STL files are already turned this way.

## Assembly

![See-through view of one motor, adapter and knob](../../docs/images/km100-04-see-through-knob-closeup.png)

1. Align the optics by hand first. The adapters will cover the knobs.
2. Put a square nut in each adapter slot and start all six set screws by a turn or two.
3. Screw both motors to the plate from the front, two M1.6 screws each, with the wires leaving to the side.
4. Push both adapters fully onto the knobs and tighten the two knob screws on each.
5. Slide the motor shafts into the adapters, with the flat of each shaft facing its shaft screw.
6. Set the gap between adapter and plate to 3.5 mm. A 2 mm and a 1.5 mm hex key side by side make a gauge. If the knobs sit at different depths, set the average.
7. **Side 2, fixed:** tighten the shaft screw.
8. **Side 1, sliding:** put a small drop of threadlocker on the shaft screw and turn it until it just touches the shaft. Check that the shaft still slides.

**Never tighten both shaft screws.** The knobs move in and out as they turn, so the plate would push on them and could bend the adjusters.

From here on, move the knobs only with the motors.

## Travel limit

Keep the two knobs within **4 turns** (1.27 mm) of each other. That is all the room the sliding side has.

## Useful parameters

| Parameter | Value | File | Meaning |
|---|---|---|---|
| `knob_clr` | 0.1 mm | adapter | Cup on the knob, per side |
| `shaft_clr` | 0.1 mm | adapter | Bore on the motor shaft, per side |
| `nut_clr` | 0.2 mm | adapter | Square nut in its slot, per side |
| `fit_clr` | 0.2 mm | plate | Gearbox in its pocket, per side |
| `axis_dist` | 53.34 mm | plate | Distance between the two knobs |
| `knob_d`, `cup_depth` | 14.73, 8 mm | adapter | Knob size |

To fit another mount, change `axis_dist`, `knob_d` and `cup_depth`.
