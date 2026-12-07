# Choosing the finish and the stencil

Module 9, lecture 3. KiCad 10.0.8, on the two-motor board (`klp5e-c2-m6-drv8833`). Numbers are the ones on the slides, with the working shown.

## HASL against ENIG

Bare copper corrodes between the factory and your bench, so every board gets a finish on its pads.

| | HASL | ENIG |
|---|---|---|
| What it is | The board is dipped in solder and blown level with hot air | A plated film of nickel, then a skin of gold on top |
| Surface | Domed, and each dome is a little different | Flat, one thickness everywhere |
| Cost | Cheaper | Costs more |
| Thickness standard | None; the lands of `U1` differ by about 8 µm between highest and lowest | IPC-4552B: 3 to 6 µm of nickel, 0.05 to 0.10 µm of gold |

For this board ENIG is a preference, not a requirement. `U1` has a 0.65 mm pitch on 0.45 mm lands and a 3.4 × 5.0 mm thermal pad, and both sit better on flat pads. Plenty of chips like this are built on HASL.

In KiCad the finish is one field: Board Setup › Board Stackup › "Board Finish", "Copper finish:". It changes only what the Gerber job file records, so the next time you plot, the job file says ENIG. The factory's order form does not read it; you choose the finish there again (lecture 9.6). Not "Physical Stackup": that page has no finish field.

## Paste coverage under the thermal pad

Three nested shapes: the copper pad, the mask window inside it, and the two paste apertures inside that.

1. The mask window is 2.46 × 2.31 mm, 5.68 mm².
2. Each paste aperture is 0.99 × 1.86 mm with corners rounded to a radius of 0.2475 mm, so its area is 0.99 × 1.86 minus the four corners: 1.789 mm². Two apertures make 3.58 mm².
3. Coverage is 3.58 / 5.68 = 63 per cent, inside the usual 50 to 80 per cent. Too little paste starves the joint; a full window floats the chip.

Square corners would give 3.68 mm² and 65 per cent. That is not what the stencil is cut to, so the slides use the rounded figures.

## Six holes left open, and why

`U1`'s thermal pad has twelve holes of 0.3 mm. Six sit inside the mask window and are open; the six outer ones are tented by the mask. They are pads of `U1`, drilled as component holes, not vias, so the mask is not drawn over them. TI's note in the DRV8833 datasheet (page 27, package `PWP0016C`) says to fill, plug or tent vias under paste. The footprint does not, because it was drawn for a hand method that filled them from underneath with an iron. That method proved too difficult to recommend, so the open holes are now simply what the ordered boards have. If you reflow the board or have it assembled, plugging the twelve holes, as TI asks, is the better choice (Volume 2, Chapter 8). The order in lecture 9.6 names all twelve holes because they are one drill tool.

## The two ratios

IPC-7525 sets two tests for whether paste lets go of the stencil walls. Area ratio is the opening's area over the area of its walls (perimeter × foil thickness). Aspect ratio is the opening's narrow width over the foil thickness. Revision B's minimums are 0.66 and 1.5.

| Foil | Area ratio | Aspect ratio |
|---|---|---|
| 0.125 mm | 1.789 / (5.275 × 0.125) = 2.71 | 0.99 / 0.125 = 7.92 |
| 0.12 mm | 1.789 / (5.275 × 0.12) = 2.83 | 0.99 / 0.12 = 8.25 |

NextPCB has no 0.125 mm foil, so we choose 0.12. Both ratios rise, and the paste volume falls by 0.12 / 0.125 = 0.96, about 4 per cent: a cleaner release for a little less paste.

## The stencil as ordered

| Field | Value |
|---|---|
| Size | 100 × 150 mm |
| Thickness | 0.12 mm |
| Side | Top (front) only, because `B.Paste` is empty |
| Frame | Non-framework (frameless), for a hand jig |

Lecture 9.6 places the order. The stencil is cut from `F.Paste` at 1:1, and the split of the paste under `U1` is on purpose.
