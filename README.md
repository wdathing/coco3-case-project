# CoCo3 Streamline Case

A parametric, 3D-printable replacement case for the Tandy Color Computer 3 (26-3334 motherboard), or the CoCo 2
"Ziggy" (26-313xA) reproduction motherboard, styled after
the never-released "CoCo4" prototype: a low keyboard deck in front of a taller louvered tower that houses the
motherboard and two 3.5" drive bays.

![The case: main tower and detachable keyboard shell](docs/case_preview.png)

Everything is generated from OpenSCAD source ([`coco3_case.scad`](coco3_case.scad)). The motherboard outlines,
mounting holes and connector positions come from the KiCad models of the real boards, so the rear ports and the
right-side cartridge slot line up with the board. Both boards fit the same case envelope; only the main case's
insides and rear panel change between them.

## Features

- **Fits a 250 x 250 mm bed.** The main case and keyboard shell are split into left/right halves, joined with M3
  screws, nuts and printed pins. "Whole" versions of each part are included for bigger printers.
- **Multipak-compatible cartridge slot.** The motherboard sits at the stock height above the desk, so a Multipak
  or a cartridge plugs into the right-side slot as it would on a stock case.
- **Keyboard shell** for either the original CoCo3 keyboard or an Artemis v3 replacement keyboard, each with its
  own bezel. The shell attaches with magnets (detachable) or bolts (permanent).
- **Two 3.5" drive bays** in the tower for floppy or Gotek drives, with filler plates for empty bays and a tray
  that holds a CoCo FujiNet board and its OLED display in a bay.
- **Modern I/O:** USB-C power input that replaces the OEM power connector, USB passthrough faceplates for a Pico-based
  USB keyboard controller, a rear panel for an HDMI/video add-on board, and mounting for a Raspberry Pi Zero
  (RGBtoHDMI) or an HDMI bulkhead coupler.
- **Build variants:**
  - **One-piece bottom.** The main bottom and keyboard shell print as a single part, for large printers
    (~334 x 354 mm footprint).
  - **Hinged lid.** The rear wall becomes part of the bottom and the top swings up on a 3 mm rod for access to the
    drives and motherboard.
  - **Compact.** A low hinged case with no drive bays; a CoCo FujiNet board and the video option live inside.

## Gallery

Rendered from the OpenSCAD source. The orange part is the bolt-in RGBtoHDMI video module.

**Hinged lid**

| Front | Rear | Lid open |
|---|---|---|
| ![Hinged case, front](docs/gallery/hinged-front.png) | ![Hinged case, rear ports](docs/gallery/hinged-rear.png) | ![Hinged case with the lid open](docs/gallery/hinged-open.png) |

**Compact**

| Front | Rear | Lid open |
|---|---|---|
| ![Compact case, front](docs/gallery/compact-front.png) | ![Compact case, rear ports](docs/gallery/compact-rear.png) | ![Compact case with the lid open](docs/gallery/compact-open.png) |

**Detached keyboard** (shared by every case; shown with the Artemis v3 bezel)

| Front | Back |
|---|---|
| ![Keyboard shell with the Artemis v3 bezel](docs/gallery/keyboard-front.png) | ![Keyboard shell, back wall with the built-in faceplate openings](docs/gallery/keyboard-rear.png) |

**Accessories** (hinged and compact cases; in `hinged-stls/`)

