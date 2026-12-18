### Hi, I'm Nithin Rohit

I'm an Electrical Engineering undergraduate at **IIT Jodhpur** (Minor in VLSI Systems), graduating in June 2027. Most of my work is in **RTL design, FPGA prototyping, hardware-software co-design, and formal verification**.

Right now I'm working on my B.Tech Project—architecting a streaming genome-sketching ASIC in Verilog and taking it through a 4-metal RTL-to-GDSII flow on 180nm CMOS using Yosys and OpenROAD.

**Tools & Stack**
- **HDLs & Languages:** Verilog, SystemVerilog, C/C++, Python, Assembly
- **Hardware & EDA:** Vivado, Vivado HLS, Yosys, SymbiYosys, OpenROAD, ModelSim, Cadence, STM32CubeIDE
- **Software & ML:** Apache TVM, Linux, PyTorch, scikit-learn

**Featured Projects**
- **[Cut-Through NASDAQ ITCH-5.0 Hardware Order Book & Risk Gate](https://github.com/nithin-2530/itch50-tick-to-trade)** — Pure SystemVerilog tick-to-trade pipeline (`2,134` LoC): 64-bit MoldUDP64 deframer, 4-way BRAM order table with 1-cycle RAW forwarding, 8-level book, and AXI4-Lite risk gate (`10`-cycle latency, verified with SymbiYosys and Xilinx `xc7` synthesis).
- **[180nm Streaming Genome Sketching ASIC](https://github.com/vkdati/genome-sketch-rtl-to-gds)** — Multiplier-free ntHash-32 and 4-bank HyperLogLog design in Verilog, verified bit-accurately and taken through a DRC-clean 0.61 mm² RTL-to-GDSII layout (Yosys + OpenROAD).
- **[AXI4-Lite to APB4 Bridge & Verification Suite](https://github.com/nithin-2530/axi4lite-apb-bridge)** — Parameterized SystemVerilog bridge handling skewed AW/W arrivals and APB4 wait states, verified with a 529-transaction testbench, SymbiYosys k-induction proofs, and 3 protocol bug-injection checks.
- **[Audio Noise Cancellation on Zynq-7020](https://github.com/nithin-2530/Audio-Noise-Cancellation-HW-SW)** — Partitioned an NLMS adaptive filter between ARM and custom Vivado HLS IP, keeping filter state on-chip to avoid AXI transfer overhead (14.2x speedup over ARM).
- **[Linear vs. Kernel SVM on FPGA for HFT](https://github.com/nithin-2530/HFT-SVM-FPGA)** — Pipelined Linear SVM vs. RBF Kernel SVM comparison on Zynq-7020 using Vivado HLS (7.4 µs latency, <5% LUT/DSP utilization).
- **[Apache TVM Hardware Kernel Optimization](https://github.com/nithin-2530/tvm-hardware-kernels)** — Manual TensorIR (`s_tir`) scheduling, custom grid-search tile tuning, and `Dense + Bias + ReLU` operator fusion on AVX2 CPUs (144.26 GFLOPs, 71.50x speedup over default).
- **[STM32 Zero-Copy DMA & Lock-Free Telemetry Stack](https://github.com/nithin-2530/stm32-zero-copy-dma-telemetry)** — Bare-metal STM32F4 circular RX DMA (`HT` + `TC` + `IDLE`), lock-free Bip-Buffer TX DMA chaining, COBS+CRC16 framing, and register-level PC HIL testbench (`1M+500k` pthread verified).
- **[Industrial Systems Alarms Analyzer](https://github.com/nithin-2530/Industrial-Systems-Alarms-Analyzer)** — Time-series alarm anomaly detection and PCA visualization web app built during my summer internship at IGCAR.

Contact: [b23ee1030@iitj.ac.in](mailto:b23ee1030@iitj.ac.in) · [LinkedIn](https://linkedin.com/in/nithin-rohit-aa7069288)
