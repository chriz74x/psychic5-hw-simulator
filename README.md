# Psychic 5 HW Simulator

A hardware-level simulator of the original Jaleco Psychic 5 arcade PCB (1987), developed as an interactive virtual electronics laboratory and diagnostic bench.

## Download

[Download the latest release](https://github.com/chriz74x/psychic5-hw-simulator/releases/latest)

## What's new in v1.2

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.2-signal-flow.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.2-signal-flow.webp" alt="Psychic 5 HW Simulator v1.2 - Signal Flow, Component Logic View and detached arcade monitor" width="1000"></a>

*Live downstream signal tracing from the 74LS74 clock divider on the VIDEO PCB, with synchronised Component Logic View and a detached arcade monitor running in slow motion.*

- **Signal Flow:** interactive visualisation of electrical signals across the CPU and VIDEO PCBs, with directional connections and cross-board navigation.
- **Signal Activity:** visual representation of observed signal transitions in PIN mode.
- **Follow Signal:** upstream and downstream tracing with configurable depth from 1 to 8 component stages.
- **Component Logic View:** internal logic gates and functional blocks, with live terminal states and synchronised signal tracing.
- **Interactive pin actions:** direct access to fault injection, probes and repair from DIP and Logic views.
- **Simulation timing controls:** real-time execution, slow motion, pause and clock stepping.
- **Detachable monitor:** independent native arcade monitor window on macOS and Windows.
- **New application icon:** PCB-inspired artwork integrated into both platform binaries.
- **Expanded user guide:** step-by-step instructions for circuit inspection, fault injection, signal tracing and simulator controls, included in the distribution packages.

Signal Flow displays logical connections rather than physical copper routing. Animated pulses represent observed PIN-mode transitions. FAST-mode internal pin states may be stale.

## Project origin

The idea for this project came from a faulty Psychic 5 bootleg PCB in my collection. I wanted to investigate a graphical fault associated with A5 of the foreground graphics EPROM, located at position 5F on the original PCB.

By lifting its A5 address pin (pin 5) and connecting it to VCC (pin 28) inside the simulator, I was able to reproduce the graphical corruption I observed on my physical arcade board.

The goal is to reproduce the behaviour of its hardware and provide an interactive environment for circuit analysis, experimentation and fault diagnosis.

## Simulator interface

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-video-inspect.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-video-inspect.webp" alt="Psychic 5 HW Simulator v1.0 - VIDEO PCB and foreground EPROM inspection" width="800"></a>

*VIDEO PCB logical layout, arcade monitor, domain controls and the 27256 foreground EPROM at 5F selected for inspection. In FAST mode, internal pin states may be stale; select PIN for live electrical signals.*

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-cpu-dip.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-cpu-dip.webp" alt="Psychic 5 HW Simulator v1.0 - CPU PCB and DIP switch configuration" width="800"></a>

*CPU PCB logical layout, arcade monitor, interactive DIP switch banks and decoded switch configurations.*

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-physical-pcb.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-physical-pcb.webp" alt="Psychic 5 HW Simulator v1.0 - Physical CPU PCB placement" width="800"></a>

*Physical CPU PCB view, based on board photographs. Components with unverified placement are shown separately in the unmapped area.*

## Real hardware fault reproduction

The investigation began by comparing the behaviour of the faulty bootleg board with controlled address-line fault experiments. The A5 stuck-high hypothesis reproduced the characteristic repeated and corrupted foreground text.

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/a5-preliminary-diagnosis.png?v=2"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/a5-preliminary-diagnosis.png?v=2" alt="Preliminary A5 diagnostics - MAME comparison and photograph of the real faulty PCB" width="900"></a>

*Preliminary diagnostic comparison in MAME: normal output, VRAM A1 forced low, foreground EPROM A5 forced high and the actual bootleg PCB output (right). This image predates the native simulator.*

The same A5-high fault was subsequently reproduced through the native simulator's virtual pin and jumper controls. Reproducing the same graphical corruption strongly suggests a stuck-high condition on the foreground EPROM A5 address line. However, this hypothesis has not yet been verified through electrical measurements on the physical bootleg PCB.

## Simulation architecture

The simulator models the original arcade hardware using two complementary execution modes:

- **PIN:** electrical simulation at component and terminal level, including logic states, floating signals, bus contention and signal propagation.
- **FAST:** optimised functional simulation designed for real-time execution.

The hardware is divided into eight independently selectable domains: CLOCK, CPU, FG, BG, SPRITE, MIXER, INPUT and AUDIO.

Individual domains can be switched between PIN and FAST modes. Introducing a physical intervention automatically returns the affected domain to PIN mode, allowing the effects of the fault to be observed through the simulated circuit.

## Features

- Native application for macOS and Windows.
- Real-time execution in FAST mode.
- Independent PIN/FAST execution domains.
- Interactive CPU and VIDEO PCB layouts.
- Logical placement, physical placement and component list views.
- Interactive IC package and pinout inspection.
- Live electrical pin states in PIN mode.
- Signal probes and digital oscilloscope.
- Pin lifting and signal disconnection.
- Virtual jumpers between component terminals.
- Forced logic levels through GND and VCC connections.
- Component removal and repair.
- Original Z80 program execution.
- Foreground, background, sprite and video mixer simulation.
- Dual YM2203 FM and SSG audio simulation.
- JAMMA arcade controls.
- Interactive DIP switch configuration.

## Educational purpose

The simulator can also be used to explore digital electronics and understand how arcade hardware works.

## Installation

1. Download the package for your operating system.
2. Extract the ZIP, or copy the contents of the DMG to a writable folder.
3. Place your legally obtained `psychic5.zip` (World version) inside the `roms` folder next to the executable or macOS application bundle.
4. Launch Psychic 5 HW Simulator.

No original game ROMs are included.

## Keyboard controls

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 movement |
| Z | Button 1 |
| X | Button 2 |
| 1 | Player 1 Start |
| 2 | Player 2 Start |
| 5 | Coin 1 |
| 6 | Coin 2 |
| 9 | Service |

Arcade controls and DIP switches are also accessible directly from the graphical interface.

## Credits

- **Development:** [@chrzx74](https://x.com/chrzx74) (X)
- **Schematics and FPGA Verilog reference:** @RCAVictorCo ([ika-musume](https://github.com/ika-musume))
- **Pin-level simulation engine:** Salvatore Sanfilippo / antirez
- **Z80 CPU core:** Andre Weissflog / floooh
- **Graphics, window management and audio:** Sokol
- **Graphical user interface:** Nuklear
- **FM synthesis reference:** ymfm / Aaron Giles

Psychic 5 was originally developed and released by Jaleco in 1987.

## Distribution and licenses

Psychic 5 HW Simulator is distributed in precompiled binary form.

Third-party software retains its respective licenses. Full license notices are included in the distribution packages.

Original game ROMs are not distributed with this project.

This is an independent hardware simulation, preservation and educational project, not affiliated with or endorsed by Jaleco.
