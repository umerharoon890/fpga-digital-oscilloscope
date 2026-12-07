# FPGA digital oscilloscope

For my digital system design project, I used Verilog to capture what happens immediately before and after a trigger. The capture logic joins 320 samples before the trigger with 320 after it, so an edge appears in context on a 640 × 480 VGA display. The acquisition path carries four 12-bit inputs; a fifth **display trace** can show a calculation on two of them.

![VGA writer waveforms from my ModelSim presentation](docs/media/modelsim-vga.png)

[Browse the Quartus source](quartus/) · [Code walkthrough](docs/design.md) · [RTL and simulation gallery](docs/gallery.md) · [Watch the 9-second presentation excerpt](docs/media/presentation-excerpt.mp4)

## How it works

| Stage | What the RTL does |
| --- | --- |
| Acquire | The serial ADC state machine selects channels, shifts in 12 bits at a time and packs four channel slots into one 48-bit word. |
| Select a time base | A programmable divider passes one accepted sample per interval and applies backpressure when a kept sample cannot move forward. |
| Capture | A selectable threshold detects a rising or falling edge, or compares pulse duration with a configured width. Two RAM buffers retain the history around the event. |
| Display | The VGA writer reads a captured column at a time, scales and offsets the traces, and writes pixels into a framebuffer. |

**Target in the supplied project:** Cyclone V, device `5CSEMA5F31C6`, top entity `DE1_SoC_Computer`. The Quartus project and pin assignments are for the DE1-SoC design. Check the board and pinout before using any other Cyclone V kit.

## Open the engineering project

1. Open [DE1_SoC_Computer.qpf](quartus/DE1_SoC_Computer.qpf) in Quartus Prime with Cyclone V support. The archived build records **20.1.1 Lite**; the Platform Designer subsystem descriptions reference 15.x IP, including University Program video/ADC components.
2. Open [Computer_System.qsys](quartus/Computer_System.qsys) in Platform Designer with the project directory on its IP search path. Install the compatible IP catalog, resolve any version prompts and generate **Verilog synthesis HDL** into the default `Computer_System/synthesis/` location. The project references the generated `Computer_System.qip`.
3. Run Analysis & Synthesis, then the fitter, timing analysis and assembler if you intend to use the board. There is **no programming image** in this repository.

The larger working tree’s saved summary reports successful **analysis and synthesis** on 14 May 2025, 20:26. A smaller deliverable from 20:04 failed on undeclared top-level HPS ports. This repository uses the later project. The old summary is evidence for that stage only: a full place-and-route, timing closure, and a physical board run have not been reproduced here.

The source archive includes generic board examples, but does not identify a matching oscilloscope HPS control application. The HDL accepts configuration through the HPS PIO and has reset defaults; the upstream design documents its separate HPS software. See [source notes and credits](docs/design.md#credits-and-source-notes).

## Coursework

Muhammad Umer Haroon · Digital System Design (EE-421), NUST.

Portfolio editions: [Technical report](docs/coursework/report.pdf) · [Presentation](docs/coursework/presentation.pdf) · [Project proposal](docs/coursework/proposal.pdf)
