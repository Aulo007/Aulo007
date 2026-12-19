<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Aulo Cezar (@Aulo007). Embedded systems and microcontrollers; systems programming in C, C++, Rust and Python; web interfaces and AI tooling. Electrical Engineering, IFBA, Vitória da Conquista, Brazil.">
</picture>

I mostly build embedded systems: bare-metal firmware for the RP2040 and ATmega328P, sensor telemetry over LoRa and MQTT, and the browser interfaces that talk to the boards. I program in **C, C++, Rust and Python**, with TypeScript for web tools. Outside hardware I work on an open-source CAD-BIM editor and on post-training open-weight models.

Hugging Face: [Eirwyn007](https://huggingface.co/Eirwyn007)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg">
  <img src="./assets/pillars-light.svg" width="100%" alt="Three areas. Embedded and microcontrollers (main focus): bare-metal C, C++ and Rust on RP2040 and ATmega328P, LoRa, MQTT, sensors. Web interfaces and tooling: browser UIs for hardware, CAD-BIM, TypeScript, Web Serial. AI and systems engineering: Python, PyTorch, vLLM, RLVR and GRPO post-training, sandboxes.">
</picture>

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Embedded systems and RP2040 telemetry</b><br>
      Bare-metal C and C++ on the RP2040 (Raspberry Pi Pico, BitDogLab): a
      <a href="https://github.com/Aulo007/Estacao-Meteorologica-com-Interface-Web">weather station with a live web interface</a>,
      a <a href="https://github.com/Aulo007/Transmissor_Lora">LoRa transmitter</a>,
      an <a href="https://github.com/Aulo007/IMU_DataLogger">IMU data logger</a>,
      a <a href="https://github.com/Aulo007/Balanca-com-celula-de-carga">load-cell scale</a>
      and <a href="https://github.com/Aulo007/Atividade_MQTT">MQTT telemetry</a>.<br>
      <code>C</code> <code>C++</code> <code>RP2040</code> <code>LoRa</code> <code>MQTT</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Aulo007/OpenConstructionDesign"><b>OpenConstructionDesign</b></a><br>
      Open-source CAD-BIM editor for the browser, desktop and CLI. People and AI agents work through the same 144 modeling tools, over MCP too, with IFC import/export and ERP integration.<br>
      <code>TypeScript</code> <code>Web</code> <code>MCP</code> <code>IFC</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Aulo007/halo"><b>halo</b></a> · <a href="https://huggingface.co/Eirwyn007">Eirwyn007 on Hugging Face</a><br>
      Post-training for open-weight coding and multimodal LLMs with verifiable rewards (RLVR, Offline GRPO), vLLM inference and sandboxed verification of generated code.<br>
      <code>Python</code> <code>PyTorch</code> <code>vLLM</code> <code>Sandboxes</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Aulo007/z-domain-motor-control"><b>z-domain-motor-control</b></a><br>
      Bare-metal ATmega328P speed controller running at 50 Hz in 731 B of SRAM, with a browser UI over Web Serial that identifies <i>G(z)</i> models in <code>float64</code>.<br>
      <code>C++11</code> <code>ATmega328P</code> <code>Web Serial</code> <code>JS</code>
    </td>
  </tr>
</table>

## Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | C, C++, Rust, Python, TypeScript |
| **Embedded and microcontrollers** | RP2040 / Pico SDK, ATmega328P, PlatformIO, CMake, LoRa, MQTT, sensor telemetry, hardware-in-the-loop |
| **Web interfaces and tooling** | TypeScript, JavaScript, HTML / CSS, Canvas and SVG, Web Serial, MCP, IFC |
| **AI and systems engineering** | PyTorch, Transformers, PEFT / LoRA, Offline GRPO / RLVR, vLLM, Linux `bubblewrap`, Modal gVisor, Docker |

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-light.svg">
  <img src="https://raw.githubusercontent.com/Aulo007/Aulo007/output/github-contribution-grid-snake-light.svg" width="100%" alt="Contribution graph for the last year, with a snake moving across the cells.">
</picture>
