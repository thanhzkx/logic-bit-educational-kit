
cd D:\logic-bit-educational-kit

$readme = @'
<h1 align="center">🚀 Logic Bit</h1>

<p align="center">
  Educational Digital Logic Hardware Kit
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-Digital%20Electronics-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/PCB-Altium%20Designer-A5915F?style=flat-square&logo=altiumdesigner"/>
  <img src="https://img.shields.io/badge/Logic-6%20Gates-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/EdTech-Electroverse-purple?style=flat-square"/>
</p>

## 📖 Overview

Logic Bit is a rocket-shaped educational hardware kit 
co-developed at Electroverse to introduce students to 
digital electronics through hands-on logic gate experiments.

The product features a custom PCB, interchangeable logic ICs,
binary input switches, and LED output indicators.

## ✨ Key Features

- Six fundamental logic gates: AND, OR, NAND, NOR, XOR, NOT.
- Custom rocket-shaped PCB.
- Interchangeable DIP-14 logic ICs.
- Interactive binary input switches.
- LED output indicators.
- CR2032 battery-powered design.
- Illustrated assembly and user manual.

## 📸 Hardware Design

<p align="center">
  <img src="images/logic-bit-pcb.png" width="70%" alt="Logic Bit PCB"/>
</p>

<p align="center">
  <em>Logic Bit custom PCB</em>
</p>

## 🛠️ Tools & Technologies

| Category | Technology |
|---|---|
| PCB Design | Altium Designer |
| Circuit Design | Digital Logic |
| Components | 74-Series Logic ICs |
| Power Supply | CR2032 |
| Interface | Switches and LEDs |

## 📂 Project Files

| Directory | Description |
|---|---|
| [hardware/altium](hardware/altium/) | Altium design files |
| [images](images/) | Product images |
| [docs](docs/) | Product documentation |

📄 [Logic Bit User Manual (Vietnamese)](docs/Logic_Bit_User_Manual_VI.pdf)

## 🤝 Contribution

- **Nguyen Minh Thanh** — Co-inventor & Hardware Co-designer.
- **Maria Nhu** — Co-inventor, Co-designer & Documentation.
- **Ngo Hoang Nhat Anh** — Graphic Design & Illustrations.

Developed collaboratively at [Electroverse](https://www.facebook.com/electroverse25).

---

<p align="center">
  <strong>Nguyen Minh Thanh</strong><br>
  Electronics & Telecommunications Engineering
</p>
'@

[System.IO.File]::WriteAllText(
    (Join-Path (Get-Location).Path "README.md"),
    $readme,
    (New-Object System.Text.UTF8Encoding($false))
)
