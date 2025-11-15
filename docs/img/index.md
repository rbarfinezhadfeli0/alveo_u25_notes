# Image Directory Index

This directory contains 122 images documenting the Alveo U25 hardware debugging, configuration, and setup procedures.

## Overview

All images in this directory are screenshots, photographs, and diagrams that provide visual documentation for the hardware reverse engineering and debugging process.

## Image Categories

### Debug Connector Images
- Debug connector pinout traces
- I2C communication screenshots
- JTAG connection photographs
- UART signal traces

### Vivado/Vitis Screenshots
- Hardware Manager sessions
- Configuration steps
- Programming procedures
- Test results

### Hardware Photographs
- PCB traces and annotations
- Component identification
- Test setups
- Physical modifications

### Block Diagrams
- System architecture
- Block designs
- AXI address maps
- Pin configurations

## Complete File List

| Filename | Size | Documentation |
|----------|------|---------------|
EOF

# Generate the complete list dynamically
ls -lh /home/user/alveo_u25_notes/img/ 2>/dev/null | grep -v "^total" | grep -v "^d" | awk '{print "| " $9 " | " $5 " | [📄 Docs](./" $9 "_docs.md) |"}'
