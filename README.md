<div align="center">
  <img src="./assets/hero-catppuccin.svg" alt="Aulo Cezar — LLM Post-Training (RLVR / GRPO), Multi-Agent Systems, Embedded C/C++ and Digital Control" width="100%" />
</div>

<br />

I build systems that connect **low-level deterministic control and firmware** with **verifiable LLM post-training (`RLVR` / Offline GRPO)** and **multi-agent tooling**. Based in Vitória da Conquista, Bahia (Electrical Engineering, IFBA), I spend most of my time shipping reproducible C/C++ hardware loops, isolated execution sandboxes, and GPU training harnesses where outputs can be checked mathematically or programmatically.

- **Hugging Face:** [Eirwyn007](https://huggingface.co/Eirwyn007)
- **Focus:** Post-training open-weight coding models, sandboxed code verification, agentic CAD/BIM tooling, and discrete-time embedded control.

<br />

<div align="center">
  <img src="./assets/stack-pipeline.svg" alt="Silicon-to-Frontier systems pipeline: Bare-Metal & Control, Isolated Verification, Agents & CAD Tooling, LLM Post-Training" width="100%" />
</div>

<br />

## Selected work

<div align="center">
  <img src="./assets/projects-bento.svg" alt="Flagship repositories: OpenConstructionDesign, halo, z-domain-motor-control, and RP2040 Weather Station & Telemetry" width="100%" />
</div>

<br />

| Repository | What it does | Stack |
| --- | --- | --- |
| **[`OpenConstructionDesign`](https://github.com/Aulo007/OpenConstructionDesign)** | Open-source CAD-BIM editor where engineers and AI agents edit the same live model with 144 shared tools across desktop, browser, CLI, MCP, and IFC/ERP workflows. | TypeScript · MCP · IFC |
| **[`halo`](https://github.com/Aulo007/halo)** | Post-training and verifiable-reward (`RLVR` / GRPO) workflows for open-weight coding models built on White Circle Halo. | Python · PyTorch · vLLM |
| **[`z-domain-motor-control`](https://github.com/Aulo007/z-domain-motor-control)** | Bare-metal `ATmega328P` PI speed controller (`50 Hz`, `731 B` SRAM) with exact ZOH IIR filtering, Skogestad SIMC tuning, `-20 %/s` soft-stop ramping, and a `float64` Web Serial identifier for 1–3 pole `G(z)` models. | C++11 · Web Serial · JS |
| **[`Estacao-Meteorologica-com-Interface-Web`](https://github.com/Aulo007/Estacao-Meteorologica-com-Interface-Web)** | RP2040 embedded weather station firmware in C with live web telemetry. | C · CMake · RP2040 |
| **[`Transmissor_Lora`](https://github.com/Aulo007/Transmissor_Lora)** · **[`IMU_DataLogger`](https://github.com/Aulo007/IMU_DataLogger)** | Low-level C firmware for LoRa wireless telemetry and IMU sensor data logging. | C · LoRa · Embedded |

## Core stack

| Domain | Tooling |
| --- | --- |
| **LLM post-training & inference** | PyTorch, Hugging Face Transformers, PEFT / LoRA, Offline GRPO / RLVR, vLLM, White Circle Halo |
| **Verification & agentic infra** | Linux `bubblewrap` (`bwrap`), Modal gVisor, Baseten Sandboxes, Python, TypeScript, MCP, Docker |
| **Embedded & digital control** | C, C++11, ATmega328P (`Timer1` / `INT0`), RP2040 SDK, PlatformIO, Web Serial, SymPy, `python-control`, Z-domain identification (ARX / OE-LM), LoRa, MQTT |

## Contribution activity

<div align="center">
  <img src="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-dark.svg" alt="Animated Catppuccin Mocha GitHub contribution snake" width="100%" />
</div>
