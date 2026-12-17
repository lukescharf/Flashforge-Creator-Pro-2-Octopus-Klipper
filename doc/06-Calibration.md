# 6. Calibration Steps

This printer is used primarily for **Polymaker PolyLite ASA**. Calibrate with
that filament and the temperatures, cooling, and chamber conditions you intend
to use for production prints. [Polymaker's PolyLite ASA guidance][polylite-asa]
lists nozzle temperatures of 240–260°C and bed temperatures of 75–95°C. The
250°C nozzle and 90°C bed targets below are examples within those ranges, not
measured settings for every machine; use your actual printing targets and stay
within the ratings of the installed components and print surface. Other
materials need their own filament profiles and calibration.

## Standard Klipper Calibration Steps

1. `PID_CALIBRATE HEATER=extruder TARGET=250` — Example PolyLite ASA nozzle target.
2. `PID_CALIBRATE HEATER=extruder1 TARGET=250` — Calibrate both hotends.
3. `PID_CALIBRATE HEATER=heater_bed TARGET=90` — Example PolyLite ASA bed target.
4. `PID_CALIBRATE HEATER=chamber_heater TARGET=55` — Use your intended chamber
   operating temperature, within component ratings and the configured 65°C limit.
   Only run this after the chamber wiring, sensor and independent overtemperature
   protection have been verified; see the
   [chamber-heater safety notes](04-Physical-Conversion.md#120-v-ac-chamber-heater-wiring).
5. Bed leveling using bed-screws. The FFCP2 bed is very flat, but extreme
   precision here pays off when performing the IDEX Z-Offset Calibration below.
6. Standard Klipper Z-offset calibration (perform after bed leveling and IDEX
   Z-Offset Calibration).

## IDEX Z-Offset Calibration

**Prerequisite:** Bed leveling to at least a 0.05mm precision.

### Z-Offset Calibration Notes

- The typical layer-height is around 0.2mm, and we need to be level to within a
  fraction of that height to get a consistent first layer in MIRROR or COPY
  modes.
- A metric feeler gauge set is the standard tool. A Post-it note is a practical
  substitute for a 0.15mm–0.20mm feeler gauge when comparing nozzle clearances;
  paper thickness varies, so use it as a relative reference rather than a
  calibrated measurement.
- Revisit this calibration after changing nozzles, or any mechanical changes to
  the hotend.

### Z-Offset Calibration Procedure

1. Preheat each nozzle and clean the tip with a paper towel to remove any
   excess filament around the orifice and the cone, since excess filament can
   throw off the feeler gauge readings. The nozzles can be cool after this point.
2. Home the axes: `G28`.
3. Position the heads: `_POSITION_CENTER`.
4. Adjust the bed position using the motion controls and a 0.15mm (or 0.20mm)
   feeler gauge, or a Post-it note, passed below both nozzles to position the
   lower nozzle at an appropriate Z-height above the bed.
5. Use the feeler gauges to measure each nozzle's clearance from the bed. If
   using a Post-it note, compare the drag beneath both nozzles instead.
6. Find the difference between the two feeler gauge measurements. On the first
   printer I converted, the right nozzle was 0.18mm lower than the left nozzle.
   If using a Post-it note, select shims iteratively until both nozzles produce
   similar drag rather than calculating a precise difference from the paper
   thickness.
7. Position the heads for service: `_POSITION_SERVICE`.
8. Remove the lower toolhead from its X-carriage using a hex driver.
9. Insert M3x6mm shim washers in the height closest to the Z-difference that you
   calculated in Step 6. In my case, I used M3x6x0.2mm shim washers to raise the
   lower toolhead by 0.2mm, which is about right for that printer. Note that you
   can mix and match different thicknesses of shims front & back or side-to-side
   if you need a 0.05mm Z-height resolution for your particular printer.
   **This step is the main point of this procedure.**
10. Re-attach the toolhead to its X-carriage using a hex driver.
11. Repeat the procedure from Step 3, until you're satisfied that the Z-height
    is as close together as physically possible.
12. Perform the standard Klipper Z-offset calibration to set your actual
    Z-offset.

## First-layer wizard

Prerequisites:
1. Level the bed
2. Match the nozzle heights (physical calibration with washers)
3. `Z_ENDSTOP_CALIBRATE`

Next, run `FIRST_LAYER_CALIBRATION` from Mainsail or KlipperScreen. It prints
its own pattern; no slicer file is needed. Use an idle printer with a clear
plate, loaded filament and clean nozzles. Verify the configured edge prime
positions in `printer.cfg` before first use. The pattern assumes the FFCP2
shared print area and the project's 0.4 mm nozzles.

1. Select **Left (T0)** as the reference, then select the material. The
   material button starts heating. Presets are in
   [`First_Layer.cfg`](../config/First_Layer.cfg) (bed, nozzle in °C).
   The wizard heats the bed and selected nozzle(s); arrange any chamber
   preheat separately. It homes and primes once temperatures are within
   4% of the bed target and 2% of the nozzle target.
2. Watch the seven passes across the rear of the plate. Use the **dialog**
   buttons to change clearance by 0.01 or 0.05 mm, up to ±0.10 mm in total.
   Minus brings the nozzle closer; plus increases clearance. Allow queued
   moves to finish before judging a change. Use **Reset adjustment** to
   return to the configured clearance. Avoid other motion or offset controls.
3. Choose **Print patch** or let the meander finish. Inspect the roughly
   25 mm square at the front. Gaps between strands suggest moving closer;
   raised ridges suggest increasing clearance. Aim for joined lines with a
   smooth surface. Each patch uses a fixed adjustment, 0.20 mm layer height,
   0.48 mm nominal line width and 15 mm/s. Adjust and print again if needed.
   There is room for three patches, left to right.
4. **Save global Z and restart** appears for a nonzero correction tested on
   the latest patch. This applies just the adjustment to the shared physical
   endstop using `Z_OFFSET_APPLY_ENDSTOP` and `SAVE_CONFIG`. It affects
   **both tools** and restarts Klipper. Resolve other pending configuration
   changes first. If the original clearance was correct, use **Discard / stop**.


**Custom temperatures:** These examples skip the menus and start heating
immediately:

```gcode
FIRST_LAYER_CALIBRATION TOOL=0 BED_TEMP=90 EXTRUDER_TEMP=240
FIRST_LAYER_COMPARE BED_TEMP=90 EXTRUDER_TEMP=250
```

**Compare both** (`FIRST_LAYER_COMPARE`) prints two neighboring patches
sequentially, T0 on the left and T1 on the right. Use the same filament
in both. The test retains XY registration but temporarily ignores relative
nozzle Z corrections, as both nozzles share one Z axis in COPY/MIRROR.
It turns off heat after printing and offers no save. If the patches differ,
check tramming, extrusion and nozzle shims before changing global Z.

**Stopping:** Closing the dialog alone does not stop the test. Run
`FIRST_LAYER_CALIBRATION` without arguments to reopen it, or use
`FIRST_LAYER_ABORT` to discard. Pause, cancel and timeouts also discard.
Allow up to 15 minutes for startup and the meander; each patch and inspection
has a five-minute timeout. Cleanup turns off all heaters (including chamber),
parks if homed, and leaves the last tool selected with its configured offsets.
The wizard uses macros rather than a file print, so use its dialog for progress.

## IDEX XY-Offset Calibration

1. Print an [XY-Offset Calibration test][xy-offset-test] in IDEX/TOOLCHANGER mode.
2. Adjust the `t1_nozzle_adjust_*` variables in your printer's `printer.cfg`
   based on what you learn.
3. Repeat starting from Step 1 until the results meet the precision required
   from your multi-material prints.

## Filament Shrinkage Profiling

Use [RutiluSS's Shrinkage tool][shrinkage-tool] to profile your filament before
printing dimension-critical parts. The model is a 100 mm tool with inner and
outer measurement features. Start with Polymaker PolyLite ASA for this printer,
and repeat the process for other filaments rather than assuming one material's
compensation applies to another.

**Prerequisites:** Correct mechanical calibration and tuned filament temperature
and flow settings. Shrinkage compensation does not replace fixing skew, belt
problems, or incorrect extrusion.

1. Print the tool at 100% object scale with material shrinkage compensation
   disabled or set to its neutral value. Use your intended nozzle, bed and
   chamber temperatures, cooling, and normal cooldown procedure so the result
   represents your production prints.
2. Let the tool cool fully to room temperature before measuring. Use calipers
   to measure the model's nominal spans in X and Y; rotate and reprint the tool
   if needed to test both directions. Compare corresponding inner and outer
   features, avoiding first-layer bulges. If those measurements disagree,
   investigate flow or horizontal-size errors rather than attributing every
   error to uniform shrinkage.
3. Record the measured dimensions and printing conditions in your filament
   profile notes. Apply compensation using the slicer's filament-specific
   shrinkage setting, following its percentage convention. If using object
   scaling instead, calculate `scale (%) = nominal / measured * 100` for each
   measured axis. For example, a nominal 100 mm span measuring 99.50 mm needs
   approximately 100.50% scale. Do not apply both methods to compensate for the
   same shrinkage, and do not change Klipper's `rotation_distance` to compensate
   for a material-specific effect.
4. Reprint with the correction enabled and verify the cooled dimensions. Save
   the validated compensation in the appropriate filament profile or, if using
   object scaling, record the scale factors for reuse. Recheck when changing
   filament formulation or color, or substantially changing printing and cooling
   conditions.

## Gross Skew Calibration

**Prerequisites:** N/A.

### Gross Skew Calibration Notes

- This is usually only necessary if the printer has been serviced, stored or
  transported on its back. With the steppers off, the gantry can strike the back
  of the printer and cause a belt to skip teeth on one side, leading to severe
  skew in printed objects.
- Don't do this too often. It will eventually damage the belts and the toothed
  pulley.

### Gross Skew Calibration Procedure

1. Turn off the steppers.
2. With one hand on each side of the gantry, pull the gantry forward until it
   hits the forward end-stop.
3. Keep pulling. The belt may skip teeth until it's aligned.

[xy-offset-test]: https://www.printables.com/model/129617-offset-xy-dual-extruder-idex-calibration
[shrinkage-tool]: https://www.printables.com/model/375254-shrinkage-tool
[polylite-asa]: https://polymaker.com/product/polylite-asa
