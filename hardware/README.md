# Room Intelligence hardware

## rev C: modules on a small black board (December 2026)

![rev C board, top](../images/rev-c/board-top.jpg)

Every part is a module or a through-hole part, so you can solder it all at home with a normal iron. No factory assembly.

| File | What it is |
|---|---|
| [`rev-c/schematic.pdf`](rev-c/schematic.pdf) (+ `.svg`) | Schematic with notes for each module |
| [`rev-c/gerbers/RoomIntelligence_revC_gerbers.zip`](rev-c/gerbers/) | Gerber + drill files, the exact set we sent to PCBWay |
| [`rev-c/kicad/`](rev-c/kicad/) | KiCad 9 project: schematic, board, our own symbols and footprints. The XIAO footprint is named `XIAO_ESP32S3_Headers`; the C3 and S3 share the same header layout |
| [`rev-c/print-1to1.pdf`](rev-c/print-1to1.pdf) | Print at 100 % and lay your modules on it to check the fit |
| [`rev-c/BOM.csv`](rev-c/BOM.csv) | Parts list with shops and prices (prices checked 28 Nov 2026, some are estimates) |
| [`rev-c/case/`](rev-c/case/) | Pebble case: `RI_revC_case_shell.stl` and `RI_revC_case_base.stl` |
| [`rev-c/3d/RoomIntelligence_revC_assembly.glb`](rev-c/3d/) | 3D model of board + case (drag into any glTF viewer) |

### Board

- 34 × 47 mm, 2 layers, 1.6 mm, black solder mask, HASL finish, white silkscreen on every pin and pad. The hummingbird is bare copper.
- **Brain:** Seeed XIAO ESP32-C3 hangs under the board on its headers. Its USB-C is the power input at the back of the case.
- **Air:** any SCD41 module stands on its own pins in the 9 × 7 grid of free holes. Four short wires go from its pins to 3V3, GND, SDA, SCL, so the pin order of your module does not matter.
- **Light:** BH1750 (GY-302) on a 5-pin header, lying over the XIAO, chip under the small window in the lid.
- **Sound:** INMP441 microphone on six wires.
- **Window:** a reed switch on two wires. This is the ground truth for "window open".
- **Status:** a 5 mm LED with a 220 Ω resistor under the dot on the lid.

### Pin map (XIAO ESP32-C3)

| XIAO pin | Goes to |
|---|---|
| D1 | Window reed switch (to GND, internal pull-up) |
| D2 | Status LED |
| D3 | Mic SCK |
| D10 | Mic WS |
| D7 | Mic SD (mic L/R to GND) |
| D4 / D5 | I²C SDA / SCL: SCD41 at 0x62, BH1750 at 0x23 |
| D9 | BOOT button, used for Wi-Fi setup (pin hole in the base) |
| D0, D6, D8, 5V | free, broken out on pads |

If none of your modules has I²C pull-ups, add 10 kΩ from 3V3 to SDA and from 3V3 to SCL.

KiCad checks: ERC 0 errors, DRC 0 violations, 0 unconnected, schematic and board in sync.

### Case "pebble"

46 × 59 × 28 mm. Two M2 × 20 countersunk screws go from below through the base posts and the board into the lid. Air comes in through a hidden ring at the bottom and leaves through three slots at the back. Both parts were drawn for 9600 resin (JLC3DP); the size fits any home printer bed (for example a Bambu Lab P2S).

![take apart](../images/rev-c/take-apart.jpg)

### Ordering the board

Upload the gerbers zip to PCBWay or JLCPCB: 2 layers, 1.6 mm, any colour (ours is black), HASL, no assembly.

## Earlier versions

- **Breadboard prototype (Oct 2026):** Freenove ESP32-WROVER CAM, SCD41, DHT22, KY-038 and a reed switch. Firmware in [`../esp32/room_intelligence_v2/`](../esp32/room_intelligence_v2/), wiring in [`../docs/HACKATHON.md`](../docs/HACKATHON.md#hardware).

## License

Hardware files in this folder are under the [CERN Open Hardware Licence v2, Strongly Reciprocal](LICENSE): you can make, change and sell boards, and if you share a changed design, share its sources under the same licence. The Solder & Sugar hummingbird on the silkscreen is our mark, please take it off boards you sell.
