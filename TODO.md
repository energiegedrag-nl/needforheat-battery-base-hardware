# TODO – needforheat-battery-base-hardware

Open work for this repository. Status on 17 November 2026: the design is complete (schematic, routed PCB,
fabrication files, enclosure; DRC and fit checks clean), with the fixes from the independent review of 17 November
2026 (boost layout, pads and rule areas under the contacts' feet, fuse F1, PCA9536 power-up, latch resistors,
enclosure play) on branch `feature/review-fixes`; not built yet. How the
design is generated and checked: [README § Developing](README.md#developing).

## Soon

- [ ] Decide whether the vendor's 3D model of the MY-AAA-01 (`pcb/bbase.3dshapes/MYOUNG_MY-AAA-01.step`, from
  LCSC/EasyEDA, no licence stated) may stay in the repository, or is fetched locally by
  `tools/import_leaf_model.py`.
- [ ] Verify on the first board and with samples: see [docs/design.md § 7](docs/design.md#7-open-points-to-verify)
  (SW overshoot, a module with cells but not on a CoreInk, the MY-AAA-01 pin spacing, spring travel and solder
  joints, the off-state current, the charge current) and
  [enclosure/README.md](enclosure/README.md#assumptions-to-verify).
- [ ] Order with the P1-BASE v3 prototype (JLCPCB, around 8 December 2026). Re-quoted on 17 November 2026 with the
  review fixes: 5 boards, PCBA on both sides, LF-HASL (€ 139.93; F1 is now the Brightking SMD0805B050TF, C269104,
  because the JK-SMD0805-050 was out of stock), and one printed set (tray, lid, cradle; $ 4.57) plus the spare lid
  `battery-base-lid-loose` ($ 1.46). **Order W2026111819155859, paid on 20 November 2026, in production**
  (PCB + PCBA Y7 x5 with the assembly remark from [README § Printed Circuit Board](README.md#printed-circuit-board),
  prints: tray 5, cradle 5, lid 3, lid-loose 2, and the P1-BASE tray 5, lid 3, lid-snap050 2). Paid $ 247.88:
  goods $ 194.02, FedEx DDP $ 28.64, customs duties & taxes $ 53.99, PayPal fee $ 1.23, Black Friday PCBA coupon
  −$ 30.00 (one coupon per order). The assembly remark added no surcharge.
  JLC3DP's thin-wall review: the BatteryBASE parts (lid tongues 0.5-0.7 mm, cradle 0.8 mm, thin left wall) are
  accepted as intended. Two design errors in the P1-BASE parts were fixed in the P1-BASE repo and the files replaced:
  the tray's 0.15 mm ledge above the snap grooves (3103f82), and the lids' corner pillars, which ended 0.5 mm below
  the Technic groove with the feet on a 0.18 mm ring (96f0db8: blind bore with a 1.0 mm floor). The crush ribs on
  the posts (0.45 mm) are accepted. Check the DFM result for the 1.5 mm contact pins in the 1.6 mm board.
- [ ] Next print order: only the lid `battery-base-lid-loose` (with the new pry recess at its bottom end), tray and
  cradle; `battery-base-lid` is dropped (the loose lid worked best in W2026111819155859). Check on that print that a
  fingernail or a small flat screwdriver opens the lid with the recess.
- [ ] → LEGO posts without crush ribs in the next print (tray): the module comes off the CoreInk too stiffly — see
  [needforheat-p1-base-hardware](https://github.com/energiegedrag-nl/needforheat-p1-base-hardware/blob/main/TODO.md#posts).
  Same change in this repository's `enclosure/kuip.py` (`lego_post`); check that the module stays on with three cells in.
- [ ] After the print: check the leaf contacts with real cells (contact force, the leaf's top clear of the cradle's
  rib), the cradle bars (each cell must lie flat in its lane), the thin left wall, the sliding fit and click. If
  cells rattle under the lid: a strip of felt or soft foam (1–1.5 mm) on the lid's underside between the cradle's end
  ribs; no ribs under the lid (they would hit the cradle's top rib and the top wall when the lid slides out).
- [ ] Update the design brief (`docs/design-brief.md`, PR #1) to the design as built: plain 2x8 header pins down,
  electronics facing the CoreInk, firmware-started charging, I²C addresses 0x48 / 0x41, MY-AAA-01 leaf contacts.

## Later

- [ ] <a id="emptycells"></a>**Keep an empty set blocked until other cells are put in.** The hardware must not start a
  charge from cells that are already found empty.
  - *Why:* U3 sets the latch when the LiPo drops below 3.5 V, even briefly, and only releases at 3.7 V. U4 stops the
    charge at 2.8 V, but the cells recover at rest, so the next start can follow: an empty set cannot lift the LiPo to
    3.7 V. This drains NiMH cells deeper each time (a risk of reversing the weakest cell) and makes alkaline cells
    more likely to leak.
  - *Seen* on 23 December 2026 (living room module v2.0.0-rc.33, empty 3 × LADDA the firmware had marked empty): at
    3.608 V at rest a 60 mA charge ran that the firmware had not started; the cells went from 3.53 to 3.31 V and it was
    cut within 10 minutes. Probably a current peak of the CoreInk pulled the LiPo below 3.5 V for a moment; the dip
    itself was not measured.
  - *What it costs now:* from v2.0.0-rc.34 the firmware switches the module off at 3.65 V instead of 3.60 V when there
    are cells in the BatteryBASE, about 15 h of 16 days. Blocking in the firmware alone is no solution: INHIBIT ends
    when the CoreInk switches off, while U3 still asks for a charge.
  - *Options, to be simulated and compared:* (a) leave U3 out: the firmware starts every charge, and U3 is only the
    safety net for a CoreInk without BatteryBASE support. The simplest, perhaps also as a rework of the first boards; it
    also ends the topping up of a BatteryBASE that is not on a CoreInk ([design.md § 7](docs/design.md#7-open-points-to-verify)).
    Check that the latch input stays off without U3, and accept that a nearly empty LiPo is then not rescued. (b) Let
    U4's cut set a lock-out that only ends when the cells are taken out, or by a FORCE from the firmware. (c) Filter
    U3's supply, so short dips do not count; this does not help once the LiPo really stays below 3.5 V.
  - *Done when:* with an empty set and the LiPo going down to 3.4 V no charge starts, new cells work without extra
    steps, and the off-state current stays below 1 µA. Then the firmware can go back to 3.60 V
    (→ [generic firmware #lowbattery](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#lowbattery)).
- [x] Firmware support in needforheat-generic-firmware: detection, FORCE below 3.95 V, INHIBIT on USB, cell voltage,
  charge current and charges in the data (living room module v2.0.0-rc.13 and later, field test from 4 December 2026);
  the cells' remaining charge in the hours left and on the screen in
  [generic firmware #89](https://github.com/energiegedrag-nl/needforheat-generic-firmware/pull/89). Still open there:
  INHIBIT while a P1-BASE charges ([TODO #batterybase](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#batterybase)).

## Ideas: contributions welcome

Improvements for a next board or enclosure revision. The maintainers have no new revision planned; this is open
hardware, so if you want to take one up, open an issue or a pull request. Each idea says why, so it can be weighed.
Compared with what M5Stack offers (December 2026: the Base AAA for the Core, LiPo bases for Atom and Core, none for
the CoreInk), the BatteryBASE's own strengths are the firmware-controlled charging of the CoreInk's LiPo, the
sub-µA off state and the measurements in the data; these ideas build on that.

- [ ] <a id="idea-pins"></a>**Charger state and USB on the free PCA9536 pins.** U6's IO2 (pin 3) and IO3 (pin 5) are
  not connected; the firmware would read them over I²C. Now "charging" is a current above 3 mA, and USB is inferred
  from the LiPo voltage, which cannot tell USB while the BatteryBASE (or a P1-BASE) charges.
  - *Charging:* the TP4056's **~CHRG** (U2 pin 7, now open, on this board only) to IO2: low = charging. Leave
    **~STDBY** alone: it resets the latch through R17, and the PCA9536's fixed 100 kΩ pull-up would shift that node
    (the latch simulations would have to be redone). "Done" follows from ~CHRG and the measured current.
  - *USB:* the bus pin **5VIN** (net `EXT_5VI` in the CoreInk; USB reaches it through D8, about 4.7 V; now not
    connected on J1) to IO3. Not a plain divider: the PCA9536's inputs have fixed 100 kΩ pull-ups to 3V3, and U6 is
    unpowered while the CoreInk is off, so 5VIN must not drive the pin directly (back-powering through its input).
    Use a small N-MOSFET or transistor buffer powered from the CoreInk's 3V3 side, like Q11 for the charge current;
    simulate it with the other blocks.
  - *Behind a P1-BASE:* no conflict. The P1-BASE's stacking socket passes all 16 bus pins and does not use 5V_IN, so
    the BatteryBASE sees the same 5VIN; ~CHRG stays on the BatteryBASE; I²C addresses differ (0x41/0x48 against
    0x62/0x70). It even helps: a P1-BASE charging from a DSMR 4/5 meter feeds BAT, not 5VIN, so the firmware can tell
    USB from meter charging. Keeping at most one charger on (INHIBIT while the P1-BASE charges) needs no hardware: the
    firmware switches the P1-BASE's charger itself (G25) (→ [generic firmware #batterybase](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#batterybase)).
- [ ] <a id="idea-cellcurrent"></a>**Current on the cell side.** The ADS1115 measures the charge current into the
  LiPo only. A shunt on the ADS1115's AIN2 / AIN3 (now tied to GND) (or a monitor such as the INA226 on M5Stack's Base Dual 16340) would
  measure what the cells deliver: the real efficiency (designed about 77 %) and the cells' used charge, instead of
  the firmware's estimate from the LiPo side.
- [ ] <a id="idea-transport"></a>**Transport off-switch or pull-tab.** A BatteryBASE with cells but not on a CoreInk
  keeps topping up its capacitors via U3 ([design.md § 7](docs/design.md#7-open-points-to-verify)). M5Stack's Base AAA
  has a power switch; a small slide switch or an insulating pull-tab in the cell path would stop that drain during
  shipping and storage.
- [ ] <a id="idea-capacity"></a>**More capacity.** A variant for three AA cells (about 2.5 times the charge of AAA)
  or four cells, for places where a larger module is acceptable; the boost and the charge current stay the same.
- [ ] <a id="idea-hosts"></a>**Other host boards.** The idea (small cells that top up a board's own LiPo, started
  and stopped by the firmware over I²C) is not CoreInk-specific: a variant for other M5Stack boards (Atom, Core) or
  other ESP32 boards with a LiPo would reuse the circuit; the firmware driver needs only the I²C bus and the LiPo's
  ADC (→ [generic firmware ideas](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#ideas-contributions-welcome)).
- [ ] <a id="idea-usb-charge"></a>**Charging the AAA cells from USB: considered, deliberately not done.** It would let
  participants without a NiMH charger recharge the cells now and then. Technically possible: USB is on the bus
  (5VIN, about 4.7 V, also behind a P1-BASE), and slow charging of three NiMH cells in series (about C/10, 70 mA) with
  a time limit is a known method. Not chosen because:
  - *Alkaline cells cannot be recognised reliably.* A half-used alkaline cell (1.25–1.35 V) looks like a NiMH cell;
    the firmware's recognition from the resting voltage (generic firmware #89) is good enough for an estimate, not
    as a safeguard. AAA cells have no mechanical keying, and a NiMH/alkaline switch or menu setting moves the risk to
    the participant. Charged alkaline cells can gas, leak and burst, in a closed enclosure in someone's living room.
  - *Product-safety responsibility.* Safety standards for electronics (such as IEC 62368-1) expect equipment to
    prevent the charging of non-rechargeable cells that users may put in; that would have to be shown. The
    BatteryBASE would become a charger (heat in a small enclosure, an extra IC, 5VIN connected to the cells), not
    only a source.
  - *Little gain.* Someone with a USB cable can already charge the CoreInk's LiPo; the BatteryBASE is off (INHIBIT)
    while on USB and the cells wait.
  - *Simpler alternatives:* hand out alkaline cells (no charging, and the longest life: about 27 against 20 days with
    NiMH when uploading every 3 hours), two NiMH sets per participant swapped by the researcher, or a certified
    charger with the cells (IKEA STENKOL, about € 10).

  Conditions if someone takes it up anyway: a dedicated NiMH charger IC with time and temperature termination, no
  back-feed into 5VIN, and a hardware solution against charging alkaline cells, not a setting.
