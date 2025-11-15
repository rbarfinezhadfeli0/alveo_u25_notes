# Documentation: zynqu_arm_dap.jtag

## File Metadata

| Attribute | Value |
|-----------|-------|
| **File Path** | `zynqu_arm_dap.jtag` |
| **File Size** | 289 bytes |
| **Last Modified** | 2025-11-15 08:53:16 |
| **Word Count** | 47 words |
| **File Type** | .jtag |

## Overview

This document provides comprehensive documentation for `zynqu_arm_dap.jtag`.

## Configuration File Content

```
signal GND
signal TMS
signal TDO
signal TDI
signal TCK
instruction length 4
register DIR 32
register BSR 1
register BYPASS 1
instruction PRELOAD 0001 BSR
instruction SAMPLE/PRELOAD 0001 BSR
instruction EXTEST 0000 BSR
instruction BYPASS 1111 BYPASS
instruction IDCODE 1110 DIR
bit 0 O 0 *

```

## Technical Details

This is a JTAG configuration file used for hardware configuration.

## Key Concepts and Terms

The following terms and concepts are central to this file:

- **BSR**
- **BYPASS**
- **DIR**
- **EXTEST**
- **GND**
- **IDCODE**
- **PRELOAD**
- **SAMPLE**
- **TCK**
- **TDI**
- **TDO**
- **TMS**

## Related Files

- [../index.md](../index.md) - Repository root index
- [../README.md](../README.md) - Main documentation

## References

Links and references found in this file will be validated in the verification report.
