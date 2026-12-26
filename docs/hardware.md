# Hardware

"Confirmed" means read from a label or measured on the actual part. Everything else says where it came from.

## STM32 board: Nucleo-F446RE

We have this board. Confirmed on 25 December 2026: it powers up over USB, `LD2` blinks, and the PC sees its ST-Link (USB ID `0483:374b`, V2.1) and a drive labelled `NOD_F446RE`. ST's programmer reads the chip as an STM32F446xx (Cortex-M4) with 512 KB of flash, supplied at 3.26 V. `A0` and the serial link were checked in ST's board manual (UM1724) and work in `firmware/voltmeter`. The other figures below are from memory, so check them against ST's datasheet and board manual before relying on them.

| Item | Value |
|---|---|
| Processor | Cortex-M4, up to 180 MHz |
| Memory | 128 KB RAM, 512 KB flash |
| ADCs | 3, 12-bit, up to 2.4 million samples/s each (7.2 combined) |
| DAC | 2 outputs, useful for generating test signals |
| Programmer/debugger | Built in (ST-Link) |
| USB cable | Mini-B |
| Green LED `LD2` | Pin `PA5` |
| Analog input `A0` | Pin `PA0` |
| Serial link to the PC | `USART2`, through the ST-Link's USB |

### Current wiring

As of 26 December 2026:

| Nucleo | Connected to |
|---|---|
| USB (ST-Link) | PC |
| `A0` | `GND`, with one jumper wire |
| All other pins | Nothing |

In the [photo](images/voltmeter.jpg), the wire is on the outer double row of pins (`CN7`), not on the inner sockets labelled `A0` and `GND`. The exact pin numbers were not checked.

## Screen

It comes from the lid of an Asus Eee PC T101MT.

![Back of the panel, with its label, the display connector and the touch controller](images/panel-back.png)

| Item | Value | Source |
|---|---|---|
| Model | HannStar `HSD100IFW1`, Rev 1-F01 | Confirmed: label |
| Resolution | 1024x600 | Specification |
| Connector | 30 pins, 1.0 mm apart, JAE `FI-XB30SL-HF10` or equivalent | Specification; contact row measures about 3 cm, which fits |
| Signal | LVDS, single channel, 6-bit | Worked out from the pin table |
| Works? | Unknown | Not powered since removal |

### Pin table

From the [HSD100IFW1-F01 specification](https://manualmachine.com/hannstar/hsd100ifw1f01/24388895-product-specification). The site files it under F01, but the page header we saw says only `HSD100IFW1`, revision 1.0.

| Pins | Function |
|---|---|
| 1, 10, 13, 16, 19, 22, 23 | Ground |
| 2, 3 | VDD: 3.3 V panel power |
| 4, 6, 7 | EDID (screen identification): 3.3 V, clock, data |
| 5 | ADJ: brightness, 0-3.3 V PWM at 18-22 kHz, 20-100% duty |
| 8, 9 | LVDS data 0 -, + |
| 11, 12 | LVDS data 1 -, + |
| 14, 15 | LVDS data 2 -, + |
| 17, 18 | LVDS clock -, + |
| 20, 21, 27, 28 | Not connected |
| 24, 25, 26 | VLED: **5 V** backlight power |
| 29 | VDD_EN: panel on, 3.3 V (3.6 V maximum) |
| 30 | VLED_EN: backlight on, 3.3 V (3.6 V maximum) |

The text for pins 27-30 is scrambled in the online copy, so their order is inferred.

## Touch layer

![Electrodes along the edge of the touch layer](images/touch-layer-edge.png)

- Resistive touch layer with its own controller board, marked EETI and `EMR4822012A-T101MT`.
- Linux has a [driver for this netbook's eGalax touch panel](https://github.molgen.mpg.de/mariux64/linux/commit/0c3910c255d3f9caeef4ebad5d5a1156a2d33f69), and it connects over USB. EETI is the company behind eGalax.
- Still unknown: supply voltage, and which wires carry power, ground and USB data. Do not power it until these are known.
- Keep the controller board and its ribbon cables attached. Do not scratch, bend or peel the electrodes.

## Driver board (not bought)

The Raspberry Pi outputs HDMI and the panel only understands LVDS. A driver board translates between them and powers the panel.

Candidate: eBay seller `zhongweilz`, "For HSD100IFW1-A00/A05/F01 1024x600 LVDS 30-Pin Screen HDMI+VGA LCD Driver Board", EUR 20.20 plus EUR 7.48 shipping, seen on 22 December 2026.

These boards are sold for many panels, and some of those use a 12 V backlight. Ours uses 5 V, so the wrong version could destroy it. The seller replied on 23 December 2026. Nothing here has been measured:

| Question | Seller's answer |
|---|---|
| Configured for this exact panel? | Yes, for `HSD100IFW1-F01`, with 1024x600 firmware installed |
| 30-pin cable included? | Yes |
| Panel power, pins 2 and 3 | 3.3 V |
| Backlight power | 5 V, taken from a 5 V pin on the driver board. Pins 24-26 were not named |
| Second small plug on the cable | Connects to that 5 V pin, to power the backlight |
| Pins 5, 29 and 30 | "Should not exceed 3.6 V". This repeats our limit; it does not say what the board puts out |
| Power supply | 12 V DC, 3 A, 5.5 x 2.5 mm plug, positive in the centre. Not included |

The seller also says to make sure the panel still works before buying. Ours is untested.

On 25 December 2026 the seller sent a photo of a reference board, marked `W58CDT9-AV7`, Rev 02. It shows:

- a removable jumper cap (a small plug that joins two pins) that sets the panel power to 3.3 V. In another position it may give the panel a higher voltage, so check it before powering the board;
- a single red wire in a white plug right beside that cap, labelled "5V backlight";
- a blue wire that leaves the picture. Its purpose is unknown, but it may be the backlight on/off or brightness signal.

The photo does not show the voltages on pins 5, 29 and 30.

The board runs from 12 V, so 12 V may also be present near the 5 V pin. When it arrives, identify the 5 V pin with a multimeter before connecting the small plug. Then measure pins 2, 3, 5, 24-26, 29 and 30 at the cable end **before** plugging in the panel.

## Open question: the rest of the netbook

If the bottom half of the netbook still exists and works, it could drive the screen and touch by itself. That would replace both the driver board and the Raspberry Pi.

## Still needed

We already have a USB Mini-B cable, breadboard, jumper wires, multimeter, soldering iron, SD card and HDMI cable, so nothing needs buying before stage 5.

| Part | For stage |
|---|---|
| Resistors, capacitors, op-amps, protection diodes, BNC connector, scope probe | 5 |
| Raspberry Pi or similar and its power supply, driver board and its 12 V adapter | 6 |
| Enclosure | 7 |
