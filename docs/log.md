# Log

Newest first.

## 26 December 2026

- Created `firmware/voltmeter`. It reads `A0` through the ADC's registers twice a second and sends the raw reading (0-4095) to the PC as text, at 115200 bits per second.
- The ADC's clock is set to 84 MHz / 4 = 21 MHz. The power-on setting would give 42 MHz, above the 36 MHz limit (the limit is from memory: check the datasheet).
- First measurements of `A0`, as raw readings:

| `A0` connected to | Readings | Average | In volts, with a 3.26 V reference |
|---|---|---|---|
| Nothing | 32 to 677, wandering | - | Meaningless: nothing sets the voltage |
| GND | 0 to 2 (16 readings) | 0.75 | 0.0006 V |
| 3V3 | 4091 to 4095 (7 readings) | 4092.9 | 3.258 V |

- The 3V3 result cannot confirm the supply voltage. The ADC measures against that same supply, so it would read close to 4095 at any supply voltage.
- Built the serial half first, with a number that counted up, so that a fault could only be in one place. The bytes that arrived for 9 and 10 were correct.
- Mistakes found on the way:
  - Sending the size of the text's memory instead of the length of the text. Short readings would have carried extra bytes.
  - Making that memory too small. It needs 7 bytes: 4 digits, 2 line-ending characters and the zero that C adds to the end of text.
  - Switching on the clock of ADC2 instead of ADC1.
  - Waiting for the "finished" flag with SysTick's bit instead of the ADC's (`EOC`, bit 1 of `ADC1->SR`). The program would have waited forever.
- Serial as text carries about 1,920 readings per second at most (6 bytes each, 10 bits per byte). The ADC is far faster, so stage 3 has to store a burst in memory first and send it afterwards.
- **Decision:** send the voltage in millivolts, with decimals. This needs the project setting that lets the small C library (newlib-nano) print decimals.
- The program now sends millivolts, as `reading * (3260 / 4096)`. One step of the ADC is about 0.8 mV. Measurements of `A0`:

| `A0` connected to | Readings | Lowest | Highest | Average |
|---|---|---|---|---|
| GND | 15 | 0.00 mV | 7.16 mV | 1.27 mV |
| 3V3 | 21 | 3251.25 mV | 3259.20 mV | 3257.12 mV |

- This passes the stage 2 test: about 0 V on GND and about 3.3 V on 3V3. On GND, 13 of the 15 readings were at most 2 steps from zero; the other two were 6.37 and 7.16 mV (8 and 9 steps). Their cause was not investigated.
- Mistakes found while converting:
  - Dividing 3260 by 4096 as whole numbers. C drops the decimals, so the result was 0. One of the two numbers has to be a `float`.
  - Leaving the text's memory at 7 bytes. `3259.20` with its line ending and final zero needs 10.
- The clock divider is now set in two steps: clear both of its bits, then write the new value. Setting bits alone cannot turn a 1 into a 0. The first two tries cleared a single wrong bit (11, then 10); the right mask is two 1s moved to bit 16, `3U << 16`.
- The measurements above were taken before that divider change. The new version builds, but its readings were not written down. The divider value should be the same as before.
- Explained the program from pin to PC screen, one step at a time.
- **Decision:** close stage 1 as it is. The LED blinks about once a second by eye, but the rate was not timed, there is no photo, and the program was not explained without notes.
- Took a photo of the board during the GND test. **Stage 2 is complete.**

![The Nucleo board on USB power, with a jumper wire from A0 to GND](images/voltmeter.jpg)

- Started stage 3 with the idea of samples and sample rate. Nothing built yet.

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
