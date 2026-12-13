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
