# SPI Slave with Single-Port RAM

<p align="center">
  <img src="pictures/spi.png" alt="SPI to RAM Overview" width="600">
</p>

![Language](https://img.shields.io/badge/Language-Verilog-blue)
![Tool](https://img.shields.io/badge/Tool-QuestaSim-green)
![Tool](https://img.shields.io/badge/Tool-Vivado-orange)
![Board](https://img.shields.io/badge/Board-Basys%203-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

This project implements an **SPI (Serial Peripheral Interface) Slave** connected to a **single-port synchronous RAM** using **Verilog RTL**.  
It includes complete RTL design files, testbench, constraints, synthesis results, bitstream, and documentation.

---

## 📂 Repository Structure
├── RTL_Files/ # RTL Verilog source files

├── Testbench_File/ # Testbench files for simulation

├── pictures/ # Simulation waveforms & synthesis screenshots

├── Constraints_basys3.xdc # FPGA pin assignments & timing constraints

├── SPI_bitstream.bit # Generated bitstream file for FPGA

├── SPI_Netlist.v # Post-synthesis/implementation netlist

├── run_spi.do # QuestaSim DO file for automated simulation

├── SPI.pdf # Detailed project documentation

└── README.md # Project description (this file)

---

## ⚡ SPI Interface Overview
- **Protocol:** SPI (Serial Peripheral Interface)
- **Signals:**
  - `MOSI` – Master Out, Slave In
  - `MISO` – Master In, Slave Out
  - `SCK` – Serial Clock
  - `SS_n` – Active-low Slave Select
- **FSM States:** `IDLE`, `CHK_CMD`, `WRITE`, `READ_ADD`, `READ_DATA`

---

## 💾 RAM Specifications
- **Type:** Single-port synchronous RAM  
- **Depth:** 256 locations  
- **Address Width:** 8 bits  
- **Data Width:**
  - Input: 10 bits (with control bits)
  - Output: 8 bits  
- **Control Signals:** `rx_valid`, `tx_valid`  
- **Clock & Reset:** `clk`, `rst_n`

---

## 🛠 Design & Verification
### RTL Modules
- **`spi_slave.v`** – Implements SPI FSM and data handling
- **`single_port_ram.v`** – RAM storage module
- **`spi_wrapper.v`** – Integration of SPI Slave with RAM

### Testbench
- Verifies:
  - Reset functionality
  - Write address/data operations
  - Read address/data operations
  - Correct MOSI/MISO communication
  - State machine behavior
- Includes waveform analysis and automated DO file execution

---

## 🔍 Tools & Simulation
- **Simulation:** QuestaSim
- **Synthesis & Implementation:** Xilinx Vivado
- **Linting:** QuestaLint (0 warnings, 0 errors)
- **Target Board:** Basys 3 FPGA

---

## ⏱ Performance Analysis
- FSM encoding styles tested: **Sequential**, **Gray**, **One-hot**
- **Best Frequency:** Sequential encoding
- Reports for area, timing, and utilization are included in `pictures/` and `SPI.pdf`

---

## ▶️ How to Run Simulation
1. Open **QuestaSim**
2. Compile RTL and testbench files:
   ```tcl
   vlib work
   vlog RTL_Files/*.v
   vlog Testbench_File/*.v
3. Run the provided DO file:
   do run_spi.do

 ---
 
## 📌 Author

  Menna Allah Mohamed Farag Mahmoud
