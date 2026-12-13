# glovebox

A tiny Bluetooth audio receiver for cars that only have an AUX jack. Plug it into the car's USB port and the 3.5 mm AUX input. When you start the car it powers up, reconnects to your phone, and plays whatever you're listening to.

![glovebox PCB, 3D render](assets/readme/pcb-iso.png)

## Why

My car has no Bluetooth and I want to listen to music without a cable hanging off the dash. Cheap AUX dongles exist, but they use SBC at low bitrates, hum on car power, and need a button press every time. I wanted one that:

- sounds good with an iPhone (**AAC**, if the module's firmware has it: see Codecs under Parts)
- has a real **DAC** with a clean 3.5 mm line output, not a dongle's headphone amp
- **comes on with the ignition** and reconnects on its own
- charges and runs from **USB-C**
- is small enough to disappear in the center console

## Parts

| | |
| --- | --- |
| Bluetooth | Ebyte EWM104-BT5125(I2S) (Qualcomm QCC5125, stereo) or EWM104-BT3040(I2S) (QCC3040, mono per Ebyte). Same footprint and pins: the board takes either |
| Codecs | SBC for sure. The BT3040 user manual also lists AAC and aptX, but Ebyte's comparison table lists AAC for neither module and marks aptX as needing a Qualcomm license: ask the seller before buying |
| DAC | TI PCM5102A, 32-bit / 384 kHz capable, 112 dB SNR, 2.1 V RMS line out |
| Output | 3.5 mm TRS (PJ-320D) |
| Power | USB-C 5 V (charges the module's battery input) + optional 1S LiPo |
| Battery | optional 1S LiPo with its own protection board, soldered to two pads |
| Auto power | load switch follows the car's USB power (with an ~8 s hold), AUTO / ON solder jumper (AUTO by default) |
| PCB | 33 x 30 mm, 4 layers. JLCPCB assembles every part on the top; the Bluetooth module is hand soldered on the bottom, next to the 2.4 GHz antenna etched on the board |

## How it works

```
car USB-C 5 V ──► VCHG (module charger) ──────────────┐
              └─► Schottky OR ─► XC6206 3.3 V LDO ──► PCM5102A + module I/O
1S LiPo (protected) ─► Q1 load switch ─► VBAT (module)
                                   ▲
                    ignition RC (USB present) / ON jumper

phone ══ Bluetooth ══► QCC5125 / QCC3040 ── I2S ──► PCM5102A ──► RC filter ──► 3.5 mm jack ──► car AUX
```

- **No microcontroller.** The Bluetooth module runs its own firmware: pairing, reconnect, codecs, the charger.
- **Either module fits.** Both use the same 54-pad footprint and the same pins for power, USB, I2S, LEDs and reset. Only the pairing input differs (PIO2 on pin 31 for the BT3040, PIO4 on pin 25 for the BT5125), so both pins have their own test pad.
- **Ignition sensing**: the car's USB port only has power while the car is on. A small RC network turns Q1 on whenever USB is present and holds it for a few seconds after, so a crank-dip doesn't reset the module, but the battery isn't drained overnight.

## Board

![PCB top](assets/readme/pcb-top.png)

![PCB bottom](assets/readme/pcb-bottom.png)

## Cost

JLCPCB quote from December 2026, in USD. JLCPCB always makes at least 5 bare boards; you choose how many of them it assembles.

| | 5 assembled | 2 assembled |
| --- | ---: | ---: |
| PCB (5 boards made) | $8.00 | $8.00 |
| Parts | $13.80 | $6.45 |
| Extended part fees (USB-C, DAC, jack, ESD chip) | $12.36 | $12.36 |
| Setup | $8.24 | $8.24 |
| Stencil | $1.55 | $1.55 |
| Assembly labour | $1.19 | $0.52 |
| Nitrogen reflow | $0.91 | $0.86 |
| **Boards + assembly** | **$46.05** | **$37.98** |
| Per working board | $9.21 | $18.99 |

Most of the cost is fixed (setup, stencil and the extended part fees are $22.15 either way), so 3 more working boards only cost $8.07 more. I'm going with 5: the module is hand soldered on the bottom, so spares are useful.

Shipping to Canada for the 5-board order is **$1.50** with Global Standard Direct Line (8-12 business days, a discount from $8.33), or $24.82 with UPS (3-5 business days). With the cheap shipping the order comes to **$47.55**. My account also had a $6 coupon, which brought it down to $41.55.

![The 5-board order in the JLCPCB cart](assets/readme/jlcpcb-cart.png)

### Total

The Bluetooth module comes from AliExpress, so here's everything together for one working glovebox. CAD at 1.438 CAD per USD (December 2026):

| | USD | CAD |
| --- | ---: | ---: |
| JLCPCB: 5 boards, 5 assembled | $46.05 | $66.22 |
| JLCPCB shipping (Global Standard) | $1.50 | $2.16 |
| Bluetooth module: EWM104-BT5125(I2S), AliExpress, free shipping | $9.73 | $13.99 |
| **Total** | **$57.28** | **$82.37** |

That's before sales tax and import fees (and before my $6 JLCPCB coupon, which brings it to about US$51.28 / C$73.74). The other 4 boards are already assembled, so each extra glovebox is just another module (C$13.99).

Not included:

- **Case:** I'm printing the box and lid myself on my own 3D printer, so it's only a little filament.
- **Battery:** optional, because the car's USB powers the board.
- **Cables:** an AUX cable and a USB cable, which most people already have.

Everything is listed in [BOM.csv](BOM.csv).

## Firmware

No firmware or code is needed on my side. There's no microcontroller on the board, and the Bluetooth module's stock firmware should handle everything: pairing, reconnecting to the phone, the audio codecs, the I2S output to the DAC and the battery charger. If the first board shows a setting needs changing (like the device name or auto-reconnect), the module can be configured over the USB-C port with Qualcomm's configuration tool, which is still not code.
