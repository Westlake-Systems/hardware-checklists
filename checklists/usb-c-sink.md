# USB-C sink hardware design checklist

What to check on a USB-C sink: 5.1 kΩ CC resistors, current limits, inrush, VBUS protection, USB PD, dead-battery start, power path, and bench tests.

Interactive and printable version: [https://westlakesys.com/tools/checklists/usb-c-sink/](https://westlakesys.com/tools/checklists/usb-c-sink/)

A USB-C sink is the device end of a Type-C power link: it puts a 5.1 kΩ Rd pull-down on each CC pin, draws only the current the port allows, and survives whatever voltage the port can deliver. This list covers the power path from the receptacle to the charger or first regulator, bench checks, and EU common charger triggers for 5 V Type-C, USB PD, and battery-charged boards.

Run through it during schematic review and again before ordering boards. Skip the PD, battery, or EU sections if your product does not use them.

## 1. Port architecture and power budget

- [ ] **1.1** Port role is settled and matches firmware: sink only, or dual-role such as an on-the-go boost.
  A dual-role port still presents at most 10 µF on VBUS while not sourcing and needs back-feed protection.
- [ ] **1.2** Target power sources are picked for the load: Default USB Power, Type-C 1.5 A or 3.0 A, Battery Charging 1.2, USB PD, PPS or AVS, or EPR.
  Every step above the unconfigured current is something the device has to ask for or detect.
- [ ] **1.3** Power source precedence follows the Type-C specification: PD contract first, then Type-C 1.5 A or 3.0 A advertisement, then Battery Charging 1.2, then Default USB Power.
- [ ] **1.4** Worst-case input current at the connector stays under what the port promises at the top of the input-limit tolerance band.
  Use (Vbat × Icharge + Vsys × Isys) / (η × Vin) for a switching charger, or Icharge + Isys for a linear charger, not the schematic charge setting alone.
- [ ] **1.5** Peak draw stays inside the unconfigured limit, 100 mA on USB 2.0 and 150 mA on single-lane USB 3.x, until a higher allowance is confirmed.
  USB unit loads are an absolute maximum, not an average, so a radio burst over the limit breaks the rule.
- [ ] **1.6** The product still charges, even slowly, from a plain 5 V port when its preferred PD voltage is not available.
- [ ] **1.7** Voltage drop is budgeted from a 4.75 V source through the longest shipped cable, board copper, and input switch, with the charger input-voltage regulation threshold below what remains.
  A compliant 3 A cable allows up to 750 mV round-trip drop, leaving about 4.0 V at the receptacle, so a 4.5 V regulation threshold throttles charging.

## 2. CC pins, Rd resistors, and source detection

- [ ] **2.1** Each CC pin has its own 5.1 kΩ pull-down resistor to ground, never one resistor shared between CC1 and CC2.
  A shared resistor ends up in parallel with the 800 Ω to 1.2 kΩ Ra termination of an electronically marked cable, so the source sees a cable instead of a sink and leaves VBUS off.
- [ ] **2.2** Rd tolerance is ±10 percent whenever the charger or firmware reads the advertised Type-C current, with thresholds checked against both current-source and resistor pull-ups.
  Into a ±10 percent Rd the specification bands are 0.277 to 0.612 V (Default), 0.746 to 1.164 V (1.5 A), and 1.369 to 2.042 V (3.0 A); into ±20 percent, a 1.5 A advertisement can land in the threshold band above its window, where a sink may read it as 3.0 A.
- [ ] **2.3** A sink drawing more than Default USB Power keeps monitoring CC and adjusts its current within 60 ms if the advertisement drops.
  A multi-port adapter can lower a port advertisement when a second device plugs in; under an active PD contract the contract governs instead.
- [ ] **2.4** On a Type-C to Standard-A cable, which advertises Default USB Power through a 56 kΩ pull-up, the sink still runs Battery Charging 1.2 detection on D+ and D− and holds unconfigured current until one confirms more.

## 3. Inrush, VBUS protection, and back-feeding

- [ ] **3.1** No more than 10 µF sits directly on VBUS at the connector at attach, with larger bulk capacitance isolated behind soft-start or current-limiting circuitry.
  USB 2.0 and USB 3.2 cap attach capacitance at 10 µF (330 mV target hub droop in USB 2.0); PD allows up to 100 µF after a contract, and more only behind current limiting.
- [ ] **3.2** Input voltage ratings or a clamp cover hot-plug ringing from cable inductance into low-ESR ceramic input capacitors at the highest voltage the port can be offered.
  Hot-plug spikes into ceramic capacitors can reach roughly twice the applied VBUS voltage.
- [ ] **3.3** The VBUS TVS diode standoff voltage sits above the highest normal VBUS, tolerance included, and its clamping voltage stays below the absolute maximum rating of every downstream part.
  A TVS picked for a 5 V rail starts conducting when a PD contract raises VBUS to 9 V or higher.
- [ ] **3.4** Parts that cannot withstand the highest offered voltage sit behind an overvoltage-protection switch rated above what the connector can deliver and set to trip above the highest requested contract.
  USB PD states that a standard-range sink should tolerate 24 V on VBUS without damage even if it only asks for 5 V; EPR sinks need correspondingly higher ratings.
- [ ] **3.5** CC1 and CC2 tolerate a short to the neighboring VBUS pins, in the controller pin rating or through a port-protection IC.
  Whatever sits on CC still leaves Rd present when the board is unpowered, or a dead battery never gets VBUS.
- [ ] **3.6** Unplugged and running on battery or another supply, VBUS at the receptacle reads near zero: no battery switch, boost converter, barrel jack, solar input, or I/O pin can back-feed it.
  A Type-C source expects VBUS near zero before turning on, so leakage onto VBUS can prevent attachment.

## 4. USB Power Delivery and hard reset (when used)

- [ ] **4.1** The PD approach is settled (standalone sink IC or firmware-driven port controller), and startup current at Type-C power before firmware boots fits the budget.
- [ ] **4.2** Every voltage the sink can request (up to 5.5 V at the 5 V level, and ±5 percent above it) stays within the rating of every downstream part, and requests above 3 A rely on a 5 A electronically marked cable.
  Extended Power Range (28, 36, or 48 V) also requires an EPR-capable cable and a port rated above 100, 140, or 180 W for 28, 36, and 48 V respectively.
- [ ] **4.3** During voltage transitions the sink stays at or under 500 mA, load steps stay within 150 mA/µs, and post-negotiation VBUS capacitance stays at or below 100 µF unless current-limited.
- [ ] **4.4** The input current limit tracks the accepted PD contract with the top of its tolerance band under the limit, rather than staying at a fixed setting from another adapter.
  USB PD sets no standard over-current trip threshold, so drawing over the contract can trigger a hard reset depending on the adapter.
- [ ] **4.5** The product survives a PD hard reset, riding through on its battery or resetting cleanly when VBUS is lost for up to about 2 s, from the reset until 5 V returns (about 2.4 s in EPR).
  Holding up 0.5 W for 1.0 s from 9 V down to a 3.5 V regulator takes about 14.5 mF, so dead-battery and batteryless designs normally reset instead.
- [ ] **4.6** While VBUS is at or below 0.8 V during a hard reset (for 0.66 to 1.0 s in standard range), the sink draws at most 1 mA.
- [ ] **4.7** After a hard reset or boot, the PD stack starts on Type-C current, answers protocol messages within tReceiverResponse (15 ms), well inside the source response timer (27 ms minimum), and renegotiates without entering a reset loop.
- [ ] **4.8** Where PPS is used, firmware sends periodic keep-alive requests, falls back safely if an adapter lacks PPS or hard-resets, and does not require the deprecated 3.3 V minimum.
  A PPS source treats silence as a fault and hard-resets VBUS if firmware stalls mid-charge.

## 5. Battery charging, dead-battery startup, and power path

- [ ] **5.1** The charger's hardware default input limit is 100 mA, not pin-strapped to 500 mA, until enumeration, BC 1.2, CC detection, or PD confirms more.
  A charger strapped to 500 mA draws five unit loads from a port that agreed to one and can still survive casual bench tests.
- [ ] **5.2** On USB bus suspend, input current drops to 2.5 mA or less (including bus pull-up and pull-down current) unless the source exempts the sink.
  Type-C 1.5 A and 3.0 A advertisements and BC 1.2 charging ports allow charging through suspend; under PD, the USB Suspend Supported flag in the source capabilities says whether the sink must follow suspend.
- [ ] **5.3** With a dead battery, Rd is present on both CC pins while unpowered (discrete resistors or a dead-battery clamp), and switching to firmware-controlled Rd leaves no gap long enough to trigger a detach.
  A dead-battery clamp blocks PD messages and cannot read CC current levels, so the product must assume Default USB Power until it switches to resistors.
- [ ] **5.4** Boot, precharge, and charger startup fit inside what a dead battery gets from the weakest port the product will plug into.
- [ ] **5.5** With a blank or stalled processor, the charger hardware defaults for input limit, charge current, charge voltage, and safety timer stay safe for both the cell and the port.
- [ ] **5.6** A product that runs while charging uses a power path so system load does not confuse charge termination, and total input current stays under the port limit at the top of the input-limit tolerance.
- [ ] **5.7** On a linear charger, worst-case dissipation (Vin − Vbat) × I stays inside the package thermal limit at the highest voltage the port can supply.
  Charging a two-cell pack at 6.0 V and 1 A from fixed 9 V dissipates 3 W in a linear charger.

## 6. Connector, data lines, layout, and ESD

- [ ] **6.1** Every VBUS and GND pin on the receptacle is tied in copper, shell anchor pins are through-hole or reinforced for cable torque, unused SBU pins float (or tolerate VBUS if used), and the footprint matches the exact part.
- [ ] **6.2** On 16-pin or 24-pin receptacles using USB 2.0 data or BC 1.2, A6 is tied to B6 (D+) and A7 is tied to B7 (D−) close to the receptacle so both plug orientations work.
- [ ] **6.3** If a 6-pin power-only receptacle is used, giving up D+ and D− is intentional: the board cannot enumerate or run Battery Charging 1.2 detection.
  On a charging-only board that does include D+ and D− pins, leaving them open disables BC 1.2 detection and holds a flat product to unconfigured current.
- [ ] **6.4** Where D+ and D− go to both a charger BC 1.2 detector and an MCU USB peripheral, the MCU pull-up is isolated until detection finishes and its pins tolerate the detection voltages.
- [ ] **6.5** Copper for VBUS and its ground return is sized for the highest input current within the voltage-drop and temperature-rise budget.
  The PCB trace width calculator gives the resistance and drop of the board share.
- [ ] **6.6** ESD protection sits right at the receptacle on VBUS, CC, and data pins with a short return to ground and capacitance low enough for the USB speed used.
- [ ] **6.7** At 20 V and EPR voltages, soldermask dams, flux cleanup, and routing around the 0.5 mm receptacle pitch guard against VBUS-to-CC shorts from bridges, residue, or moisture.

## 7. Bench verification

- [ ] **7.1** Attach to a computer port with the processor held in reset: steady draw stays at or under 100 mA (150 mA on USB 3.x), and VBUS capacitance at the connector is 10 µF or less.
- [ ] **7.2** An electronically marked C-to-C cable is tested in both plug orientations, and the input limit tracks each source type and mid-charge advertisement drops.
- [ ] **7.3** With the host asleep on a standard computer port at Default USB Power, steady current drops to 2.5 mA or less.
- [ ] **7.4** With a 4.75 V supply through the longest shipped cable, measured charge current matches the target setting without early input-voltage throttling.
- [ ] **7.5** A PD hard reset with a dead battery reboots, renegotiates, and resumes charging without looping; with PPS, halting firmware mid-charge is tested for clean recovery.
- [ ] **7.6** Unplugged and running on battery (and any secondary supply), VBUS at the receptacle measures near zero.
- [ ] **7.7** Dead-battery startup and any clamp-to-Rd handoff are tested across a computer port, a Battery Charging 1.2 port, a Type-C 3.0 A adapter, and a USB PD charger.
  Power-cycle the processor while attached to confirm the source does not drop VBUS during the CC handoff.

## 8. EU common charger and compliance notes (when applicable)

- [ ] **8.1** EU common charger scope (Directive (EU) 2022/2380) is checked: it covers wired-rechargeable radio equipment in a closed category list, in force since 28 December 2024 (laptops since 28 April 2026).
- [ ] **8.2** In-scope products include a USB Type-C receptacle complying with EN IEC 62680-1-3, accessible and operational at all times, and charge with compliant cables.
- [ ] **8.3** In-scope products charging above 5 V, above 3 A, or above 15 W incorporate USB Power Delivery (EN IEC 62680-1-2), and any proprietary fast-charge scheme leaves full PD functionality intact with any charger.
  Any one of the three thresholds triggers PD: a 9 V, 1 A (9 W) device requires PD.
- [ ] **8.4** Where an in-scope product is sold with a charger, an unbundled version without a charger is also offered, packaging carries the required pictogram, and product documentation states the required charger power.

## Related reading

- [How much current can a device draw from USB and USB-C?](https://westlakesys.com/articles/usb-c-charging-current/)
- [Charging while the device is on: system load and the power path](https://westlakesys.com/articles/charging-under-load/)
- [Charging from solar, a vehicle, wireless or PoE, and from more than one source](https://westlakesys.com/articles/charging-from-multiple-sources/)
- [Voltage divider calculator](https://westlakesys.com/tools/voltage-divider/)
- [PCB trace width calculator](https://westlakesys.com/tools/trace-width/)
- [Schematic and layout review checklist](https://westlakesys.com/tools/checklists/design-review/)
- [AI-designed PCB review checklist](https://westlakesys.com/tools/checklists/ai-designed-pcb/)
- Next step: [First board bring-up checklist](board-bring-up.md)

---

From [Westlake Systems](https://westlakesys.com/). Licensed under [CC BY 4.0](../LICENSE): reuse and adapt freely, with credit and a link to the original page.
