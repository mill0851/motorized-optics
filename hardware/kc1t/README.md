# Motorized KC1T: build guide

Two N20 gearmotors turn two of the three adjusters of a Thorlabs KC1T in a 30 mm cage. The third adjuster stays manual.

> The parts have been checked in CAD but not printed or tested yet. Print one coupling first and try the fit.

<img src="../../docs/images/kc1t-02-from-below.png" width="420" alt="KC1T assembly seen from below, showing both motors in the bracket">

## Files

| Part | Print | STL | STEP | Fusion |
|---|---|---|---|---|
| Motor bracket | 1 | [stl](stl/kc1t-motor-bracket.stl) | [step](step/kc1t-motor-bracket.step) | [f3d](fusion/kc1t-motor-bracket.f3d) |
| Motor coupling | 2 | [stl](stl/kc1t-motor-coupling.stl) | [step](step/kc1t-motor-coupling.step) | [f3d](fusion/kc1t-motor-coupling.f3d) |

The coupling's STEP and Fusion files also contain the hex key piece and a tube that stands in for the spring. Only the hub is printed.

## Parts to buy

| Part | Qty | Notes |
|---|---|---|
| Thorlabs KC1T | 1 | The mount being motorized |
| Thorlabs CP33 cage plate | 1 | Base of the cage |
| Cage rod, 6 mm × 4 in (Thorlabs ER4) | 4 | |
| N20 gearmotor with encoder, 3 mm D-shaft, 10 mm long | 2 | |
| Socket head screw, M1.6 × 0.35 × 3 mm | 4 | Holds the motors. Not longer than 3 mm. McMaster [91290A020](https://www.mcmaster.com/91290A020/) |
| Flat-tip set screw, M3 × 10 mm | 2 | Clamps the bracket to two rods. McMaster [92605A104](https://www.mcmaster.com/92605A104/) |
| Square nut, M3, 5.5 mm wide, 1.8 mm thick | 2 | M3 hex nuts also fit here. McMaster [97259A111](https://www.mcmaster.com/97259A111/) |
| Compression spring, 2.5 mm OD × 12.5 mm long | 2 | McMaster [8969T195](https://www.mcmaster.com/8969T195/). The diameter varies by ±0.4 mm, so buy a spare and use the two that slide in best |
| Hex key, 2 mm, long arm | 1 | Cut two straight 19 mm pieces from it |
| Epoxy or super glue, light grease | | |

Plus the [electronics](../../docs/wiring.md).

## Printing

- **Bracket:** top face on the bed, motor cradles pointing up. It needs support only over the two motor holes.
- **Coupling:** hex end on the bed, no supports.

The STL files are already turned this way.

## Assembly

![Section through one motor, coupling and adjuster](../../docs/images/kc1t-07-section-drivetrain-closeup.png)

1. Glue a 19 mm hex key piece into each coupling, pushed all the way in. The pocket is 8 mm deep.
2. Put a square nut in each of the two bracket slots and start the set screws.
3. Push each motor into its cradle until the gearbox face sits flat against the screw ledges, with the wires pointing away from the cage rod. Fasten each with two M1.6 screws.
4. Drop a spring into the D-shaped bore of each coupling. Put a little light grease on the motor shafts and slide the couplings on.
5. Put the four rods in the CP33. Slide the bracket on with the motors pointing toward the CP33.
6. Turn the two adjusters you will motorize to mid travel. Slide the KC1T onto the rods so that both hex keys enter the adjusters through the knobs, then lock the KC1T to the rods.
7. Set the bracket so that its top face is **33.85 mm** from the KC1T's back plate, which is the same as **18.8 mm** from the knob faces. Tighten the two set screws.
8. Check that each coupling slides and springs back.

Set the distance in step 7 carefully. At the end of the 8-turn travel, the spring has only about 0.1 mm left before it is fully squashed.

## Travel limit

Keep each motorized adjuster within **8 turns** of mid travel. The coupling absorbs only about ±2.5 mm.

## Useful parameters

| Parameter | Value | Meaning |
|---|---|---|
| `fit_clr` | 0.2 mm | Gearbox in its pocket, per side |
| `screw_clr` | 0.1 mm | M1.6 screw in its slot, per side |
| `rod_clr` | 0.125 mm | Cage rod in its hole, per side |
| `shaft_clr` | 0.1 mm | Coupling on the motor shaft, per side |
| `hex_clr` | 0.05 mm | Hex key in its pocket, per side |
