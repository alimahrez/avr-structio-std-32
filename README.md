# STRACTIO STD32

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/Version-v1.0-success)
![Hardware](https://img.shields.io/badge/Hardware-ATmega32-red)

---

# Overview

**STRACTIO STD32** is an AVR development board designed for embedded systems education, rapid prototyping, and laboratory experimentation.

The board integrates an **ATmega32** microcontroller with an onboard **USBasp programmer**, providing a complete development platform for programming, debugging, and testing AVR applications using the C programming language.

Its exposed GPIO headers, removable DIP microcontroller, and accessible power rails make it suitable for educational institutions, electronics enthusiasts, and embedded systems developers.

---

# Target Audience

- Students learning Embedded Systems
- Electronics Engineering Laboratories
- Universities & Technical Institutes
- Makers & Hobbyists
- AVR Firmware Developers
- Embedded Systems Researchers

---

# Key Features

- ATmega32 8-bit AVR Microcontroller
- 40-Pin DIP Socket for easy MCU replacement
- Integrated USBasp Programmer
- USB Type-B Programming Interface
- Compatible with AVRDUDE
- Compatible with eXtreme Burner
- Compatible with AVR-GCC Toolchain
- Accessible GPIO Headers
- Dedicated +5V and GND Headers
- Reset Push Button
- 5V–12V DC Input
- Compact PCB Design
- Designed for Education and Rapid Prototyping

---

# Hardware Specifications

| Parameter | Specification |
|-----------|---------------|
| MCU | ATmega32 |
| Architecture | 8-bit AVR RISC |
| Flash Memory | 32 KB |
| SRAM | 2 KB |
| EEPROM | 1 KB |
| ADC | 8 Channels (10-bit) |
| PWM | 4 Channels |
| UART | 1 |
| SPI | 1 |
| I²C (TWI) | 1 |
| Timers | 2 × 8-bit, 1 × 16-bit |
| Clock Frequency | Up to 16 MHz |
| Programming | USBasp |
| Input Voltage | 5–12 VDC |

---

# Pinout Configuration

## GPIO Header Mapping

| MCU Port | Pins | Function |
|----------|------|----------|
| Port A | PA0–PA7 | ADC / Digital I/O |
| Port B | PB0–PB7 | SPI / Digital I/O |
| Port C | PC0–PC7 | General Purpose I/O |
| Port D | PD0–PD7 | UART / Interrupts / Digital I/O |

---

## Power Headers

| Pin | Description |
|-----|-------------|
| +5V | Regulated Output |
| GND | Ground |

---

# Hardware

<p align="center">
    <img src="images/03_Dim.png" width="272">
    <img src="images/01_structio_std_32.png" width="335">
</p>

---

<p align="center">
    <img src="images/02_ss32.png" width="500">
</p>

---


# Assembly Instructions

## PCB Manufacturing

manufacturing files from PCB CAD software including:

- Gerber Files
- Drill Files

PCB Specifications:

- 2 Layers
- FR4
- 1.6 mm Thickness
- 1 oz Copper
- HASL or ENIG Finish

---

# License

This project is released under the **MIT License**.

See the `LICENSE` file for the complete license text.

---