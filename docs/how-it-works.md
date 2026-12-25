# How it works

An oscilloscope measures a voltage many times per second and draws the result as a graph, with time across and voltage up.

| Step | What happens | Where |
|---|---|---|
| 1. Condition | The signal is scaled and shifted to fit 0-3.3 V, and dangerous voltages are blocked | Analog input board |
| 2. Sample | The voltage becomes numbers | STM32's ADC |
| 3. Store and trigger | A burst of samples is kept, lined up on the same point of the wave | STM32 firmware |
| 4. Send | The samples travel over USB | STM32 to PC or Raspberry Pi |
| 5. Draw | The numbers become volts and seconds, then a plot | Program on the PC or Pi |
| 6. Show | The picture reaches the touchscreen | Pi and driver board |

## Sampling

**ADC** (analog-to-digital converter): the part of the chip that turns a voltage into a number.

**Resolution:** a 12-bit ADC has 4096 steps. Over a 3.3 V range, one step is about 0.8 mV.

**Sample rate:** how many measurements are taken per second. It must be more than twice the highest frequency in the signal, and about ten times for a wave that looks right. At 2.4 million samples per second, that means about 240 kHz.

**Aliasing:** when sampling is too slow, the scope draws a convincing wave at the wrong frequency.

## Capturing

**Timer:** hardware that decides exactly when each sample is taken, so samples are evenly spaced.

**DMA** (direct memory access): hardware that copies samples into memory without the processor's help.

**Interrupt:** a function the hardware calls when something happens, such as DMA filling its buffer.

**Trigger:** starts every drawing at the same point of the wave, for example when it rises past 1 V. Without it, the wave slides around the screen.

## Circuits

**Ground:** voltage is always measured between two points. The scope and the circuit being tested must share a ground.

**Voltage divider:** two resistors that shrink a voltage by a fixed ratio.

```
Vin --[ R1 = 30k ]--+--[ R2 = 10k ]-- GND
                    |
                    +-- to ADC

Vout = Vin x R2 / (R1 + R2) = Vin / 4
```

A 12 V input becomes 3 V, and the software multiplies by 4 to show the real value. This simple version handles neither negative voltages nor spikes. The analog input board adds an offset for the first and protection for the second.

**Op-amp buffer:** passes a voltage on without disturbing the circuit being measured.

**RC filter:** a resistor and a capacitor that smooth out fast changes. It can remove noise, but it also limits how fast a signal the scope can see.
