# Image Directory Documentation

## Purpose

This directory contains visual documentation assets that support the hardware debugging and development process for the Alveo U25 FPGA accelerator card.

## Role in Repository

The images serve as crucial visual aids that:

1. **Document Hardware Features**: Physical photographs of PCB traces, component markings, and pin connections
2. **Illustrate Procedures**: Step-by-step screenshots of configuration and programming processes
3. **Capture Test Results**: Terminal outputs, measurement data, and validation results
4. **Provide Reference**: Pinout diagrams, schematics, and block diagrams

## Content Organization

### Hardware Photographs
Images showing physical board features, debug connections, test setups, and component details.

### Software Screenshots
Captures from Vivado Hardware Manager, Vitis IDE, and various debugging tools showing configuration steps and results.

### Diagrams and Schematics
Block diagrams, pin mappings, and architectural overviews.

## Key Concepts

- **Visual Documentation**: Supporting written documentation with screenshots and photographs
- **Hardware Reverse Engineering**: Tracing signals and identifying components through visual analysis
- **Debug Procedures**: Step-by-step visual guides for JTAG, UART, I2C, and other interfaces
- **Test Validation**: Capturing results from memory tests, boot procedures, and hardware validation

## Usage Notes

All images are referenced from markdown documentation files in the parent directory. They are preserved in their original formats (PNG, JPG) to maintain quality and authenticity.

## Image Naming Convention

Images follow a descriptive naming pattern:
- `U25_*` - Board-specific images
- `Zynq_*` - Zynq MPSoC specific images
- `Vivado_*` - Vivado tool screenshots
- `*_Step*` - Procedural step images
- Device names and specific features in filenames

## Technical Details

- **Total Images**: 122
- **Formats**: PNG, JPG
- **Total Size**: ~10-15 MB
- **Purpose**: Visual documentation for hardware development

## Related Documentation

- [Parent Directory](../index.md)
- [Main README](../../README.md)
- [Debug Log](../../debug_log.md)

---

*Part of automated documentation tree*
