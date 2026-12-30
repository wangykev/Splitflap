# Split-Flap Wall BOM (Bill of Materials)

A 3 × 16 (48-module) split-flap wall: Adam G Makes modules on Kevin's ATtiny1616 driver board, an
ESP32-S3 RS-485 gateway, a 12 V SK6812 RGBW LED perimeter strip, and a Raspberry Pi running Home Assistant
with a "Hey Venus" voice satellite. See `../gateway/CLAUDE.md` for the full project plan.

**Prices checked 2026-10-19 (JLCPCB driver + bus board quote 2026-10-27, not yet ordered; power supply 2026-10-27; LED strip 2026-12-17), in USD, before sales tax and shipping unless a row says otherwise.**
The *Price* column marks where each number came from:
- **LIVE**: read from the product page.
- **SNIP**: taken from a search-result snippet, because the store blocked page loads.
- **EST**: an estimate.

Pack prices are rounded up to whole packs.

## Cost summary

| Section | Cost |
|---|---|
| [1. Driver PCBs V5, assembled by JLCPCB (50 boards)](#1-driver-pcb-jlcpcb-assembled) | in the JLCPCB order |
| [2. Bus boards (15 bare PCBs)](#2-bus-board) | in the JLCPCB order |
| Power board (5 boards, SMD parts assembled; see [§6](#6-power)) | in the JLCPCB order |
| ↳ **JLCPCB checkout for all three (quote 2026-10-28, final checkout incl. shipping and tariffs)** | **$369.57** |
| [3. Module hardware (48 modules)](#3-module-hardware-48-modules) | $237.66 |
| [4. Programming (UPDI flasher)](#4-programming-updi-flasher) | incl. above |
| [5. Gateway & RS-485 bus](#5-gateway--rs-485-bus) | $18.99 |
| [6. Power](#6-power) | $67.07 |
| [7. LED perimeter strip](#7-led-perimeter-strip) | $52.98 |
| [9. Case (plywood back, laser-cut acrylic)](#9-case) | ≈ $99.09 |
| **Wall total (Kevin's hardware side)** | **≈ $845.36** |
| [8. Raspberry Pi + voice satellite (software side)](#8-raspberry-pi--voice-satellite) | $253.45 |
| **Grand total** | **≈ $1,099** |

Realistic all-in budget: **≈ $1,115–1,140**, about $165–190 over the $950 the proposal asks for.
- The total above already includes shipping and tariffs for JLCPCB (the full checkout quote) and Elecrow.
- Add roughly $45–70 for shipping from the other stores: Vetco, Adafruit, Seeed, Jameco, DigiKey, Waveshare and Laser by the Creek. Amazon is usually free over $35 or with Prime; Home Depot is store pickup.

Owned parts are listed with **Already have** and count as $0.

Optional add-ons, not in the total:
- Ferrule crimp kit: +$39.95
- Pi 5 8GB instead of 4GB: +$70
- J5 header populated: +$14

3D-printed parts are not priced; see [section 10](#10-3d-printed-parts-not-priced).

---

## 1. Driver PCB (JLCPCB assembled)

Source: `PCBs/Driverv5/SplitFlapDriverV5.kicad_pcb.kicad_pcb` (driver board **V5**). The board is 30 × 60 mm, 2-layer, 1.6 mm.

The order is 50 boards (48 needed plus 2 spares) using JLCPCB **Economic PCBA**, top side only.
JLCPCB solders the two through-hole connectors (J3, J4) too. Parts marked DNP are left off the
BOM and CPL and are fitted by hand.

| Ref | Part | LCSC | JLC lib | Qty/board | Order qty |
|---|---|---|---|---|---|
| U1 | ATtiny1616-MNR (VQFN-20, 3 × 3 mm) | [C507118](https://www.lcsc.com/product-detail/C507118.html) | Extended | 1 | 50 |
| U2 | TI ULN2003ADR (SOIC-16, 3.9 mm narrow body) | [C7512](https://www.lcsc.com/product-detail/C7512.html) | Basic | 1 | 50 |
| U3 | TI THVD1400DR RS-485, 3–5.5 V, 500 kbps (SOIC-8, 3.9 mm narrow body) | [C3235232](https://www.lcsc.com/product-detail/C3235232.html) | Extended | 1 | 50 |
| U5 | MaxLinear SPX3819M5-L-3-3/TR, 3.3 V LDO (SOT-23-5) | [C9055](https://www.lcsc.com/product-detail/C9055.html) | Extended | 1 | 50 |
| U6 | MaxLinear SPX3819M5-L-5-0/TR, 5 V LDO (SOT-23-5) | [C13417](https://www.lcsc.com/product-detail/C13417.html) | Extended | 1 | 50 |
| F1 | Ruilon SMD1812P075TF/24 resettable fuse: 750 mA hold, 1.5 A trip, 24 V (1812) | [C12557](https://www.lcsc.com/product-detail/C12557.html) | Extended | 1 | 50 |
| D3 | MDD SS34 Schottky, 40 V 3 A (SMA), reverse-polarity protection | [C8678](https://www.lcsc.com/product-detail/C8678.html) | Basic | 1 | 50 |
| C1 | KNSCHA 100 µF 25 V electrolytic (6.3 × 5.4 mm) | [C4747964](https://www.lcsc.com/product-detail/C4747964.html) | Extended | 1 | 50 |
| C2, C3, C6, C8 | Samsung 470 nF 25 V X7R 0603 | [C1623](https://www.lcsc.com/product-detail/C1623.html) | Basic | 4 | 200 |
| C4 | Samsung 10 µF 25 V X5R 0805 (12 V rail) | [C15850](https://www.lcsc.com/product-detail/C15850.html) | Basic | 1 | 50 |
| C5, C9 | Samsung 10 µF 10 V X5R 0603 (3.3 V / 5 V rails) | [C19702](https://www.lcsc.com/product-detail/C19702.html) | Basic | 2 | 100 |
| C7, C10, C11 | Yageo 100 nF 50 V X7R 0603 | [C14663](https://www.lcsc.com/product-detail/C14663.html) | Basic | 3 | 150 |
| R2 | 470 Ω 0603 (status LED) | [C23179](https://www.lcsc.com/product-detail/C23179.html) | Basic | 1 | 50 |
| R3, R4 | 10 kΩ 0603 (R3: DE/RE pull-down; R4: RXD pull-up) | [C25804](https://www.lcsc.com/product-detail/C25804.html) | Basic | 2 | 100 |
| D1 | Red LED 0603 (KENTO KT-0603R) | [C2286](https://www.lcsc.com/product-detail/C2286.html) | Basic | 1 | 50 |
| J3 | JST-XH B5B-XH-A, 5-pin (stepper) | [C157991](https://www.lcsc.com/product-detail/C157991.html) | Extended | 1 | 50 |
| J4 | JST-PH B3B-PH-K-S, 3-pin 2.0 mm (Hall sensor) | [C131339](https://www.lcsc.com/product-detail/C131339.html) | Extended | 1 | 50 |
| J1 | 1×3 2.54 mm UPDI header, **DNP**: program through a temporary header or pogo clip | – | – | – | – |
| J5 | 1×5 2.54 mm IO breakout header, **DNP** | – | – | – | – |
| J2, J6, J7, J8 | Pogo-pin pads (+VBUS, GND, A, B), **DNP**. The pins are hand-soldered and counted in §3 | – | – | – | – |

**JLCPCB order (not yet placed).** The checkout quote of 2026-10-28 for the 50 driver boards (with the THVD1400DR), the 15 bus boards
and 5 assembled power boards together is **$369.57**, the final checkout price including shipping and tariffs; nothing is added on top. That is the figure used in the cost summary.
The table below is the older driver-only breakdown (quote 2026-10-25, adjusted by hand for the U3 swap), kept for reference.

| Item | Cost |
|---|---|
| Boards, parts, assembly and Extended-part fees, 50 assembled boards | $136.74 |
| Customs and duties | $71.80 |
| Shipping | $45.00 |
| Other checkout fees (the difference between the line items and the quoted checkout total) | $5.31 |
| **Total (≈ $5.39 per needed board)** | **$258.85** |

Notes:
- **Changes from V4:**
  - RS-485 moved to the ATtiny's hardware USART: TXD on PA1, RXD on PA2, DE/RE on PA4 (XDIR). The firmware must use `Serial.swap(1)`; firmware built for V4 (SoftwareSerial on PA5/PA6/PA7) won't talk on the bus.
  - U2 and U3 now use the narrow 3.9 mm SOIC footprints that match the parts JLCPCB places. V4 had 5.3 mm footprints.
  - U3 changed from the SN65HVD72DR to the TI THVD1400DR (2026-10-28): same SOIC-8 pinout (R, /RE, DE, D, GND, A, B, VCC), failsafe, 1/8 unit load, ±16 V bus fault protection, about a quarter of the price. No layout or firmware change.
  - Added F1 (polyfuse) and D3 (reverse-polarity diode) in the 12 V input, R3 (DE/RE pull-down), R4 (RXD pull-up), and C10/C11 (decoupling).
  - R1 (0 Ω link) removed. R2 changed to 470 Ω; the LED runs at about 3 mA.
  - PC0 is tied to GND as a board ID. With `INPUT_PULLUP` it reads LOW on V5 and HIGH on V4 (floating), so one firmware can pick the right serial pins at boot. Never drive PC0 as an output.
- **8 Extended parts** (U1, U3, U5, U6, F1, C1, J3, J4), each with a JLC loading fee. These are included in the quote.
- **Motors must be the 12 V 28BYJ-48** (coils about 130–200 Ω). A 5 V motor (about 50 Ω) draws about 0.47 A per module on this board, overheats, and breaks the power budget. Measure one coil (red to any other wire) on every batch.
- **Check the stock column** when JLC matches the BOM, especially for the Extended parts.
- In JLC's assembly preview, check pin 1 on U1, U2, U3, U5 and U6, the polarity of C1, D1 and D3, and that J3 and J4 sit on their holes.

## 2. Bus board

Source: `PCBs/bus-board-5-module/` (Gerbers: `FAB/SplitFlapBusBoard-5module-202mm.zip`). This is
Adam G's 5-module bus board rebuilt in KiCad with the A/B labels fixed. It's a 202 × 24 mm bare
2-layer PCB with exposed copper strips for +12 V, B, A and GND on the front, where the module pogo
pins ride. A row of 16 modules is 16 × 40.4 mm = 646.4 mm, so each row uses 3 whole boards (15 modules)
plus a 40.4 mm piece for the 16th. Cut the pieces from the ends of spare boards, because only the ends
have joining holes: each spare gives 2, so the 3 rows use 9 whole boards and 2 cut ones. 11 of the 15
are used. After cutting, file the edge and check with a meter that no strips touch.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| Bare PCB, 202 × 24 mm, 2-layer, 1.6 mm, ordered together with the §1 driver boards | JLCPCB | 15 | $0.753 | $11.30 | LIVE |
| Extra shipping, customs and fees from adding them to the §1 order ($348.75 − $327.23 − $11.30) | – | – | – | $10.22 | LIVE |
| **Subtotal** | | | | **$21.52** | |

Notes:
- **Labels:** Adam's original files print `12V / A / B / GND`. The strip next to 12 V actually meets
  the driver's **B** pin, so this version reads `12V / B / A / GND` (back silkscreen), and the nets
  match the driver board. Wire the gateway's A and B terminals to the strips by these labels.
- **Joining boards:** each end has 4 holes (1.0 mm), 2.54 mm in from the edge, so matching holes on
  two butted boards are 5.08 mm apart. Bridge each strip with a short wire, or a 3-pin 2.54 mm
  header with the middle pin pulled: 4 bridges per joint, 36 in total (3 joints per row). Use **20 AWG** for 12 V and
  GND (the joint nearest the feed carries up to ~4 A); 18 AWG is too thick for the holes.
- Keep solder off the strip faces where the pogo pins slide, and wipe the strips with isopropyl
  alcohol before installing.
- `PCBs/bus-board/` holds a single-piece 606 mm version of the same board, not ordered: it would
  have cost about $41.18 for 5 boards. It only holds 15 modules.

## 3. Module hardware (48 modules)

| Part | Qty/module | Need | Product | Pack | Packs | $/pack | Ext | Price |
|---|---|---|---|---|---|---|---|---|
| M3 hex nut | 12 | 576 | [300 pcs M3 hex nuts, 304 SS](https://www.amazon.com/dp/B0DM1JHK1D) | 300 | 2 | $6.88 | $13.76 | LIVE |
| M3 × 8 mm flat head | 4 | 192 | [KADRICK M3×8 countersunk, 300 pcs](https://www.amazon.com/dp/B0H1CKZ7PS) | 300 | 1 | $9.99 | $9.99 | LIVE |
| M3 × 30 mm flat head | 4 | 192 | [KADRICK M3×30 countersunk, 200 pcs](https://www.amazon.com/dp/B0H1CMJY7Q) | 200 | 1 | $9.99 | $9.99 | LIVE |
| M3 × 40 mm flat head | 4 | 192 | [KADRICK M3×40 countersunk, 170 pcs](https://www.amazon.com/dp/B0H1CTDXTB) | 170 | 1 | $9.99 | $9.99 | LIVE |
| M3 × 40 mm (top-up, 22 short) | – | 22 | [iexcell M3×40, 50 pcs](https://www.amazon.com/dp/B0GRB2DW2T). Confirm it's flat head, or buy a 2nd KADRICK pack (+$4) | 50 | 1 | $5.98 | $5.98 | LIVE |
| A3144 Hall sensor | 1 | 48 | [A3144, 30 pcs](https://www.amazon.com/dp/B0DQ4GV916) | 30 | 2 | $6.88 | $13.76 | LIVE |
| 28BYJ-48 stepper, **12 V** | 1 | 48 (+2 spare) | [Elecrow 28BYJ-48 12 V](https://www.elecrow.com/28byj48-high-quality-stepper-motor-12v-p-784.html). Ships from China; check the cart for real shipping and confirm the 5-pin JST-XH plug | 1 | 50 | $1.00 | $50.00 | LIVE |
| ↳ Elecrow shipping (~2.2 kg) + possible tariff | – | – | – | – | – | – | ≈ $25.00 | EST |
| *Alternative:* 28BYJ-48 12 V + ULN2003, 10 sets | – | – | [Amazon](https://www.amazon.com/dp/B0D4WS7MR6), select the 12 V option | 10 | (5) | $24.00 | ($120.00) | LIVE |
| Pogo pin, 9 mm (2.0 mm head, 5.0 mm tube, 1.0 mm tail) | 4 | 196 (192 + 4 for the gateway; only 4 spare) | [Yibuy 2 mm gold pogo pins, 100 pcs](https://www.amazon.com/dp/B07FPKKK9W). This is the designer's listing | 100 | 2 | $12.99 | $25.98 | LIVE |
| 3 × 1 mm N52 magnet | 1 | 48 | [N52 D3×1 mm, 1000 pcs](https://www.amazon.com/dp/B0F4CD3GC1). Cheaper packs don't state the grade | 1000 | 1 | $21.59 | $21.59 | LIVE |
| Hall sensor cable, 3-pin | 1 | 48 | [JST 3-pin pigtails, 60 pairs](https://www.amazon.com/dp/B0F6T5CJ2T). ⚠ This listing is JST-**XH** 2.54 mm, but J4 is JST-**PH** 2.0 mm. Buy a JST-PH 3-pin pigtail pack instead (similar price) | 60 | 1 | $11.99 | $11.99 | LIVE |
| 35 mm DIN rail, 1 m (cut to ~640 mm per row) | – | 3 | [Slotted steel DIN rail, 1 m](https://www.amazon.com/dp/B019Q9E86W) | 1 | 3 | $7.95 | $23.85 | LIVE |
| **Subtotal** (incl. §4) | | | | | | | **$237.66** | |

## 4. Programming (UPDI flasher)

See `../gateway/SplitFlapUniversalFirmware/FLASHER.md`. Solder the diode across TXD/RXD on one
adapter, with the band at TXD.

| Part | Product | Qty | Price | Status |
|---|---|---|---|---|
| CH340 USB-TTL adapter | [HiLetgo CH340, 5 pcs](https://www.amazon.com/dp/B00LZV1G6K) | 1 pack | $9.79 | LIVE |
| 1N5817 Schottky diode | [BOJACK 1N5817, 125 pcs](https://www.amazon.com/dp/B07Q5H1SLY) | 1 pack | $5.99 | LIVE |
| F-M jumper wires | [40 pcs 20 cm Dupont F-M](https://www.amazon.com/dp/B0BRTHR2RL) ($3.99) | 1 pack | $0 | **Already have** |

These are included in the §3 subtotal.

## 5. Gateway & RS-485 bus

The gateway clips onto the DIN rail in its printed case (`SplitFlapGatewayCase.3mf`) and takes
12 V plus the bus from the conductor rail through 4 pogo pins (counted in §3). It also needs a few
cm of thin wire and superglue.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| Waveshare ESP32-S3-RS485-CAN | [waveshare.com](https://www.waveshare.com/esp32-s3-rs485-can.htm) (also on [Amazon](https://www.amazon.com/dp/B0FNCWZ3D1)) | 1 | $18.99 | $18.99 | LIVE |
| Resistors: 120 Ω (bus termination). The 330 Ω LED data resistor is on the power board (R9) | [SparkFun kit](https://www.sparkfun.com/resistor-kit-1-4w-500-total.html) ($9.95) / [Vetco 120 Ω](https://vetco.net/products/nte-qw112_120_ohm_1-4_watt_resistor) ($0.29) | 1 + 2 | – | $0 | **Already have** |
| Twisted pair for RS-485 A/B between rows, ~2–3 m (self-made) | [Vetco Cat-6](https://vetco.net/products/cat-6_ethernet_cable_10_ft) ($6.49) | 1 | – | $0 | **Already have** |
| **Subtotal** | | | | **$18.99** | |

## 6. Power

**Power board** (`PCBs/power-board/`): 5 boards from JLCPCB with the SMD parts assembled, in the same order as §1 and §2 (its cost is inside the $369.57 checkout). The DIN jack, the 1000 µF capacitor and the wires are hand-soldered.

An **external** 12 V brick: no mains wiring enters the case. The brick plugs into the wall, and its
DC cable plugs into the power board's 4-pin DIN jack, whose barrel pokes 4 mm through a Ø13.5 mm hole in the case side (panel at most 4 mm thick there).

**Load estimate:**
- 48 steppers: about 7.5 A typical, 9.6 A worst case (48 × ~0.2 A), only while flaps are moving. The firmware releases the coils after every move, so they draw nothing at rest.
- Driver logic and gateway: about 1.5 A.
- SK6812 strip: about 5.5 A at full brightness uncapped (two rows of ~2.3 m = 4.6 m × 14.4 W/m ≈ 66 W at 12 V; the whole 5 m roll would be 72 W, 6 A). It runs straight off the switched 12 V, with no fuse.

**LED cap:** the gateway gives the strip whatever the motors leave, to keep the 15 A brick under 12 A (80%):

`LED cap = 10.5 A − 0.2 A × (modules moving)`, limited to the strip's ~6 A maximum

- 0–22 modules moving: no dimming; the strip can run at full brightness.
- All 48 moving: the cap drops to 0.9 A.
- The gateway counts a module as moving from the moment it sends that module a move. It lowers the cap *before* sending, and raises it only after the move's expected time has passed, so the LEDs and motors never briefly overlap.

**Calibrate the cap:** the gateway drives the strip with Adafruit NeoPixel, which has no current limiter, so the gateway estimates the current itself. (FastLED's `setMaxPowerInVoltsAndMilliamps` wouldn't help: its model is for 5 V RGB WS2812B, not 12 V RGBW.) Measure the cut strip's current with each channel (R, G, B, W) alone at 255, and with all four at 255. Then estimate a frame as the sum over pixels of (channel value ÷ 255 × that channel's measured current per pixel), and scale brightness down when it's over the cap. The 14.4 W/m figure is the seller's, so trust the measurement.

**Voltage at the modules:** 12.0 V from the brick, minus about 0.1 V (typical) to 0.4 V (peak) in its DC cable, minus the 0.3 V drop of each driver's D3 Schottky diode. That leaves about **11.25–11.6 V**, which is fine: the ULN2003 already drops about 1 V, and the 5 V regulator needs only about 5.4 V. No boost converter is needed. Don't extend the brick's DC cable; if you need more reach, extend the AC side.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| Mean Well OWA-200U-12: 12 V, 15 A, 180 W brick. Fully potted, IP67, fanless, Class II (no earth). US plug cord attached; 4-pin power DIN output plug (Kycon KPPX-4P or equivalent). 195 × 68 × 39.5 mm | [Jameco 2324383](https://www.jameco.com/z/OWA-200U-12-MEAN-WELL-12V-15A-180W-Moisture-proof-Power-Adaptor-DIN4_2324383.html) / [Bravo Electro](https://www.bravoelectro.com/owa-200u-12.html) ($61.80) | 1 | $59.50 | $59.50 | SNIP |
| Kycon KPJX-4S-S: female 4-pin power DIN jack, right angle, PCB mount, shielded (J1 on the power board, hand-soldered). Mates with the brick's plug. **Before first power-up, check which pins are +V and −V with a multimeter on the brick's plug**; if it is reversed, use the power board's cut links (NT1/NT2) | [DigiKey 9990088](https://www.digikey.com/en/products/detail/kycon-inc/KPJX-4S-S/9990088) | 1 | $1.64 | $1.64 | SNIP |
| Switch Components RF2-1A-DC-2-RL: mini rocker, SPST off-on, 16 A at 12 V DC, red LED dot that lights when on. 3 × 0.187" (4.8 mm) quick-connect tabs. Snap-in, 19.2 × 13.0 mm cutout, panel 0.75–3.0 mm thick. Main switch, wired to the power board's SWITCH pads (J10) with 16 AWG; it carries the whole load (~11 A worst case). The LED's ground tab goes to NT2's GND hole (see note) | [DigiKey](https://www.digikey.com/en/products/detail/switch-components/RF2-1A-DC-2-RL/11492834) (also [TME](https://www.tme.com/us/en-us/details/rf2-1a-dc-2-rl/rocker-switches/switch-components/)) | 1 | $3.43 | $3.43 | LIVE |
| *Alternative:* Switch Components RF1-1A-DC-2-B-2: same 16 A at 12 V DC rocker, no LED, with ON-OFF printed on the rocker. 2 tabs, so no ground wire | [Jameco 2847895](https://www.jameco.com/z/RF1-1A-DC-2-B-2-Switch-Components-Mini-Rocker-2P-SPST-OFF-ON-with-ON-OFF-Print_2847895.html) | (1) | – | – | – |
| 16 AWG wire for the switch loop (~2 ft), ~1 ft of 22–24 AWG for the LED ground, and three 0.187" (4.8 mm) female quick-connects | – | 1 | $2.50 | $2.50 | EST |
| 18 AWG red/black wire for 12 V runs. About 15 ft: power board → 3 bus rows + both strip ends + gateway | [Vetco](https://vetco.net/products/jsc-2440_18_awg_2_conductor_red-black_speaker_wire_-_power_wire_-usa_made) ($1.05/ft) | ~15 ft | – | $0 | **Already have** |
| Heat-shrink tubing | – | – | – | $0 | **Already have** |
| *Optional:* ferrule crimp kit with 1800 ferrules | [Vetco](https://vetco.net/products/vupn1576_ferrule_wire_crimping_tool_kit_with_1800pcs) | (1) | $39.95 | – | LIVE |
| **Subtotal** | | | | **$67.07** | |

Notes:
- **Main switch:** the brick has none, so the rocker on the case switches the 12 V after the jack. Use a switch with a real DC rating: AC-only ratings (like the common KCD1 "20 A" Amazon rockers, really 6 A / 250 V AC) arc and wear out on 12 V DC.
  - **Red LED:** red was picked as the least bright of the four colours (red, amber, green, blue); the eye is least sensitive to it. The datasheet gives no brightness figures, so this is a judgment, not a measured value. The power board's own red ON LED is inside the case.
  - **LED ground:** the power board has no free GND pad, so solder the LED's ground wire into the GND-side hole of the NT2 cut link (pad 2, 1.7 mm). Beep it to J9's GND pad with a meter first: the other NT2 hole is the jack side.
  - **Panel thickness:** the switch takes 0.75–3.0 mm. 1/8" acrylic is nominally 3.18 mm, so measure the side panel; if it is over 3.0 mm, mount the switch in a thin printed plate or thin the area around the cutout.
- **Protection:** the brick shuts down on a short, overload or overheating. The power board adds a 15 V TVS crowbar on the input, a 7 A resettable fuse per row and a 3 A fuse for the gateway, each with a red LED that goes dark when it trips. Each driver also has its own 1.5 A polyfuse (F1).
- **Removed from the earlier internal-supply plan:** Mean Well LRS-350-12 ($33.30), C14 inlet with fuse and switch ($13.89), 4 A fuses ($7.50), IEC C13 cord ($5.95; the brick's cord is attached), and the mains wire. Later replaced by the power board: the KPJX-PM-4S-S panel jack ($2.60) and the WAGO lever connectors.

## 7. LED perimeter strip

SK6812 RGBW, 12 V, 60 LED/m, in **two rows** around the perimeter, chained into one data line. Data
comes from GPIO2 through the power board, which has the level shifter (U1, 74AHCT1G125), its own 5 V
regulator (U2, 78L05) and the 330 Ω series resistor (R9). The strip wires to the power board's LED START
(J8: 12V, DIN, GND) and LED END (J9: 12V, GND) pads, so it is powered from the 12 V supply. **Leave J8's
BIN pad empty:** the SK6812 has no backup data line, and BIN is only tied to DIN on the board, so nothing
needs changing. Details are in `../gateway/CLAUDE.md`, Phase 2.

- **Pixels, not LEDs:** on this 12 V strip one IC drives a group of 3 LEDs, so it has **20 pixels/m**
  (cuttable every 3 LEDs, about 50 mm) even though it has 60 LEDs/m. Two rows of ~2.3 m come to about
  92 pixels, and `LED_COUNT` in the gateway counts pixels. Animations such as the thinking comet move in
  50 mm steps. Behind the 10 mm standoff and the black LED acrylic that should still read as a glow. If it
  doesn't look smooth enough, look for a 12 V RGBW strip sold as "1 IC per LED" (60 pixels/m) instead.
- **Two rows, one chain:** run row 1 from the start corner all the way around and back to it, then carry
  on into row 2 beside it, going the same direction, until it ends at the start corner again. Row 1's DO
  feeds row 2's DI at that corner. On one continuous strip that's just a step over to the second row. If
  the strip won't bend that far, cut at a cut mark and bridge 12V, data and GND with short wires. Since
  both rows run the same way, pixel *i* and pixel *i* + (pixels per row) sit side by side.
- **Power:** all the strip ends land at the start corner. Tie their 12 V together and their GND together
  there, and feed that point from both J8 and J9: two 18 AWG feeds in parallel. Splice the wires off the
  board, since each pad takes only one 18 AWG wire. The point farthest from the feed is then the middle of
  each row, ~1.1 m away. Put the 1000 µF capacitor at that corner.
- **No backup data line:** one dead pixel blacks out every pixel after it, including all of row 2. Keep
  the leftover strip: to fix a dead pixel, cut out its 3-LED segment and splice in a spare.
- **Byte order:** SK6812 RGBW is usually GRBW (`NEO_GRBW + NEO_KHZ800` in Adafruit NeoPixel). Check
  it on the bench by lighting red, green, blue and white one at a time.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| Superlighting SK6812-RGBW-60W10-12V: SK6812 RGBW, 12 V, 60 LED/m (20 pixels/m, 3 LEDs per IC), 10 mm wide, 14.4 W/m, white FPC, one 5 m roll. Choose **Non-Waterproof IP20 - Adhesive Back** (no surcharge; IP67 is +$6) and either RGB + Warm White 3000 K or RGB + Daylight White 6000 K (one buyer says the 6000 K looks closer to neutral) | [Superlighting](https://www.superlightingled.com/sk6812-rgbw-60ledsm-dc12v-10mmwide-digital-intelligent-addressable-led-strip-lights-5m164ft-per-roll-p-2400.html) | 1 | $52.98 | $52.98 | LIVE |
| *Alternative:* BTF-LIGHTING 12 V SK6812 RGBW 60 LED/m, 5 m, IP30. The store blocked page loads, so the price is from a search result: check the pixels per meter and the price before buying | [BTF-LIGHTING](https://www.btf-lighting.com/products/dc12v-sk6812-rgbw-led-strip-individual-addressable) | (1) | $39.99 | (−$12.99) | SNIP |
| 1000 µF capacitor, ≥16 V. One is C1 on the power board (bulk cap after the switch, hand-soldered), one goes across the strip's power input at the strip | [Vetco](https://vetco.net/products/1000uf25vdc_1000uf_25_volt_electrolytic_capacitor) ($2.85 ea) | 2 | – | $0 | **Already have** |
| **Subtotal** | | | | **$52.98** | |

**Replaced by the power board:** the SN74AHCT125N level shifter ×2 ($1.39), the 12 V → 5 V buck converter
(Vetco D93), the perfboard (Adafruit #571) and the separate 330 Ω resistor. The buck and perfboard were
already owned, so only the $1.39 comes off.

**Who pays:** we buy the strip ourselves, not Build18, and it isn't bought yet (see the note under §8).

Strip length: the strip runs around the inside of the case's side panels (§9). The case is about 880 × 280 mm, so one lap is about 2.3 m and the two rows need about 4.6 m. One 5 m roll leaves about 0.4 m for the corners, the step between the rows and spare segments. If the measured lap comes out over ~2.4 m, buy a second roll. The two 10 mm rows sit side by side across the 95 mm depth of the side panels.

**Replaced (2026-12-17):** the WS2815 144/m strip (3 × 1 m BTF-LIGHTING, $56.67). Two rows of SK6812 RGBW 60/m cover a wider band for less power: 120 LEDs per metre of perimeter instead of 144.

## 8. Raspberry Pi + voice satellite

This is Jace's side: Home Assistant, the Assist satellite, the LLM and the Companion app.
The USB-RS485 dongle in the original Adam G BOM is **not needed**, because the gateway replaces it.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| Raspberry Pi 5 4GB ([8GB is $200](https://www.adafruit.com/product/5813)) | [Adafruit #5812](https://www.adafruit.com/product/5812) | 1 | $130.00 | $130.00 | LIVE |
| Official 27 W USB-C PSU | [Adafruit #5814](https://www.adafruit.com/product/5814) | 1 | $14.04 | $14.04 | LIVE |
| Official Pi 5 Active Cooler. The Pi 5 throttles under sustained HA + voice load without one | [Adafruit #5815](https://www.adafruit.com/product/5815) | 1 | $13.50 | $13.50 | LIVE |
| Seeed ReSpeaker XVF3800 USB 4-Mic Array: 360° far-field pickup rated to 5 m, with beamforming, noise suppression and echo cancellation. Has a 3.5 mm out and a 5 W JST speaker amp. Buy the USB version, not the XIAO version | [Seeed](https://www.seeedstudio.com/ReSpeaker-XVF3800-USB-Mic-Array-p-6488.html) | 1 | $60.99 | $60.99 | LIVE |
| Pi 5 case. Leave an opening above the Active Cooler's fan | [Adafruit #5816](https://www.adafruit.com/product/5816) ($12.00) | 1 | – | $0 | **3D-printing own** |
| microSD, 32 GB or more, A1/A2, ideally an endurance card (HA writes constantly) | [PiShop.us SanDisk High Endurance](https://www.pishop.us/product/sandisk-high-endurance-microsdhc-card-32gb-blank/) ($29.95) | 1 | – | $0 | **Already have** |
| Dayton Audio ND65-4: 2.5" aluminum-cone full-range driver, 4 Ω, 15 W RMS, 85 Hz–20 kHz, 83 dB. Bare driver for a custom sealed enclosure (see note). Driven by the ReSpeaker's 5 W JST amp | [Parts Express 290-204](https://www.parts-express.com/Dayton-Audio-ND65-4-2-1-2-Aluminum-Cone-Full-Range-Driver-290-204) | 1 | $23.98 | $23.98 | SNIP |
| *Cheaper alternative:* Peerless by Tymphany TC6FD00-04: 2" paper-cone full-range, 4 Ω, 15 W, 81.6 dB. Less bass than the ND65-4 | [Octopart](https://octopart.com/tc6fd00-04-peerless+by+tymphany-78639440) | (1) | ≈ $9.75 | (−$14.23) | SNIP |
| *Fallback:* speaker, 8 Ω, the one already owned | [Adafruit #3351](https://www.adafruit.com/product/3351) ($3.95) | (1) | – | $0 | **Already have** |
| Speaker gasket tape: foam tape to seal the driver's rim and the enclosure seams | [Amazon B0C2KHHDXV](https://www.amazon.com/dp/B0C2KHHDXV) | 1 | $5.99 | $5.99 | – |
| Ambient light sensor: VEML7700 lux sensor, I2C, STEMMA QT (see note) | [Adafruit #4162](https://www.adafruit.com/product/4162) | 1 | $4.95 | $4.95 | LIVE |
| **Subtotal** | | | | **$253.45** | |

- **Speaker:** a 2.5" full-range driver (Dayton ND65-4), bought new instead of reusing the owned 8 Ω one, so spoken replies sound natural:
  - It goes in a custom sealed enclosure with the ReSpeaker, below the display, firing downwards. Leave a gap of at least 1/2–1" under the driver so the sound can spread out, and seal the box's joints so it doesn't leak air.
  - Wire it to the ReSpeaker's JST speaker port, which has an onboard 5 W amp, so no separate amplifier is needed. At 83 dB per watt, a watt or two is plenty for speech. The owned PAM amp boards are only needed if a speaker is ever driven from a line-level source instead (the ReSpeaker's 3.5 mm jack, or a USB audio dongle on the Pi).
  - The ReSpeaker's 3.5 mm jack can feed a JBL. The Pi 5 has no 3.5 mm jack. Test whether plugging into the jack mutes the JST speaker.
  - Nothing audio-related goes in the display.
  - Because the ReSpeaker plays the audio, its echo cancellation works.

- **Ambient light → LED brightness:** the brighter the room, the brighter the LEDs.
  - **Why this sensor:** a bare photodiode needs an analog input, which the Pi doesn't have. The VEML7700 measures lux itself and talks I2C, so it plugs straight into the Pi with no other parts.
  - **Wiring:** Pi 3V3 (pin 1), SDA (GPIO2, pin 3), SCL (GPIO3, pin 5) and GND (pin 6). Enable I2C on the Pi.
  - **Placement:** mount the sensor at the Pi, below the display, facing into the room. Point it away from the LED strip, or the strip's own light will brighten itself.
  - **Cable:** no STEMMA QT cable is bought; wire the sensor's header pads to the Pi with 4 jumper wires. About 1 m of 4-wire cable still works at the standard 100 kHz I2C speed if the sensor sits further away.
  - **Home Assistant (Jace):** HA has no built-in VEML7700 integration. Read it with a small script or add-on that publishes lux over MQTT, or with a custom integration.
  - **Brightness curve:** an automation turns lux into a brightness level and sends it to the gateway.
    - Eyes see brightness logarithmically, so map log(lux) to brightness. For example, about 10% at 10 lux, rising to 100% at 1,000 lux or more.
    - Average the reading over about 30 s and add a little hysteresis, so passing shadows don't make the LEDs pump.
  - **The power cap still wins:** the gateway uses the lower of the brightness from HA and the motor-budget cap in §6. A bright room never pushes the brick past its limit.

Pi prices are high in 2026 because of the RAM shortage.

**Who pays:** the Pi 5, its power supply, the Active Cooler, the ReSpeaker, the VEML7700, the gasket tape and the LED strip (§7) are bought by us, not Build18 ("Ourselves" on the Build18 parts list). The speaker driver goes through Build18.
- **Still to buy (red rows on the parts list):** the Pi 5, its power supply, the Active Cooler, the gasket tape and the LED strip.
- **Already bought:** the ReSpeaker and the VEML7700.

## 9. Case

The modules (646 × 240 mm) sit in the middle, with a bay about 114 mm wide on each side for the electronics. That makes the case about **880 × 280 × 95 mm** outside. The height is 240 mm of modules, plus about 15 mm above and below for the LED strip and its standoff, plus the two 3 mm panels.

- **Left bay:** no longer holds mains or a power supply, since the 12 V brick sits outside the case. It only needs the power board (157 × 25.5 mm), whose DIN jack pokes through the case side next to the rocker switch, so it can shrink.
- **Right bay (low voltage):** the gateway, on the top rail extended into the bay. Nothing else goes here now that the level shifter is on the power board.

How it goes together:
- **Back:** 3/8" plywood, cut to 880 × 280 mm. It carries the 3 DIN rails, the bay electronics and the wall hangers. 3/8" (instead of 1/4") gives screws about 9 mm of thread and keeps the 880 mm span flat; cut it on a table or circular saw, since most hobby lasers won't cut it cleanly.
- **Front:** 1/8" black acrylic, laser-cut in one piece. It has one window per module (3 rows of 16), sized from the module CAD. It's held on with M3 countersunk screws into printed brackets, so it comes off for service.
- **Sides:** 1/8" black LED acrylic, about 95 mm deep. It looks matte black when the LEDs are off and passes about 29% of their light, in the LEDs' own colour. The two rows of SK6812 strip sit side by side on printed clips about 10 mm inside the panels so the LEDs blend instead of showing as dots. The 4-pin DIN power jack goes through the left end panel.
- **Joints:** printed corner brackets plus M3 screws and nuts left over from §3, which has about 108 spare M3×8 screws and only 24 spare nuts. The brackets need about 24, so buy a few more nuts.
- **Laser bed:** the front and back each need a bed of at least about 900 × 290 mm, and the one-piece top and bottom side strips need about 900 × 100 mm. The 18 × 36" front sheet fits whole on a 36 × 24" bed; on a smaller bed, trim it to about 290 mm tall on a table saw first.

| Item | Link | Qty | Unit | Ext | Price |
|---|---|---|---|---|---|
| 3/8" × 2 × 4 ft sanded plywood (back). Price is an estimate between the 1/4" ($11.22) and 23/32" (≈ $25) panels; check the store | [Home Depot 2 × 4 ft sanded plywood](https://www.homedepot.com/b/Lumber-Composites-Plywood/2-ft-x-4-ft/Sanded/N-5yc1vZbqm7Z1z1abxgZ1z1tly8) | 1 | ≈ $18.00 | ≈ $18.00 | EST |
| 1/8" black cast acrylic, 18 × 36" (front: 880 × 280 in 914 × 457, which leaves room for a border or a taller case). eStreet Plastics #2025, cast, ships in 1–3 business days. The 12 × 36" sheet ($14.55) also fits, with only about 12 mm spare top and bottom | [eStreet Plastics B011251836](https://estreetplastics.com/product/1-8-x-18-x-36-black-plexiglass-acrylic-sheet-cast-2025/) | 1 | $21.14 | $21.14 | LIVE |
| *Alternative:* 24 × 36" of the same sheet, if 18 × 36" is out of stock | [Home Depot 308669314](https://www.homedepot.com/p/Falken-Design-24-in-x-36-in-x-1-8-in-Thick-Acrylic-Black-Opaque-Sheet-Falken-Design-ACRYLIC-BK-1-8-2436/308669314) | (1) | $40.92 | (+$19.78) | SNIP |
| 1/8" black LED cast acrylic, 24 × 36" (sides). Cut into 95 × 914 mm strips: one piece each for the top and bottom (880 mm, no seam), and both 280 mm end panels from a third strip. That leaves about three strips spare for mistakes | [Laser by the Creek](https://laseredbythecreek.com/products/1-8-black-led-cast-acrylic-sheets-matte-gloss-finish) | 1 | $59.95 | $59.95 | LIVE |
| *Alternative:* 2 × 12 × 18" of the same material ($14.95 each), but then the top and bottom are each two strips joined at the centre | same listing | (2) | $14.95 | (−$30.05) | LIVE |
| M3 screws and nuts for the brackets and front panel | spares from §3 | ~24 | – | $0 | **Already have** |
| **Subtotal** | | | | **≈ $99.09** | |

## 10. 3D-printed parts (not priced)

| Part | Qty/module | Qty (48 modules) |
|---|---|---|
| Enclosure Body | 1 | 48 |
| Enclosure Right Cover | 1 | 48 |
| Enclosure Left Cover | 1 | 48 |
| Drum Body | 1 | 48 |
| Drum Cap | 1 | 48 |
| DIN Rail Mount | 1 | 48 |
| Motor Gear | 1 | 48 |
| Center Gear | 1 | 48 |
| Gear Plate | 1 | 48 |
| Wire Retainer | 1 | 48 |
| Flap | 64 | 3072 |
| Gateway case (base + shell, `SplitFlapGatewayCase.3mf`) | – | 1 |
| Case corner brackets (side ↔ back and side ↔ front), front-panel screw brackets, top/bottom strip splices, LED strip clips, wall hangers (to design) | – | ~30 |
