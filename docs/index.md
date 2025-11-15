# Alveo U25 Notes - Documentation Index

## Repository Overview

**Repository**: alveo_u25_notes
**Commit**: 10d63ebdf50a680db6ce27aa78cbf5bb063bd2f0
**Files Scanned**: 131 (9 text, 122 images)
**Documentation Generated**: 2025-11-15

This is a comprehensive, automatically-generated documentation repository for the [Alveo U25](https://www.xilinx.com/products/boards-and-kits/alveo/u25.html) FPGA board notes and reverse-engineering project.

## Quick Navigation

- [Comprehensive Book](./comprehensive_book.md) - Complete documentation in book form
- [Global Keywords Index](./keywords.md) - All technical terms and references
- [Verification Report](./verification_report.md) - Link validation and quality checks
- [README](./README.md) - How this documentation is organized

## Core Documentation Files

### Main Documentation
| File | Description | Documentation | Keywords |
|------|-------------|--------------|----------|
| [LICENSE](../LICENSE) | BSD 2-Clause License | [docs](./LICENSE_docs.md) | [keywords](./LICENSE_kw.md) |
| [README.md](../README.md) | Main board documentation | [docs](./README.md_docs.md) | [keywords](./README.md_kw.md) |
| [debug_log.md](../debug_log.md) | Detailed debugging notes | [docs](./debug_log.md_docs.md) | [keywords](./debug_log.md_kw.md) |
| [debug_log_vitis.md](../debug_log_vitis.md) | Vitis development log | [docs](./debug_log_vitis.md_docs.md) | [keywords](./debug_log_vitis.md_kw.md) |

### Scripts & Configuration
| File | Description | Documentation | Keywords |
|------|-------------|--------------|----------|
| [getallio](../getallio) | UrJTAG IO pin reader | [docs](./getallio_docs.md) | [keywords](./getallio_kw.md) |
| [getallpsmio](../getallpsmio) | UrJTAG PS MIO reader | [docs](./getallpsmio_docs.md) | [keywords](./getallpsmio_kw.md) |
| [u25_constraints.xdc](../u25_constraints.xdc) | Vivado constraints | [docs](./u25_constraints.xdc_docs.md) | [keywords](./u25_constraints.xdc_kw.md) |

### JTAG Definitions
| File | Description | Documentation | Keywords |
|------|-------------|--------------|----------|
| [xczu19eg_ffvc1760.jtag](../xczu19eg_ffvc1760.jtag) | FPGA JTAG definition | [docs](./xczu19eg_ffvc1760.jtag_docs.md) | [keywords](./xczu19eg_ffvc1760.jtag_kw.md) |
| [zynqu_arm_dap.jtag](../zynqu_arm_dap.jtag) | ARM DAP JTAG definition | [docs](./zynqu_arm_dap.jtag_docs.md) | [keywords](./zynqu_arm_dap.jtag_kw.md) |

## Visual Documentation

**Image Directory**: [img/](./img/index.md) (122 images)

The img/ folder contains photographs, screenshots, and diagrams documenting:
- Hardware pinouts and component locations
- JTAG and debug adapter connections
- Software tool configurations (Vivado, Vitis)
- Debug console outputs and error messages
- Test results and validation procedures

See the [Image Index](./img/index.md) for complete listing and [img/doc.md](./img/doc.md) for narrative context.

## Documentation Structure

This documentation follows the Repo Book Generator format:

```
docs/
├── manifest.json                 # Repository metadata and file map
├── index.md                      # This file - main navigation
├── keywords.md                   # Global keyword index
├── comprehensive_book.md         # Complete documentation book
├── verification_report.md        # Quality assurance report
├── README.md                     # Documentation organization guide
├── <filename>_docs.md            # Detailed docs for each file
├── <filename>_kw.md              # Keywords for each file
└── img/                          # Image documentation
    ├── index.md                  # Image directory index
    ├── doc.md                    # Image documentation narrative
    └── <image>_docs.md           # Docs for each image
```

## Technical Content Summary

### Hardware Topics
- Alveo U25 board architecture and components
- XCZU19EG Zynq UltraScale+ MPSoC FPGA
- JTAG debugging and boundary scan
- PCIe interface and bifurcation
- Debug connector pinout and usage
- Power, reset, and configuration signals

### Software Topics
- Vivado FPGA design and constraints
- Vitis embedded software development
- UrJTAG configuration and scripting
- XSDB/XSCT debugging procedures
- Linux driver and firmware installation
- Boot image programming

### Development Workflows
- Board bring-up and debugging
- JTAG adapter design and usage
- Signal tracing and hardware reverse engineering
- FPGA configuration memory programming
- Embedded application development
- DDR4 memory testing

## Search and Navigation Tips

1. **By Topic**: Use the [Global Keywords Index](./keywords.md) to find all references to specific terms
2. **By File**: Use this index page to navigate to specific file documentation
3. **Linear Reading**: Read the [Comprehensive Book](./comprehensive_book.md) for complete context
4. **Visual Reference**: Browse [img/index.md](./img/index.md) for screenshots and hardware photos

## Metadata

- **Generator**: Repo Book Generator v1.0.0
- **Generator Mode**: Deterministic, verifiable, resumable
- **Repository Fingerprint**: 10d63ebdf50a680db6ce27aa78cbf5bb063bd2f0
- **Total Repository Size**: 9.7 MB
- **Documentation Generated**: 2025-11-15

## Related Resources

- [Original Repository](https://github.com/mwrnd/alveo_u25_notes)
- [Xilinx Alveo U25 Product Page](https://www.xilinx.com/products/boards-and-kits/alveo/u25.html)
- [Zynq UltraScale+ Documentation](https://www.xilinx.com/products/silicon-devices/soc/zynq-ultrascale-mpsoc.html)

---

*This is an auto-generated documentation index. For information on how to update or regenerate, see [README.md](./README.md)*
