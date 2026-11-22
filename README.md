# pumphouse-pressure-monitor

Water pressure and freeze monitoring for a well pump house, reporting to Home Assistant.

## Overview

Three 4–20 mA pressure sensors bracket the filters and the booster pump in a well pump house. A wired-Ethernet ESP32 board reads them, along with the pump house temperature, and reports to Home Assistant, which keeps the history and sends phone alerts. The project is in planning: the hardware is chosen, and the software is being designed.

## Features

* **Well pressure**: watches the well pump's 30/50 psi cycle, for short-cycling and a pump that won't shut off.
* **Filter pressure drop**: the difference between the well and the booster inlet shows when the filters need service.
* **House pressure**: what the house actually gets from the booster.
* **Freeze warning**: the pump house temperature, before the pipes or the UV unit freeze.
* **Sensor faults**: a broken wire or failed sensor raises a fault.
* **Wired and isolated**: an Olimex ESP32-POE-ISO on Ethernet, in a DIN-rail enclosure.

## Documentation

* [Overview](docs/overview.md): the water path, the sensors and the booster.
* [Hardware](docs/hardware/): [parts](docs/hardware/parts.md), [plumbing](docs/hardware/plumbing.md) and [wiring](docs/hardware/wiring.md).
* [Software](docs/software/): [firmware](docs/software/firmware.md), [Home Assistant](docs/software/home-assistant.md) and [alerts](docs/software/alerts.md).
* [Initial plan](docs/initial-plan/): the original build plan.

## Contributing

Fork the repository and open a pull request.

## License

MIT. See [LICENSE](LICENSE).

## Author

Chad Humphries | [Website](https://grunclepug.com/) | [GitHub](https://github.com/GrunclePug) | [More projects](https://github.com/GrunclePug?tab=repositories)

Chris Humphries
