### Hi, I'm Nithin Rohit

I'm an Electrical Engineering undergraduate at **IIT Jodhpur** (Minor in VLSI Systems), graduating in June 2027. Most of my work sits at the overlap of **RTL design, FPGA prototyping, embedded systems, and applied AI / backend tooling**.

Right now I'm working on my B.Tech Project, architecting a streaming genome-sketching ASIC in Verilog and taking it through a 4-metal RTL-to-GDSII flow on 180nm CMOS using Yosys and OpenROAD.

**Tools & Stack**
- **Languages:** Python, C/C++, Verilog, SystemVerilog, SQL, Assembly
- **Backend, Cloud & AI:** FastAPI, AsyncIO, WebSockets, SSE, SQLite (WAL), Docker, Azure OpenAI (REST), PyTorch, scikit-learn, Apache TVM, Linux
- **Hardware & EDA:** Vivado, Vivado HLS, Yosys, SymbiYosys, OpenROAD, Icarus Verilog, ModelSim, Cadence, STM32CubeIDE

**Featured Projects**
- **[RTL Agent Workbench](https://github.com/nithin-2530/rtl-agent-workbench)** - FastAPI + SSE verification/debug loop for Verilog/SV with hybrid BM25 + TF-IDF RRF retrieval, pluggable Azure OpenAI or offline solver, and real Icarus Verilog + Yosys tool checks (10/10 pass@1 on built-in benchmarks).
- **[Edge Telemetry Hub](https://github.com/nithin-2530/edge-telemetry-hub)** - Async FastAPI ingestion backend for JSON and STM32-compatible COBS/CRC-16 binary frames, token-bucket limiting, WAL SQLite batching/rollups, EWMA + Isolation Forest anomaly detection, and HMAC webhooks with DLQ (15k events/s, p95 3.05 ms).
- **[180nm Streaming Genome Sketching ASIC](https://github.com/vkdati/genome-sketch-rtl-to-gds)** - Multiplier-free ntHash-32 and 4-bank HyperLogLog design in Verilog, verified bit-accurately and taken through a DRC-clean 0.61 mm² RTL-to-GDSII layout (Yosys + OpenROAD).
- **[Cut-Through NASDAQ ITCH-5.0 Hardware Order Book & Risk Gate](https://github.com/nithin-2530/itch50-tick-to-trade)** - Streaming SystemVerilog tick-to-trade pipeline: 64-bit MoldUDP64 deframer, 4-way BRAM order table with 1-cycle RAW forwarding, 8-level book, and AXI4-Lite risk gate (10-cycle latency, SymbiYosys + Xilinx `xc7` synthesis).
- **[AXI4-Lite to APB4 Bridge & Formal Verification](https://github.com/nithin-2530/axi4lite-apb-bridge)** - Parameterized SystemVerilog bridge handling skewed AW/W arrivals and APB4 wait states, verified with a 529-transaction testbench, SymbiYosys k-induction proofs, and injected protocol faults.
- **[Apache TVM Hardware Kernel Optimization](https://github.com/nithin-2530/tvm-hardware-kernels)** - Manual TensorIR (`s_tir`) scheduling, custom grid-search tile tuning, and `Dense + Bias + ReLU` operator fusion on AVX2 CPUs (144.26 GFLOPs, 71.5x speedup over default).
- **[Audio Noise Cancellation on Zynq-7020](https://github.com/nithin-2530/Audio-Noise-Cancellation-HW-SW)** - Partitioned an NLMS adaptive filter between ARM and custom Vivado HLS IP, keeping filter state in BRAM to avoid AXI overhead (14.2x speedup over ARM).
- **[STM32F4 DMA Telemetry Firmware](https://github.com/nithin-2530/stm32-zero-copy-dma-telemetry)** - Bare-metal STM32F4 circular RX DMA (`HT` + `TC` + `IDLE`), Bip-Buffer TX DMA chaining, COBS+CRC16 framing, and host C peripheral simulator with multithreaded stress tests.
- **[Industrial Systems Alarms Analyzer](https://github.com/nithin-2530/Industrial-Systems-Alarms-Analyzer)** - Time-series alarm anomaly detection and PCA visualization web app built during my summer internship at IGCAR.

Contact: [b23ee1030@iitj.ac.in](mailto:b23ee1030@iitj.ac.in) · [LinkedIn](https://linkedin.com/in/nithin-rohit-aa7069288)
