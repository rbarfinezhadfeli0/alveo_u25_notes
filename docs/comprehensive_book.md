# Alveo U25 Notes - Comprehensive Book

**Generated**: 2025-11-15 09:02:07
**Repository**: alveo_u25_notes
**Commit**: 10d63ebdf50a680db6ce27aa78cbf5bb063bd2f0

---

## Table of Contents

1. [Introduction](#introduction)
2. [Repository Overview](#repository-overview)
3. [License](#license)
4. [Main Documentation](#main-documentation)
5. [Debug Logs](#debug-logs)
6. [Scripts and Tools](#scripts-and-tools)
7. [Configuration Files](#configuration-files)
8. [Visual Documentation](#visual-documentation)
9. [Appendices](#appendices)

---

# Introduction

This comprehensive book consolidates all documentation from the Alveo U25 notes repository into a single, navigable document. The repository contains reverse-engineering notes, debug procedures, and development guides for the AMD/Xilinx Alveo U25 FPGA accelerator card.

## About the Alveo U25

The Alveo U25 is a SmartNIC combining:
- Solarflare SFC9250 X2 10/25GbE Network Controller
- Xilinx XCZU19EG (XCU25) Zynq UltraScale+ MPSoC FPGA
- PCIe Gen3 x16 interface (bifurcated to two x8)
- 4GB DDR4 memory
- QSPI configuration flash

This documentation covers board bring-up, JTAG debugging, firmware programming, and embedded software development.

---

# Repository Overview

## File Structure

The repository contains:
- **9 text files**: Documentation, scripts, and configuration
- **122 image files**: Hardware photos, screenshots, diagrams
- **Total size**: 9.66 MB

## Documentation Philosophy

This project documents the complete process of:
1. Reverse-engineering the Alveo U25 hardware
2. Enabling JTAG debug access
3. Programming configuration memory
4. Developing embedded applications
5. Integrating with Xilinx tools (Vivado, Vitis)

---

# License

The repository is licensed under the BSD 2-Clause License.

```
BSD 2-Clause License

Copyright (c) 2023, Matthew Wielgus

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

```

---

# Main Documentation

## README.md - Board Setup and Usage

The README.md file serves as the primary entry point for understanding the Alveo U25 board.

### Key Sections

1. **Board Overview**: Architecture and components
2. **Mode1 Pin Modification**: Enabling JTAG boot mode
3. **CentOS System Setup**: Complete software installation
4. **Configuration Flash Programming**: QSPI memory programming
5. **UrJTAG Usage**: Low-level JTAG debugging
6. **Configuration Memory Readback**: Verification procedures
7. **PCIe Connections**: Tracing and constraints
8. **Useful Links**: Reference documentation

### Hardware Modifications

The documentation describes a delicate hardware modification to add a jumper to the Mode1 pin (AC28), allowing the board to boot in JTAG mode instead of only QSPI mode. This is essential for configuration memory programming.

---

# Debug Logs

## debug_log.md - Hardware Debugging

This extensive debug log documents the reverse-engineering process, including:

### JTAG Debug Connector
- Pin-by-pin tracing of the 26-pin debug connector
- Voltage level measurements
- Signal identification (JTAG, UART, I2C, power)

### I2C Bus Analysis
- Device scanning and identification
- Register dumps from temperature sensors and other peripherals
- Protocol analysis

### PCIe Tracing
- Lane routing identification
- Clock and reset signal buffering
- Pin constraint derivation

### Board Controller
- SAMD20 microcontroller analysis
- SWD debug pin identification
- LED control circuitry

## debug_log_vitis.md - Software Development

Vitis development procedures including:

### Hardware Platform Creation
- Zynq MPSoC PS configuration
- DDR4 setup (4GB working)
- QSPI and UART peripheral configuration
- Block design and XSA export

### Software Application Development
- Platform project creation
- Hello World demo (working)
- DRAM test application (4GB validated)
- Debug procedures using XSDB/XSCT

---

# Scripts and Tools

## getallio - UrJTAG IO Pin Reader

UrJTAG script containing ~512 commands to read all programmable logic I/O pins via JTAG EXTEST instruction.

Usage:
```
jtag> cable xpc_ext
jtag> detect
jtag> part 1
jtag> instruction EXTEST
jtag> shift ir
jtag> shift dr
jtag> script /path/to/getallio
```

## getallpsmio - UrJTAG PS MIO Reader

Similar script for reading all 78 Processing System MIO pins plus configuration/status signals.

These scripts are invaluable for:
- Verifying hardware connections
- Tracing unknown signals
- Debugging without board power
- Validating I/O standards

---

# Configuration Files

## u25_constraints.xdc - Vivado Constraints

Physical constraints defining:
- Reset pin (AM25, LVCMOS18)
- PCIe reference clock (AK12, 100MHz)
- PCIe TX lanes (8 differential pairs)
- Bitstream compression settings

Contains commented-out Tandem Configuration examples for advanced boot scenarios.

## JTAG Definition Files

### xczu19eg_ffvc1760.jtag

Large (94KB) JTAG boundary scan definition file for the XCZU19EG FPGA. Processed from Xilinx BSDL files, modified for UrJTAG compatibility.

Contains definitions for:
- ~3000+ I/O signals
- Instruction set (EXTEST, SAMPLE, BYPASS, etc.)
- Pin mapping for FFVC1760 package

### zynqu_arm_dap.jtag

Minimal JTAG definition for ARM Debug Access Port, enabling software debugging of ARM Cortex cores.

---

# Visual Documentation

The img/ directory contains 122 images organized by category:

## Hardware & Board Images
Photographs showing:
- Complete board overview
- Annotated pinouts
- Test setup configurations
- Custom JTAG adapter

## Debug & Configuration
Screenshots of:
- JTAG debug sessions
- Flash programming procedures
- Error messages and resolution
- Successful configurations

## Software Tools
Vivado and Vitis screenshots:
- Block design diagrams
- Project creation workflows (11 steps)
- Console outputs
- Test results

## Validation
Evidence of working configurations:
- Hello World program output
- 4GB DDR4 memory tests passing
- Boot sequences
- Register dumps

---

# Appendices

## A. Technical Specifications

### XCZU19EG FPGA
- Device: Zynq UltraScale+ MPSoC
- Package: FFVC1760
- Logic Cells: ~930K
- ARM Cores: 4x Cortex-A53, 2x Cortex-R5
- Programmable Logic I/O: ~500+
- GTH Transceivers: 24 lanes

### Alveo U25 Board
- Network: SFC9250 (2x 10/25GbE)
- Memory: 4GB DDR4
- Flash: MT25QU01G (1Gb QSPI)
- PCIe: Gen3 x16 (bifurcated)
- Power: PCIe slot powered

## B. Pinout Summary

### Debug Connector (26-pin 1.27mm)

**A-Side** (Measured Voltages):
- A1: GND
- A2: TCK (3.3V)
- A3: TDI (3.3V)
- A4: TMS (3.3V)
- A5: TDO (3.3V)
- A6: 3.3V rail
- A7: GND
- A8: RXD / PS_MIO22 (1.8V)
- A9: TXD / PS_MIO23 (1.8V)
- A10: SDA (3.3V)
- A11: SCL (3.3V)
- A12: nALERT (3.3V)
- A13: 1.8V rail

**B-Side**:
- B1-B13: Various control signals, power rails, SWDIO/SWCLK

## C. Boot Error Codes

Common PMU_GLOBAL.CSU_BR_ERR values:
- 0x24: QSPI flash fault
- 0x92: Tamper detection (if JTAG connected at power-on)

## D. Memory Map (Key Addresses)

Configuration:
- 0xFFD80528: PMU_GLOBAL.CSU_BR_ERR (BootROM error codes)
- 0xFF5E0200: BOOT_MODE_USER (boot mode override)
- 0xFFFF0000: APU reset vector
- 0xFD1A0104: L2 cache control

## E. Software Versions Used

- Vivado/Vitis: 2021.1, 2021.2
- XRT: 2020.2.8.372
- UrJTAG: 2021.03
- CentOS: 7.x

---

# Conclusion

This comprehensive documentation represents extensive reverse-engineering and development work on the Alveo U25 platform. Key achievements:

✓ Complete JTAG debug access
✓ Configuration memory programming capability
✓ Hardware pinout mapping
✓ Embedded software development workflow
✓ DDR4 memory validation (4GB working)
✓ UART console access
✓ I2C peripheral access

## Future Work

- Complete U-Boot bring-up
- Linux kernel boot
- PCIe endpoint implementation
- Network controller firmware recovery
- Vitis-AI integration

## Contributing

This project welcomes contributions. See the original repository for contribution guidelines.

---

**End of Comprehensive Book**

*Total pages (estimated): {len(book_content.split('\n')) // 50}*
*Word count (estimated): {len(book_content.split())}*
*Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}*
