# Documents Index

## By Title (A–Z)

### A

**[Alveo U25 Debug Log](../debug_log.md)**
- **Path**: `./debug_log.md`
- **Topics**: Hardware Debugging, JTAG Pinout, UART, I2C, PCIe Tracing, Boot Issues, Firmware, Voltage Measurements
- **Description**: Detailed hardware debug log documenting the reverse engineering and debugging of the Alveo U25 board, including JTAG connector pinout discovery, UART signal tracing, I2C bus analysis, PCIe signal tracing, and boot troubleshooting

**[Alveo U25 FPGA Setup and Usage Notes](../README.md)**
- **Path**: `./README.md`
- **Topics**: Alveo U25, FPGA, Xilinx Zynq Ultrascale+, XCZU19EG, JTAG, Hardware Setup, Configuration, PCIe, Software Installation
- **Description**: Comprehensive setup and usage guide for the Alveo U25 FPGA board, including hardware overview, JTAG configuration, Mode1 jumper modification, system software installation, QSPI flash programming, and UrJTAG setup

**[Alveo U25 Vitis Debug Log](../debug_log_vitis.md)**
- **Path**: `./debug_log_vitis.md`
- **Topics**: Vitis Software Development, Zynq MPSoC Configuration, DRAM Testing, Application Development, Vivado Block Design
- **Description**: Software development notes for creating Vitis applications on the Alveo U25, including Zynq MPSoC hardware setup in Vivado, Hello World demo creation, DRAM testing application, and UART configuration

---

## By Folder

### Root Directory (`./`)

**[README.md](../README.md)** - Alveo U25 FPGA Setup and Usage Notes
- Main documentation covering hardware overview, JTAG setup, Mode1 jumper modification, CentOS system setup, QSPI flash programming, UrJTAG compilation and configuration, configuration memory readback, and useful reference links

**[debug_log.md](../debug_log.md)** - Alveo U25 Debug Log
- Detailed hardware debugging documentation including JTAG debug connector pinout discovery, configuration/reset/status pin measurements, I2C signal tracing, UART signal identification (PS_MIO22/PS_MIO23), SAMD20 board controller analysis, IS25WP128 flash memory backup, PCIe connection tracing, and boot mode troubleshooting

**[debug_log_vitis.md](../debug_log_vitis.md)** - Alveo U25 Vitis Debug Log
- Software development guide covering Zynq MPSoC hardware setup in Vivado (DDR4, QSPI, UART0 configuration), Vitis application project creation, Hello World demo implementation, DRAM testing application, and xsdb/xsct console usage for debugging

---

## Supporting Files

### JTAG Configuration
- **[xczu19eg_ffvc1760.jtag](../xczu19eg_ffvc1760.jtag)** - UrJTAG definition file for XCZU19EG FFVC1760 package
- **[zynqu_arm_dap.jtag](../zynqu_arm_dap.jtag)** - UrJTAG definition file for Zynq Ultrascale+ ARM Debug Access Port

### Scripts
- **[getallio](../getallio)** - UrJTAG script to read all Programmable Logic (PL) I/O pin states
- **[getallpsmio](../getallpsmio)** - UrJTAG script to read all Processing System (PS) Multiplexed I/O pin states

### Hardware Constraints
- **[u25_constraints.xdc](../u25_constraints.xdc)** - Vivado constraints file for Alveo U25 PCIe and other pin assignments

### License
- **[LICENSE](../LICENSE)** - Repository license file

---

## Image Gallery

The repository contains 117 detailed hardware debug images in the `./img/` directory, documenting:
- Board overview and system setup
- JTAG adapter connections and configurations
- Debug connector pinout and signal tracing
- PCIe signal analysis
- I2C bus device dumps
- UART voltage translation circuits
- Vivado and Vitis software screenshots
- Boot process and error analysis
- DRAM testing results

---

*Last Updated: 2025-11-15*
*Total Documents: 3*
*Repository: alveo_u25_notes*
