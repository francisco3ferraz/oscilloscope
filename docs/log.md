# Log

Newest first.

## 25 December 2026

- Powered up the Nucleo for the first time, over USB with nothing on its pins. The PC sees its ST-Link and the `NOD_F446RE` drive.
- Installed STM32CubeIDE 2.3.0 and STM32CubeMX 6.19.0 on Arch Linux. ST's programmer connects to the board: it reports an STM32F446xx, 512 KB of flash and a 3.26 V supply.
- Tested the whole tool chain with a small program that used ST's library: `LD2` toggled every 500 ms, and pausing in the debugger froze it.
- The driver board seller sent a photo of the 3.3 V panel and 5 V backlight settings. Pins 5, 29 and 30 are still unanswered. Details are in [Hardware](hardware.md#driver-board-not-bought).
- **Decision:** the project is for learning firmware and electronics, and is finished after stage 7. Its author writes all the code and designs the circuits; AI explains and reviews.
- **Decision:** use ST's library for clocks and serial, and registers for pins, ADC, timers and DMA. The registers teach the parts that matter most in an oscilloscope.
- **Decision:** every stage ends with measured results in these documents.
- **Decision:** drop the plan to replace the Nucleo with a custom circuit board as a last stage.
- **Decision:** delete the test program and restart the repository. Stage 1 begins again with registers, because the first version worked but taught little.
- Wrote the stage 1 program in `firmware/blink`. It sets `PA5` as an output and flips it through registers. With ST's delay function, `LD2` blinked about once a second by eye.
- **Decision:** write the delay through registers too, using SysTick, a countdown timer inside the processor. It counts at 84 MHz / 8 = 10.5 MHz, so 500 ms is 5,250,000 counts. On the board it blinks about once a second by eye; this has not been timed.
- The first version of that delay was wrong. It counted 8,000,000 cycles, which is 500 ms at 16 MHz but only about 95 ms at the 84 MHz set by the generated code. At 84 MHz, 500 ms does not fit in SysTick's 24-bit counter, so the final version uses the slower clock, divided by 8.
- Paused the program in the debugger and read port A's mode register (`MODER`) before changing it: `0xA80000A0`. The manual's starting value is `0xA8000000`; the difference is the two serial pins, `PA2` and `PA3`, set up by the generated code.
- **Decision:** start stage 2 before closing stage 1. Still to do for stage 1: measure the blink rate, take a photo, and explain the program without notes.

## 23 December 2026

- The driver board seller replied: the board suits our panel, with a 5 V backlight supply. The voltages on pins 5, 29 and 30 were not clearly answered.

## 22 December 2026

- Opened the lid and identified the panel: HannStar `HSD100IFW1`, Rev 1-F01.
- Found its pin table. The connector measures about 3 cm, which fits the 30-pin type in the specification.
- Found a candidate driver board, and sent the seller questions about voltages and wiring.
- **Decision:** wait to buy the driver board until the STM32 can capture and plot a signal. The display is the later part, and the capture is the core of the project.
- **Decision:** use the Nucleo-F446RE, already available, instead of buying an STM32G474 board. Its ADCs are fast enough and it has a built-in debugger.
- **Decision:** keep all project memory in this repository, with a fixed way to start and end each session, so nothing depends on an old chat.

## 21 December 2026

- Had the idea: reuse an old Eee PC T101MT touchscreen as an oscilloscope.
- **Decision:** split the work between an STM32 (capture) and a Raspberry Pi (display), because a microcontroller cannot easily drive this panel.
