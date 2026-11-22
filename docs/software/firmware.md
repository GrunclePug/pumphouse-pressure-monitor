# Firmware

The program on the pump house ESP32: it reads the sensors and reports to Home Assistant.

## Settled

- **Board:** Olimex ESP32-POE-ISO, on wired Ethernet for data only, powered from 5 V.
- **Inputs:** pins, ADC channels and sensor ranges come from [the hardware wiring doc](../hardware/wiring.md#what-the-firmware-depends-on). Don't copy them here.

## Open questions

The initial plan's answers are a starting point, not decisions. Its starting config is [`initial-plan/pumphouse.yaml`](../initial-plan/pumphouse.yaml).

- **Framework:** ESPHome or a custom sketch. The plan uses ESPHome; it's the likely choice.
- **Where it's built:** from this repository with a pinned toolchain, or in Home Assistant's ESPHome add-on.
- **What it reports:** the plan reports the three pressures, the filter pressure drop (sensor 1 minus sensor 2), the pump house temperature, and a fault flag per sensor.
- **Sampling and reporting:** the plan reads each sensor every 500 ms and sends a 4-sample average every 2 s.
- **Converting to psi:** the plan maps 0.60 V → 0 psi and 3.00 V → 100 psi, with a two-point calibration per sensor against the dial gauges.
- **Sensor faults:** the plan flags a reading below −5 psi (a broken wire reads about −25 psi).
- **Pump cycles:** whether to work out well pump run time and cycles from the well pressure.
