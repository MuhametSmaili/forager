# TODO: Piantor stagger branch (`piantor-stagger`)

Remaining work after the PCB layout and case changes in commits `db66ce7` and `bd7adb9`.

## PCB (`forager-pcb/forager-pcb.kicad_pcb`)

- [ ] Reroute the traces to every moved part. The old traces are still at the old positions.
  - [ ] Middle, ring and pinky column switches, on both halves
  - [ ] Power switches `PSW1` / `PSW2`, now at y 5
  - [ ] Diodes `RD1`–`RD10`, `RD12`, `RD13`, `RD16`, `RD17`, `LD13`–`LD15`
  - [ ] `RCH10`, rotated from 180° to 0°
  - [ ] Traces along the bottom of the board, around the battery notch
- [ ] Refill the zones (`B`)
- [ ] Run the design rule check (DRC) and fix the errors
- [ ] Update the silkscreen revision text, e.g. `rev. 2.1` → `rev. 2.2`
- [ ] Export new Gerbers, BOM and CPL. `forager-pcb/jlcpcb/` is out of date.

## Case (`case/case_piantor_stagger/`)

- [ ] Open the STLs in the slicer and check them before printing
- [ ] Check the fit of the step wall at x ±97 and the square bottom wall next to the battery pocket
- [ ] Measure the MagSafe ring (outer diameter, inner diameter, thickness). The groove assumes 56 / 46 × 0.5 mm. Regenerate the case if the ring differs.
- [ ] Optional: the right base has one non-manifold edge, also present in the original. Let the slicer repair it.
- [ ] Check the fit of the 2 mm top bump over the ring and middle columns (x ±61 to ±97)

## Decide

- [ ] Diodeless direct wiring with the XIAO nRF52840 Plus (as in PR #19)? Decide before routing, because it changes the schematic and every trace.

## Parts

- [ ] LiPo 501535 (5 × 15 × 35 mm, about 250 mAh), × 2. Check the plug polarity before connecting.
- [ ] MSK12C02 power switch, **long-lever version**, × 2
- [ ] MagSafe steel ring, × 2
- [ ] M2 countersunk screws about 1 mm longer than before (5–6 mm), because the floor is 1.2 mm thicker
- [ ] Kapton tape

## Build

- [ ] Sand the battery notch edges smooth and cover them with Kapton tape
- [ ] Press the MagSafe ring into the groove. Glue it or cover it with Kapton, then fit the PCB.
- [ ] Test Bluetooth range with the ring in place
- [ ] Optional: update the ZMK Studio physical layout to the new key positions. The keymap itself does not change.

## Git

- [ ] Push the branch: `git push -u fork piantor-stagger`
- [ ] Optional: make `power-switch` the default branch on GitHub
