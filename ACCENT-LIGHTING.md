# Accent lighting (optional, parked)

Status on 2026-12-24: an idea for later, not part of the current build. First check the space in the enclosure and where parts sit on the board. Build the board as planned, because everything here can be added afterwards.

## Part

[Adafruit 6509](https://www.adafruit.com/product/6509): NeoPixel stick with eight LEDs that mix warm white, cool white and amber. 5V, 50.8 x 10.1 x 2.5 mm, plus room for wires.

## Wiring

Use the end of the stick marked **DIN**.

| Stick pad | Goes to |
|---|---|
| 5V | J12 pad 1 (5V, switched by the knob) |
| GND, either one | J12 pad 4 (GND) |
| DIN | J1 pin 2, the empty middle spot in the LED cable's XHP-3 housing |
| Other GND | Leave empty |

- **R15:** fit a plain wire. The schematic calls for 470 ohm, but the stick already has 470 ohm on its data line.
- **R1:** leave the 1K resistor in place. The schematic says to replace it with a wire for a NeoPixel on J1, but the ordinary panel LED would then have no resistor.
- **J10:** do not take 5V from here. It stays on when the radio is off.
- **DOUT end:** only for chaining another stick.

## Questions answered

**What does using J12 give up?** Nothing this build uses. J12 is an unused spot for a USB port on the DFPlayer. The stick uses only its 5V and GND pads, so the two data pads stay free.

**Are the stick's two ground pads separate?** No. In Adafruit's board file all the GND pads are one connection. To confirm on the real part, a meter should beep between them, and neither should beep to 5V.

## Firmware changes needed

Not started. In firmware 26.0.3:

- `config.py` drives the RP2040-Zero's own light on GPIO16. The stick would be on GPIO6, so it needs its own setting.
- `led.py` sets only the first LED and sends three colour channels. The stick has eight LEDs and uses four channels.
- Hold the data line low while the radio is off. The RP2040-Zero stays powered then but the stick does not, and it should not be fed through its data pin.
- Cap the brightness, for a soft glow and a small power draw.

## Still to decide

- [ ] Does the stick fit, and where?
- [ ] Steady glow, or something that reacts to the radio?
- [ ] Bench test the stick before fitting it. The RP2040 sends 3.3V data to a 5V stick, which often works but is not guaranteed. If it flickers, it needs a 5V level shifter such as a 74AHCT125.

## Sources

- [Radio board schematic](https://github.com/mloit/zbvr/blob/main/assets/zbvr-pwb-v1-a-sch.pdf): J1, J12, R1, R15
- [Adafruit board files](https://github.com/adafruit/NeoPixel-Sticks): `NeoPixel Stick 8 WWA rev D`
- [Radio firmware](https://github.com/mloit/zbvr-firmware)
