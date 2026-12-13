# Stand for agent-display

3D-printable desk stand for the ESP32-2432S028 "Cheap Yellow Display" (two-port version), portrait,
USB-C cable going in from below. The screen tilts from 90° to 45° in 9° steps; the board sits in a module that is
held by magnets, so it can be swapped for another one in a few seconds.

<p align="center">
  <img src="assembly/img_en/00_cover.png" width="640" alt="The assembled stand">
</p>

## What is here

| Folder / file | What |
|---|---|
| [`print/`](print/) | the stand: STL of every part, four ready 3MF print plates (235 × 235), the Fusion model `agent-display-stand.f3d` |
| [`board_module/`](board_module/) | the swappable module: `tray` (the board is screwed into it) and `cover` (with the screen window), STL + STEP, a 3MF plate |
| [`assembly/`](assembly/) | the assembly guide: [`ASSEMBLY.md`](assembly/ASSEMBLY.md) (Russian) and a picture booklet (PDF), pictures in `img/` |
| [`drawings/`](drawings/), [`cyd2usb_board.png`](cyd2usb_board.png) / `.svg` | dimensioned drawings: the board (measured with calipers on a real one), the USB-C plug and the stylus |
| [`PLAN.md`](PLAN.md), [`HANDOFF.md`](HANDOFF.md) | the design brief, measurements and history of the decisions (Russian) |

The drawings of the board are measured, not copied from a datasheet: other "CYD" boards differ by a millimetre or
two, so check yours before printing a module for it.

## How it works

- **Tilt lock = toothed clutch.** Each side cheek has 40 internal teeth (9° pitch). A button with the same teeth
  outside sits in it and is pushed out by a spring. Press both buttons: the teeth disengage, the screen tilts.
  Release: it locks at the nearest step. Both sides hold at once, with all teeth.
- **End stops** at 90° and 45° are plastic against plastic, not the teeth.
- **Cable.** The straight USB-C cable that comes with the board plugs in from below; the tilt axis runs through the
  end of the plug, so the cable doesn't pull when you tilt. It leaves through a slot at the back.
- **Swappable module.** Board, tray and cover are one unit held by 6 magnets against the back panel. To change it:
  stand the screen upright (90°), take the back panel off, pull the module back. A spare module in another colour or shape
  drops right in.

## What to buy

| What | How many |
|---|---|
| Neodymium magnets Ø5 × 2 mm | **28**: 8 in the frame, 14 in the back panel, 6 in the module tray |
| Stainless steel rod Ø2 mm (AISI 304) | ~125 mm, cut into **10 pins of 12 mm** (±0.2): 4 join the frame to the cradle, 6 are the button axis |
| Compression spring, wire 0.4 mm, Ø5 mm, 30 mm long | 2 |
| Rubber cylinder damper 10 × 3.5 mm | 4 |
| Adhesive-backed weight, one section 19.35 × 9.61 × 4.8 mm, 5 g | 6 |
| Cyanoacrylate glue, a Ø2 mm drill bit | 1 each |
| The USB-C cable that came with the board (straight plug) | 1 |
| Micro self-tapping screws M1.4 × 6, flat head Ø3.8 | to fasten the board to the tray posts |

**No bearings are needed.** The first idea used them, the final clutch design doesn't.

The magnets must **attract** in each pair (frame ↔ back panel, back panel ↔ module tray): the assembly guide shows
how to keep the poles straight while printing.

## Print

Tested on Elegoo Neptune 4 Pro, PETG, 0.4 mm nozzle, 0.2 mm layer. All files are already rotated the way they lie on
the bed. Four ready plates:

| Plate | What is on it |
|---|---|
| 1 | both cheeks + frame (textured bed, fuzzy skin on the cheeks) |
| 2 | base centre + back panel (smooth bed, three pauses to insert weights and magnets) |
| 3 | the 2 buttons |
| 4 | cradle bottom (support only inside the plug channel) + 2 stems + 2 washers |

The module (`board_module/`) prints separately. Magnets and weights are dropped in during the print on a pause: the
heights are in the assembly guide.

## Build it

Open [`assembly/ASSEMBLY.md`](assembly/ASSEMBLY.md) (text in Russian): the steps are short and every one has a picture.
The same pictures with English labels are in [`assembly/img_en/`](assembly/img_en/), in the order of the steps:
`step01` … `step10`, then `use_tilt` and `use_remove_module`.

## Notes

- The TN screen fades at an angle, so it is tilted slightly towards you rather than straight up.
- The RGB LED on the back of the board is not visible through the case; it is not used by the firmware anyway.
- Everything here is under the same [MIT license](../LICENSE) as the rest of the repository.
