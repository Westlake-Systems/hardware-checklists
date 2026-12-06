# AI-designed PCB review checklist

What to check on a PCB made with ChatGPT, Claude, Gemini, Flux, atopile, or Quilter (in KiCad or other EDA) before ordering: parts, power, USB-C, layout.

Interactive and printable version: [https://westlakesys.com/tools/checklists/ai-designed-pcb/](https://westlakesys.com/tools/checklists/ai-designed-pcb/)

An AI-designed PCB is a circuit board whose schematic, BOM, or layout was generated or assisted by ChatGPT, Claude, Gemini, or an AI board tool such as Flux, atopile, or Quilter, then finished in an EDA tool such as KiCad. A board like this can pass ERC and DRC cleanly and still carry a wrong-package pinout, a part number that does not exist, a rail that sags under peak load, or a USB-C port that refuses to charge. This checklist covers what to check against the datasheets before you order boards.

Run through it once the schematic settles and again before sending fabrication files. Skip the USB-C, battery, or AI-review sections if they do not apply.

## 1. Parts, packages, and BOM against datasheets

- [ ] **1.1** Every part number exists at a distributor, is active in production, and has stock for your build quantity.
  Models can invent plausible part numbers or pull components that went obsolete years ago.
- [ ] **1.2** The exact ordering code on the BOM matches the voltage, package, and temperature grade used in the datasheet checks.
  Suffix letters change voltage ratings and pinouts, and a family datasheet can describe a sibling part.
- [ ] **1.3** Every schematic symbol is checked pin by pin against the pin table for the exact package being bought, including off-the-shelf modules.
  Reading pin names off a generated symbol is not a check; another package of the same chip can have a different pinout.
- [ ] **1.4** Every footprint matches the datasheet land pattern dimension by dimension, with pin 1 and connector orientation checked.
  Printing the layout at 1:1 scale and setting the parts on paper catches mirrored connectors and wrong pitch.
- [ ] **1.5** Reference circuits are recalculated for the parts on your BOM rather than copied by value: crystal load capacitors, feedback dividers, and antenna matching.
  Component values lifted from a different crystal or radio pass every rule check and still miss the target.
- [ ] **1.6** Net names and pin-to-pin connections are checked for typos that split a net, unintended merges, and swapped pairs such as UART TX/RX or I2C SDA/SCL.
  Label-heavy generated schematics can hide broken or crossed nets without triggering an ERC error.
- [ ] **1.7** Every rating or limit the design relies on traces to a datasheet page or table, not a model recollection.
  A second model can repeat the same wrong number because both recall the same source.

## 2. Power, worst-case margins, and voltage domains

- [ ] **2.1** Each regulator handles peak rail current and holds its output in the worst-case datasheet column.
  Check lowest battery voltage minus peak current times cell and wiring resistance minus maximum dropout against every chip minimum supply, not the typical column.
- [ ] **2.2** Capacitor voltage ratings (with DC bias derating) and switching inductor saturation currents clear the highest rail voltage and peak switch current.
  A generated BOM can pair a 6.3 V ceramic with a higher-voltage rail or size an inductor for average load instead of peak current.
- [ ] **2.3** Switching regulator feedback, inductor, and compensation fit your input and output range, and LDO output capacitors meet any minimum ESR stability requirement.
  A ceramic-only output capacitor on an older LDO that needs ESR, or a buck circuit copied from another voltage ratio, can oscillate on the bench.
- [ ] **2.4** On every net crossing two supply domains, the driver highest output stays under the receiver maximum input at the highest supply voltage.
  Each block looks clean on its own sheet, which is how a 5 V pull-up ends up driving a 3.3 V processor pin.
- [ ] **2.5** Every supply pin is connected with the decoupling capacitors its datasheet specifies, and regulator startup sequencing is met.
  Missing decoupling on an analog or PLL supply rail passes ERC and shows up later as noise or random resets.
- [ ] **2.6** Power dissipation at the highest input voltage stays inside each regulator and resistor thermal limit.
  A linear regulator running from the top of its input range dissipates (Vin − Vout) × I.
- [ ] **2.7** No unintended path holds a rail alive after shutdown through ESD clamp diodes, powered I/O pins, or a back-fed supply.
  A driven logic pin can half-power a processor through its input protection diode even with the power switch off.

## 3. USB-C power input (AI schematic slips)

- [ ] **3.1** Each CC pin has its own 5.1 kΩ pull-down resistor to ground, never omitted and never one resistor shared between CC1 and CC2.
  A USB-A-to-C cable powers the board without CC resistors, so bench testing passes while a USB-C charger leaves VBUS off.
- [ ] **3.2** The CC network is wired as a sink (pull-downs to ground), not pull-ups copied from a source or dual-role reference design.
  A charger seeing a pull-up treats the board as another source and supplies no power.
- [ ] **3.3** Every part on VBUS is rated for the highest voltage the port can be offered or request, with any TVS standoff voltage above that level.
  A 5 V TVS diode or low-voltage capacitor conducts or fails when a USB PD contract steps VBUS higher.
- [ ] **3.4** The receptacle symbol, footprint, and pin map match the exact variant: all VBUS and GND pins tied, shell anchors reinforced, and A6/B6 (D+) plus A7/B7 (D−) paired on 16-pin or 24-pin data receptacles.
  USB-C library symbols disagree on pin order and pin count, and a 6-pin power-only part drops D+/D− completely.
- [ ] **3.5** Copied charger reference circuits do not hard-strap the input above unconfigured USB current (100 mA on USB 2.0) before enumeration, BC 1.2, CC detection, or PD confirms more.
  For battery charging, USB PD, or higher Type-C currents, run the full USB-C sink hardware design checklist.

## 4. Lithium battery charging and protection (when used)

- [ ] **4.1** The charger IC matches the cell chemistry, with charge voltage, charge current, and termination calculated from the cell datasheet using the charger formulas.
  Program resistors copied from a sibling charger or another chemistry end charge at the wrong voltage or current.
- [ ] **4.2** A protection circuit or protected pack covers overcharge, over-discharge, overcurrent, and short circuit, with FETs rated for the peak load.
  A board runs fine on a bench supply without protection, which is why it gets left out.
- [ ] **4.3** From battery positive to every load, a shorted or reversed cell has a fuse or defined protection path, and the battery connector is keyed.
- [ ] **4.4** A thermistor sits against the cell, its divider thresholds match the cell charge temperature range, and the charger safety timer is set.
  Leaving the temperature pin open or tied to a fixed resistor either blocks charging or silently disables temperature cutoff.
- [ ] **4.5** Charger status and interrupt pull-ups go to the processor supply rail (not VBUS) whenever the receiving pin is not 5 V tolerant.
  An open-drain status line pulled up to VBUS can overdrive a 3.3 V GPIO and back-power the rail.
- [ ] **4.6** With a blank or stalled processor, the charger hardware defaults for input limit, charge current, charge voltage, and safety timer stay safe for the cell and the port.
- [ ] **4.7** A product that runs while charging uses a power path so system load does not hold off charge termination.
  A running load wired straight across the cell makes the battery look like it never fills.

## 5. Layout, rules, antennas, and ESD

- [ ] **5.1** Fabricator design rules and net classes are assigned to power, differential, and high-voltage nets, and DRC passes with them active.
  Rules declared in KiCad or another EDA tool but never assigned to nets let every power trace pass at default width.
- [ ] **5.2** Power traces, vias, and connector contacts are sized for peak current within the voltage-drop and temperature-rise budget.
  Connectors picked by pin count can exceed their per-contact current rating.
- [ ] **5.3** Return paths stay continuous under fast signals, switching loops stay compact, decoupling sits at the supply pins, and exposed thermal pads have thermal vias.
  Flooding every layer with ground while threading thin supply tracks through it breaks return paths, and missing thermal vias can overheat a regulator or PA.
- [ ] **5.4** Autorouted or AI-routed layouts (such as Quilter output) are inspected for stubs, differential pair impedance and length matching, and reference-plane splits.
- [ ] **5.5** Antenna placement follows the module or antenna layout guide for your actual board size, with copper cleared on every layer inside the keep-out.
  A keep-out drawn only on outer layers lets an inner ground plane pour under the antenna; inspect every copper layer.
- [ ] **5.6** ESD protection sits right at every connector, button, and exposed line with a short return to ground.
  Whole-board checks like connector ESD can drop out when a schematic is generated or reviewed block by block.

## 6. Bring-up, debug access, and firmware match

- [ ] **6.1** A programming and debug header is present and none of its pins are repurposed by another peripheral.
  A board you cannot flash or debug is finished before bring-up starts.
- [ ] **6.2** Boot, mode, and strapping pins sit at the levels the datasheet requires at power-up, reset has its datasheet pull-up and capacitor, and I2C buses have one sized set of pull-ups.
- [ ] **6.3** Test points reach every power rail and key signal, and a zero-ohm resistor or jumper can isolate each regulator from its load.
  Isolating a rail stops one short or runaway load from hiding every other check.
- [ ] **6.4** Firmware pin assignments match the actual netlist, and sensor axes in code match the component orientation on the board.
  AI-generated firmware and PCB layouts are typically built in separate sessions, so a swapped pin or rotated sensor throws no error in either tool.
- [ ] **6.5** First power-up is planned on a current-limited bench supply with expected idle current noted, and power-up, brownout, and low-battery states have been walked through.

## 7. Manufacturing files and assembly sanity check

- [ ] **7.1** Gerbers, drill files, and placement files are regenerated from the final board and inspected layer by layer in a separate viewer.
- [ ] **7.2** Layer count, board thickness, copper weight, and surface finish on the fab order match the layout stackup.
- [ ] **7.3** Board outline, mounting holes, keep-outs, and connector openings match the enclosure drawing.
- [ ] **7.4** Schematic, layout, BOM, placement file, and silkscreen agree on reference designators, values, polarity, rotation, and part count per side.
  AI-assisted re-annotation or back-annotation drift can scramble designators, and counting parts per side catches mismatched assembly notes fast.
- [ ] **7.5** Do-not-populate flags, fiducials, and pin-1 or polarity silkscreen marks match the BOM and placement rotations.
  Automated assembly exports can drop DNP flags or rotate diodes and ICs by 90 or 180 degrees relative to an assembler library.
- [ ] **7.6** Fabricator and assembler DFM checks are run on the actual export package, and each warning is fixed or explained.

## 8. Auditing an AI review report

- [ ] **8.1** Every finding cites a datasheet page or table row for the exact ordering code on your BOM, with worst-case math shown where margins matter.
  A figure without a page or table behind it is unverified, however confident it reads.
- [ ] **8.2** Every "checked" item states what was inspected and which file answered it, and every "not checked" item names the missing input.
  In a summary, "no issues found" and "never checked" look identical unless the report separates them.
- [ ] **8.3** Spot-check at least three findings against the schematic: reference designators, pin numbers, and component values all match.
  If the first few findings carry wrong references or values, the rest of the report needs checking too.
- [ ] **8.4** The report covers joins between blocks (connectors, cross-domain nets, firmware-to-board pinouts), names which operating states were walked through, and suggests fixes that can be ordered in your package and voltage grade.
  Suggested drop-in replacements can exist only in a different footprint or lower voltage rating.

## Related reading

- [An AI tool designed your board. What to check before you order it](https://westlakesys.com/articles/ai-designed-board-before-you-order/)
- [What AI PCB review tools miss](https://westlakesys.com/articles/ai-pcb-review-misses/)
- [Review of AI-designed schematics and PCBs](https://westlakesys.com/services/ai-pcb-review/)
- [Example design review findings](https://westlakesys.com/services/review-examples/)
- [USB-C sink hardware design checklist](https://westlakesys.com/tools/checklists/usb-c-sink/)
- [How much current can a device draw from USB and USB-C?](https://westlakesys.com/articles/usb-c-charging-current/)
- [Schematic and layout review checklist](https://westlakesys.com/tools/checklists/design-review/)
- Next step: [First board bring-up checklist](board-bring-up.md)

---

From [Westlake Systems](https://westlakesys.com/). Licensed under [CC BY 4.0](../LICENSE): reuse and adapt freely, with credit and a link to the original page.