| Video cover | RGBtoHDMI module | DV I/O module | DE-9 dust plug |
|---|---|---|---|
| ![video_module_blank: plain cover for the back plate's video window](docs/gallery/video-module-blank.png) | ![video_module_rgbtohdmi: Raspberry Pi Zero shelf, seen from inside](docs/gallery/video-module-rgbtohdmi.png) | ![video_module_dvio: CoCo DV I/O panel](docs/gallery/video-module-dvio.png) | ![de9_plug: friction-fit dust plug for the DE-9 pocket](docs/gallery/de9-plug.png) |
| `video_module_blank` | `video_module_rgbtohdmi` | `video_module_dvio` | `de9_plug` |

## Which files to print

Ready-to-print STLs are in [`stl/`](stl) (the standard case) and [`hinged-stls/`](hinged-stls) (hinged-lid
versions of the main case parts), both for the CoCo3 motherboard. Pick one row from each group that applies:

| Part | Fits 250 mm bed (split) | Bigger printer (whole) |
|---|---|---|
| Main case bottom | `main_bottom_left` + `main_bottom_right` | `main_bottom_whole` |
| Main case top | `main_top_left` + `main_top_right` | `main_top_whole` |
| Keyboard shell | `keyboard_bottom_left` + `keyboard_bottom_right` + `keyboard_joiner_keys` | `keyboard_bottom_whole` |
| Keyboard bezel, stock keyboard | `bezel_oem_left` + `bezel_oem_right` | `bezel_oem_whole` |
| Keyboard bezel, Artemis v3 | `bezel_artemis_left` + `bezel_artemis_right` | `bezel_artemis_whole` |

Plus:

- `main_faceplate`: the USB/LED/button plate for the main case front (not needed for the two-piece hinged bottom,
  which has it built in). The keyboard shell has its faceplate built into its back wall by default
  (`kb_fp_merged = true`); set it to `false` to go back to the separate snap-in `keyboard_faceplate`. With it
  built in, fit the controller board's rearmost screw before the board is boxed in: the window used to be the way
  to reach it.
- `keyboard_main_keys`: bow-tie keys that join the keyboard shell to the main bottom underneath.
- `keyboard_magnet_plugs` (detachable keyboard) **or** `keyboard_bridge_plate` (permanently attached keyboard).
- `usbc_clip`: holds the USB-C power board.
- Optional: `fujinet_tray`, `floppy_filler_plate` + 2x `floppy_filler_clip` (per empty bay).

**One-piece bottom (large printers):** print `bottom_one_piece` in place of the main bottom and keyboard shell
(and their keys/plugs), with `main_top_whole_1p` as the top. Its skirt is 5 mm taller to match.

**Hinged lid:** use the main case parts (`main_bottom_*`, `main_top_*`, `bottom_one_piece`, `main_top_whole_1p`) from
`hinged-stls/`; everything else still comes from `stl/`. The lid has a flat front at the drive bays, and the angled front
is a separate solid wedge, `main_top_ramp_whole` (or `_left` + `_right`; `main_top_ramp_whole_1p` with the one-piece
bottom), printed face down as exported with sparse infill and no support. Ten M3 screws through the lid's front wall
thread into its back, and the two front-corner screws come up through the base into heat-set inserts in its underside.
The two-piece hinged bottom has the faceplate built into its front wall (no `main_faceplate`). For the joystick
port, the Ziggy has a recessed panel-mount DE-9 in its right side wall; `de9_plug` (also in `hinged-stls/`) is an
optional dust plug for that recess, printed standing as exported. The CoCo 3 instead has an opening in the front wall,
right of the button, for the keyboard controller board's own right-angle DE-9 (J2). The hinged and compact back plates
have no CN3 (RGB) opening: video comes out through the video module instead.

Built-in breakaway supports replace slicer supports in two places on the hinged parts, so leave slicer supports off there.
- **The lid:** a comb of thin posts stands in each drive opening. Snap it out and file the small nubs before fitting the drives.
- **The bottom's back plate:** the video window prints closed by a knock-out panel, which also keeps the window covered until you
  choose a video option. Push it out from the inside and trim the tab nubs.

The hinged back plate has a rectangular window for the video option, so you can choose it later: print
`video_module_rgbtohdmi` (Raspberry Pi Zero shelf), `video_module_dvio` (DV I/O panel) or `video_module_blank` (a plain
cover) from `hinged-stls/`, for either motherboard, printed standing as exported. It fits from the inside with the lid up and is held by four M3 x 10
screws from the outside. On a split bottom, bolt the halves together first.

**CoCo 2 "Ziggy" motherboard (26-313xA):** take the main case bottom and top (`main_bottom_*`, `main_top_*`,
`bottom_one_piece`, `main_top_whole_1p`) from [`ziggy-stls/`](ziggy-stls), or from
[`ziggy-hinged-stls/`](ziggy-hinged-stls) for the hinged lid. Everything else, including `main_faceplate`, comes
from `stl/` (and the hinged lid's angled front and `de9_plug` from `hinged-stls/`), as for the CoCo3.

**Compact case:** a low hinged case with no drive bays: the main bottom and top from
[`compact-stls/`](compact-stls) (CoCo 3) or [`ziggy-compact-stls/`](ziggy-compact-stls) (Ziggy); the keyboard and
everything else from `stl/`. The lid is about 53.5 mm tall. That height is set by the hinge: opening, the lid has to
clear the rear DIN jacks. It has its own sloped front, so there is no separate wedge.
- **FujiNet:** the bare CoCo FujiNet board screws straight onto posts at the base's front-left (M3 self-tappers; three
  posts on the CoCo 3, four on the Ziggy), with its buttons, LEDs, microSD and the ESP32 DevKit's micro-USB through a
  small raised section of the front wall. Fit it after the motherboard. The 0.96" OLED stands in a pocket just to its
  right, behind the front wall.
- **Video:** both options are built in by default (`compact_video = "both"`; `"rgbtohdmi"` or `"dvio"` for just one).
  The RGBtoHDMI's Pi Zero screws onto four standoffs on the floor at the rear-left, its ports out through the left side
  wall, between the USB-C power board and the motherboard. The CoCo DV I/O panel (HDMI, RCA, two buttons) is cut into
  the base's rear wall below JK2/JK3, turned upside down. Its board hangs on two M3 bosses under the
  motherboard. On the Ziggy it sits under JK1, clear of the base's seam lug. Only the panel template is known, not the
  board's size, so check the board fits before printing.
- **Vents:** five grooves across the back of the roof, each slotted through (2 mm, with ties); none on the sides.
  Air comes in through the floor vents and out the roof.

## Hardware

- M3 screws throughout. By default they self-tap into 2.6 mm pilot holes; set `screw_mount_type = "heat_set"` for
  brass heat-set inserts (4.0 mm holes) instead.
- M3 x 10 (or x 12) socket-head screws and M3 nuts for the seams between split halves. Bolt the main case halves
  together *before* fitting the drives.
- 6 x 3 mm disc magnets for the detachable keyboard.
- 5 mm stick-on rubber feet.
- Hinged lid only: a 3 mm steel rod, about 306 mm long, glued at the ends.

## Building the STLs yourself

The STLs are generated from the `.scad` files by a build script. It needs an
[OpenSCAD development snapshot](https://openscad.org/downloads.html#snapshots) (2024 or later): the scripts use
the Manifold backend, which renders the whole set in seconds. The 2021.01 stable release doesn't have it.

```sh
./build_stls.sh                  # Linux / macOS: everything
./build_stls.sh hinged-stls      # just one folder
./build_stls.sh main_top_left    # just one part (in every folder that has it)
```

```bat
build_stls.cmd                   :: Windows, same arguments (or .\build_stls.ps1 from PowerShell)
```

The scripts find OpenSCAD on the `PATH` or in its default install location; set `OPENSCAD` to point at a specific
binary. The list of parts, with the settings each one is built with, is in [`stl_parts.txt`](stl_parts.txt).

## Customizing

Open `coco3_case.scad` in OpenSCAD and use the Customizer, or edit the variables at the top of the file. The most
useful ones:

| Variable | What it does |
|---|---|
| `motherboard` | `"26-3334"` (CoCo3) or `"26-313xA"` (CoCo 2 "Ziggy"). |
| `part` | Which part to render. `"preview"` shows the case assembled; the full list is in the PART SELECTOR block at the end of the file. |
| `keyboard_attached` | `false` = detachable keyboard (magnets), `true` = bolted on. |
| `one_piece_bottom` | Fuse the main bottom and keyboard shell into one print. |
| `kb_fp_merged` | Build the keyboard faceplate into the keyboard shell (default) instead of a separate snap-in plate. |
| `main_hinged` | Hinged-lid build. |
| `screw_mount_type` | `"self_tap"` or `"heat_set"`. |
| `new_foot_height` | Height of your stick-on feet. The standoffs adjust to keep the cartridge slot at Multipak height. |
| `tol` | General fit clearance. |

The floppy filler plate lives in its own file, [`coco3_floppy_filler.scad`](coco3_floppy_filler.scad).

## Status

This is a hobby project. Parts have been test-printed and fitted as the design evolved, but not every variant
has been printed. Check fit on your own printer before committing to a long print. A few dimensions are best
estimates, such as the height of the OEM rubber feet that the cartridge-height calculation starts from. They are
marked `PLACEHOLDER` / `TODO` in the source.

## Third-party files

These reference files are included for convenience and are **not** covered by this project's license. They
remain under their original owners' terms:

- `coco3.step`: CoCo3 motherboard model, from
  [qbancoffee/coco_motherboards](https://github.com/qbancoffee/coco_motherboards) (GPL-3.0). The Ziggy's data was
  taken from the 26-313xA board in the same repository (not included here).
- `coco4_reference.jpg`: photo of the CoCo4 prototype, used as the styling reference.
- `Artemis v3 bezel.stl`: bezel model for the Artemis v3 keyboard.
- `CoCo-FujiNet-Rev000.stl`: model of the CoCo FujiNet board.

## License

Copyright (c) 2026 Bill Athing.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can share, remix and
sell prints or derivatives, as long as you give credit, e.g. *"CoCo3 Streamline Case" by Bill Athing,
https://github.com/wdathing/coco3-case-project*, and note any changes you made.
