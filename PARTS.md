# Parts checklist

Quantities are for one radio, standard USB-powered build. Tick what is on hand. "Step" refers to [BUILD-PLAN.md](BUILD-PLAN.md).

## Decide first: which amplifier?

The board takes either module, and the headers differ. Check yours before soldering step 6.

| Amplifier | Board position | Female headers |
|---|---|---|
| DFRobot DFR0119-O (DigiKey) | M3 | 1x 6-pin, 1x 4-pin |
| Generic PAM8403 (Amazon) | M4 | 1x 3-pin, 3x 2-pin |

## Circuit board

| Have | Qty | Part | Goes to | Step |
|---|---|---|---|---|
| [ ] | 1 | Bare PCB, ZBVR-ZERO-PWB | | 3 to 7 |
| [ ] | 4 | 1K resistor | R1, R4, R5, R7 | 4 |
| [ ] | 1 | 4.7K resistor | R10 | 4 |
| [ ] | 2 | 10K resistor | R8, R9 | 4 |
| [ ] | 3 | 2K resistor | R2, R3, R6 | 4 |
| [ ] | 2 | 100 ohm resistor | R13, R14 | 4 |
| [ ] | 1 | 10nF ceramic capacitor (marked 103) | C1 | 4 |
| [ ] | 2 | 100nF ceramic capacitor (marked 104) | C2, C3 | 4 |
| [ ] | 2 | JST PH 2-pin connector, B2B-PH-K-S | J4, J5 (speakers) | 5 |
| [ ] | 1 | JST XH 2-pin connector, B2B-XH-A | J3 (button) | 5 |
| [ ] | 1 | JST XH 3-pin connector, B3B-XH-A | J1 (LED) | 5 |
| [ ] | 1 | JST XH 5-pin connector, B5B-XH-A | J2 (knob) | 5 |
| [ ] | 2 | 9-pin female header | M1 | 6 |
| [ ] | 1 | 5-pin female header | M1 | 6 |
| [ ] | 2 | 8-pin female header | M2 | 6 |
| [ ] | set | Amplifier female headers, see above | M3 or M4 | 6 |
| [ ] | 1 | 10uF electrolytic capacitor | C4 | 7 |
| [ ] | 1 | **100uF electrolytic capacitor**, 16YXJ100M5X11, DigiKey 1189-2195-ND or similar | J10 | 7 |

**The 100uF capacitor is not in the v1.2 PDF.** It is a later fix in the online guide, for boards that reset when switched on. Check whether it came with your order.

## Modules

| Have | Qty | Part | Step |
|---|---|---|---|
| [ ] | 1 | RP2040-Zero | 1, 3, 6 |
| [ ] | 1 | DFPlayer Mini, DFR0299 | 3, 6 |
| [ ] | 1 | PAM8403 amplifier, either type above | 3, 6 |

## Wiring

| Have | Qty | Part | Step |
|---|---|---|---|
| [ ] | 1 | 10K potentiometer with switch | 2 |
| [ ] | 1 | Pushbutton | 2 |
| [ ] | 1 | LED, 3mm or 5mm | 2 |
| [ ] | 2 | JST XHP-2 housing | 2 |
| [ ] | 1 | JST XHP-3 housing | 2 |
| [ ] | 1 | JST XHP-5 housing | 2 |
| [ ] | 2 | 6in JST XH pre-crimped lead, both ends crimped | 2 |
| [ ] | 4 | 12in JST XH pre-crimped lead, cut in half | 2 |
| [ ] | 2 + 5 | Heatshrink, 1/16in and 1/8in (optional) | 2 |

## Final assembly

| Have | Qty | Part | Step |
|---|---|---|---|
| [ ] | 1 | Printed enclosure set | 9 |
| [ ] | 2 | Speaker | 8, 9 |
| [ ] | 1 | microSD card, 32GB or less is simplest | 8 |
| [ ] | 4 | M3x5 screw, mount and back | 9 |
| [ ] | 1 | M3x6 screw, antenna | 9 |
| [ ] | 4 | M2x6 screw, speakers | 9 |
| [ ] | 4 | BT2x6 self-tapping screw, circuit board | 9 |
| [ ] | 5 | M3 heat-set insert | 9 |
| [ ] | 1 | USB-C cable that carries data | 1, 8 |
| [ ] | 1 | USB charger block | 9 |
| [ ] | 1 | Knob (optional) | 9 |
| [ ] | 1 | Telescopic antenna (optional) | 9 |

## Tools

Soldering iron, solder, wire cutters and wire strippers are required. A multimeter is worth having for the checks in step 7. Also useful: solder wick, tweezers, heat gun, marker and ruler.
