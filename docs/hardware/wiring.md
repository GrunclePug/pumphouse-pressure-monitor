# Wiring

![Control box layout, front view](images/box-layout.png)

Power on the top rail, boards on standoffs, field wires on the bottom rail. Every field wire lands on the bottom rail; the two small boards sit on standoffs and connect through the wire duct.

## What the firmware depends on

The software is written against these. When one changes, open an issue so the firmware follows.

| Item | Value |
|------|-------|
| Sensors | 4–20 mA, 0–100 psig, 2-wire loop |
| Loop resistor | 150 Ω, so 4–20 mA reads as 0.60–3.00 V |
| ADC | ADS1115 at I2C address 0x48 |
| ADC inputs | A0 sensor 1 (well), A1 sensor 2 (booster inlet), A2 sensor 3 (house), A3 spare |
| I2C | SDA GPIO13, SCL GPIO16 |
| Temperature | DS18B20, data on GPIO4 with a 4.7 kΩ pull-up to 3.3 V |
| Board power | 5 V from the converter; Ethernet is data only |

Confirm GPIO13, GPIO16 and GPIO4 against Olimex's pin map for the board revision received.

## Current loop

Each sensor is a 2-wire current loop from the 24 V supply, through the sensor, into a 150 Ω resistor to ground. 4–20 mA through 150 Ω gives 0.60–3.00 V, which the ADS1115 reads.

![One sensor's wiring, from the pipe tee to the box](images/sensor-wiring.png)

```
CURRENT LOOP (repeat for each sensor)
  24V (+) ──► Sensor (+)
               Sensor (–) ──► SIG terminal block ──┬──[1 kΩ]──► ADS1115 input
                                                   └──[150 Ω]──► COM block
  24V (–) ──► COM (common with 5V converter and ESP32 GND)
```

- **150 Ω resistors:** legs go straight under the top screws of each sensor's SIG and COM terminal blocks. Fold each leg back or crimp a ferrule so it clamps tight.
- **1 kΩ resistors:** spliced into each thin SIG-to-ADS1115 wire, soldered and covered with heat-shrink. They protect the ADS1115 if a sensor faults high (22–25 mA) and don't change the reading.
- **Shielded cable, shield grounded at the box end only.** Route it away from the SCALA2 and well pump power cords.

## ADS1115

![ADS1115 hookup, STEMMA QT version, top view](images/ads1115-hookup.png)

Adafruit STEMMA QT version. Only the input row gets screw terminals; the plug-in cable handles power and data to the ESP32.

```
Input row, left to right: A+  A3  A2  A1  A0  A–
  two 3-pin 0.1" screw terminals soldered over these six pads
  A+ and A– screws: leave empty
Other row (VIN GND SCL SDA ADDR ALRT): leave empty
STEMMA QT cable, female ends onto the Olimex:
  3.3V, GND, SDA → GPIO13, SCL → GPIO16
Address is 0x48 from the factory, no jumper needed
```

Check fit before soldering: hold the two 3-pin terminals over the input row to confirm they sit side by side and clear the corner mounting hole and plug socket.

## Temperature probe

```
DS18B20
  Red → 3.3V   Black → GND   Yellow (data) → GPIO4
  4.7 kΩ from data to 3.3V
```

## Power

```
120V → L / N / ground terminal blocks → Mean Well HDR-15-24 → 24V
24V  → 5V converter → Olimex 5V pin
Olimex Ethernet → switch port (data only, PoE off on that port)
```

## Mounting

Both small boards sit on M2.5 nylon standoffs screwed to the back plate. Everything else clips onto the DIN rails. Wire duct between rows keeps the thin wires protected from pump vibration.
