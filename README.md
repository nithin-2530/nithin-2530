### Hi, I'm Nithin Rohit

I'm an Electrical Engineering undergraduate at **IIT Jodhpur** (graduating June 2027) building **applied AI systems, async Python backends, and hardware-software co-design tooling**.

**Tools & Stack**
- **Languages:** Python, C/C++, SQL, Verilog, SystemVerilog, Bash
- **Backend, Cloud & AI:** FastAPI, Flask, AsyncIO, REST, WebSockets, SSE, SQLite (WAL), Docker, Azure OpenAI & Container Apps, PyTorch, scikit-learn, Apache TVM, Linux
- **Hardware & EDA:** Vivado, Vivado HLS, Yosys, SymbiYosys, OpenROAD, Icarus Verilog, ModelSim, Cadence, STM32CubeIDE

**Featured Projects**
- **[Enterprise Ops Copilot Platform](https://github.com/nithin-2530/ops-copilot-platform)** - Multi-tenant FastAPI + SSE AI copilot with RBAC pre-filtered hybrid RAG (BM25 + TF-IDF RRF), read-only SQLite `set_authorizer` SQL tool, prompt-injection guardrails, Azure OpenAI support, TTL-LRU cache, and audit logs (`15/15` eval, `100%` citation grounding, `3/3` RBAC isolation).
- **[Edge Telemetry Hub](https://github.com/nithin-2530/edge-telemetry-hub)** - Async FastAPI ingestion backend for JSON and STM32-compatible COBS/CRC-16 binary frames, token-bucket limiting, WAL SQLite batching/rollups, EWMA + Isolation Forest anomaly detection, and HMAC webhooks with DLQ (`15k events/s`, `p95 3.05 ms`).
- **[RTL Agent Workbench](https://github.com/nithin-2530/rtl-agent-workbench)** - FastAPI + SSE verification/debug loop for Verilog/SV with hybrid BM25 + TF-IDF RRF retrieval, pluggable Azure OpenAI or offline solver, and real Icarus Verilog + Yosys tool checks (`10/10 pass@1` on built-in benchmarks).
- **[Apache TVM Hardware Kernel Optimization](https://github.com/nithin-2530/tvm-hardware-kernels)** - Manual TensorIR (`s_tir`) scheduling, custom grid-search tile tuning, and `Dense + Bias + ReLU` operator fusion on AVX2 CPUs (`144.26 GFLOPs`, `71.5x` speedup over default).
- **[Industrial Systems Alarms Analyzer](https://github.com/nithin-2530/Industrial-Systems-Alarms-Analyzer)** - Python/Flask time-series alarm anomaly detection (rolling/FFT features, Isolation Forest) and Plotly PCA web app built during my summer internship at IGCAR.
- **[Cut-Through NASDAQ ITCH-5.0 Hardware Order Book & Risk Gate](https://github.com/nithin-2530/itch50-tick-to-trade)** - Streaming SystemVerilog tick-to-trade pipeline: 64-bit MoldUDP64 deframer, 4-way BRAM order table with 1-cycle RAW forwarding, 8-level book, and AXI4-Lite risk gate (10-cycle latency, SymbiYosys + Xilinx `xc7` synthesis).
- **[180nm Streaming Genome Sketching ASIC](https://github.com/vkdati/genome-sketch-rtl-to-gds)** - Multiplier-free ntHash-32 and 4-bank HyperLogLog design in Verilog, verified bit-accurately and taken through a DRC-clean 0.61 mm² RTL-to-GDSII layout (Yosys + OpenROAD).
- **[AXI4-Lite to APB4 Bridge & Formal Verification](https://github.com/nithin-2530/axi4lite-apb-bridge)** - Parameterized SystemVerilog bridge handling skewed AW/W arrivals and APB4 wait states, verified with a 529-transaction testbench, SymbiYosys k-induction proofs, and injected protocol faults.
- **[STM32F4 DMA Telemetry Firmware](https://github.com/nithin-2530/stm32-zero-copy-dma-telemetry)** - Bare-metal STM32F4 circular RX DMA (`HT` + `TC` + `IDLE`), Bip-Buffer TX DMA chaining, COBS+CRC16 framing, and host C peripheral simulator with multithreaded stress tests.
- **[Audio Noise Cancellation on Zynq-7020](https://github.com/nithin-2530/Audio-Noise-Cancellation-HW-SW)** - Partitioned an NLMS adaptive filter between ARM and custom Vivado HLS IP, keeping filter state in BRAM to avoid AXI overhead (14.2x speedup over ARM).

Contact: [b23ee1030@iitj.ac.in](mailto:b23ee1030@iitj.ac.in) · [LinkedIn](https://linkedin.com/in/nithin-rohit-aa7069288)
