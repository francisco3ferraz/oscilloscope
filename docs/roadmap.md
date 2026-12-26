# Roadmap

Each stage leaves something that works. Stages 1-4 need only the Nucleo board and a PC. The project is finished after stage 7.

A stage is complete when:

1. its "Done when" test passes;
2. its results are measured and written down, with a photo or plot (for example, the real sample rate or the voltage error);
3. its author can explain how it works without notes.

The clocks and serial link use ST's tools and library. The pins, ADC, timers and DMA are programmed through the chip's registers, the memory addresses that control its hardware, because those are the core of an oscilloscope.

## Stage 1: blink an LED

**Status:** closed on 26 December 2026 without meeting every condition. The LED blinks, but its rate was only checked by eye.

Create a project for the Nucleo-F446RE and blink `LD2` by writing to the chip's registers, using ST's reference manual (RM0390). The board and the tools are already set up and tested.

**Learn:** the tools, registers, changing single bits, output pins, the debugger.
**Done when:** the LED blinks at a chosen rate through registers alone, and the program can be paused in the debugger.

## Stage 2: read a voltage

**Status:** done on 26 December 2026. Measurements are in the [log](log.md).

Read `A0` and send the value to the PC over serial.

**Learn:** the ADC, serial communication, shared ground.
**Done when:** the PC shows about 0 V with `A0` wired to GND and about 3.3 V with it wired to 3V3.

## Stage 3: capture and plot a burst

Use a timer and DMA to fill a buffer, send it to the PC and plot it. The board can generate its own test signal.

**Learn:** timers, DMA, interrupts, sample rate, aliasing, designing a data format.
**Done when:** a test signal of known frequency appears with the correct frequency and voltage.

## Stage 4: trigger

Start each capture at the same point of the wave.

**Learn:** trigger level and edge, circular buffers.
**Done when:** a repeating wave stands still on the screen. This is a basic working oscilloscope.

## Stage 5: analog input board

Design the circuit that accepts real probes: divider, offset, buffer, protection. Breadboard first, then a soldered version.

**Learn:** dividers, op-amps, filters, protection, calibration.
**Done when:** known positive and negative voltages read correctly, and an input beyond the range leaves no more than 3.3 V at the STM32 pin (checked with a multimeter before connecting the STM32).

## Stage 6: touchscreen

Move the display program to a Raspberry Pi, connected to the panel through the driver board, and get touch working. See [the voltage checks](hardware.md#driver-board-not-bought) first.

**Done when:** the scope runs without a PC and can be controlled by touch.

## Stage 7: enclosure

One box with the screen, BNC inputs, a power socket and a switch.

**Done when:** it can sit on a desk and be used as one device.
