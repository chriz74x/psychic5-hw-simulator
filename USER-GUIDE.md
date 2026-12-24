# Psychic 5 HW Simulator — User Guide

For the v1.2 interface.

[Download the latest release](https://github.com/chriz74x/psychic5-hw-simulator/releases/latest) · [Hands-on experiments](EXPERIMENTS.md) · [Project README](README.md)

## 1. Start the simulator

1. Download the package for your operating system. Extract the ZIP, or copy all contents of the DMG to a writable folder.
2. Place your own **World version** of `psychic5.zip` in the empty `roms` folder next to the executable or macOS app bundle. Keep it zipped.
3. Launch Psychic 5 HW Simulator. The default configuration is **FAST** for all eight execution domains and **Realtime** on.
4. Wait for the arcade screen. In the normal workspace, **Run** starts or pauses the board; **HOLD RESET** resets it when held and released while running. The monitor can be rotated 90 or 270 degrees.

The original ROMs are not included.

## 2. Simulator interface

![Normal layout with VIDEO PCB, arcade screen and EPROM selected](images/guide/inspect-board.webp)

- **Top:** execution modes, simulated time, run/reset and timing. The eight domains are CLOCK, CPU, FG (foreground), BG (background), SPRITE, MIXER, INPUT and AUDIO.
- **Left:** CPU PCB and VIDEO PCB, component selection, search and domain filters.
- **Centre:** arcade monitor, JAMMA controls, DIP switches and a digital Probe trace.
- **Right:** Inspect, where a part's package, pins, actions and internal logic can be examined.

A PCB is a printed circuit board. An IC (integrated circuit) is a chip with numbered metal terminals, called pins or legs. A **net** is an electrical connection joining terminals; one or more outputs can drive it, and inputs read its state. Pins marked NC have no original board connection. A bus is a group of related signals, such as the address or data lines of a memory chip.

| Mark | Colour | Meaning |
| --- | --- | --- |
| H | Red | High (logic 1). |
| L | Blue | Low (logic 0). An active-low signal can be asserted at L. |
| P | Yellow | Observed signal transition. |
| Z | Gray | Floating or high impedance. No active drive; the connection may still be physically present. |
| Contention | Amber / yellow outline | Conflicting drivers. Signal Flow also marks multiple active drivers in amber, even when they agree; no unique direction is assumed. |
| Selected / Probe | Cyan accents or marked outline | Selection, traced path or attached probe, depending on context. |
| Fault | Marker or badge | A physical intervention is present. The pin actions and active-interventions list identify it. |

An isolated output can still have an internal H/L drive. It cannot deliver that drive to the disconnected PCB track. A floating **input** may be interpreted by its IC as 0 or 1.

## 3. Arcade controls and DIP switches

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 directions |
| Z / X | Player 1 buttons 1 / 2 |
| 5 / 6 | Coin 1 / 2 |
| 1 / 2 | Player 1 / 2 Start |
| 9 | Service |

The normal interface has on-screen cabinet controls, including TEST, and player controls. Direction, action and Start mouse buttons are momentary: release the mouse, or move off the button, to release that contact. Click outside the component search field to re-enable keyboard shortcuts.

### DIP switch banks

![DIP switch banks](images/guide/native/dip-banks.webp)

![Decoded configuration and switch meanings](images/guide/native/dip-settings.webp)

1. Click **DIP1 / DIP2** below the monitor.
2. Each bank has eight numbered switches. ON closes the contact (up); OFF opens it (down).
3. The Inspect panel tells you which combination is selected. Change a single switch at a time.
4. For example, DIP1 switch 3 ON disables **demo sound** in attract mode. Switch it back OFF to restore the normal setting.
5. Reset or restart the game if a setting is only read at startup.

The settings table in Inspect is the reference for lives, difficulty, cabinet, flip screen, coinage and other options.

## 4. Component inspection

- Pick **CPU PCB** or **VIDEO PCB**.
- **Board:** logical placement. Tiles are coloured by domain.
- **List:** compact list. Use **Find component / net** to search, e.g. `V_Upos_5F`, `U7` or `V.CLK6M`. A prefix of `C_` means CPU PCB and `V_` means VIDEO PCB.
- **Physical PCB:** photographic placement. Scroll or use + / - to zoom, drag to pan, and press **Fit** to reset the camera. **Expand** provides more space.
- Parts whose positions have not been established are placed in the unmapped lane.

![Physical CPU PCB view, including unmapped lane](images/guide/physical-pcb.webp)

*Colours identify the hardware domains.*

Click a component. In **Inspect**, the DIP drawing displays the notch, package number, pin functions and states. Select **Logic** to see functional units where a supported internal logic map exists. For complex parts, such as Z80s, EPROMs and YM2203s, the diagram groups pins by function.

## 5. Execution modes

| Mode | When to use it |
| --- | --- |
| FAST | Playing the game or reaching the desired screen at normal speed. Internal pin snapshots can be incomplete or stale. |
| PIN | Inspecting live terminal states and fault injection. Can be substantially slower on a busy board. |

The domains can be selected independently. For live inspection, select the relevant domain's **PIN** button. In Signal Flow, **Use PIN** requests PIN for the observed network and its applicable domains. **Live PIN** indicates active pin-level observation.

A physical intervention automatically brings its affected domain(s) into PIN. A component or net may be shared by multiple domains. **Return to FAST** (in Signal Flow or the applicable Logic controls) requests accelerated execution. If a fault prevents that request the UI reports `PIN active: fault present`.

After an experiment, repair the intervention first, then return affected domains to FAST. For a clock trace, keep CLOCK in PIN while observing it. If clock animation stops in FAST, select PIN again and advance time.

## 6. Pin actions and fault injection

In the normal Inspect view, click a numbered DIP or Logic terminal to open **Pin actions**. In the Signal Flow PCB map, a direct pin click traces the net without opening the popup; in that workspace's right-hand DIP or Logic tab, a pin click both selects/traces the connected signal and opens Pin actions.

![Two inverter units with an unrelated pin intervention](images/guide/native/unused-pin.webp)

*One unused output is forced low while the clock output remains connected. The selected inspection terminal and the Follow seed need not be the same.*

![5F EPROM with a jumper from A5 to VCC](images/guide/native/jumper.webp)

*The package and active-intervention list identify the jumper endpoints.*

| Action | Simulated physical effect |
| --- | --- |
| Lift | Isolate the package leg from its original board connection. |
| To GND | Force a low logic state. |
| To VCC | Force a high logic state. |
| Jumper A / Jumper B | Select the two endpoints of a virtual wire. Choose A first, then B on another terminal. |
| Cut trace / Mend trace | Open or restore the selected terminal's board branch. Other pads remain connected. |
| Remove component / Refit component | Disconnect or reconnect the entire component model. |
| Repair pin | Remove interventions on that terminal, including a jumper touching it. |
| Repair component | Restore the selected part and its interventions. It does not remove unrelated faults elsewhere. |
| Remove jumper | Remove the installed bench wire. Cancel jumper A abandons an unfinished first endpoint. |

To force **only the isolated leg**, use **Lift first**, then **To GND** or **To VCC**. If the leg is still seated, the connected net can be affected, including other chips. The two force levels are mutually exclusive. One jumper can be installed at a time. A jumper between two seated pins may join their nets.

Use these tests **only in the simulator**. Do not copy virtual shorts or direct connections to a powered physical PCB.

## 7. Logic probe

1. Enable PIN for the observed domain.
2. Open Pin actions on a pin and click **Probe**. The Probe panel in the normal layout displays the part reference, pin number and function.
3. Watch the short sampled digital history. The pin marker and active intervention/probe list identify which pin is connected.
4. For a slow manual input, compare its current H/L state as well as the trace. The history is finite and a slow button press may fall outside the visible history.
5. To stop observing, use **Unprobe** on the observed terminal; attaching to another pin changes the selected probe.

![Probe close-ups of COIN1 input in two states](images/guide/native/coin-probe.webp)

*COIN1 input: idle high and held low using To GND.*

The probe displays sampled logic states; transitions between samples may be missed. Experiment 1 demonstrates an active-low cabinet input; experiments 2–4 show what an intact or broken clock looks like.

## 8. Signal Flow

![Signal Flow with Component Logic and detached monitor](images/guide/flow-logic-detached.webp)

*VIDEO PCB: downstream tracing from V_U38 pin 9, depth 2, with Component Logic View and detached monitor.*

1. Click **Signal Flow** in the board panel. Select the CPU or VIDEO PCB.
2. Zoom to a pin and click it, or click a chip and choose a terminal from the right-hand **Signal** pin picker. Use the domain buttons to dim unrelated areas. Filtering affects only the display.
3. Choose a view:
   - **Trace Net / Logic State:** shows the connected endpoints on the selected net, with driver and receiver symbols. A single active driver can establish direction; a floating or contended net does not have a unique live directional flow.
   - **Signal Activity:** displays observed changes of the selected signal.
   - **Bus view:** if the selected network is a recognised indexed address/data bus, the panel shows its bits and hex value. X means an unresolved hex digit (Z, contention or missing bit). Click a bit to inspect its net.
4. Press **Use PIN** and advance time. Use **Slow motion** for the most readable transitions. A static line or endpoint highlight does not necessarily mean a signal is changing.
5. Select another pin to trace a different network. A previously unconnected pin can be inspected without replacing a valid existing trace seed.
6. Where a selected net reaches a real inter-board connector, a badge such as `-> CPU PCB` identifies the other board. Change board selector to continue inspecting the matching connection.

![Close-up of the recognised foreground address bus](images/guide/native/bus.webp)

![Examples of sampled Signal Activity and FAST status](images/guide/native/activity.webp)

*Signal Activity for A5 and the 12 MHz and 6 MHz clocks.*

Coloured paths represent netlist connections.

### Time controls

| Control | Effect |
| --- | --- |
| Real time | Target normal emulated speed. PIN may run more slowly. |
| Slow motion | 120 ticks = 1 microsecond per UI refresh; observed domains and CLOCK are normally put in PIN unless explicitly overridden. |
| Pause | Stop advancing simulated time for inspection. |
| Clock step | While paused, advance to the next scheduled oscillator edge (12 or 5 MHz). |

## 9. Follow Signal and Component Logic View

**Trace Net** stops at the electrical network. **Follow Signal** goes further: it expands known input-to-output logical dependencies in supported chips, using Upstream (towards sources) or Downstream (towards possible destinations).

1. Choose **Follow Signal**, direction and Depth (1–8 package stages, start with 2).
2. Observe the dashed cyan dependencies, stage markers S1–S8 and terminal markers T.
3. Choose **Signal**, **DIP**, or **Logic** in the right-hand panel.
4. In Logic, the selected unit and path are highlighted in cyan; click an output to start tracing from its network. The existing camera, direction and depth are retained.
5. Use Pin actions directly from the DIP/Logic terminals to introduce or repair a fault.

![Logic view of the second U38 flip-flop before and after a D2 fault](images/guide/native/divider.webp)

*Compare the original feedback input with the isolated input held at GND. The detailed explanation is in [experiment 4](EXPERIMENTS.md#4-follow-a-clock-through-a-flip-flop).*

High-impedance/isolated branches and unsupported complex ICs can end the path. Dashed lines show logical dependencies; animated pulses indicate observed PIN transitions.

## 10. Detachable monitor

- Click **Detach monitor** next to the rotation controls. On macOS and Windows the monitor opens in a native separate window that can be moved and resized.
- In Signal Flow, detaching frees the right column for DIP and Logic.
- Click **Attach monitor** in the main window, **Attach** in the detached window, or close the detached window to dock it again.
- Click the Signal Flow toggle again to return to the ordinary workspace.

## Hands-on experiments

[Open the illustrated experiments](EXPERIMENTS.md) for practical circuit inspection and fault injection.
