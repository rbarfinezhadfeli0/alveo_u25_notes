# Image Documentation Narrative

## Purpose

This folder contains comprehensive visual documentation for the Alveo U25 FPGA development and debugging process. The images serve multiple critical purposes:

1. **Hardware Reverse Engineering**: Detailed photographs of the board's underside showing component placement, signal routing, and pin connections that were manually traced during reverse engineering.

2. **Debug Process Documentation**: Screenshots capturing the iterative debugging process, including JTAG sessions, boot failures, error messages, and successful configurations.

3. **Setup Procedures**: Step-by-step visual guides for configuring development tools (Vivado, Vitis), connecting JTAG adapters, and setting up the development environment.

4. **Validation Evidence**: Test results showing successful DRAM tests, Hello World programs running, and hardware validation procedures.

## Image Organization Philosophy

Images are named systematically:
- **Prefix**: Usually `U25_` to indicate Alveo U25 specific
- **Component**: Hardware component or software tool name
- **Action/State**: What is being shown or demonstrated
- **Descriptor**: Additional context

Example: `U25_Debug_Connector_I2C_Dump_0x4D_TMP411.png`
- Device: U25
- Location: Debug Connector
- Protocol: I2C
- Action: Dump
- Address: 0x4D
- Device: TMP411 temperature sensor

## Technical Context

### Hardware Documentation
The hardware images document:
- JTAG connection pinouts and voltage levels
- I2C bus devices and addresses
- PCIe lane routing and signal tracing
- Power sequencing and voltage measurement
- Component identification (ICs, connectors, passives)

### Software Documentation
The software screenshots capture:
- Vivado block designs and constraints
- Vitis project creation workflows (11-step process)
- XSDB/XSCT console sessions
- Hardware Manager operations
- Boot sequences and error codes

### Debug Process
The debug images show:
- Evolution from non-functional to working board
- Identification of configuration issues
- Resolution of boot problems
- Validation of hardware connections

## Image Quality and Standards

- **Resolution**: Images range from 16KB to 413KB
- **Formats**: PNG for screenshots, JPG for photographs
- **Annotations**: Many images include text overlays identifying pins, signals, and components
- **Compression**: Optimized for web viewing while maintaining technical clarity

## Related Documentation

These images are referenced extensively in:
- README.md - Main setup and configuration guide
- debug_log.md - Detailed reverse engineering notes
- debug_log_vitis.md - Vitis development procedures

Each image adds visual context to the written documentation, making complex hardware and software procedures more accessible.

---

*Generated: 2025-11-15*
