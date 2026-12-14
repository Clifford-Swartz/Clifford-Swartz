# Clifford Swartz

**Applied AI, Silicon Digital Twins & LLM Inference Systems**  
B.S.E. Electrical Engineering · Los Angeles, CA · [cliffordswartz1@gmail.com](mailto:cliffordswartz1@gmail.com)

8+ years in semiconductors and applied AI—building production multi-agent systems, cycle- and silicon-validated virtual hardware platforms, local LLM runtimes, and native developer tooling across Rust, Python, C/C++, and TypeScript.

---

### Silicon Digital Twins, Robotics & Bare-Metal Firmware

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[peripheral-pretender](https://github.com/Clifford-Swartz/peripheral-pretender)** | C#, C, Python, Renode `tlib`, QEMU, SPICE, MCP | Digital twin verified across **3,196 / 3,196 active Microchip silicon parts (20 ISAs)**, 840 Gerber-rendered dev boards, and 149 MikroE Clicks. Combines Renode 1.17 + 6 custom `tlib` CPU cores with QEMU 11.1 deterministic replay, SPICE co-simulation, logic-analyzer timeline, VS Code extension, and MCP bench tools. |
| **[faze4-digital-twin](https://github.com/Clifford-Swartz/faze4-digital-twin)** | Python, C, Three.js, Web Bluetooth, CAN | Browser digital twin for a 6-DOF robot arm with live encoder-driven joint tracking and Web Bluetooth teleoperation over a SAME70 CAN bridge to ODrive S1. Zero-dependency single-file server. |
| **[AM32-microchip](https://github.com/Clifford-Swartz/AM32-microchip)** & **[bootloader](https://github.com/Clifford-Swartz/AM32-bootloader-microchip)** | Embedded C, ARM Cortex-M | Bare-metal AM32 ESC motor-control firmware and 4 KB single-wire bootloader ports for PIC32CM / SAM microcontrollers. |
| **[curiosity-nano-circuitpython](https://github.com/Clifford-Swartz/curiosity-nano-circuitpython)** | C, Python, Zephyr | CircuitPython 11 board ports for SAM E51 & PIC32CM JH01 Curiosity Nano + zero-dependency Explorer board peripheral drivers. |
| **[zephyr-bsp-copilot](https://github.com/Clifford-Swartz/zephyr-bsp-copilot)** | Zephyr RTOS, C, Agent Specs | Specification-driven coding-agent harness and constraints playbook for MCU board/SoC bring-up in Zephyr RTOS. |

### Agentic Developer Tooling, LLM Inference & Model Distillation

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[jac-rs](https://github.com/Clifford-Swartz/jac-rs)** | Rust (`egui` / `wgpu`), MCP | Native GPU-accelerated desktop AI & EDA workbench: multi-model coding agents, MCP tool orchestration, computer-use, schematic/PCB/simulation views, and remote pairing. |
| **[jac-llm-server](https://github.com/Clifford-Swartz/jac-llm-server)** | C/C++, `llama.cpp` | Custom `llama-server` inference runtime featuring `pmem-tier` memory tiering and `TurboQuant` KV-cache compression for long-context local execution. |
| **[platos-key](https://github.com/Clifford-Swartz/platos-key)** | Python, GGUF, BF16 LoRA | 3-Pass Orthogonal Procrustes manifold distillation and surgical BF16 LoRA GGUF patching for looped Mixture-of-Experts models (`Inkling-2-Mini-Plato`). |

### Scientific Computing, Formal Verification & Graph Systems

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[cyto-zstack](https://github.com/Clifford-Swartz/cyto-zstack)** | Python, Safetensors | Bounded-error 3-tier volumetric cytopathology Z-stack container (`.czs`), dual-scale physical-µm ML Cell-Packs, and zero-dependency out-of-core streamers across 9 clinical WSI scanner formats. |
| **[formalgen-registry](https://github.com/Clifford-Swartz/formalgen-registry)** | Python, Lean 4 | Open-access, Lean 4-verified physical mechanism registry built on MIT LAMM FormalGen. |
| **[provenance](https://github.com/Clifford-Swartz/provenance)** | TypeScript, Next.js, MCP | Zero-key EVM fund-flow graph intelligence platform with address entity profiling and an autonomous graph-driving AI analyst. |
