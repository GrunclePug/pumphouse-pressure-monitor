# Parts

About $300–$550 in all, depending mostly on which sensors are bought. Prices are approximate as of November 2026; check before ordering.

## Electronics and enclosure

| Qty | Part | Example / part number | Approx. each |
|-----|------|-----------------------|--------------|
| 3 (+1 spare) | Pressure transmitter, 4–20 mA, 0–100 psig, ¼" NPT male, stainless | [AutomationDirect ProSense SPT25-20-0100D](https://cdn.shopify.com/s/files/1/0017/8749/4463/files/prosensespt25transmitters.pdf) (DIN plug connector), or a generic stainless 4–20 mA unit | $25–$110 |
| 1 | 24 VDC DIN-rail supply, 15 W | [Mean Well HDR-15-24](https://www.digikey.com.mx/en/products/detail/mean-well-usa-inc/HDR-15-24/7703794) | $15–$25 |
| 1 | 24 V → 5 V DC converter, DIN-rail or small buck module | Mean Well DDR-15G-5, or any 1 A buck | $10–$20 |
| 1 | ESP32 board with wired Ethernet | [Olimex ESP32-POE-ISO](https://www.digikey.de/en/products/detail/olimex-ltd/ESP32-POE-ISO/10258716) | ~$30 |
| 1 | 16-bit analog-to-digital converter, 4 channel (STEMMA QT version, two rows of 6 pins) | [Adafruit ADS1115, #1085](https://www.adafruit.com/products/1085) | $15 |
| 1 | STEMMA QT / Qwiic cable, JST SH 4-pin to female sockets (ADS1115 to ESP32, no soldering) | search "STEMMA QT JST SH 4-pin cable female sockets" | $3–$5 |
| 1 pack | 3-pin screw terminal, 0.1" pitch (need 2, soldered onto the ADS1115 input row) | Pololu #2492, 3-pack | $3 |
| 1 kit | Nylon standoff kit, mixed M2.5 and M3, about 10 mm, with screws and nuts (4 for the ADS1115, 4 for the ESP32; match screw size to each board's holes) | any assorted M2 / M2.5 / M3 nylon standoff kit | $10–$15 |
| 3 | 150 Ω resistor, 0.1% (1% is fine), ½ W | Digikey / Amazon | $1 |
| 3 | 1 kΩ resistor, ¼ W (one in each SIG wire to the ADS1115) | Digikey / Amazon | $1 |
| 1 | Waterproof temperature probe | DS18B20 stainless probe + 4.7 kΩ resistor | $5–$10 |
| 1 | Weatherproof enclosure, about 12 × 10 in, with removable back plate | NEMA 4X polycarbonate box | $50–$80 |
| 5 | Cable glands (3 sensors, 120 V, network) | sized to each cable | $2 |
| 2 ft | 35 mm DIN rail (two short pieces: power row and terminal row) | AutomationDirect, Phoenix or Wago | $5 |
| 14 | DIN-rail feed-through terminal blocks (L, N, ground block, 3 per sensor, 2 common) + 2 end stops + 1 jumper bar for the common blocks | AutomationDirect, Phoenix or Wago | $1–$2 |
| 3 ft | 1" narrow-slot wire duct with cover | AutomationDirect, Panduit or similar | $15 |
| 1 | 22 AWG stranded hookup wire, heat-shrink, small ferrules | electronics or electrical supplier | $15 |
| ~100 ft | 2-conductor shielded instrument cable, 18–22 AWG | Belden 8760 or equivalent | $40 |

## Plumbing

| Qty | Part | Example / part number | Approx. each |
|-----|------|-----------------------|--------------|
| 2 | 1" PVC Sch 40 tee, slip × slip × ½" FIPT | [NIBCO 402-130](https://nibco.navbeta.traceparts.com/printitem/pvc-schedule-40-fittings/tee-slip-x-slip-x-fipt-pvc-schedule-40-4612/l14650y) or Charlotte equivalent | $3 |
| 3 | ½" MNPT × ¼" FNPT bushing, lead-free brass | hardware store | $4 |
| 3 | ¼" lead-free ball valve, FNPT × MNPT | hardware store | $10 |

## Notes

- The SPT25 runs on 9–36 VDC ([installation sheet](https://cdn.shopify.com/s/files/1/0017/8749/4463/files/spt25_series_installation.pdf)), so the 24 V supply covers it with room for the 3 V dropped across the 150 Ω resistor.
- Don't power the Olimex board from the network switch: its PoE is passive 24/48 V, not the standard kind this board expects. Power it from the 5 V converter and use the Ethernet port for data only.
