# Build log

Newest first.

## 2026-12-24

- Started the project with most of the parts on hand.
- Collected the guides and wrote the parts checklist and build plan.
- Found that the v1.2 PCB guide predates a fix: a 100uF capacitor at J10 that stops the board resetting at switch-on. Added to the parts list and step 7.
- Checked the DigiKey packing list: enough parts for five radios, including the 100uF capacitor, and headers for the generic PAM8403 amplifier.
- Missing: XHP-3 housing for the LED cable. The packing list shows five shipped.
- Compared the packing list with the [DigiKey list](https://www.digikey.com/en/mylists/list/B0VSUA3P00): 28 of 29 lines match at five times the quantity. Line 19, the XHP-5 housing for the knob cable (455-2268-ND), was not shipped.
- Found an XHP-5 housing in a connector box, so the knob cable can go ahead once its fit is checked. XHP-3 is still missing. The order was for five radios.
- Correction: the XHP-3 housings did arrive. The XHP-5 was the missing one, and it has been found, so every connector is now on hand.
- All parts are now on hand, including the 100uF capacitor. Ready to start step 1.
- Looked into accent lighting with an Adafruit 6509 LED stick. It can run from the board with no other module, but needs a firmware change. Parked until the enclosure space and board layout are checked. Notes in [ACCENT-LIGHTING.md](ACCENT-LIGHTING.md).
- **Step 1 done for the first radio.** Loaded the firmware on one RP2040-Zero. The light is blue/purple, not the green the guide mentions. The firmware code shows this is right for a bare module: it is waiting for a DFPlayer. Added the light colours to step 8.
- Next: step 2, the three cables, and step 3, pins on the modules.
