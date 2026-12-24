# Psychic 5 HW Simulator

A hardware-level simulator of the original Jaleco Psychic 5 arcade hardware (1987), designed as an interactive virtual electronics laboratory and diagnostic bench.

## Download

[Download the latest release](https://github.com/chriz74x/psychic5-hw-simulator/releases/latest)

## Documentation

- [Illustrated User Guide](USER-GUIDE.md) — installation, simulator controls and circuit inspection.
- [Hands-on Hardware Experiments](EXPERIMENTS.md) — 12 illustrated experiments covering signal tracing, fault injection and circuit behaviour.

The illustrated user guide is included in the distribution packages.

## What's new in v1.2

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.2-signal-flow.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.2-signal-flow.webp" alt="Psychic 5 HW Simulator v1.2 - Signal Flow, Component Logic View and detached arcade monitor" width="1000"></a>

*Downstream signal tracing from the 74LS74 clock divider on the VIDEO PCB, with Component Logic View and a detached arcade monitor running in slow motion.*

- **Signal Flow:** interactive signal tracing across the CPU and VIDEO PCBs, including cross-board connections.
- **Signal Activity:** display of observed signal transitions in PIN mode.
- **Follow Signal:** upstream and downstream tracing with configurable depth from 1 to 8 component stages.
- **Component Logic View:** internal logic gates and functional blocks with live terminal states and synchronised signal tracing.
- **Interactive pin actions:** fault injection, probes and repair directly from DIP and Logic views.
- **Timing controls:** real-time execution, slow motion, pause and clock stepping.
- **Detachable monitor:** separate native arcade monitor window on macOS and Windows.
- **New PCB-inspired application icon.**

Signal Flow displays logical connections, not physical copper routes. Animated pulses represent observed PIN-mode transitions.

## Simulation architecture

Two complementary execution modes:

- **PIN:** digital simulation at component and terminal level, including logic states, floating signals, bus contention and signal propagation.
- **FAST:** optimised functional simulation for real-time execution. Internal pin states can be incomplete or out of date.

The eight hardware domains — CLOCK, CPU, FG, BG, SPRITE, MIXER, INPUT and AUDIO — can be switched independently between PIN and FAST. Introducing a physical intervention automatically switches the affected domains to PIN.

## Features

- Native application for macOS and Windows.
- Independent PIN and FAST execution domains.
- Interactive CPU and VIDEO PCBs, with logical layout, photographic placement and component list views.
- IC package, pinout and internal logic inspection.
- Live terminal states, signal tracing, bus inspection and sampled digital logic probes.
- Pin lifting, trace cutting, virtual jumpers and forced logic levels through GND and VCC.
- Component removal, refit and repair.
- Original Z80 program execution.
- Foreground, background, sprite and video mixer simulation.
- Dual YM2203 FM and SSG audio simulation.
- JAMMA arcade controls and interactive DIP switch configuration.

## Simulator interface

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-video-inspect.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-video-inspect.webp" alt="Psychic 5 HW Simulator v1.0 - VIDEO PCB and foreground EPROM inspection" width="800"></a>

*VIDEO PCB logical layout, arcade monitor, domain controls and inspection of the 27256 foreground EPROM at position 5F.*

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-cpu-dip.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-cpu-dip.webp" alt="Psychic 5 HW Simulator v1.0 - CPU PCB and DIP switch configuration" width="800"></a>

*CPU PCB logical layout, arcade monitor, DIP switch banks and decoded switch configurations.*

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-physical-pcb.webp"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/v1.0-physical-pcb.webp" alt="Psychic 5 HW Simulator v1.0 - Physical CPU PCB placement" width="800"></a>

*Physical CPU PCB view, based on board photographs. Components without an assigned physical position appear in the unmapped area.*

## Project origin and hardware fault reproduction

I started this project to investigate a graphical fault on a Psychic 5 bootleg PCB in my collection.

Lifting the A5 address pin (pin 5) of the foreground graphics EPROM at position 5F and connecting it to VCC (pin 28) in the simulator reproduces the characteristic repeated and corrupted foreground text visible on the physical PCB.

<a href="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/a5-preliminary-diagnosis.png?v=2"><img src="https://raw.githubusercontent.com/chriz74x/psychic5-hw-simulator/main/images/a5-preliminary-diagnosis.png?v=2" alt="Preliminary A5 diagnostics - MAME comparison and photograph of the real faulty PCB" width="900"></a>

*Diagnostic comparison in MAME: normal output, VRAM A1 forced low, foreground EPROM A5 forced high and the faulty bootleg PCB output (right).*

The matching corruption is consistent with a stuck-high condition on the foreground EPROM A5 address line. Electrical measurements on the physical PCB are still required to confirm the cause.

## Installation

1. Download the package for your operating system.
2. Extract the ZIP or copy the contents of the DMG to a writable folder.
3. Place your legally obtained `psychic5.zip` (World version) in the `roms` folder next to the executable or macOS app bundle. Keep the archive zipped.
4. Launch Psychic 5 HW Simulator.

Original game ROMs are not included.

## Keyboard controls

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 movement |
| Z | Player 1 button 1 |
| X | Player 1 button 2 |
| 1 | Player 1 Start |
| 2 | Player 2 Start |
| 5 | Coin 1 |
| 6 | Coin 2 |
| 9 | Service |

Arcade controls and DIP switches are also accessible from the graphical interface.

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

Psychic 5 HW Simulator is distributed as precompiled binaries. Third-party software retains its respective licenses. Full license notices are included in the distribution packages.

This is an independent hardware simulation, preservation and educational project, not affiliated with or endorsed by Jaleco.
