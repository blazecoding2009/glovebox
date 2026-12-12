# glovebox

A tiny Bluetooth audio receiver for cars that only have an AUX jack. Plug it into the car's USB port and the 3.5 mm AUX input. When you start the car it powers up, reconnects to your phone, and plays whatever you're listening to.

![glovebox PCB, 3D render](assets/readme/pcb-iso.png)

## Why

My car has no Bluetooth and I want to listen to music without a cable hanging off the dash. Cheap AUX dongles exist, but they use SBC at low bitrates, hum on car power, and need a button press every time. I wanted one that:

- sounds good with an iPhone (**AAC**, plus aptX for Android)
- has a real **DAC** with a clean 3.5 mm line output, not a dongle's headphone amp
- **comes on with the ignition** and reconnects on its own
- charges and runs from **USB-C**
- is small enough to disappear in the center console

## Parts

| | |
| --- | --- |
| Bluetooth | Ebyte EWM104-BT3040(I2S), Qualcomm QCC3040, Bluetooth 5.2 |
| Codecs | AAC, SBC, aptX / aptX HD / aptX Adaptive |
| DAC | TI PCM5102A, 32-bit / 384 kHz capable, 112 dB SNR, 2.1 V RMS line out |
| Output | 3.5 mm TRS (PJ-320D) |
| Power | USB-C 5 V (charges the module's battery input) + optional 1S LiPo |
| Battery | optional 1S LiPo with its own protection board, soldered to two pads |
| Auto power | load switch follows the car's USB power (with an ~8 s hold), AUTO / ON solder jumper (AUTO by default) |
| PCB | 42 x 31.6 mm, 4 layers, every SMD part on the top side (JLCPCB assembly), 2.4 GHz antenna etched on the board |

## How it works

```
car USB-C 5 V ──► VCHG (module charger) ──────────────┐
              └─► Schottky OR ─► XC6206 3.3 V LDO ──► PCM5102A + module I/O
1S LiPo (protected) ─► Q1 load switch ─► VBAT (module)
                                   ▲
                    ignition RC (USB present) / ON jumper

phone ══ Bluetooth (AAC) ══► QCC3040 ── I2S ──► PCM5102A ──► RC filter ──► 3.5 mm jack ──► car AUX
```

- **No microcontroller.** The QCC3040 module runs its own firmware: pairing, reconnect, codecs, the charger.
- **Ignition sensing**: the car's USB port only has power while the car is on. A small RC network turns Q1 on whenever USB is present and holds it for a few seconds after, so a crank-dip doesn't reset the module, but the battery isn't drained overnight.

## Board

![PCB top](assets/readme/pcb-top.png)

![PCB bottom](assets/readme/pcb-bottom.png)
