# Overview

Three 4–20 mA pressure sensors in the pump house feed one ESP32 board on wired Ethernet. It reports to Home Assistant, which keeps the history and sends phone alerts.

## Water path

Shallow well pump (1¼" suction, 30/50 psi switch) → pressure tank → ionizing self-cleaning filter → 2-stage media filter → UV → Grundfos SCALA2 booster → 1" rigid PVC → HDPE underground → house.

![Water path with the three sensors](images/water-path.png)

## Sensors

| Sensor | Location | Normal reading | What it tells you |
|--------|----------|----------------|-------------------|
| 1: Well | Pressure tank tee | Cycles 30 → 50 psi | Well pump health, short-cycling, a pump that won't shut off |
| 2: Booster inlet | After UV, before the SCALA2 | Sensor 1 minus a few psi | Filter clogging (sensor 1 minus sensor 2), low water to the booster |
| 3: House | After the SCALA2 | Steady at the SCALA2 setting | What the house actually gets |

All three can be the same 0–100 psi part, so one spare covers any spot.

## Booster

Grundfos SCALA2 3-45 AKCCDE (PN 98562862, made late 2020). It adds up to about 64 psi (45 m head), and the housing is rated to 145 psi (1 MPa). The setting is step 4 of 5; the Grundfos GO app shows the exact pressure. It has no wired outputs, only Bluetooth to the app, so sensor 3 is still needed.

## Later add-ons (undecided)

Ideas from the initial plan, none of them decided:

- **Suction vacuum sensor** on the spare input A3: a compound 4–20 mA transducer (−14.7 to +30 psi) on the 1¼" suction line. Rising vacuum over months means a dropping water table, or a clogging foot valve or strainer, before the pump loses prime.
- **Pump run time and cycles:** power monitoring on the well pump and SCALA2 circuits, to catch short-cycling and a well pump that won't shut off.
- **UV lamp check:** current monitoring on the UV unit's power. Lamp current dropping to near zero means the lamp died and the water is no longer disinfected.
- **Floor leak sensor:** any water sensor Home Assistant supports.
- **Checking sensor 3 against the SCALA2:** compare the Grundfos GO app's pressure with the house pressure reading.

## Documentation

- [`hardware/`](hardware/): [parts](hardware/parts.md), [plumbing](hardware/plumbing.md) and [wiring](hardware/wiring.md).
- [`software/`](software/): [firmware](software/firmware.md), [Home Assistant](software/home-assistant.md) and [alerts](software/alerts.md).
- [`initial-plan/`](initial-plan/): the original build plan, kept as it was written.
