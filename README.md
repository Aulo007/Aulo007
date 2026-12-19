<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Aulo Cezar. Electrical engineering, IFBA, Vitória da Conquista, Bahia, Brazil. A stem plot of a simulated PI step response settling on its setpoint.">
</picture>

Most of what I build is a feedback loop. Some of them run at 50 Hz on an 8-bit microcontroller with no operating system. Others train open-weight models on rewards a program can check (RLVR), with the checks running in a sandbox. I also work on CAD-BIM tooling that people and AI agents edit together.

Hugging Face: [Eirwyn007](https://huggingface.co/Eirwyn007)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/loop-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/loop-light.svg">
  <img src="./assets/loop-light.svg" width="100%" alt="Block diagram of one negative feedback loop labelled twice. Motor controller: setpoint, PI with SIMC tuning, motor and driver, shaft speed, speed feedback at 50 Hz. Post-training: task, Offline GRPO, open-weight model, completion, sandboxed verifier.">
</picture>

<sub>The same loop with two different plants: a motor on an ATmega328P and a language model under post-training.</sub>

## Selected work

**[OpenConstructionDesign](https://github.com/Aulo007/OpenConstructionDesign)**<br>
An open-source CAD-BIM editor where a person and an AI agent share the same 144 modeling tools, from the desktop app, the browser, a CLI or an MCP server. It reads and writes IFC and connects to ERP systems.<br>
<sub>TypeScript · MCP · IFC</sub>

**[halo](https://github.com/Aulo007/halo)**<br>
Post-training workflows for open-weight coding and multimodal models, using verifiable rewards and Offline GRPO. Built on White Circle Halo.<br>
<sub>Python · PyTorch · vLLM</sub>

**[z-domain-motor-control](https://github.com/Aulo007/z-domain-motor-control)**<br>
A bare-metal `50 Hz` digital PI speed controller for the ATmega328P that fits in `731 B` of SRAM, with an exact ZOH IIR filter, Skogestad SIMC tuning and a `-20 %/s` soft stop. The browser side identifies 1 to 3 pole `G(z)` models over Web Serial in `float64` (OE-LM). Steady-state error is `0.006 RPM`, and the fit holds at `R² = 0.9991` up to `243.3 RPM`.<br>
<sub>C++11 · Web Serial · JavaScript</sub>

**Embedded and telemetry**<br>
Bare-metal C on the RP2040: a [weather station with a web interface](https://github.com/Aulo007/Estacao-Meteorologica-com-Interface-Web), a [LoRa transmitter](https://github.com/Aulo007/Transmissor_Lora) for radio telemetry, and an [IMU data logger](https://github.com/Aulo007/IMU_DataLogger).<br>
<sub>C · RP2040 · LoRa</sub>

## Stack

<dl>
  <dt>Post-training and inference</dt>
  <dd>PyTorch, Transformers, PEFT / LoRA, Offline GRPO / RLVR, vLLM, White Circle Halo</dd>
  <dt>Agent systems and sandboxes</dt>
  <dd>Linux <code>bubblewrap</code>, Modal gVisor, Baseten Sandboxes, MCP, Docker, TypeScript, Python</dd>
  <dt>Control and bare metal</dt>
  <dd>C / C++11, ATmega328P, RP2040, PlatformIO, Web Serial, SymPy, <code>python-control</code></dd>
</dl>

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-light.svg">
  <img src="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-light.svg" width="100%" alt="Contribution graph for the last year, with a snake moving across the cells.">
</picture>
