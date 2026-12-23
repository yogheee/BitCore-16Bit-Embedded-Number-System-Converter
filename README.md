<div align="center">

# BitCore — 16-Bit Embedded Number System Converter

### A Hardware-Based Binary-to-Decimal and Hexadecimal Conversion System

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Embedded_C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Altium](https://img.shields.io/badge/Altium_Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-16_Bit-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

<img src="Photos/pic.png" alt="BitCore Embedded Number System Converter" width="85%">

**Embedded Firmware | Digital Electronics | Custom PCB | Hardware Design**

</div>

---

## Overview

**BitCore** is a 16-bit embedded number system converter designed to convert physical binary inputs into their corresponding decimal and hexadecimal representations in real time.

The system integrates AVR-based embedded firmware, an I2C GPIO expander, LED display drivers, a multiplexed seven-segment display, custom PCB design and a 3D mechanical enclosure.

Unlike conventional software-based number converters, BitCore provides a dedicated hardware interface that demonstrates the practical implementation of digital logic, binary arithmetic, peripheral communication, interrupt-driven programming and embedded power management.

---

## Key Features

- 16-bit physical binary input interface.
- Binary-to-decimal conversion.
- Binary-to-hexadecimal conversion.
- Unsigned numerical range from 0 to 65,535.
- Real-time numerical display updates.
- Six-digit multiplexed seven-segment display.
- Push-button-based output mode selection.
- I2C communication with MCP23017 GPIO expander.
- Timer-based interrupt-driven display refresh.
- Bitwise manipulation and bit-order reversal.
- Automatic low-power sleep mode.
- Custom PCB designed using Altium Designer.
- Mechanical enclosure designed using SolidWorks.

---

## System Architecture

```mermaid
flowchart TD
    A[16-Bit Binary Switch Input] --> B[MCP23017 GPIO Expander]
    B -->|I2C Communication| C[AVR Microcontroller]
    D[Mode Selection Button] --> C
    C --> E[Number Conversion Logic]
    E --> F[Decimal Mode]
    E --> G[Hexadecimal Mode]
    F --> H[Display Buffer]
    G --> H
    H --> I[SCT2024 LED Driver Interface]
    I --> J[Six-Digit Seven-Segment Display]
    C --> K[Low-Power Management]
```

---

## Hardware Components

| Component | Function |
|---|---|
| AVR Microcontroller | Central processing and firmware execution |
| MCP23017 | 16-bit I2C GPIO expansion |
| SCT2024 | Serial LED driver |
| Seven-Segment Display | Numerical output visualization |
| Binary Input Switches | Physical 16-bit binary input |
| Push Button | Decimal and hexadecimal mode selection |
| DC-DC Converter Circuit | Power supply management |
| Custom PCB | Electronic component integration |
| Mechanical Enclosure | Hardware packaging and protection |

---

## Technical Specifications

| Parameter | Specification |
|---|---|
| Input Resolution | 16 Bits |
| Input Format | Binary (Base 2) |
| Output Formats | Decimal (Base 10), Hexadecimal (Base 16) |
| Decimal Range | 0–65,535 |
| Hexadecimal Range | 0x0000–0xFFFF |
| Display | Six-digit seven-segment LED |
| Communication Protocol | I2C |
| Firmware Language | Embedded C++ |
| Display Refresh Architecture | Timer Interrupt |
| Timer Interrupt Period | 2 ms |
| Serial Debugging | 115200 Baud |
| Power Management | AVR Power-Down Sleep Mode |
| PCB Design | Altium Designer |
| Mechanical Design | SolidWorks |

---

## Working Principle

### 1. Binary Input Acquisition

The user enters a 16-bit binary number using physical switches. The MCP23017 GPIO expander captures the switch states and communicates them to the microcontroller through the I2C interface.

### 2. Binary Data Processing

The firmware processes the input using bitwise operations, logical inversion and bit-order reversal to reconstruct the unsigned 16-bit numerical value.

### 3. Number System Conversion

The processed value is converted into decimal or hexadecimal format according to the selected display mode.

### 4. Mode Selection

A hardware push button changes the output mode using an interrupt-driven state machine.

### 5. Display Multiplexing

The converted numerical value is processed using a segment lookup table and displayed through the SCT2024 LED driver interface. Timer interrupts periodically refresh the seven-segment display.

### 6. Power Management

The firmware disables the ADC when it is not required and implements AVR power-down sleep mode after a period of inactivity to reduce unnecessary power consumption.

---

## Conversion Examples

| Binary Input | Decimal Output | Hexadecimal Output |
|---|---:|---:|
| 0000 0000 0000 0000 | 0 | 0x0000 |
| 0000 0000 0000 1010 | 10 | 0x000A |
| 0000 0000 1111 1111 | 255 | 0x00FF |
| 0001 0010 0011 0100 | 4660 | 0x1234 |
| 1000 0000 0000 0000 | 32768 | 0x8000 |
| 1111 1111 1111 1111 | 65535 | 0xFFFF |

Theoretical conversion examples for the supported unsigned 16-bit range. Leading zeros may be omitted on the physical display.

---

## Firmware Architecture

The firmware is organized into dedicated functions for input acquisition, numerical conversion, display control and power management.

| Function | Description |
|---|---|
| `setup()` | Hardware and peripheral initialization |
| `loop()` | Main firmware execution |
| `updateSwitches()` | Binary input acquisition and bit processing |
| `calculateBin()` | Converts the binary input value into decimal display digits |
| `calculateHex()` | Generates hexadecimal display digits |
| `updateStateMachine()` | Manages output mode selection |
| `btnInt()` | Handles button interrupts |
| `updateDisplay()` | Performs timer-driven display refresh |
| `printNumbers()` | Sends segment data to the LED driver |
| `removeLeadingZeros()` | Suppresses unnecessary leading zeros |
| `goToSleep()` | Activates low-power sleep mode |

### Firmware Concepts

- Interrupt Service Routines (ISR)
- Hardware timer configuration
- Finite State Machine (FSM)
- I2C peripheral communication
- Bitwise arithmetic and manipulation
- GPIO interfacing
- Lookup table implementation
- LED display multiplexing
- Microcontroller register configuration
- Embedded power management
- UART serial debugging

---

## PCB Design

The hardware design is available as an Altium Designer PCB project, including circuit schematics and PCB layout files.

The electronic design is divided into the following functional sections:

- Microcontroller circuit
- LED display interface
- DC-DC power converter
- Connectors and mechanical interfaces
- PCB layout and manufacturing output configuration

### Design Resources

- [PCB Design Files](PCB/)
- [Complete Circuit Schematic](PCB/Schematics.PDF)
- [Altium PCB Project](PCB/Calculator.PrjPcb)
- [PCB Layout](PCB/Calculator.PcbDoc)

---

## Mechanical Design

The project includes a mechanical enclosure design for integrating the electronic components into a dedicated hardware device.

SolidWorks part and assembly files are provided, along with a STEP model for compatibility with other CAD software.

- Top and bottom enclosure
- Input switch components
- Button components
- Complete mechanical assembly

[View STEP Model](Calculator.step) | [SolidWorks Assembly](submission.SLDASM)

---

## Technology Stack

| Domain | Technologies |
|---|---|
| Embedded Development | Embedded C++, Arduino |
| Microcontroller Architecture | AVR |
| Communication | I2C, UART |
| Digital Electronics | Binary Logic, Number Systems, GPIO |
| Display Interfacing | Seven-Segment LED, SCT2024 |
| PCB Development | Altium Designer |
| Mechanical CAD | SolidWorks |
| Version Control | Git, GitHub |

---

## Repository Structure

```text
BitCore-16Bit-Embedded-Number-System-Converter/
│
├── Code/
│   └── Code.ino
│
├── PCB/
│   ├── Calculator.PcbDoc
│   ├── Calculator.PrjPcb
│   ├── Calculator.PrjPcbStructure
│   ├── Connectors_and_mechanical.SchDoc
│   ├── DCDC_Converter.SchDoc
│   ├── LEDs.SchDoc
│   ├── uC.SchDoc
│   ├── Job.OutJob
│   └── Schematics.PDF
│
├── Photos/
│   └── pic.png
│
├── Bottom_part.SLDPRT
├── Button_bottom.SLDPRT
├── Button_top.SLDPRT
├── Switch_part.SLDPRT
├── Top_part.sldprt
├── Calculator.step
├── submission.SLDASM
├── LICENSE
└── README.md
```

---

## Getting Started

### Prerequisites

- Arduino IDE
- Compatible AVR microcontroller hardware
- Adafruit MCP23017 library
- TimerOne library
- Wire library
- Altium Designer (for PCB modifications)
- SolidWorks (for mechanical modifications)

> The firmware uses the legacy Adafruit_MCP23017 library API. Ensure that the installed library version is compatible.

### Clone the Repository

```bash
git clone https://github.com/yogheee/BitCore-16Bit-Embedded-Number-System-Converter.git
```

### Firmware Setup

1. Open `Code/Code.ino` in Arduino IDE.
2. Install the required libraries.
3. Select the appropriate AVR microcontroller configuration.
4. Refer to the circuit schematics for hardware connections.
5. Compile and upload the firmware.
6. Configure a binary number using the input switches.
7. Use the mode selection button to switch between decimal and hexadecimal representations.

---

## Applications

- Embedded systems education and experimentation
- Digital electronics laboratory demonstrations
- Binary and hexadecimal number interpretation
- Microcontroller peripheral interfacing
- Digital system debugging
- Hardware register value visualization
- Computer architecture fundamentals
- FPGA and VLSI learning environments

---

## Future Enhancements

- Octal number conversion.
- Signed and two's complement number representation.
- 32-bit input architecture.
- OLED or graphical LCD integration.
- USB-based computer communication.
- Firmware unit testing and automated verification.
- FPGA-based implementation using Verilog HDL.
- Further hardware and power consumption optimization.

---

## License

This repository is distributed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

---

## Maintainer

**Yogesh C L**

Electronics and Communication Engineering

PES Institute of Technology and Management, Shivamogga

Interests: Embedded Systems | Firmware Development | VLSI Design and Verification | FPGA | PCB Design

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yogiportfolio.lovable.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yogesh-cl)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yogheee)

---

<div align="center">

**Bridging Digital Logic, Embedded Firmware and Hardware Engineering.**

If you find this project useful, consider giving it a ⭐.

</div>
