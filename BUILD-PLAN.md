# Build plan

Steps 1, 2 and the printing need no circuit board, so they can be done in any order while other parts are on the way. Steps 3 to 9 run in order.

| Step | Needs | Waits for |
|---|---|---|
| 1. Load the firmware | RP2040-Zero, USB-C data cable | Nothing |
| 2. Make the three cables | Knob, button, LED, wiring parts | Nothing |
| Print the parts | Printer, filament | Nothing |
| 3. Pins on the modules | Modules, bare PCB | Nothing |
| 4. Resistors and small capacitors | PCB, those parts | 3 |
| 5. Connectors | JST board connectors | 4 |
| 6. Module headers | Female headers, all three modules | 3, 5 |
| 7. Large capacitors and checks | 10uF and 100uF capacitors | 6 |
| 8. Bench test | Steps 1, 2 and 7, speakers, SD card | 1, 2, 7 |
| 9. Final assembly | Printed parts, hardware | 8 |

If one small part is missing in steps 4 to 7, leave its position empty and carry on. The order runs from shortest to tallest only to make soldering easier. **Do not power the board with a part missing from it.** The LED cable is the exception: it can be plugged in later.

## 1. Load the firmware

- [x] Download the `.uf2.zip` from the [latest release](https://github.com/mloit/zbvr-firmware/releases/latest) and unzip it.
- [x] Plug in the RP2040-Zero. Hold RESET, hold BOOT, release RESET, then release BOOT.
- [x] Copy the `.uf2` file, not the zip, to the `RPI-RP2` drive that appears.
- [x] It restarts by itself. **On a bare module, expect a purple (blue/purple) light.** It is waiting for the DFPlayer, which is not connected yet. The firmware guide says green, but that is for a radio with the knob turned off.

No drive usually means a charge-only cable.

Done for the first RP2040-Zero on 2026-12-24.

## 2. Make the three cables

Follow `docs/Wiring Harness Assembly Guide.pdf`. Cut the four 12in leads in half to get eight. Seven are used. Check that the heatshrink fits over the crimps; if not, slide it on before soldering.

**Button** (2-pin): either wire in either position.

**LED** (3-pin at the board, 2-pin at the LED).

| Board plug | LED plug | LED leg |
|---|---|---|
| Pin 1 | Pin 1 | Long |
| Pin 2 | empty | |
| Pin 3 | Pin 2 | Short |

**Knob** (5-pin): hold it with the shaft facing away from you and the three terminals pointing down.

| Board plug | Knob terminal |
|---|---|
| Pins 1 and 2 | The two switch terminals on the back, either way round |
| Pin 3 | Right |
| Pin 4 | Centre |
| Pin 5 | Left |

- [ ] Button cable
- [ ] LED cable
- [ ] Knob cable
- [ ] With a meter: pins 1 and 2 of the knob cable connect only when the knob is past the click

## Print the parts

From [MakerWorld](https://makerworld.com/en/models/2163838-my-vintage-radio-offline-am-style-music-player):

- [ ] Shell Normal, with button
- [ ] Circuit Board Mount (PCB Version)
- [ ] **Back Plate for PCB Version**, the one with the USB opening. The "Battery Version" plate does not fit this build.
- [ ] The remaining parts, which are common to all versions
- [ ] Optional, print first: soldering aids (lead bender and PCB holder)

## 3. Pins on the modules

Skip any module that came with pins attached.

- [ ] Drop the pins into the bare PCB, long side down, as a jig. Set the module on top and solder.

Solder only the module. The pins must lift back out of the PCB.

## 4. Resistors and small capacitors

None of these have a direction.

- [ ] 1K: R1, R4, R5, R7
- [ ] 4.7K: R10
- [ ] 10K: R9
- [ ] Solder and clip
- [ ] 2K: R2, R3, R6
- [ ] 10K: R8
- [ ] 100 ohm: R13, R14
- [ ] Solder and clip
- [ ] 10nF (103): C1
- [ ] 100nF (104): C2, C3
- [ ] Solder and clip

R11, R12 and R15 stay empty in this build. R15 is only used by the optional [accent lighting](ACCENT-LIGHTING.md), which can be added later.

## 5. Connectors

Match the direction to the photos in the PCB guide before soldering.

- [ ] Speakers: J4, J5
- [ ] Button: J3
- [ ] LED: J1
- [ ] Knob: J2

## 6. Module headers

Plug each module into its headers to hold them straight, solder one or two pins per strip, remove the module, then solder the rest.

- [ ] M1, RP2040-Zero: two 9-pin, one 5-pin
- [ ] M2, DFPlayer: two 8-pin
- [ ] M4, generic amplifier: one 3-pin, three 2-pin

## 7. Large capacitors and checks

Both have a direction. The striped side is negative.

- [ ] 10uF at C4, stripe to the white mark on the board
- [ ] 100uF at J10, between the RP2040-Zero and the DFPlayer. Use the last two holes, at the `5V` end: stripe to `GND`, other leg to `5V`. [Pictures](https://github.com/mloit/zbvr/tree/main/docs/zbvr-pwb-v1-errata)
- [ ] Look over every joint for gaps and bridges
- [ ] With a meter and no modules fitted: no short between 5V and GND

## 8. Bench test

Test before it goes in the case.

- [ ] Format the card as FAT32 with an MBR partition table. Cards over 32GB usually come as exFAT, which will not work.
- [ ] Load music with the [Vintage Radio app](https://github.com/alexnoctis76/Vintage_radio/releases/latest), or by hand: folders `01`, `02` and so on with no gaps, files `001.mp3`, `002.mp3` and so on, constant bit rate, no ID3 tags
- [ ] Unplugged: fit the modules, card, speakers, button and knob cables, and the LED cable if it is made
- [ ] Plug in USB and turn the knob past the click

| Control | Result |
|---|---|
| Knob | On, off and volume |
| 1 short press | Next track |
| 2 short presses | Previous track |
| 3 short presses | Restart album |
| Long hold | Next album |

Light on the RP2040-Zero, from firmware 26.0.3:

| Light | Meaning |
|---|---|
| Green | Radio is off at the knob, waiting |
| Purple | Knob is on, waiting for the DFPlayer or the microSD card. Normal for a moment; if it stays, check both |
| Cyan | Playing the radio sound effect |
| Blue | Playing a song |
| Orange | Warning, such as resyncing the track list or restarting |
| Red | Error. Turn the knob off to restart it |

If anything gets hot or smells, unplug it and go back to step 7.

## 9. Final assembly

- [ ] Follow [Zion's assembly video](https://youtu.be/RLCvYiBWue8)
