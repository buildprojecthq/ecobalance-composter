<div align="center">

# 🌱 EcoBalance: Automated Aerobic Kitchen-Waste Composter

**Zero-odor, closed-loop kitchen composting powered by continuous paddle aeration & gas-triggered dry-leaf dosing.**

[![Platform](https://img.shields.io/badge/Platform-Arduino%20Nano%20%28ATmega328P%29-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Sensor](https://img.shields.io/badge/Sensor-MQ--135%20Gas%20%2F%20VOC-10B981?style=for-the-badge)](firmware/main.ino)
[![Actuation](https://img.shields.io/badge/Actuation-12V%2030%20RPM%20%2B%20SG90%20Servo-F59E0B?style=for-the-badge)](firmware/main.ino)
[![Built by](https://img.shields.io/badge/Built%20by-buildproject.in-2563EB?style=for-the-badge)](https://buildproject.in/)

</div>

---

## ✨ Why EcoBalance?

Wet kitchen scraps compact quickly, block oxygen, and turn foul-smelling (`NH₃`, `H₂S`, VOCs). **EcoBalance** solves this autonomously in a compact `30 × 20 × 20 cm` benchtop unit:

| Feature | How It Works |
| :--- | :--- |
| 🌀 **Continuous Aeration** | A `12V 30 RPM` geared motor turns 4 staggered curved PVC paddles inside a `~2.4 L` transparent drum—gently folding waste to keep it oxygen-rich. |
| 👃 **Smart Odor Detection** | An `MQ-135` sensor monitors headspace gases with a `5-minute` warm-up gate, `5-sample` smoothing, and Schmitt-trigger hysteresis. |
| 🍂 **Auto Dry-Leaf Dosing** | When anaerobic gas crosses `RED_ENTER (180)`, an `SG90` servo smoothly opens the overhead hopper chute for `1 s` to drop carbon-rich dry leaves. |
| 🚦 **3-LED Live Diagnostics** | Instant visual status via **Green** (healthy), **Yellow** (rising gas), and **Red** (dispensing) LEDs + `9600` baud Serial telemetry. |

---

## 📸 Prototype Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/20261126_172610.jpg.jpeg" alt="Front-Side Elevation" />
      <br />
      <sub><b>1. Front Elevation</b> — Open 30×20×20 cm aluminum frame, 12V motor, 4 PVC paddles & 3-LED panel</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/20261126_172711.jpg.jpeg" alt="Angled Three-Quarter View" />
      <br />
      <sub><b>2. Three-Quarter View</b> — Staggered paddle geometry, 608ZZ lid bearing & clean wire harness</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/20261126_173003.jpg.jpeg" alt="Operational Green LED State" />
      <br />
      <sub><b>3. Live Monitoring</b> — MQ-135 active & solid Green LED confirming normal aerobic state</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/20261126_173411.jpg.jpeg" alt="Top-Down Plan View" />
      <br />
      <sub><b>4. Top-Down Layout</b> — Sloped PVC foam board dry-leaf hopper, LM2596 buck & Arduino Nano</sub>
    </td>
  </tr>
</table>

> 🎥 **Watch it in action:** [`assets/20261126_173053.mp4`](assets/20261126_173053.mp4)

---

## ⚡ System Architecture

```text
  12V 2A Adapter ──┬──▶ PWM Speed Controller ──▶ 12V 30 RPM Motor ──▶ 8mm Shaft & 4 PVC Paddles
                   │
                   └──▶ LM2596 Buck (5.0V) ──▶ Arduino Nano (ATmega328P)
                                                  ├── A0 : MQ-135 Gas Sensor
                                                  ├── D9 : SG90 Chute Servo (110° ↔ 170°)
                                                  └── D4 / D3 / D2 : Green / Yellow / Red LEDs
```

> [!TIP]
> **Clean Power Isolation:** The `LM2596` switching buck converter (~85–90% efficient) powers the `5V` logic rail directly, preventing thermal shutdown and keeping `MQ-135` ADC readings rock-steady.

---

## 🔄 How It Works in 4 Steps

1. **Load & Tumble:** Add wet kitchen scraps via the yellow screw-on lid and crushed dry leaves into the top hopper. The `30 RPM` paddles continuously aerate the mix.
2. **Warm-Up Gate (`5 min`):** On boot, LEDs stay `OFF` while the `MQ-135` heater stabilizes, then **Green** lights up (`< 162` ADC).
3. **Early Warning:** Rising moisture/VOCs (`≥ 162` ADC) trigger the **Yellow LED** (`STATE_YELLOW`).
4. **Auto-Balance:** At `≥ 180` ADC (`STATE_RED`), the **Red LED** lights up and the `SG90` servo ramps open (`110° → 170°`), drops dry leaves for `1 s`, and cools down for `12 s`—restoring porosity and the `C:N` ratio.

---

## 🚀 Quick Start

1. Open [`firmware/main.ino`](firmware/main.ino) in **Arduino IDE** (uses built-in `<Servo.h>` & `<EEPROM.h>`).
2. Select **Arduino Nano (`ATmega328P`)** and upload.
3. Open **Serial Monitor (`9600` baud)**, plug in the `12V 2A` adapter, and tune the PWM knob for smooth tumbling.

```text
Warm-up complete. Monitoring active.
Raw: 145 | V: 0.71 | GREEN
Raw: 168 | V: 0.82 | YELLOW
Raw: 186 | V: 0.91 | RED -> Dispensing dry leaves
```

---

## 📂 Repository Structure

```text
ecobalance-composter/
├── assets/                          # 4 prototype photos + demo video
├── firmware/main.ino                # Arduino Nano hysteresis FSM & servo control
├── components.md                    # Hardware components reference
├── EcoBalance_Composter_Project_Report.pdf
└── README.md
```

---

<div align="center">

### 🚀 Built by [buildproject.in](https://buildproject.in/)

Designed, fabricated, and bench-tested by **[buildproject.in](https://buildproject.in/)**.  
Explore more verified hardware builds, BOM estimators, and pinout tools on **[buildproject.in](https://buildproject.in/)** • **[GitHub (@buildprojecthq)](https://github.com/buildprojecthq)**

</div>
