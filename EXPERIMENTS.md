# Psychic 5 HW Simulator — Hands-on experiments

[User guide](USER-GUIDE.md) · [Project README](README.md) · [Download](https://github.com/chriz74x/psychic5-hw-simulator/releases/latest)

Explore the Psychic 5 hardware by following signals, manipulating individual pins and introducing faults.

**Before starting:** launch the simulator with the World ROM set, reach attract mode and clear any active interventions. Restore the board after each experiment. Use Slow motion for PIN-intensive operations and reset the game if necessary. Perform these experiments only in the simulator, never on a powered real PCB.

**Component references:** `V_` identifies the VIDEO PCB and `C_` the CPU PCB. Use the search box to locate components by their full reference. In Signal Flow, zoom in on a package or select a component and choose a pin in Signal. Components not assigned a physical position appear in the unmapped lane.

## Choose an experiment

| Topic | What to observe |
| --- | --- |
| [1. COIN1 input](#1-an-active-low-input-coin1) | Active-low input and disconnected buffer output |
| [2. Unused inverter pin](#2-a-fault-that-does-not-affect-a-circuit) | Fault confined to an unused output |
| [3. Clock interruption](#3-interrupt-and-restore-the-clock) | Live clock path, Lift and repair |
| [4. Clock divider](#4-follow-a-clock-through-a-flip-flop) | Follow Signal, D flip-flop and feedback |
| [5. Cut trace](#5-break-one-branch-without-stopping-its-source) | Isolation of a receiving branch |
| [6. Foreground EPROM](#6-a-faulty-eprom-address-reproduce-the-characteristic-foreground-corruption) | Stuck-high and stuck-low A5, virtual jumper |
| [7. Address bus and activity](#7-read-a-bus-not-just-one-bit) | Hexadecimal bus values and signal activity |
| [8. Inter-board connectors](#8-follow-a-signal-between-two-physical-pcbs) | Connections between the CPU and VIDEO PCBs |
| [9. Contention](#9-two-outputs-sharing-a-wire-contention) | Multiple drivers and electrical conflicts |
| [10. Red colour mixer](#10-remove-and-refit-the-red-channel-component) | Component removal and refit |
| [11. DIP switches](#11-dip-switch-inputs-and-the-game-settings) | Game settings and active-low inputs |
| [12. Sound command latch](#12-interrupt-the-sound-command-latch-clock) | Command strobe and isolated clock fault |

## 1. An active-low input: COIN1

**Setup:** normal UI, CPU PCB, INPUT in PIN, Run enabled. Leave the other domains in FAST.

1. Find **C_U7**, a 74LS367 buffer (CPU PCB, position 1K).
2. In DIP or Logic, select **pin 14 (6A)**, net `C.FLT1_OUT3`. Attach **Probe** to inspect the signal.
3. Observe the pin with COIN1 released. Hold COIN1 (or key 5 with the search box unfocused), then release it.
4. Observe the transition from H to L and back to H. Insert a coin to register a credit.

![COIN1 input released, pressed and released again](images/guide/coin-active-low.svg)

![U7 pin 14 and Probe panel: idle high versus forced low](images/guide/native/coin-probe.webp)

*The right-hand image shows the input held low using To GND. Probe identifies the merged network as C.JAMMA_COIN1. Use Repair pin and Unprobe before continuing.*

The coin contact connects an input held high by a pull-up to GND. U7 buffers the signal onto the CPU data bus when enabled. Pin 13 (6Y) is the buffer output and can be Z when the CPU is not reading the input port; pin 14 is the input to monitor.

### Now disconnect the buffer output

1. Reset the game and return to attract mode with no credits. Keep INPUT in PIN.
2. Select **C_U7 pin 13 (6Y)** and click **Lift**.
3. Insert a coin and release it. Observe that the game remains in attract mode without registering the credit.
4. Click **Repair pin** and insert another coin.

| Normal: coin accepted | Output lifted: credit not accepted |
| --- | --- |
| ![Normal credit screen](images/guide/credit_normal.png) | ![Attract screen with lifted U7.13](images/guide/credit_lift.png) |

An input can change state even when its connection to the CPU data bus is interrupted.

**Restore:** repair pin 13, detach the probe and set INPUT to FAST.

## 2. A fault that does not affect a circuit

**Setup:** Signal Flow, VIDEO PCB. Select **V_U47 pin 12 (6Y)**, net `V.CLK12M`. Choose Follow Signal, Downstream, Depth 2 or 3, Slow motion and Use PIN. Keep CLOCK in PIN.

1. In the DIP view, find **V_U47 pin 2 (1Y)**. V_U47 is a 74HC04 containing six independent inverters.
2. Click pin 2, choose **Lift**, then **To GND**. This output is not connected on the PCB (NC).
3. Close Pin actions and observe the clock path from pin 12.
4. Notice that the clock continues to propagate.

![U47 inverter 1 and inverter 6](images/guide/native/unused-pin.webp)

*Pin 2 is isolated and held at GND; pin 12 continues to drive V.CLK12M.*

![Clock path with unused output grounded](images/guide/native/unused-pin-flow.webp)

Pin 2 belongs to inverter 1, whereas pin 12 belongs to inverter 6. Grounding the isolated, unused output does not interrupt the clock circuit.

**Restore:** repair pin 2. Keep the clock path selected for experiment 3.

## 3. Interrupt and restore the clock

**Setup:** continue from experiment 2 with **V_U47 pin 12** selected.

1. Select V_U47 pin 12 in the DIP tab. Click **Lift** and close Pin actions.
2. Observe the interruption of the clock path. The detached output can still toggle between H and L.
3. Select **V_U38 pin 11 (CK2)**, the receiving clock input. It is now undriven. The divider output **V_U38 pin 9 (Q2)** stops toggling.
4. Repair V_U47 pin 12 and advance time with CLOCK still in PIN. Observe the clock and divider output again.
5. Switch CLOCK to FAST for comparison. Switch back to PIN and advance time to resume live signal observation.

![Connected clock and U47.12 output gate](images/guide/native/clock-normal.webp)

![Lifted pin 12 and interrupted clock network](images/guide/native/clock-lift.webp)

![Clock network after restoring pin 12](images/guide/native/clock-repaired.webp)

![12 MHz and 6 MHz terminal traces under different fault conditions](images/guide/clock-measurement.svg)

*H/L transitions sampled over 1 µs at 120 MHz (8.33 ns per tick). Z indicates an undriven receiver.*

| Condition (1 µs) | U47.12 output | U38.11 input | U38.9 output |
| --- | ---: | ---: | ---: |
| Normal | 24 | 24 | 12 |
| Unused U47.2 grounded | 24 | 24 | 12 |
| U47.12 lifted | 24 | 0 | 0 |
| Repaired | 24 | 24 | 12 |

The oscillator continues to drive its own output after the leg is lifted, but the PCB track no longer receives the signal. Without clock edges at U38.11, the divider stops toggling.

**Restore:** repair pin 12 and keep CLOCK in PIN for experiment 4.

## 4. Follow a clock through a flip-flop

**Setup:** repaired board; Signal Flow, VIDEO PCB, Follow Signal, Slow motion.

1. Select U47 pin 12, Downstream, Depth 1. Locate **V_U38**, a 74LS74 at position 6A.
2. Select V_U38 and open the **Logic** tab. Its second D flip-flop uses pin 11 (CK2), pin 12 (D2), pin 9 (Q2) and pin 8 (/Q2).
3. Select pin 9 and close Pin actions without applying an intervention. Follow Signal now starts from `V.CLK6M`.
4. Compare Upstream and Downstream. Use Upstream to trace potential signal sources and dependencies, or Downstream to trace the receiving circuits.
5. Increase Depth from 1 to 2, 4 and 8 to explore successive circuit stages.

![Clock-divider schematic](images/guide/clock-divider.svg)

![U38.9 in Logic view with Downstream depth 2](images/guide/flow-logic-detached.webp)

Pin 8 feeds pin 12 through `V.DIV_D`. On each rising clock edge, Q2 takes the previous value of /Q2 and toggles. This divides the 12 MHz input clock by two, producing a 6 MHz output.

### Optional: stop the divider without cutting its clock

Select **pin 12 (D2)**, click **Lift**, then **To GND**. The clock input remains connected, but D is held at 0. Q2 remains low after a rising clock edge because the feedback path is interrupted.

![Second flip-flop before and after interrupting the D2 feedback](images/guide/native/divider.webp)

Use Clock step to inspect the logic one oscillator edge at a time. Static dependency lines represent possible signal paths; they do not indicate that every path is switching. Use Signal Activity to observe sampled transitions.

**Restore:** repair pin 12 if modified. Return to Real time and FAST when finished.

## 5. Break one branch without stopping its source

1. Start with a working clock and CLOCK in PIN. Trace **V_U47 pin 12**.
2. In V_U38's DIP view, apply **Cut trace** to **pin 11 (CK2)**.
3. Observe U47.12: the output remains connected to its original net and continues toggling. The receiving branch to U38.11 is isolated (Z), and U38.9 stops toggling.
4. Use **Mend trace** or **Repair pin** on U38.11 to restore the branch.

![U38 second flip-flop with its CK2 branch cut](images/guide/native/cut-trace.webp)

![Clock signals with the receiving branch cut and restored](images/guide/cut-trace-measurement.svg)

Cut trace isolates the selected PCB connection while leaving the source connected to its net. Use Trace Net to inspect the remaining connections. The simulator represents pad-to-net connectivity rather than individual geometric segments of copper tracks.

**Restore:** repair pin 11 and return CLOCK to FAST when finished.

## 6. A faulty EPROM address: reproduce the characteristic foreground corruption

**Setup:** VIDEO PCB, Board/List/Physical PCB workspace; Run and Real time enabled. Start at the golden title logo, if possible, with all domains in FAST.

1. Find **V_Upos_5F**, a 27256 foreground EPROM at position **5F**. Select **pin 5 (A5)**.
2. Click **Lift**, then **To VCC**. The isolated address pin is held high, and FG automatically switches to PIN.
3. Let a few frames advance and observe the foreground logo or text.
4. Keep Lift active and switch from To VCC to **To GND**. Compare the resulting corruption.
5. Click **Repair pin** and advance a few frames to restore the graphics.

![Foreground logo with A5 connected and forced high](images/guide/native/fg-normal-high.webp)

![Foreground with A5 forced low and after Repair pin](images/guide/native/fg-low-repaired.webp)

![Address selection with A5 stuck high or low](images/guide/address-bit.svg)

A5 represents bit 5 of the address, with a value of 32 (0x20). Holding it high or low makes addresses differing only in that bit access the same memory location. Incorrect graphics bytes produce repeated or garbled patterns.

### Equivalent test using a jumper

1. Restore the original circuit. Lift V_Upos_5F pin 5 and select **Jumper A** on that pin.
2. Select pin 28 (VCC) on the same component and choose **Jumper B**. The isolated A5 leg is now held high.
3. Observe the corruption. Remove the jumper and repair pin 5.
4. Repeat with Jumper B on pin 14 (GND) to hold A5 low.

![EPROM jumper from A5 to VCC](images/guide/native/jumper.webp)

**Restore:** remove the jumper, repair pin 5 and return FG to FAST.

## 7. Read a bus, not just one bit

1. Restore the board. Open Signal Flow, VIDEO PCB, and select the 5F EPROM's connected pin 5 (A5).
2. Choose **Bus view**, then **Use PIN** and Slow motion. The `V.FG_ROM_A` address bus contains 15 bits (A0–A14). Inspect the individual bit states and the combined hexadecimal address.
3. Pause the simulation to read a stable address. Use Clock step or Slow motion to see it change.
4. Select another bit in the panel to inspect its corresponding net.
5. Observe the affected hexadecimal digit as X if a bit is floating or contended. When switching to FAST, the panel identifies the value as a FAST snapshot.

![Foreground address bus displaying $1FFC](images/guide/native/bus.webp)

The address changes as the graphics hardware reads the EPROM. If an EPROM leg is lifted, select an intact endpoint to inspect the original PCB bus rather than the isolated leg.

### Signal Activity

With the board repaired and Slow motion active, choose **Signal Activity**. Select the foreground A5 line, then U47.12 and U38.9. Enable PIN for the corresponding domains, including CLOCK when observing the clocks. Wait for a new sample after each selection.

![Signal Activity for A5, 12 MHz, 6 MHz and FAST/mixed snapshots](images/guide/native/activity.webp)

For a periodic square wave with sufficient sampling, two edges correspond to one cycle. The 12 MHz and 6 MHz clocks therefore produce 24 and 12 transitions per microsecond, respectively. Signal Activity counts observed transitions; a finite sampling interval can miss edges or changes outside the interval.

**Restore:** resume Real time and return the observed domains to FAST.

## 8. Follow a signal between two physical PCBs

1. In Signal Flow, VIDEO PCB, select **V_U38 pin 9** (`V.CLK6M`) in Trace Net or Follow Signal.
2. Find **V_CN1 pin 20** in the endpoint list or on the board. Follow its corresponding CPU PCB connection: **C_CN1 pin 31**, net `C.CLK6M0`.
3. Switch to CPU PCB, select C_CN1 pin 31 and inspect the connection. Use PIN to observe its live state.
4. Return to VIDEO PCB. Explore another connection on the same clock network, from **V_CN2 pin 49** to **C_CN2 pin 2** (`C.CLK6M1`).

![VIDEO PCB view of CN2.49 and the clock network](images/guide/native/connector-video.webp)

![CPU PCB view of the same selected clock network](images/guide/native/connector-cpu.webp)

Board-local net names and physical pin numbers can differ across a connector. Follow the paired terminals to trace the signal between the two PCBs.

## 9. Two outputs sharing a wire: contention

**Setup:** repaired board, VIDEO PCB, CLOCK in PIN, Signal Flow.

1. Pause the simulation. Select **V_U38**, the 74LS74 clock divider. Choose **Jumper A** on pin **8 (/Q2)** and **Jumper B** on pin **9 (Q2)**. Leave both legs connected.
2. Advance briefly using Slow motion or Clock step. The two outputs normally have complementary states. Connecting their nets can cause contention.
3. Inspect the amber indication and the two jumper endpoints. Use the terminal states to distinguish multiple drivers from an electrical conflict.
4. Remove the jumper and inspect the separate nets again.

![Q2 and /Q2 jumper endpoints and amber markings](images/guide/native/contention.webp)

![Amber net overlay after linking the divider outputs](images/guide/native/contention-board.webp)

Amber indicates multiple active drivers or contention. A conflict occurs when drivers simultaneously assert incompatible logic levels. The digital resolver detects incompatible drive states but does not model current draw or component damage.

**Restore:** remove the jumper, clear any remaining intervention and return CLOCK to FAST. Reset if necessary.

## 10. Remove and refit the red channel component

1. Start at the title screen with all domains in FAST. Select VIDEO PCB and locate **V_HIC_MIX_R** (red mixer, M67636).
2. Click **Remove component**. The affected domain switches to PIN. Let a few frames advance.
3. Observe the loss of the red contribution to the video output.
4. Click **Refit component** or **Repair component** and wait for the display to refresh.

![Normal monitor and monitor after removing the red mixer](images/guide/native/red-mixer.webp)

![Recovered colour after refitting the red mixer](images/guide/red_repaired.png)

| Red channel | Digital output range |
| --- | --- |
| Normal | 0–255 |
| Mixer removed | 0 |
| Mixer refitted | 0–255 |

Video colours combine red, green and blue contributions. Removing a component in the final red mixer chain alters the colour composition without changing the address lines of the graphics memories.

**Restore:** refit V_HIC_MIX_R and return MIXER to FAST.

## 11. DIP switch inputs and the game settings

1. Open the **DIP1 / DIP2** tab and note the current settings.
2. Set DIP1 switch 3 ON and inspect the Demo sound option. This controls sound during attract mode.
3. Select **CPU PCB**, **C_U10** (74LS245), pin **16 (B2)**, net `C.DIP1_3`. Enable INPUT PIN and compare the electrical input in the two switch positions.
4. Return DIP1 switch 3 to its original position. Reset the game or return to attract mode if necessary.

![DIP1 and DIP2 switch banks](images/guide/native/dip-banks.webp)

![Decoded DIP switch settings](images/guide/native/dip-settings.webp)

| DIP1 switch 3 | C_U10 pin 16 |
| --- | --- |
| OFF | H |
| ON | L |

The switch closes a connection to GND when set to ON. The CPU reads the resulting active-low bit through an input port.

**Restore:** restore the original DIP configuration and return INPUT to FAST.

## 12. Interrupt the sound command latch clock

1. With the board repaired, reach attract mode, insert a coin and prepare to start the game. Select **CPU PCB**, **C_U18** (74LS374, position 2H), the sound command latch. Select **pin 11 (CLK)**, net `C./SOUNDLATCH_LD`.
2. Enable AUDIO PIN and attach **Probe**. Observe the pin while starting the game. Use Slow motion or Signal Activity to inspect the command strobes.
3. Return to the same starting state. On pin 11, click **Lift**, then **To GND** to hold the isolated clock input low.
4. Start the game again. Observe that the latch clock no longer receives rising edges, and check the effect on sound.
5. Repair pin 11 and resume the game.

![U18 sound latch: normal and pin 11 lifted and grounded](images/guide/native/sound-latch.webp)

| Latch clock | Observed H/L transitions over 0.25 s after P1_START |
| --- | ---: |
| Normal | 26 |
| Isolated and grounded | 0 |

The 74LS374 captures a data word on a clock edge. Holding CLK low prevents new sound commands from reaching the latch. This does not necessarily stop sounds already playing or other clocks in the audio subsystem.

**Restore:** repair pin 11, detach the probe and return AUDIO to FAST. Reset if necessary.

## Troubleshooting

| Observation | Check |
| --- | --- |
| No animated flow | Check the selected signal, enable PIN for the relevant domains and advance simulation time. A static level may be correct. |
| Flow pauses after changing FAST/PIN | Re-enable PIN for the observed domains, including CLOCK if needed, and advance time. |
| No unique arrows | Inspect whether the net is undriven, a supply connection or driven by multiple outputs. |
| DIP/Logic pin state differs from the PCB net after Lift | The package leg and PCB track are disconnected. Inspect an intact endpoint to read the PCB net. |
| Game remains stuck after a clock fault | Repair the fault first, then reset if necessary. |
| No credit after repair | Reinsert a coin with the search box unfocused and the game running. |
| Cannot return to FAST | Identify and repair active physical faults before changing execution mode. |
| Small parts are difficult to select | Zoom in or select the component first, then choose a numbered terminal in Signal, DIP or Logic. |
| Simulation runs slowly | Use PIN for short signal-level experiments and return to FAST to play. |

Use the simulator to explore fault symptoms and their possible causes. Confirm the cause of faults on a physical PCB with appropriate electrical measurements.
