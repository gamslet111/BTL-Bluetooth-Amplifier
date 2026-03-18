# BTL Bluetooth Amplifier — V2.2

A custom-designed **Class-D Bluetooth audio amplifier** on a 4-layer SMD PCB, built in Altium Designer.  
Designed by **Kilian Pfeifer** as part of a school project at HTL St. Pölten.

---

## Origin Story

I started with a functional but inefficient **THT-based (Through-Hole) Bluetooth amplifier**. It consumed too much power and was too bulky for modern applications. My vision was to **re-engineer it into a professional, market-ready product** — smaller, more efficient, and properly packaged.

The result is this fully custom **4-layer SMD PCB** featuring a Class-D amplifier IC, a Bluetooth audio receiver module, onboard power regulation, interior lighting, and a 3D-printed enclosure. From THT prototype to finished product.

---

## Photos

<p align="center">
  <img src="images/photos/photo_04.jpg" width="45%" alt="Amplifier in enclosure"/>
  &nbsp;&nbsp;
  <img src="images/photos/photo_14.jpg" width="45%" alt="Assembled PCB top view"/>
</p>
<p align="center">
  <img src="images/photos/photo_19.jpg" width="45%" alt="PCB without enclosure"/>
  &nbsp;&nbsp;
  <img src="images/photos/photo_22.jpg" width="45%" alt="PCB bottom side SMD"/>
</p>

---

## PCB Layout

| Top Layer | Bottom Layer |
|:---------:|:------------:|
| ![PCB Top](images/pcb/pcb_top.jpg) | ![PCB Bottom](images/pcb/pcb_bottom.png) |

> Designed in **Altium Designer** · 4-layer SMD PCB · Version 2.2 · January 2024

---

## How the Circuit Works

### 1. Bluetooth Audio Reception

A dedicated **Bluetooth Audio DIY module** (the green daughterboard) wirelessly receives audio from a smartphone or any Bluetooth source. It outputs an analog stereo signal and exposes a **MUTE pin** for hardware muting. The red status LED indicates the connection state.

### 2. Class-D Amplification (TPA3125)

The core of the circuit is the **TPA3125D2** by Texas Instruments — an efficient Class-D stereo audio power amplifier IC.

**How does Class-D work?**

Unlike traditional Class-AB amplifiers, a Class-D amplifier uses **Pulse Width Modulation (PWM)**:

1. The analog input signal is compared against a high-frequency triangle wave.
2. This produces a PWM signal whose duty cycle encodes the audio waveform.
3. Power transistors switch the supply rail to the output — fully ON or fully OFF.
4. An **LC low-pass filter** at the output reconstructs the analog audio signal.

**Advantage:** Efficiency >85% (vs. ~50% for Class-AB) → minimal heat generation, compact design possible.

```
BT Module → Analog Signal → TPA3125 (PWM) → LC Filter → Speaker Output
```

### 3. Power Supply

- **Input:** 12–24 V DC via barrel jack
- **78xx linear regulator:** Steps down the supply to a stable logic voltage (5 V or 12 V) for the Bluetooth module and auxiliary logic
- **Bulk capacitors:** Two TDK electrolytic caps (470 µF / 10 V each) buffer the supply and suppress voltage dips under transient loads

### 4. Interior Lighting

A dedicated schematic sheet (`lighting.SchDoc`) drives internal LEDs that illuminate the inside of the enclosure, giving the unit a distinctive look when viewed from above.

### 5. Connectors & Pinout

| Designator | Function |
|-----------|----------|
| J1 | DC power input (barrel jack, 5.5/2.1 mm) |
| J2 | Speaker output channel L (screw terminal) |
| J7 / J8 | Speaker output channel R (screw terminal) |
| J3 | Analog audio input (3.5 mm jack / RCA) |
| J9 / J10 | Additional output terminals |
| IC1 | TPA3125 Class-D amplifier |
| IC30 / IC31 | Bluetooth module + 78xx regulator |

