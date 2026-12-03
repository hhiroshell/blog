---
title: "Introducing Opto v0.2.1, a split wireless keyboard"
date: 2026-12-03
draft: true
tags: ["keyboard", "zmk", "build123d"]
---

Overview
---
In my [previous post](/en/posts/single-key-zmk-poc/), I tried out the XIAO nRF52840 and ZMK with a single switch, and ended by saying I'd move on to designing a wireless keyboard. That keyboard is "Opto", a split wireless keyboard, and as of v0.2.1 both halves are assembled and working together as a keyboard.

This post gives an overview of Opto as of v0.2.1. The exact dimensions and the reasoning behind each decision are in the design note in the repository ([docs/v0.2.1.md](https://github.com/hhiroshell/optokbd/blob/v0.2.1/docs/v0.2.1.md), in Japanese), so here I'll pick out the highlights.

<!-- Photo: same as /images/optokbd-v0-2-1-01.jpg in the Japanese post (both halves on the desk) -->

- Case, PCBs, and design notes: [hhiroshell/optokbd](https://github.com/hhiroshell/optokbd) (the `v0.2.1` tag)
- Firmware: [hhiroshell/zmk-config](https://github.com/hhiroshell/zmk-config)


Opto at a glance
---
- Split, 25 keys and 7 columns per hand. Column-staggered, with the thumb keys fanned out at slightly increasing angles
- MX-compatible switches, hot-swappable
- Gasket mount (the switch plate's tabs are sandwiched between PORON gaskets, above and below)
- MCU: [Seeed Studio XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/). Firmware: [ZMK](https://zmk.dev/)
- One 250 mAh LiPo battery (EEMB LP502030) per hand
- 3D-printed PLA case and an FR-4 switch plate
- Eight 5 g steel weights (40 g) built into each half

Opto draws heavily on foostan's [Cornelius](https://github.com/foostan/corneliuskbd). The exploded view in this post also follows the style of the one in Cornelius's README.

<!-- Photo: same as /images/optokbd-v0-2-1-02.jpg (one half from directly above) -->

<!-- Photo: same as /images/optokbd-v0-2-1-03.jpg (one half from the side) -->


How it got here
---
| Version | When | What |
|---|---|---|
| v0.1.0 | September 2026 | A prototype with a FreeCAD case and wired PCBs |
| v0.2.0 | November 13, 2026 | Went wireless. Rebuilt the case in build123d; assembled and tested the left half |
| v0.2.1 | November 29, 2026 | Assembled the right half too. Built-in weights, a stick for the reset button, and reworked floor foam |

<!-- Photo (if available): same as /images/optokbd-v0-2-1-04.jpg (v0.1.0 next to v0.2.1) -->


How it's put together
---
Here's an exploded view of one half. This drawing is generated from the same code as the case (more on that below).

![Exploded view of Opto's left half](/images/optokbd-v0-2-1-exploded.svg)

From top to bottom, the layers are:

1. Keycaps and MX switches
2. Top case (3D-printed)
3. FR-4 switch plate, with gaskets (PORON 3 mm) on its tabs
4. Plate foam (PORON 3 mm)
5. Matrix PCB (with hot-swap sockets and diodes already assembled)
6. Floor foam (PORON 2 mm)
7. Bay ceiling, weight pocket lids and spacers (3D-printed), and steel weights
8. Bottom case (3D-printed)
9. Lid, carrying the controller PCB (XIAO nRF52840) and the battery

A few points worth calling out:

**Two PCBs**
The switches' sockets and diodes sit on the matrix PCB, while the XIAO and the battery connector sit on a separate controller PCB. The two are connected by an 11-pin JST SH cable (50 mm). The controller PCB is mounted on the lid, and sits in a bay below the bottom case's floor. The controller PCB and the switch plate are shared between both hands; the right hand uses the same plate flipped over.

**Gasket mount**
The switch plate has four tabs, each sandwiched between 3 mm gaskets above and below. Together with the plate they're squeezed into a 6.5 mm gap, which compresses the gaskets by about 18%. There's 3 mm foam between the plate and the matrix PCB. The 2 mm foam under the PCB doesn't normally touch the board; it only catches the PCB when it flexes a lot.

**Weights inside the case**
There are pockets on both sides of the bay in the bottom case, holding weights. The weights are stick-on steel wheel balance weights for cars (5 g each).

<!-- TODO: a word on how the weights changed the feel or stability -->

<!-- Photo: same as /images/optokbd-v0-2-1-05.jpg (all the parts laid out in the order of the exploded view) -->


The case is written as code in build123d
---
In v0.1.0 I designed the case in FreeCAD, but from v0.2.0 on I rebuilt it in [build123d](https://github.com/gumyr/build123d), a Python library for writing CAD models. The case code is now about 4,000 lines of Python.

<!-- TODO: a word on why you moved from FreeCAD to build123d, if you'd like -->

**Everything starts from the switch plate's DXF**
The plan coordinates are taken straight from the switch plate's DXF (`plate/plate_left.dxf`), and every plan shape of the case is made by offsetting the plate outline edge by edge. The PCB outlines and the foam cut files come out of the same code, so when the plate's shape changes, everything else is regenerated to match.

```
plate/plate_left.dxf (the switch plate outline)
  ├─ Case parts (top case, bottom case, lid, bay ceiling, ...)
  │    → STEP / STL / 3MF for 3D printing
  ├─ Outlines of the matrix PCB and the controller PCB
  │    → loaded into KiCad's Edge.Cuts
  ├─ Foam and gasket cut files
  │    → SVGs for Yushakobo's laser cutting service
  └─ The exploded view (the drawing in this post)
```

Running `case/build.sh` regenerates all of these.

**The right hand is the left hand mirrored**
The case code only builds the left-hand shapes; the right-hand parts are exported by mirroring them.

```python
def right_hand(shape):
    return mirror(shape, Plane.YZ.offset(MIRROR_X))
```

The matrix PCB and the foam have right-hand-specific versions, since the footprints aren't mirrored, but none of the case parts need to be designed separately for each hand.

**Design rules are checked with `assert`**
Rules like "this part keeps at least this much material" or "these two parts don't collide" are written as `assert`s at the top of each module.

```python
assert ceiling_min_thickness() >= CEILING_MIN_T
assert weight_lid_min_thickness() >= WEIGHT_SKIN
```

If a dimension change breaks a rule, the build stops before any model is exported. That catches a broken design long before you'd notice it on a print.


PCBs
---
The PCBs are designed in KiCad 10 and ordered from JLCPCB.

- **Matrix PCBs** (separate left and right): 1.6 mm thick. The hot-swap sockets, the diodes (1N4148W), and the connector for the inter-board cable are assembled on the back side by JLCPCB's assembly service. The key positions are placed by a script (`scripts/place_matrix.py`)
- **Controller PCB** (shared by both hands): 1.0 mm thick. I ordered the bare board and hand-soldered the XIAO and the connectors, using 3D-printed soldering jigs to hold everything in place. There's no GND pour, to keep it away from the XIAO's antenna
- **Switch plate** (shared by both hands): copper-free FR-4 (1.6 mm), ordered as a PCB

The Gerbers and the assembly files are also exported by scripts (`scripts/export_gerbers.py`, `scripts/export_jlc_assembly.py`).

<!-- Photo: same as /images/optokbd-v0-2-1-06.jpg (back of the assembled matrix PCB) -->

<!-- Photo: same as /images/optokbd-v0-2-1-07.jpg (controller PCB with the XIAO and battery) -->


The lid and the bay
---
The XIAO and the battery sit in a bay below the bottom case's floor. The lid's outer face is flush with the bottom of the case.

**Closing the lid**
To close the lid, you tilt it with the front end down, slide the XIAO's USB-C into the hole in the case's back wall, then swing the front up using the back edge as a pivot. Four M2 screws in the corners hold it in place. If you push it straight in, the USB-C hits the back wall, which is why it goes in this order.

Before landing on this, I tried and dropped a flexing latch (couldn't print it precisely enough), a lid that pivots on hooks at the front (it started rotating while the hooks were half out, and the USB-C hit the back wall), and a single screw at the center of the back edge (the back corners lifted).

**Where the cable goes**
The inter-board cable has some slack so the lid can be removed. The extra length is coiled sideways in a groove in the bottom case, with a lip at the front of the groove that keeps it from floating up. There's a ramp below the groove that pushes a sagging cable back into the groove as the lid closes.

**A stick for the reset button**
As I wrote in the [previous post](/en/posts/single-key-zmk-poc/), flashing firmware to the XIAO means double-pressing its reset button to enter the bootloader. In Opto, though, the XIAO is hidden under the bay ceiling, so in v0.2.1 I widened the ceiling's opening over the button and 3D-printed a stick for pressing it. Put the stick into the opening and push it into the corner, and its tip lands right above the button. Even when you push it all the way down, the tip stops 0.3 mm above the XIAO's board.

<!-- Photo: same as /images/optokbd-v0-2-1-08.jpg (the bay with the lid off) -->

<!-- Photo: same as /images/optokbd-v0-2-1-09.jpg (the reset stick, and the stick in the opening) -->


3D printing
---
The case is printed on a Bambu Lab A1 with a 0.2 mm nozzle, at 0.1 mm layers, in Bambu PLA Matte. The Bambu Studio presets are in the repository too (`print/bambu/`); when I change them in Bambu Studio, a script copies them into the repository so I can commit them.

A few printing tricks:

- **Keeping the top case from warping**: the top case is printed upside down, so only a thin frame around the key openings touches the bed. With 100% infill, shrinkage lifts the ends, so I put mouse-ear brims on the corners and turn the part cooling fan off for the first 10 layers
- **Elephant's foot**: small 45° chamfers (0.3–0.4 mm) are modeled only on the edges that sit on the bed or on supports (the horizontal ones). Chamfering the vertical corners too made them bulge when printed
- **Nut pockets without supports**: the ceilings of the nut pockets in the top case are stepped bridges, so they print without supports

<!-- Photo: same as /images/optokbd-v0-2-1-10.jpg (the top case fresh off the printer, with the brim ears) -->


What changed in v0.2.1
---
After assembling the left half in v0.2.0, I changed the following by v0.2.1.

**Weight pockets**
I added pockets on both sides of the bay, each holding four weights. The actual weights measured 11.6 × 19.2 × 3.9 mm (tape included), a bit bigger than the nominal 11 × 19 × 4 mm, so the pockets are built to the measured size. A 2 × 2 arrangement didn't leave enough wall outside one of the pockets, so the weights sit three in a row front to back, with a fourth stacked on the rearmost one, where the floor is highest. The pockets are closed from above with separately printed lids and spacers, glued in place.

**Access to the XIAO's reset button**
The widened ceiling opening and the stick described above.

**Reworked floor foam** ([#1](https://github.com/hhiroshell/optokbd/issues/1))
The v0.2.0 floor foam was joined by thin strips that tore easily and were hard to cut. I removed all the curves from the cut file and made the remaining foam at least 2 mm wide between the key cutouts and at least 1.3 mm everywhere else. I also matched the socket cutouts to the actual socket (an L-shaped body).

**Small fixes**
- Narrowed the wide part at the front of the cable groove from 27 mm to 23.5 mm
- Widened the gap around the plate tabs in the top case's pockets from 0.25 mm to 0.35 mm per side (the tabs were hitting)

**Assembled the right half**
I built the right half too, and confirmed that both halves work together as a keyboard.

<!-- Photo: same as /images/optokbd-v0-2-1-11.jpg (bottom case with the weights in, before the lids go on) -->


Open issues and what's next
---
- The inter-board cable (JST SH) is stiff and awkward, which makes the lid hard to close ([#2](https://github.com/hhiroshell/optokbd/issues/2)). I plan to tackle this in v0.3.0
- I haven't checked the reworked floor foam in real life yet
- The right-hand weights sit about 15 mm from the XIAO, so I want to check whether the Bluetooth range has dropped

<!-- TODO: teaser for the post about working with Claude Code. Please check the wording -->
I also designed Opto together with Claude Code. I'm planning to write about how that went in a separate post.


Takeaways
---
- Built "Opto", a split, 25-keys-per-hand, gasket-mounted wireless keyboard on the XIAO nRF52840 + ZMK; as of v0.2.1 both halves work
- The case is written as code in build123d. Starting from the switch plate's DXF, the same code exports the case, the PCB outlines, the foam cut files, and the exploded view
- Writing design rules as `assert`s catches a broken design before anything is printed
- Each half has eight car wheel balance weights built into the case

Next up, in v0.3.0, I plan to tackle the awkward inter-board cable.
