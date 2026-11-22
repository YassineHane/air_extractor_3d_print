# Air extractor project: knowledge base

Everything established in the review session of 2026-11-22/23. The sources were the repo docs, headless inspection of every `.blend` and STL, the slicer 3MFs, web research on the K1C, and the owner's answers. Open work lives in `TODO.md`. This file explains *why* things are the way they are.

---

## 1. Purpose and scope

- **Goal:** extract fumes from a **Creality K1C** (enclosed, Klipper-based) and send them out of an open window through a cheap printed and rolled-film duct.
- **Material:** PLA only for now. ABS/ASA would change the thermal and fume assumptions (see §8.4).
- **Route:** about **7.7 m**, mounted on the wall, with **three 90° turns**. The window-end adapter is out of scope for now.
- **Duct:** rolled A4 transparent plastic sheets (0.3 mm). Acrylic tubing was rejected as too costly. Film reference: [amazon.fr B09PNHDQ4R](https://www.amazon.fr/dp/B09PNHDQ4R).
- **Current phase:** understanding and cleanup are done. Next up: the unit conversion, then the peg fit.

## 2. Environment

| Item | Value |
|---|---|
| Printer | Creality K1C, 0.4 mm nozzle, bed 220×220 mm |
| Slicer | **Bambu Studio 2.3.1**, profile "Creality K1C 0.4 nozzle - Copy" / "0.20mm Standard @Creality K1C" |
| Print settings seen | 0.2 mm layers (first layer 0.2), 2–3 walls, 10–13% infill, no supports, High Temp Plate, Arachne walls, precise outer wall on, seam "back" |
| Compensation | elephant-foot 0.15 mm; XY hole and contour compensation 0 |
| Filaments seen | SUNLU Silk PLA+ (235 °C), Panchroma PLA Matte (220 °C) |
| CAD | Blender 5.3 (final_assembly saved with 5.3.31) and 5.1; mm setup per `setup_blender_for_3d_print.md` |
| Repo | github.com/YassineHane/air_extractor_3d_print, `main` only, Git LFS for `*.blend*` and `*.stl` |

## 3. System overview

```
K1C rear exhaust fan (24 V, carbon filter kept)
  └─ printer output angled connector (done)
      └─ [section: film tube + 3 gutters] ─ joint ─ [section] ─ joint ─ ... ─ 3× elbow ... ─ window
                                            │
               joint = ring + 3 mm leg plate + ring, 4 friction pegs; leg foot taped to wall
               + 2 inline 5 V booster fans (frame removed), positions TBD by testing
```

**Pitch per section** is about **302 mm**: 297 mm film − ~8.2 mm inside each ring × 2 + 21.48 mm joint stack.

**Rough parts list for 7.7 m:** a little less than this, because elbows and fan housings take some length.

| Part | Quantity |
|---|---|
| A4 sheets / sections | ~25 |
| Joints | ~25 |
| Rings | ~50 |
| Legs + feet | ~25 |
| Pegs | ~100 |
| Gutter pieces | ~75 |

That count is why **peg fit reproducibility is critical**.

## 4. Tube (rolled film)

- The A4 sheet is rolled along its **210 mm** edge, so each section is **297 mm** long.
- Circumference = 210 mm film + **5 mm seam gap** = 215 mm. Film mid-wall **Ø68.4366** (= 215/π).
- Film thickness is 0.3 mm. Every film slot is **0.32 mm** (0.3 + 0.02 clearance).
- Modelled film: inner Ø68.1166, outer Ø68.7566.
- The tube is held together by the ring slots (both ends) and the gutter (along the seam). Everything is friction fit: no glue, no tape.

## 5. Ring connector

### 5.1 Geometry (current, v4 / final_assembly)

| Part | Inner Ø | Outer Ø | Height | Notes |
|---|---|---|---|---|
| Sleeve (`ring2_boolean-ring1`) | **64.1166** | **68.1166** | 8.378 | 2 mm wall; the film sits on its outside |
| Film slot | 68.1166 | 68.7566 | — | 0.32 mm radial |
| Outer ring (`ring_4_boolean-ring3`) | **68.7566** | **79.092** | 8.371 | ~5.17 mm wall; flat cut at x = 38.87 for the gutter tab |
| Floor ring | 64.11 | 79.09 | 1.011 | Film end stop ("sheet blocker") |
| Gutter tab (`…v3_no_slot_with_slit`) | — | — | 9.238 | 10.706 × 20 footprint |

- **Printed ring** = floor + sleeve + outer ring + tab, joined (`ready_to_print/ring_connector.stl`): 82.41 × 79.09 × 9.24 mm, 32 730 triangles.
- **Older versions:** v3 had a 9.66 mm sleeve and a 1.5457 mm floor. `utility_gutter.blend` has a ring with outer Ø76.7566.
- **The diagram is out of date** (`documentation/ring_connector_diagram.drawio`):
  - Ring 1 is shown as −2.5 mm. The model is 68.1166 − 4 = **64.1166**.
  - Ring 4 is shown as +12 mm → 80.7566. The model is **79.092**.
  - The 0.32 slot and the 68.4366 math are correct.
  - The boolean order in the doc is ring4−ring1, ring3−ring1, ring2−ring1, ring4−ring3.
  - Updating it is a TODO item.
- **Rotation latch:** designed and tested, then **dropped** in favour of pegs.

### 5.2 Peg (plug) system

- **Holes:** 4 square holes of **3.00 mm** at **r = 37.02 mm**, centres (±22.16, ±29.65), at ±53.22° / ±126.78°. They pass vertically through the outer ring wall. The cutter is `Cube plug to print_3.00mm`.
- **Pegs:** square cross-section, **20.29 mm** long, rounded ends. One peg passes through ring + leg + ring (21.48 mm stack), and the rings are held only by peg friction.
- **`negative_boolean_curves_plugs`** (hidden, in final_assembly and v4) trims the peg tops so they sit flush. **Keep it:** it's a construction tool for making new peg sizes.
- **Sizes tried:**

| Size | Where |
|---|---|
| 2.63–2.70 mm | `cube_plug_test_1.stl` |
| 2.72 mm | `cube_plug_test_2.72mm.stl`, from the object **misnamed** `Cube plug to print_2.64mm.002` |
| 2.755 mm | The file named "2.77mm" |
| 2.70 mm | Placed in final_assembly (258-vertex design; `ring_connector_square_plug_for_leg.stl`) |

- There's also a newer 261-vertex `2.70mm_lying` family with a different shape. **The final peg size is not decided.**
- **Problem:** the fit is **not reproducible**. It's too tight, and it varies **peg to peg**.
  - Pegs print **lying flat**, so their vertical side is rounded to whole 0.2 mm layers (2.72 mm = 13.6 layers → 2.6 or 2.8).
  - The first layer is also shrunk 0.15 mm by elephant-foot compensation.
- **Fix candidates:** a thickness that's a whole number of layers (2.6 / 2.8 mm), or printing upright with supports. Upright printing is hard without supports because of the rounded ends.

### 5.3 Leg and foot

- **Leg plate:** 3.00 mm thick, 82.41 × 94.06 mm (`ready_to_print/ring_connector_leg.stl`; source `connector_rings_leg.blend` / final_assembly).
  - A −Y tab, 6.64 mm wide, narrows to 5.0 mm for its last 3.5 mm, where it holds the foot.
  - A +X tab, 18.16 mm wide, carries the gutter connector.
  - **The leg is mandatory at every joint.**
- **Stack:** lower ring (upside down, z −12.27…−3.03), then leg (−3.03…−0.03), then upper ring (−0.03…9.21).
- **Foot:** current `…base_depth_v4_resized`, **20.16 × 4.74 × 20 mm**. It exists only in final_assembly and `connector_rings_feet_v4_resized.stl`.
  - It's stuck to the wall with double-sided tape. The tube axis sits about 56 mm from the wall.
  - History: round lobed pads (`ring_connector_feet.blend`) → 20×20 imprint plates → wider tests (42.55 and 53.25 mm, June, dropped) → v4.
  - The size is considered fine; revisit if a joint sags.

## 6. Utility gutter

**Role:** a "roof" over the 5 mm seam gap. It also carries the fan wiring (4 mm channel) and later an LED strip (14.5 mm channel).

**Current profile:** `utility_gutter_connector_v2_with_slit_old`. Despite the name, **it's the newest**. It went in with commit 24df9b6 on 2026-05-30.

| Feature | Current | Before 24df9b6 |
|---|---|---|
| Depth × width × length | **10.706 × 20 × 93.726** | 9.0 × 20 × 91.617 |
| LED channel | 14.5 wide × 4.0 deep | same |
| Wire channel | 4.0 wide, 2.0 deeper (bottom 6.0 from outer face) | same |
| Film slit | **0.320** (0.336 at mouth), 8.525–8.845 from outer face | 0.320, 6.78–7.10 from outer face |
| Central **bridge** | **3.2 mm** (slit ends at ±1.601) | same |
| Wall between wire channel and slit | **2.525** | 0.78 |

- **How the film edges sit:** the film edges slide into the 0.32 slit from each side and stop about 0.9 mm short of the 3.2 mm bridge.
  - The bridge was 5 mm at first, which printed badly near the slit ends, so it was reduced to 3.2 mm.
  - With the outer face at r = 42.865, the slit lands at r 34.058–34.378, **exactly the ring's film gap**.
- **Printing:** **3 pieces per sheet**, printed **upright**. 3 × 93.73 = 281 mm, which leaves about 8 mm per end to go into the rings.
- **Profiles differ:** the long gutter uses the v2 tab profile, while the ring's tab uses v3 (`no_slot_with_slit`). No long gutter with the v3 profile exists.
- **Position in final_assembly:** the gutter object is parked away from its seat, offset (+55.1, +24.0, +49.1) mm from its `utility_gutter.blend` position. It isn't seated against the ring.

## 7. Other printed parts

**Printer output angled connector:** `ready_to_print/printer_output_angled_connector.blend`. **Done and works perfectly.**
- The K1C rear exhaust port is modelled as a 75.10 × 75.10 × 16 mm rounded square, corner R ≈ 19.4.
- **Sleeve (tight fit, chosen):** inside 75.16, outside 85.22, 8.11 tall. A 1.01-scale test version (75.86 / 86.01) also exists.
- **Bend:** an exact 90° bend (centreline 76.87 mm) leads to a horizontal round outlet with the ring peg pattern (4 × 3.00 mm at r 37.02). The outlet axis sits 61.87 mm above the sleeve bottom.
- **STL:** `printer_output_angle_connector_v1.stl` is 85.27 × 87.48 × 100.76 mm with about 612 k triangles (30 MB, a very dense mesh).

**Elbow / angle connector:** `elbow_connector.blend`. **A draft.**
- **Pipe:** fully printed, Ø68.7566 outside, ~65.2 inside (~1.77 wall).
- **Bend:** Bézier with a 90.11° bend, centreline 79.26 mm, bend radius ~48–50 mm.
- **Gutter:** bent along the curve with a Curve modifier.
- **Ends:** standard outer rings.
- **Still needed:** the **4 peg holes**, plus further redesign (to be discussed).

**Fan interface connector:** not designed yet (later).
- The boosters are 60 mm fans with the **square frame cut off**. The rotor (~57–58 mm blade sweep) fits inside the 64.1 mm bore.
- It would be a ring-sized housing where the **blade-tip clearance acts as a tunable bypass**, tuned in test runs.

## 8. Fans and electrical

### 8.1 K1C rear exhaust fan (facts)

| Fact | Value | Confidence |
|---|---|---|
| Type | 60 mm axial, **24 V, 2-wire**, 2-pin JST-XH 2.5 mm, carbon filter in front | medium-high |
| Klipper | `[output_pin fan1]`, pin **PC0**, software PWM **100 Hz** (`cycle_time 0.01`) | high |
| Auto control | Shares PC0 with `[temperature_fan chamber_fan]` (watermark, target 35, max_delta 2): **on above ~37 °C, off below ~33 °C** | high (config), medium (runtime) |
| M106 macro | P0 = part fan, P1 = rear, P2 = side; **P≥3 falls back to the part fan**; P1 minimum 50/255 (~20%); quiet mode caps it at ~60%; `END_PRINT` sends `M107 P1` | high |
| Monitoring | No RPM check on the rear fan, so no error if it or an added fan dies | high |
| Port current rating, high- vs low-side switching | **Undocumented** | — |

**Your Bambu Studio settings:**
- `activate_air_filtration = 0`, so no exhaust command is sent.
- "Auxiliary fan 70%" sends `M106 P2 S178`, which drives the **side** fan.
- The custom G-code has no fan commands.
- **Result:** nothing in a print turns the rear fan on. It runs only from chamber temperature or the screen. Seen live: off during a PLA print.

**Never enable "Activate air filtration" on stock firmware.** It sends `M106 P3`, which drives the part-cooling fan. `M107 P3` is K1 error 2069.

**For PLA:** running the rear fan at 100% is fine and helps.
- The chamber should stay below ~35 °C.
- Users report fewer extruder clogs.
- Creality's only rule is to turn the chamber fan **off for ABS/ASA**.

The owner rejected adding `M106 P1 S255` to the start G-code. Finding another way is an open TODO.

### 8.2 Booster fans

- **Hardware:** 2 owned (AliExpress, 5 V, 0.21 A, 1.05 W, 60×60×12 mm, 3000 rpm, 2-wire). Possibly only one will be needed.
- **Purpose:** they only make up for losses along 7.7 m and the 3 elbows. The rear fan stays the main driver.
- **Placement:** TBD by testing. Likely evenly spaced (~1/3 and ~2/3) on straight runs, not right after an elbow.
  - Test plan: measure airflow at the window with no booster, then 1 at mid-route, then 2.
- **"Generator" / windmilling:** **not harmful electrically.** A fan that isn't powered is just an airflow restriction.
  - Rear fan off + boosters on: still extracts, more weakly, and cools the chamber. Fine.
  - Rear fan on + boosters off: the boosters restrict the flow. This is the case to avoid.
  - So the boosters just need to be **on whenever printing**. They don't need to follow the rear fan's speed.

### 8.3 Booster power: decision

**Chosen:** **tap the chamber LED line (24 V) with a Y-splitter, then a 24→5 V step-down converter** (e.g. MP1584EN).
- **LED line:** `[output_pin LED]`, pin PB0, `value: 1`, so it's on at 100% from boot. Only the screen or app light toggle changes it. It goes off on a firmware shutdown.
- **The light toggle becomes the booster on/off switch.**
- **Before connecting:** measure the line (expect 24 V). **Set the converter to 5.0 V before connecting the fans.**
- **Load:** about 0.1 A added at 24 V.
- **Wiring:** 24 AWG two-core wire in the gutter's wire channel. The far booster sees about 4.7 V.
- **Fallback:** a USB charger on the printer's power strip.
- **Later:** an inline switch and speed control. Turning the converter's trim pot down to ~3.5–4 V gives a "low pressure" mode; a small PWM controller would also work. **Not** a series potentiometer: it would run hot.

**Rejected options:**

| Option | Why not |
|---|---|
| Boosters in parallel on the rear-fan wires | 24 V on 5 V fans would destroy them and risk the mainboard |
| Step-down converter fed from the rear-fan port | Partial PWM chops the input: dropouts or no tracking, plus current surges into the converter's capacitors |
| Optocoupler-isolated MOSFET module | Works and tracks the rear fan, but over-engineered since windmilling is harmless. Kept as a possible upgrade |
| Front USB-A port (5 V) | Unknown current limit; 0.42 A plus start-up surge is close to 500 mA and could reset the printer mid-print; you'd lose the USB slot |
| Toolhead TOUCH 5 V, camera USB header, PSU or 24 V terminal | Unknown current, or opening the electronics bay (warranty risk) |

Other K1C facts:
- The PSU (CMS-350-24) is **24 V only**, 14.6 A. All 5 V comes from small regulators whose ratings aren't published.

### 8.4 Thermal caveat

- **PLA parts** soften at about 55–60 °C. That's fine for PLA printing.
- **ABS/ASA:** if ever printed, the chamber gets hot. Creality says to keep the chamber fan off, which works against the extractor. The printer-side connector would then need PETG or ASA.

## 9. Files

### 9.1 Reference rule (agreed)

| Role | Files |
|---|---|
| **Reference** (finished geometry; export STLs from here) | `final_assembly.blend`: ring, leg, foot, peg, straight gutter |
| Reference for own part | `ready_to_print/printer_output_angled_connector.blend`, `elbow_connector.blend` (draft) |
| Workbench (keeps boolean cutters; change here, then copy into final) | `ring_connectors_v4_cleaned.blend`, `connector_rings_leg.blend`, `utility_gutter.blend` |
| History | `ring_connectors.blend`, `_v2`, `_v3`, `ring_connector_feet.blend` |

### 9.2 Blend file facts

**Units:**
- mm (scale_length 0.001): final_assembly, leg, feet, elbow, printer_output.
- **Metres** (scale_length 1.0): **v4_cleaned, v3, utility_gutter**.

**Contents:**
- Booleans are almost all **applied**. The only live modifiers are a Mirror on `Cube plug_negative_boolean` (v3, v4; mirror helper empty, merge 0.001) and Curve modifiers in the elbow.
- **Object scales are never applied.** final_assembly's copies of metre objects carry a ×1000 object scale.
- No text blocks, no parenting, no materials.
- There are MeasureIt leftovers.
- A helper object "Printer Bed" is 200×200 mm; the real K1C bed is 220×220.

**final_assembly.blend:**
- Collections: connector_ring_upper / lower, plug_cube (with the curve cutter and construction objects), utility_gutter, connector_leg_middle, plug_pegs (14 test pegs), feet (7 variants).
- It's one joint, not the whole run. Many test objects are visible.
- **Misleading names to fix later:** the `_old` gutter is the newest; `2.64mm.002` is really 2.72 mm.

**Unit conversion (TODO):**
- Files: `ring_connectors_v4_cleaned.blend` and `utility_gutter.blend` only. History files aren't converted, and the leg file is already mm.
- Method:
  1. Set length to mm, unit scale 0.001.
  2. Scale objects **and positions** ×1000 around the origin, without applying the scale.
  3. Set auto-merge to 1.0.
  4. Leave the Mirror merge as is (object-local).
  5. Check by re-exporting `utility_gutter.stl` in mm and comparing it with the old one ×1000.
- Changing only the unit fields would shrink everything 1000×.

**Exporting from mm files:** export with scene units **off**; Blender units are then already mm.

### 9.3 STL ↔ source (ready_to_print, all verified identical)

| STL | Source in final_assembly |
|---|---|
| `ring_connector.stl` (May 23) | floor + sleeve + outer ring + gutter tab (upper ring) |
| `ring_connector_leg.stl` (May 23) | `floor_ring_filtered_finish` |
| `ring_connector_square_plug_for_leg.stl` (May 23) | `Cube plug to print_2.70mm.004` |
| `connector_rings_feet_v4_resized.stl` (Jun 28) | foot `…v4_resized` (48 zero-area triangles; the slicer drops them) |
| `utility_gutter.stl` (May 30, **metre export**) | gutter `…v2_with_slit_old` |
| `cube_plug_test/*.stl` (Oct 17, newest exports) | test pegs 2.63–2.72; "2.77mm" is really 2.755 with no source left |

- Most STLs in the project root are older and/or metre-unit exports (v2–v4 ring tests, gutter tests).
- **How the slicer handles units:** Bambu Studio flags metre STLs (`source_in_meters="1"`) and **bakes ×1000 into the vertices**. mm STLs import unchanged, so an mm re-export prints at the same size without the prompt.
- **Saved 3MF:** `2_ring_connectors_components.3mf` plates:

| Plates | Contents |
|---|---|
| 1, 3, 6 | Rings, legs, plugs |
| 4, 5, 7 | 36 gutters |
| 8 | Older feet |
| 9 | 16 v4 feet |

### 9.4 Docs in repo

- `documentation/ring_connector_diagram.drawio`: diameter math, the 4 construction rings, boolean order, and a screenshot. Partly outdated (§5.1).
- `documentation/utility_gutter.drawio`: same content, plus gutter dimensions from before the May 30 fix (9 mm deep).
- `diagram_1.drawio`: an early sketch.
- `documentation/ring_connector.md`: empty (TODO).

## 10. Repo conventions

- **Commits:** commit **directly to `main`** (solo project). Push only when asked. The restore point before conversion is `c6cea74`.
- **Ignored:** `.gitignore` covers `*.stl`, `*.3mf`, `*.blend1`. STLs are ignored even though `.gitattributes` routes them to LFS.
- **LFS:** `*.blend*` files go through LFS. `.drawio` files are not LFS (since 10a85c8).
- **Unrelated work stays out of this repo:** the Raspberry Pi magnet case was moved to `../Raspberry Pi Case (Chahine)/`.
- **Inspecting `.blend` files safely without touching the live Blender session:** `blender.exe -b --factory-startup --disable-autoexec <file> --python <script>`, and never save.

## 11. Timeline

| Date (2026) | Milestone |
|---|---|
| Mar 28 | Project start; first ring, zero-tolerance test |
| Apr 1–3 | 0.32 mm gap ring (v2); first gutter tests |
| May 6–22 | v3 → v4 ring (3-part ring, peg holes, curve cutter); slit variants |
| May 23 | Final ring, leg, peg and printer output connector exported |
| May 30 | Gutter correction (deeper, slit moved, wall 0.78 → 2.525 mm) |
| Jun 23 | Elbow draft |
| Jun 28 | Feet size tests → v4_resized |
| Oct 17 | Peg fit tests (2.63–2.755) |
| Nov 22–23 | Review session; cleanup commit `c6cea74` |

## 12. Open questions / not yet decided

- How to make the rear fan run during every print without the start G-code.
- Booster positions, and whether one booster is enough.
- Final peg size and printing method.
- Elbow redesign beyond the peg holes.
- Fan housing design (bypass clearance values).
- Window-end adapter; LED add-on.
- Unconfirmed facts:
  - K1C port current ratings and high- vs low-side switching.
  - Whether the front USB port is powered from switch-on.
  - LED port rating. Measure the LED voltage before tapping.

## 13. Sources

- K1C config (community copy of stock v2.0.5): https://github.com/jaysneg/klipper-creality-k1c-1
- Creality K1 Klipper source: https://github.com/CrealityOfficial/K1_Series_Klipper
- Rear fan spec (60 mm, 24 V, 2-pin): https://github.com/Guilouz/Creality-Helper-Script-Wiki/discussions/705
- K1C parts list (PSU): https://wiki.creality.com/en/k1-flagship-series/k1c/parts-list
- Mainboard photos (K1 Max board): https://wiki.creality.com/en/k1-flagship-series/k1-series-general-documents/mainboard-replacement
- Toolhead TOUCH pinout: https://pellcorp.github.io/creality-wiki/bltouch_wiring/
- Bambu Studio fan G-code: https://github.com/bambulab/BambuStudio (GCodeWriter.cpp, GCode.cpp)
- K1 error codes (2069): https://support.dremc.com.au/support/solutions/articles/51000488100-k1-error-code-summary-table
- K1C print settings (chamber fan off for ABS/ASA): https://wiki.creality.com/en/k1-flagship-series/k1c/print-parameter-settings
- Back fan behaviour reports: https://forum.creality.com/t/k1-exhaust-fan-runs-even-when-disabled-in-creality-print-or-on-printer-itself/23420 , https://klipper.discourse.group/t/back-fan-not-automatically-turning-on-during-print/16125
- PLA and chamber temperature: https://3dprinterly.com/3d-printer-enclosure-too-hot-optimal-temperatures/ , https://forum.creality.com/t/extruder-gear-constantly-blocking-on-k1-max-and-k1c/28015
- LED 24 V / MP1584EN mod: https://www.printables.com/model/648248-creality-k1-riser-for-led-mod
