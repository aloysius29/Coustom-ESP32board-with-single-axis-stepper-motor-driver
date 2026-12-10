# Single-Axis Stepper Motor Driver Board

A custom PCB design for controlling a single bipolar stepper motor using an **ESP32-S3-WROOM-1** and **DRV8825** stepper motor driver.

Developed as part of the KSUM Fablab Intern Electronics Design Challenge.

## Project Overview

The project focuses on designing a compact, single-axis stepper motor controller with motor control, homing, and end-stop detection capabilities.

The PCB integrates a surface-mount ESP32-S3 module, a removable DRV8825 driver carrier, power-management circuitry, and limit-switch interfaces.

## Components Used

- ESP32-S3-WROOM-1
- DRV8825 Stepper Motor Driver Module
- Bipolar NEMA 17 Stepper Motor (reference)
- AMS1117-3.3 Voltage Regulator
- Mechanical Limit Switches (HOME and END)
- Fuse and TVS Diode
- Capacitors and Resistors
- USB-C Power Input
- 12V Motor Power Input

## Features

- STEP/DIR-based motor control
- Adjustable motor-current regulation through DRV8825
- HOME and END limit-switch interfaces
- Separate logic and motor power inputs
- Surface-mount microcontroller integration
- Two-layer custom PCB design
- Ground copper zone for improved grounding
- Expansion possibilities using ESP32 wireless connectivity

## GPIO Connections

| Function | ESP32-S3 GPIO |
|---|---|
| STEP | GPIO4 |
| DIR | GPIO5 |
| ENABLE | GPIO6 |
| HOME | GPIO7 |
| END | GPIO8 |
| FAULT | GPIO9 |

## Power Architecture

- **5V USB:** Logic power input.
- **3.3V:** Regulated supply for the ESP32-S3 and logic circuits.
- **12V DC:** External motor supply for the DRV8825.

The 12V motor supply and low-voltage logic supply use separate input paths with a common ground reference.

## PCB Design

The schematic and PCB were designed using **KiCad**.

The layout separates the microcontroller, motor-driver, power-input, and external connector sections. Wider tracks are used for motor-power paths, while a ground copper zone provides a common reference.

## Project Files

- `stepper.kicad_sch` – Circuit schematic
- `stepper.kicad_pcb` – PCB layout
- `stepper.kicad_pro` – KiCad project settings
- `gerber/` – Gerber and drill files

## Project Status

<em>PCB design completed. Physical fabrication, assembly, and motor testing are future steps.</em>

## References

- [ESP32-S3-WROOM-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
- [DRV8825 Datasheet – Texas Instruments](https://www.ti.com/lit/ds/symlink/drv8825.pdf)
- [ESP32-S3 Hardware Design Guidelines](https://documentation.espressif.com/esp-hardware-design-guidelines/en/latest/esp32s3/index.html)

---

**Designed as part of the KSUM Fablab Intern Electronics Design Challenge.**