---

## Schematics Overview

The schematic is split across three sheets (Altium `.SchDoc`):

| File | Contents |
|------|----------|
| `amplifier.SchDoc` | TPA3125 amplifier stage, LC output filter, speaker terminals |
| `bluetooth.SchDoc` | Bluetooth module interface, MUTE logic, audio coupling |
| `lighting.SchDoc` | LED lighting circuit |

---

## Bill of Materials (excerpt)

| Component | Designator | Description |
|-----------|-----------|-------------|
| TPA3125D2 | IC1 | Class-D stereo amplifier, Texas Instruments |
| Bluetooth Audio DIY Module | IC30 | BT 4.2 audio receiver |
| 78xx | IC31 | Linear voltage regulator (5 V / 12 V) |
| TDK 470 µF / 10 V | C… | Bulk electrolytic capacitors |
| Inductors | L1–L6 | Output LC filter chokes |
| SMD resistors / capacitors | R, C | 0402 / 0603 packages |
| DC barrel jack (CJ-25) | J1 | 5.5 / 2.1 mm |
| Screw terminals | J2, J7–J10 | Speaker outputs |
| 3.5 mm jack (SJ-3523-SMT) | J3 | Analog audio input |
| Status LED | D2 | Bluetooth connection indicator |
| Lighting LEDs | D31 | Interior illumination |

---

## Project Structure

```
BTL-Bluetooth-Amplifier/
│
├── README.md
├── .gitignore
│
├── schematics/              # Altium Designer project files
│   ├── BTL_SMD.PrjPcb       # Main project file
│   ├── BTL_PCB_V2.2.PcbDoc  # PCB layout
│   ├── amplifier.SchDoc     # Amplifier schematic sheet
│   ├── bluetooth.SchDoc     # Bluetooth schematic sheet
│   └── lighting.SchDoc      # Lighting schematic sheet
│
├── gerber/                  # Manufacturing files (Gerber + drill)
│   ├── *.GTL / .GBL         # Top / Bottom copper layers
│   ├── *.GTO / .GBO         # Top / Bottom silkscreen
│   ├── *.GTS / .GBS         # Top / Bottom solder mask
│   ├── *.GKO                # Board outline (keep-out)
│   ├── *.G1 / .G2           # Inner copper layers
│   ├── *.GM1                # Mechanical layer
│   └── drill.txt            # NC drill file (Excellon format)
│
├── libraries/               # Altium schematic & PCB libraries
│   ├── PWM-BT_BAUW.SCHLIB   # Custom schematic library (all project parts)
│   ├── PWM-BT_BAUW.PcbLib   # Custom PCB library (footprints)
│   ├── LSM0603443V.*        # Inductor library
│   ├── SJ-3523-SMT-TR.*     # CUI audio jack library
│   └── CUI_SJ-3523-SMT-TR.PcbLib
│
├── docs/
│   └── PCB_Layout_V2.2.pdf  # Full PCB layout export (all layers)
│
└── images/
    ├── pcb/
    │   ├── pcb_top.jpg       # PCB render — top
    │   └── pcb_bottom.png    # PCB render — bottom
    └── photos/
        └── photo_01–22.jpg   # Build photos of the finished unit
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Altium Designer** | Schematic capture & PCB layout |
| Gerber viewer (e.g. [EasyEDA Gerber Viewer](https://gerber-viewer.easyeda.com)) | View Gerber files without Altium |

---

## Enclosure

The enclosure was **custom-designed and manufactured via FDM 3D printing**. It is dimensioned so that all connectors (screw terminals, barrel jack, audio jack) are accessible from the front panel. The interior lighting shines upward through the open top frame.

---

## Author

**Kilian Pfeifer**  
HTL St. Pölten — Electronics & Technical Computer Science  
PCB Version 2.2 · January 2024
