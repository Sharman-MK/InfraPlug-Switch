<div align="center">

# ⚡ Infraplug Switch

**Arduino Nano–Powered Smart Infrared 3-Way AC Socket Extension & Interactive 3D Digital Twin**

[![MCU](https://img.shields.io/badge/MCU-Arduino_Nano_(ATmega328P)-00979D?style=for-the-badge&logo=arduino&logoColor=white)](./CoreFiles/remotesocket.ino)
[![Wireless](https://img.shields.io/badge/Optical_Link-38kHz_NEC_Infrared-9333EA?style=for-the-badge)](#pinout--wiring-schedule)
[![AC Rating](https://img.shields.io/badge/AC_Load-240V_50Hz_%E2%80%A2_10A_Dual_Relay-DC2626?style=for-the-badge)](#digital-cad-schematics)
[![Web Twin](https://img.shields.io/badge/3D_Simulation-Three.js_WebGL-0EA5E9?style=for-the-badge&logo=threedotjs&logoColor=white)](./index.html)

<br />

<img src="./Assets/product-hero.jpg" alt="Infraplug Switch Studio Prototype Render" width="92%" />

<p>
  <em>Point. Click. Power Control — A modular 4-gang (3" × 12") BS 1363 extension combining 1 Always-On Direct AC outlet with 2 optocoupler-isolated Infrared Remote–controlled outlets.</em>
</p>

</div>

---

## ✨ Overview

**Infraplug Switch** upgrades a standard heavy-duty surface-mount extension bar into a wireless infrared smart power strip using an **Arduino Nano**, a **VS1838B 38 kHz IR receiver** soldered onto a **FR4 Prototype PCB**, and an opto-isolated **5V 2-Channel Songle Relay Module (`HL-52S`)**.

Alongside the hardware firmware, this repository includes a self-contained **Interactive Web Simulation & 360° 3D CAD Showcase** ([`index.html`](./index.html)) that runs directly in any modern browser with zero build steps.

### Key Highlights
- **1 + 2 Hybrid Outlet Architecture:** Bay 1 provides direct unswitched 240V AC power, Bay 2 conceals the electronic control stack behind a modified blank faceplate with an optical IR window, and Bays 3 & 4 provide independent IR-switched 240V AC outlets.
- **Interactive Hardware & Wiring Simulator:** Test the 17-key IR remote, toggle 240V mains and physical socket rockers, monitor live Arduino pin states and wattage, or run the guided **Auto-Demo Sequence**.
- **Full 360° Realistic 3D Model (`Three.js`):** Orbit freely in 360°, zoom into macro close-ups (`Relay HL-52S`, `Arduino Nano`, `VS1838B IR`), toggle translucent X-ray casing, and slide the **Exploded View (0%–100%)** with live-attached dynamic wiring.
- **Live Firmware Studio:** Built-in collapsible `.ino` editor and verifier that parses pin assignments and IR codes and flashes changes straight into the browser simulation.

---

## 📐 Digital CAD Schematics

### Full 4-Gang Electrical & Electronic Wiring Schematic
<p align="center">
  <img src="./Assets/digital-wiring-schematic.svg" alt="Infraplug Switch Full Digital CAD Wiring Schematic" width="96%" />
</p>

### Electronic & Relay Control Sub-Circuit
<p align="center">
  <img src="./Assets/digital-nano-relay.svg" alt="Arduino Nano, Prototype PCB, HL-52S Relay and VS1838B Sub-Circuit" width="88%" />
</p>

---

## 🔌 Pinout & Wiring Schedule

### Low-Voltage Electronic Connections (5V DC Logic)

| Module / Sensor | Terminal | Arduino Nano Pin | Logic / Notes |
| :--- | :--- | :--- | :--- |
| **VS1838B IR Receiver** | `OUT` (Pin 1) | **`A2`** | 38 kHz demodulated IR data input |
| **VS1838B IR Receiver** | `GND` (Pin 2) | **`A3`** | Configured `OUTPUT` `LOW` (`0V` reference on Proto-PCB) |
| **VS1838B IR Receiver** | `VCC` (Pin 3) | **`A4`** | Configured `OUTPUT` `HIGH` (`+5V` supply on Proto-PCB) |
| **HL-52S 2-CH Relay** | `IN1` | **`D7`** | **Active-LOW** (`LOW` = Socket 1 ON, `HIGH` = OFF) |
| **HL-52S 2-CH Relay** | `IN2` | **`D6`** | **Active-LOW** (`LOW` = Socket 2 ON, `HIGH` = OFF) |
| **HL-52S 2-CH Relay** | `VCC` | **`5V`** | +5V DC rail for relay coils & optocouplers |
| **HL-52S 2-CH Relay** | `GND` | **`GND`** | Common DC ground (pin between `RST` and `VIN`) |

### High-Voltage Mains Routing (240V AC 50Hz)

| Line | Wire Color | Routing Path |
| :--- | :--- | :--- |
| **Live (`L`)** | 🔴 Red | `13A Fused Plug (L)` → `Bay 1 Direct Socket (L)` → `Relay COM1 & COM2` |
| **Switched Live 1** | 🟠 Brown / Red | `Relay CH1 (NO1)` → `Bay 3 Controlled Socket 1 (L)` |
| **Switched Live 2** | 🟣 Crimson / Red | `Relay CH2 (NO2)` → `Bay 4 Controlled Socket 2 (L)` |
| **Protective Earth (`E ⏚`)** | 🟢 Green | `13A Plug (E)` → Common bus across `Bay 1`, `Bay 3`, and `Bay 4` `(E)` |
| **Neutral (`N`)** | ⚫ Black | `13A Plug (N)` → Common return bus across `Bay 1`, `Bay 3`, and `Bay 4` `(N)` |

> [!CAUTION]
> **High-Voltage Safety:** This hardware switches **240V AC mains electricity**. Always unplug the 13A mains plug before opening the enclosure, ensure full Creepage/Clearance isolation between the FR4 Prototype PCB and the AC screw terminals, and verify Earth continuity across all socket outlets prior to operation.

---

## 🧰 Bill of Materials (BOM)

| # | Component | Qty | Purpose |
| :-: | :--- | :-: | :--- |
| 1 | **Arduino Nano (ATmega328P)** | 1× | Main microcontroller decoding IR commands & driving relays |
| 2 | **5V 2-Channel Relay Module (`HL-52S`)** | 1× | Optocoupler-isolated Songle `SRD-05VDC-SL-C` (10A 250VAC) switching |
| 3 | **VS1838B IR Receiver LED** | 1× | 38 kHz infrared optical receiver |
| 4 | **IR Remote Control** | 1× | 17-key NEC handheld transmitter (or compatible TV remote) |
| 5 | **13A Electric Socket Outlet (BS 1363)** | 3× | 1× Direct AC outlet + 2× Relay-switched AC outlets |
| 6 | **1-Gang Blank Wall Socket Plate** | 1× | Covers Bay 2 electronics & houses the circular IR sensor window |
| 7 | **3" × 12" White Surface Switch Box** | 1× | 4-gang PVC pattress enclosure |
| 8 | **Double-Sided FR4 Prototype PCB** | 1× | Soldered carrier board for Arduino Nano & VS1838B |
| 9 | **13A 3-Pin Fused Plug (BS 1363)** | 1× | Mains input plug with BS 1362 cartridge fuse |
| 10 | **3-Core Insulated Mains Cable** | 1× | Heavy-duty Live, Neutral, and Earth wiring |
| 11 | **Dupont Jumper Wires** | 4× | Connects `5V`, `GND`, `D7`, and `D6` between Nano PCB and Relay |

---

## 🚀 Quick Start

### 1. Run the Web Simulation & 3D Viewer
No dependencies or build tools are required—`Three.js` is bundled locally in [`Assets/three.min.js`](./Assets/three.min.js):
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/infraplug-switch.git
   cd infraplug-switch
   ```
2. Open [`index.html`](./index.html) directly in your browser.

### Deploy to GitHub Pages (`github.io`)
1. Push every file (including the hidden `.nojekyll` file) to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Infraplug Switch"
   git branch -M main
   git remote add origin https://github.com/<your-username>/infraplug-switch.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings → Pages → Build and deployment**, set **Source** to `Deploy from a branch`, then pick **Branch:** `main` and **Folder:** `/ (root)`, and click **Save**.
3. After about 1–2 minutes, the site is live at `https://<your-username>.github.io/infraplug-switch/`.

> [!NOTE]
> GitHub Pages is **case-sensitive**. Keep the `Assets/` folder name capitalized exactly as it is, because `index.html` references `./Assets/...`.

### 2. Flash the Arduino Nano Firmware
1. Open [`CoreFiles/remotesocket.ino`](./CoreFiles/remotesocket.ino) in **Arduino IDE** (or download the optimized firmware directly from the website's **⚡ Live Code Edit** drawer).
2. Install the **`IRremote`** library (`v2.8.0` for legacy `decode(&results)` sketches) via Library Manager.
3. Select **Board:** `Arduino Nano` → **Processor:** `ATmega328P` (or `ATmega328P (Old Bootloader)` for CH340 clones) and click **Upload**.
4. Open **Serial Monitor (`9600 baud`)** to inspect incoming decimal IR button codes if customizing remote keys.

---

## 📁 Repository Structure

```text
├── Assets/
│   ├── product-hero.jpg               # Studio render of the finished Infraplug Switch
│   ├── digital-wiring-schematic.svg   # Full 4-gang CAD electrical & electronic schematic
│   ├── digital-nano-relay.svg         # Close-up Nano + Proto-PCB + HL-52S sub-circuit
│   ├── nano-pinout.jpg                # Arduino Nano 30-pin reference layout
│   ├── mat-*.jpg                      # Individual BOM hardware component photos
│   ├── favicon.svg                    # Site icon
│   └── three.min.js                   # Bundled offline-ready Three.js WebGL engine
├── CoreFiles/
│   └── remotesocket.ino               # Arduino Nano infrared relay control sketch
├── .nojekyll                          # Serves files as-is on GitHub Pages (skips Jekyll)
├── .gitignore
├── index.html                         # Interactive simulator, 360° 3D viewer & live code studio
└── README.md                          # Project documentation
```

---

<div align="center">
  <sub>Built with ⚡ Arduino Nano &amp; Three.js • <strong>Infraplug Switch</strong></sub>
</div>
