# ApexDrive FFB Wheel
A project that I looked forward since the last 2 years. This project would be an absolute interesting for me to make as it gives complexity, yet the fun! 

---
## About the Project
This is a 8Nm torque Direct Drive FFB beast, inspred by the commercial sim-racing cataloues like Logitech G29, Fanatec, MOVA etc. 
- 8Nm Torque
- Vertical Sequencial Shifter
- ABC pedals with load cell realistic braking simulation.

---
## The technical side
To make this thing, I chose a fully custom PCB way (since by that I can only build what i need and be cost efficeint). as far as the project is made:
- STM32F4D1CEUx (x1) - The main brain
- DVR8302DCAR (x1) - The motor driver
- Resistors (x10)
- Capacitors (x14)
- Q_NMOS_GDS (x6) - MOSFETS, for BLDC phasing
- A1102 (x2) - Hall effect sensors
- A1324LUA-T (x2) - Linear hall effect, for Accelerator and Clutch
- HX711 (x1) - For load cell [Brake]
- 4 pin connector (x2) - connecting 💀
- RJ45 Sheilded (x1) - same
- S850 (x1)

