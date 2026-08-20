# Bill of Materials (BOM) — DIY 8–10 Nm Direct Drive FFB Steering Wheel

**Target Budget:** ~Rs. 13,000 – 17,000 INR (~$160 – $210 USD)  
**Architecture:** FFBeast / Open-Source FOC (Hoverboard BLDC Motor + ODESC/ODrive Clone)  
**Target Torque:** 8–12 Nm Peak Direct Drive (Zero Gears / Zero Belts)

---

## 1. Component List & Budget Breakdown

| Item # | Category | Component & Specification | Estimated Price | Source / Search Keywords |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Actuator** | 6.5" Hub Motor with Built-in Encoder (250W–350W, 36V BLDC) | **Rs. 2,400** | [Hoverboard India Product Link](https://hoverboardindia.in/product/6-5-inch-hub-motor-encoder-hoverboard-robot/) |
| **02** | **Motor Driver** | ODESC V4.2 High-Power BLDC Controller (ODrive 3.6 Clone, 56V/50A Dual) | Rs. 4,200 – 4,900 | AliExpress / Makerbase / Robu.in: *"ODESC V4.2 56V BLDC Controller"* |
| **03** | **Encoder** | TLE5012B / AS5048A 14-bit / 15-bit Magnetic Absolute Angle Sensor *(Optional if using built-in motor encoder)* | Rs. 700 – 1,100 | Robu / Amazon / AliExpress: *"TLE5012B magnetic encoder module 14-bit"* |
| **04** | **Power Supply** | 36V 350W–400W (10A) Switching Industrial Power Supply (SMPS) | Rs. 2,200 – 2,900 | Amazon India / Robu / Local: *"36V 10A 350W SMPS switching power supply"* |
| **05** | **Safety & I/O** | Emergency Stop (E-Stop) Mushroom Push Button Switch (10A 250V NC/NO) | Rs. 350 – 550 | Amazon India / Local electricals: *"Emergency Stop push button mushroom switch"* |
| **06** | **Cooling** | 80mm / 120mm 12V DC Brushless Fan + LM2596 DC-DC Buck Converter | Rs. 350 – 600 | Robu / Amazon India: *"12V 80mm cooling fan + LM2596 buck converter"* |
| **07** | **Filament / Rig** | 1kg Spool of PETG or PLA+ (for Base Mount, Shaft Flange, and GT Wheel Rim) | Rs. 1,100 – 1,600 | Amazon India / Numakers / eSUN: *"eSUN PLA+ / PETG 1kg spool 1.75mm"* |
| **08** | **Mechanical Fasteners** | M5 & M6 Hex Socket Head Cap Screws + Locknuts Assortment Kit (304 Stainless) | Rs. 500 – 800 | Amazon India / Local Hardware: *"M5 M6 socket head bolt nut assortment"* |
| **09** | **Wiring & Connectors** | 14 AWG Silicone Wire, XT60 Connectors, USB Type-C/Micro cable, Heat Shrink | Rs. 450 – 750 | Robu / Electronics Store: *"14 AWG silicone wire + XT60 connectors"* |
| **10** | **Wheel Rim Interface** | 3D-Printed or Universal 70mm PCD Aluminum Hub Adapter Plate | Rs. 400 – 900 | 3D Print DIY / Amazon: *"70mm PCD steering wheel hub adapter"* |
| **Total** | | **Complete Direct Drive Rig** | **~Rs. 12,650 – 16,500** | |

---

## 2. Component Selection Details & Verified Direct Sources

### A. Main Motor: 6.5" Hub Motor with Encoder (250W–350W 36V BLDC)
* **Why:** High stator diameter outrunner with strong permanent neodymium magnets. Direct drive produces instant 8–12 Nm low-speed torque without belt stretch, backlash, or gear friction.
* **Key Specs:** 6.5-inch diameter, 250W–350W nominal rating, 36V DC bus voltage, dual-axle/single-axle hub with integrated encoder/hall harness.
* **Direct Source Reference:**
  * [Hoverboard India — 6.5" Hub Motor with Encoder (Rs. 2,400)](https://hoverboardindia.in/product/6-5-inch-hub-motor-encoder-hoverboard-robot/)

---

### B. Controller / FOC Driver: ODESC V4.2 (ODrive 3.6 Hardware Clone)
* **Why:** High-frequency Field-Oriented Control (FOC) driver compatible with the **FFBeast Direct Drive firmware**. Plugs directly into the PC via USB as a native DirectInput Force Feedback (FFB) gaming device.
* **Key Specs:** Input voltage up to 56V, dual-channel support (uses 1 channel for the steering motor and can drive pedals or active brake systems on the 2nd channel), hardware braking resistor included.
* **Direct Search Reference:**
  * [Makerbase / AliExpress — ODESC V4.2 Controller](https://www.aliexpress.com/w/wholesale-ODESC-V4.2.html)
  * [Robu.in / Local Robotics Suppliers](https://robu.in/)

---

### C. Sensor: TLE5012B / AS5048A High-Resolution Magnetic Encoder *(or Built-in Encoder)*
* **Why:** Direct drive requires sub-degree rotational accuracy to deliver smooth force feedback without cogging or graininess. If the motor's built-in encoder is a low-res Hall sensor, pairing it with an external 14/15-bit magnetic sensor (TLE5012B via SPI/ABI) provides ultra-smooth 32,768 CPR tracking.
* **Key Specs:** 3.3V/5V logic, diametrically magnetized cylinder magnet mounted on the central motor axle.
* **Direct Search Reference:**
  * [AliExpress / Amazon — TLE5012B Magnetic Angle Sensor Module](https://www.aliexpress.com/w/wholesale-TLE5012B-module.html)

---

### D. Power Supply: 36V 350W (10A) Switching Power Supply (SMPS)
* **Why:** Delivers clean DC bus current for instant FFB load spikes during heavy cornering and curb impacts.
* **Key Specs:** AC 110V/220V input, DC 36V output at ~9.7A–10A (350W).
* **Direct Search Reference:**
  * [Amazon India — 36V 10A 350W Switching Power Supply](https://www.amazon.in/s?k=36V+10A+350W+power+supply)

---

## 3. Recommended Open-Source Software & Firmware Ecosystem

1. **FFBeast (Firmware & GUI):**
   * Pre-compiled firmware tailored for STM32/ODESC/ODrive platforms.
   * Features real-time FFB telemetry filters, friction compensation, inertia damping, and direct USB-HID gaming profiles for *Assetto Corsa*, *iRacing*, *BeamNG.drive*, and *Automobilista 2*.
2. **OpenFFBoard / SimpleFOC (Alternative Ecosystem):**
   * Modular STM32-based firmware stack if building with an external MCU daughterboard.
3. **Thingiverse / Printables 3D Models:**
   * Search queries: *"Hoverboard FFB Wheel Base"*, *"70mm PCD GT3 Steering Wheel 3D Print"*, *"ODrive Hoverboard Motor Mount"*.

---

## 4. Assembly & Safety Precautions

* **Emergency Cutoff (E-Stop):** Always wire the E-Stop button in series with the DC power line or the ODrive enable pin. An 8–10 Nm direct drive motor can exert sharp rotational torque during initial calibration or tuning loops.
* **Cooling:** Remove the outer rubber tire tread and mount an active cooling fan blowing across the aluminum housing to maintain steady stator temperatures under heavy endurance racing loads.
* **Braking Resistor:** Connect the included 50W–100W ceramic brake resistor to the ODESC board to safely burn off regenerative back-EMF spikes during high-speed counter-steering.
