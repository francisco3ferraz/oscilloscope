# Project context for LLMs

A homemade touchscreen oscilloscope. It is a learning project that will go on the owner's resume, aimed at firmware and electronics work. Success means the owner can explain every part of it; a working scope is the proof.

The documents in `docs/` are written for humans and hold the full detail. This file is the condensed version: update both when a fact changes.

## How to work with the owner

- The owner writes all the code (firmware and viewer) and designs the circuits. Explain, give hints, point to the manual, review and debug. Write project code or circuit designs only when explicitly asked.
- Teach one step at a time, in this order: why the step exists, the concept, the owner builds it, the owner explains it back. Move on only when the explanation holds up.
- Never give a list of clicks or commands without the reason for them.
- If an approach is not decided in this file, ask before choosing one.
- The owner knows programming but is new to electronics, microcontrollers, registers and C details such as `sizeof`, pointers and masks. Assume no prior knowledge of these: explain each new word, register name or abbreviation before using it.
- Keep guiding with hints instead of straight answers: the owner likes that. But explain the idea first, so that the question can be answered from what was just said.
- Write simply: short messages, short sentences, everyday words. One idea and one question per message. No side facts, no previews of later stages, and no tables unless they are really needed.
- When the owner is stuck or guesses, make the step smaller and show a worked example with other numbers.
- Tool installation and repo chores are not the learning goal: do those directly when asked.

## Decided approach

- **Clocks and serial:** STM32CubeMX and ST's HAL library.
- **Pins, ADC, timers and DMA:** registers, written by the owner from the reference manual (RM0390).
- **Each stage** ends with its "Done when" test passed, measured results in the docs, and the owner explaining it without notes.
- **Finished** means stage 7. That is when it goes on the resume.

## Current state

- **Next step:** finish stage 2. `firmware/voltmeter` reads `A0` through ADC1's registers and sends raw readings over serial: 0-2 on GND, 4091-4095 on 3V3. Missing: sending volts instead of raw readings, a photo, and the owner's explanation without notes. The owner derived `reading * (vref / 4096)` and must now choose between whole millivolts (`vref` = 3260, recommended) and `float` (needs float support for `snprintf` switched on in the project settings). For millivolts, first get answers to: what does `reading * (3260 / 4096)` give in C, how should it be reordered, and does the largest intermediate value fit in a `uint32_t`?
- **Shaky in stage 2, worth revisiting:** `sizeof` an array versus the length `snprintf` returns, why `|=` cannot turn a 1 into a 0, matching a mask to its register, and why the 3V3 reading cannot confirm the supply voltage (asked twice, not answered).
- **Leftover in `firmware/voltmeter`:** `reading = 8` in the setup is unused.
- `A0` is still wired to `3V3` with one jumper wire.
- **Stage 1 is still open:** the owner chose to move on. `firmware/blink` drives `PA5` and SysTick through registers and works: about one blink per second by eye. Missing: a timed blink rate (60 blinks should take 59-61 s), a photo, and the owner's explanation without notes.
- **Worth revisiting in that explanation:** hex to binary, the difference between a mask (which bits) and a value (what goes in them), and what the processor can't do while it waits in an empty loop.
- No viewer or circuits exist.
- The Nucleo and the tools work: building, flashing and pausing in the debugger were all tested.
- The panel is untested. The driver board is not bought: it waits until stage 3 works.

## Development setup

- Arch Linux running directly on the PC, with STM32CubeIDE 2.3.0, STM32CubeMX 6.19.0 and `stlink`.
- Projects go in `firmware/<name>`. The CubeIDE workspace is `~/STM32CubeIDE/workspace_2.3.0`: never put it inside a project folder. Import projects without copying them.
- The board's serial port is `/dev/ttyACM0`, readable without `sudo`.
- When CubeMX starts from the board, it offers board drivers (LED, button) and demonstration code: unselect them all, or `PA5` is configured for you.
- The generated clock setup runs the chip at 84 MHz, from the internal 16 MHz clock. The ADC needs `ADCPRE` = `01` (21 MHz): the power-on setting gives 42 MHz, above its 36 MHz limit (from memory, check the datasheet).
- To read the serial port: `stty -F /dev/ttyACM0 115200 raw -echo`, then `cat /dev/ttyACM0`. Only one program should read it at a time.
- `HAL_Delay` and HAL timeouts depend on SysTick. `firmware/blink` takes SysTick over, so they would hang there; don't copy its delay into a project that uses HAL serial.
- Updating CubeIDE needs a manual download from ST, so stay on 2.3.0 unless there is a reason.

