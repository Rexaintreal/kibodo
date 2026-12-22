# Kibodo

A custom 75% mechanical keyboard designed and documented as part of Hack Club's Keebs YSWS.

Kibodo was an attempt to design and build a custom mechanical keyboard from scratch, covering component selection, circuit design, PCB planning, and hardware integration.

## Overview

The goal was to build a custom mechanical keyboard with a 75% layout, wireless connectivity, a small color display, a rotary encoder, RGB backlighting, and a gasket-mounted case.

The project focused on designing the electronics around an ESP32-S3 microcontroller, selecting compatible components, and developing the initial circuit schematic in KiCad.

## Planned Specifications

| Component | Selection |
|---|---|
| Layout | 75% (approximately 84 keys) |
| Microcontroller | ESP32-S3 DevKit |
| Connectivity | Wi-Fi and USB |
| Switches | Gateron Oil King Linear |
| Switch Mounting | Kailh Hot-swap Sockets |
| Keycaps | Starry Night PBT, Cherry Profile |
| Stabilizers | Glorious GOAT Screw-in |
| Display | 0.96" ST7735 TFT |
| Rotary Encoder | EC11 with Push Switch |
| Battery | 3.7V 2000mAh LiPo |
| Charging Module | CN3065 |
| Mounting | Gasket Mount |
| Backlighting | Planned |

These specifications represent the original design plan. The keyboard was not completed or assembled.

## Design and Development

### Microcontroller

The ESP32-S3 DevKit was selected over the Raspberry Pi Pico because of its integrated wireless capabilities and available GPIO pins.

It was intended to handle the keyboard matrix, display, rotary encoder, and wireless connectivity.

### Switches and Keycaps

The design used Gateron Oil King linear switches with Kailh hot-swap sockets, allowing switches to be replaced without desoldering.

The selected keycap set was Starry Night PBT in Cherry profile, with 135 keys.

### Display and Controls

A 0.96-inch ST7735 TFT display was selected for displaying information such as battery status.

An EC11 rotary encoder with a push switch was planned for volume control and additional input functionality.

### Power

The planned power system consisted of a 3.7V 2000mAh LiPo battery and a CN3065-based charging module.

### Circuit Design

Initial circuit design was started in KiCad.

Work included:

- Battery and charging module connectors
- ESP32-S3 DevKit pin mapping
- Keyboard matrix GPIO allocation
- Rotary encoder connections
- SPI display connections
- Initial power section planning

The planned keyboard matrix consisted of 6 rows and 14 columns.

## Repository Structure

```text
kibodo/
├── Images/
│   └── Component references and design screenshots
├── bom/
│   └── Bill of materials
├── schematics/
│   └── KiCad schematic files
├── JOURNAL.md
├── README.md
└── LICENSE
```

## Development Journal

The development process and design decisions are documented in [JOURNAL.md](JOURNAL.md).

It includes component research, hardware selection, schematic development, GPIO mapping, and progress notes.

## Project Status

**Discontinued**

Kibodo was abandoned due to time constraints and academic commitments. The Hack Club event I was developing it for also ended during my midterm examinations, leaving insufficient time to continue the build.

The project did not reach the PCB fabrication or physical assembly stages.

The repository is retained as documentation of the initial hardware design, component research, and development process.

## Author

**[Saurabh Tiwari](https://github.com/Rexaintreal)**

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
