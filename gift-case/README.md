# Czartoryski gift case plans

![The open case with a boat kit inside](images/open.jpg)

> **Don't print this case yet.** Its trays were shaped around the first version of the boat, which had 15 printed parts. The current boat has 30, and the fit has not been checked. A few tool pockets are also too short (see [What was checked](#what-was-checked)). The case, packing list and booklet links below will be updated once the boat is final.

One case holds one complete, full-size boat kit, unglued and unpainted. Checked on the computer only: **nobody has printed one yet**. Have someone qualified check the design before relying on it.

## Size

- Outside: 332 x 304 x 122 mm (13 1/8 x 12 x 4 3/4 in)
- With grips and latches: about 360 x 321 mm (14 1/8 x 12 5/8 in)
- Weight: about 2 kg empty, 5.2 kg (11.5 lb) packed

| Closed | Unpacked |
|---|---|
| ![The closed case](images/closed.jpg) | ![The trays beside the case](images/unpacked.jpg) |

*Computer renders. They show the current hull and deck, but the other small parts and the pockets are from the earlier version.*

## Layers, from the top

![The layers of the case, drawn apart](images/layers.jpg)

1. **Lid**, held by four latches: instruction booklet, a tile with a QR code for these files and instructions, and a foam sheet
2. **Hull**, set diagonally in the opening of the upper tray
3. **Upper tray:** small boat parts at the back left, tools at the front right
4. **Stand, steel bars and felt**, under the hull
5. **Lower tray:** deck on top, both masts and their rods diagonally under it, rigging parts beside them
6. **Bottom**, with slots at the sides for glues, cups, toothpicks, gloves, sandpaper and scissors

## Print the case

Files are in the [print](print) folder. Tough PLA, no supports, no paint. Print each plate once per case.

| Plate | Part | Color |
|---|---|---|
| 1 | Bottom | Navy |
| 2 | Lid | Navy |
| 3 | Lid plaque | White |
| 4 | Upper tray | Teak brown |
| 5 | Lower tray | Teak brown |
| 6 | 4 latches, 2 finger grips, 2 booklet straps, 4 spacers | Teak brown |
| 7 | QR code tile | White, then navy (see below) |

**Two-color tile.** Print plate 7 in white and change to navy for the raised code and words. In Bambu Studio, slice it, drag the layer slider to 2.0 mm (the first layer above the 1.8 mm white plate) and add a filament change there. Use 0.2 mm layers.

Filament per case: 1,240 g navy, 710 g teak brown, about 40 g white. For two cases: about 2.5 kg navy, 1.4 kg teak brown and 80 g white, plus about 10% spare.

The bottom and lid leave only 4 mm of bed at each end, so use a brim of 3 mm at most. Large flat prints can lift at the corners: clean the bed well and watch the first layers.

## Print the boats, no paint

Files are in [boat/print-no-paint](../boat/print-no-paint).

The [parts list](../boat/PARTS.md) has the files, colors and times.

## Buy for each case

- 8 M3 x 16 and 4 M3 x 20 button head screws (ISO 7380), 12 M3 lock nuts. Marine-grade (A4/316) stainless looks best; avoid aluminum screws
- 2 sheets of 3 mm craft foam, at least 324 x 296 mm
- 6 small zip bags, double-sided tape, a little epoxy for the case itself

## Pack in each kit

**Boat parts:** 15 printed parts, 2 carbon fiber rods (3 x 400 mm), 47 mm boom rod, 2 steel bars (30 x 10 x 180 mm), 2 keel screws (2.9 x 16 mm), 8 m elastic cord (about 6.4 m is used), felt, and the wire rails and 10 stanchions, already cut and bent.

**Assembly tools:** pin vise with 1.6, 1.8 and 2.5 mm bits, needle file, tweezers, small scissors, small Phillips screwdriver, 30-minute epoxy (25 ml twin syringe), thin super glue, 2 mixing cups, sticks, toothpicks, gloves, 6 mm tape, 120 and 240 grit sandpaper.

**Printed instructions.** Print [the English booklet](../instructions/instructions-en-print.pdf) or [the Polish one](../instructions/instructions-pl-print.pdf) on 3 Letter sheets, both sides, flipped on the short edge, at 100%. Fold and staple in the middle.

The tool pockets use typical sizes. **Buy and measure the tools before printing the upper tray.**

## Build the case

1. Bolt on the two finger grips, hollow side down (M3 x 20).
2. Bolt on the four latches (M3 x 16). They should swing but stay where you leave them.
3. Epoxy the plaque to the lid and the two booklet straps inside it. Glue only the straps' feet.
4. Scan the QR tile with a phone. If it opens this project, epoxy it inside the lid, code facing you: centered along one long side, its edge 6 mm in from the wall. Leave everything overnight.
5. Cut both foam sheets to 324 x 296 mm, with notches for the four lid nuts. Cut a 236 x 170 mm window in one, plus a 118 x 63 mm gap from that window to the edge for the QR tile, and tape it inside the lid.
6. Fit the four lid studs (M3 x 16) through their spacers, rim outward, and tighten the lock nuts.

## Pack it

1. Lower tray, outside the case: masts head to tail, a carbon rod beside each, and the small rigging parts in their pockets. Lay the deck on top.
2. Lower the full tray into the case, bow to the back right.
3. Add the felt and steel bars, then set the stand over them.
4. Fill the side slots. Keep both glues in closed zip bags, and put a guard on the scissors' points.
5. Fill the upper tray, lower it in, and set the hull through its opening.
6. Slip the booklet under the straps. Tape the second foam sheet along the long edge opposite the QR tile, so it opens like a page.
7. Press the lid down and click all four latches shut.

Then turn the case over above a soft bed. If anything rattles, add foam there.

## What was checked

Simulation and estimates only.

- The trays lift straight out past the latches, one after the other.
- **Known problem:** the stirring sticks, sandpaper, gloves, tweezers and epoxy syringe are 2 to 4.5 mm too long for their places and reach into the case wall. The screwdriver and needle file touch it by less than 1 mm. This has to be fixed before anyone prints the case. An earlier version of this page wrongly said that nothing overlaps.
- All plates fit the H2S bed.
- The QR code opened the right address in 23 of 27 simulated photos. The four misses were small, blurry ones. A printed tile hasn't been scanned.
- Strength, with a required margin of 3 (all estimated passes). The lifting tests used 80 N (about 8 kg) of contents plus the bottom's own weight, about twice the real load: both grips 5.1, one grip 3.35, lid with all latches shut 5.2. One latch pulled at 60 N: 3.4. One grip pulled at 80 N: 3.3.
- Lifted by one grip, the bottom bends about 16 mm, so **carry it by both grips**.

**Not checked:** drops, other boxes stacked on top for a long time, latch wear and rattling. A fall onto a corner could break it. Keep it out of hot cars and direct sun, because heat softens PLA.