## Open items

- **Driver board:** eBay seller `zhongweilz` says it suits the panel, with 3.3 V on pins 2-3 and a 5 V backlight fed by the small plug. A jumper cap sets the panel voltage: check it is on 3.3 V before powering. Still unclear: the voltage on pins 5, 29 and 30, and what the loose blue wire does. It needs a 12 V 3 A supply (not included), so find the 5 V pin with a multimeter before connecting the small plug.
- **Ask the owner:** is there a working bottom half of the netbook? It could drive the screen and touch itself, replacing the driver board and the Raspberry Pi.
- **At stage 5:** ask whether to make the analog input board as a custom PCB. A PCB to replace the Nucleo was dropped, but the resume now targets electronics.
- **Already available:** Nucleo, USB Mini-B cable, breadboard, jumper wires, multimeter, soldering iron, SD card, HDMI cable. Not available: Raspberry Pi.

## Sessions

- `/start` opens a session and `/wrap-up` closes it (in `.claude/skills/`).
- This repo is the project's only memory. Write measurements, decisions and wiring changes into the docs when they happen, not only at the end.

## Architecture

Probe -> BNC -> analog input board -> STM32 (sampling, trigger) -> USB -> Raspberry Pi (drawing, touch) -> HDMI -> driver board -> LVDS panel

- Stages 1-4 use only the Nucleo and a PC, over the ST-Link serial link.
- The Pi draws because a microcontroller cannot easily drive an LVDS panel.

Stages: 1 blink, 2 read a voltage, 3 capture and plot, 4 trigger, 5 analog input board, 6 touchscreen, 7 enclosure. "Done when" tests are in `docs/roadmap.md`.

## Key hardware facts

| Part | Facts | Confidence |
|---|---|---|
| Nucleo-F446RE | STM32F446, Cortex-M4, 512 KB flash, 3.26 V supply | Read by ST's programmer |
| Nucleo-F446RE | 3 ADCs, 12-bit, 2.4 Msps each; 128 KB RAM | From memory, check ST's datasheet |
| Nucleo-F446RE | `A0` = `PA0` = ADC1 channel 0; serial = `USART2` | Board manual (UM1724) and CubeMX; tested in `firmware/voltmeter` |
| Nucleo-F446RE | `LD2` = `PA5` | Tested: the blink program drove it |
| Panel | HannStar `HSD100IFW1` Rev 1-F01 | Read from label |
| Panel interface | 1024x600, 30-pin, single-channel 6-bit LVDS, 3.3 V logic, 5 V backlight | Specification; order of pins 27-30 is inferred |
| Touch | Resistive, EETI/eGalax controller board, USB | Supply voltage and wiring unknown |

Full pin table and sources: `docs/hardware.md`.

## Safety limits

Check these before suggesting any connection:

- STM32 inputs: 0-3.3 V only until the analog input board exists.
- Panel: 5 V backlight, never 12 V; at most 3.6 V on pins 5, 29 and 30. Measure the driver board's cable before plugging in the panel.
- Touch controller: do not power until its voltage and wiring are known.
- Never mains.

## Commits

One short line, `type: msg` (feat, fix, docs, chore, refactor, test), saying clearly what was done. No body, no trailers.

## Documentation rules

- `README.md` and `docs/` are for human readers: plain language, terms explained on first use.
- No names or personal details anywhere in the repo. It is public.
- Give the source of each hardware fact, and never present an inferred value as confirmed.
- When a stage, part or decision changes, update the README status, `docs/log.md` and this file.
