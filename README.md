# Custom-ESP32-DevBoard-
Individual project
A custom 4-layer ESP32 development board designed from scratch in Altium Designer, featuring dual 12-pin USB Type-C interfaces, optimized power plane distribution, and full DFM/CAM verification prior to fabrication.

## 1. Key Hardware Features
* **MCU Core:** ESP32 wireless module with dedicated reset/boot circuitry and decoupling network placed close to power pins.
* **Dual USB Type-C Interfaces:** Upgraded from legacy Micro-USB to dual 12-pin USB Type-C connectors with CC configuration resistors for reliable power and UART programming/debugging.
* **Custom Library Development:** Built schematic symbols and IPC-compliant PCB footprints from scratch based on component datasheets.

## 2. PCB Stackup & DFM Verification
* **4-Layer Stackup:** Signal (Top) — Solid GND Plane (L2) — Power Plane (L3) — Signal/Power (Bottom) to minimize loop inductance and improve signal integrity.
* **CAM/DFM Check:** Exported full manufacturing packages (Gerber, NC Drill, BOM, CPL) and verified board clearances, solder mask openings, and drill hits in **ViewMate** before ordering bare boards from **JLCPCB**.
* **Bring-up & Testing:** Completed manual SMD soldering and verified power rails, USB enumeration, and firmware flashing on lab instruments.

## 3. Hardware Gallery

### 3D PCB Render (Altium Designer)
![3D Render](Images/pcb-3d-top.png)

### Assembled Board & Bring-up
![Assembled Board](Images/assembled-board.jpg)

## 4. Repository Structure
* `/Hardware_Altium`: Native Altium Designer project files (`.PrjPcb`, `.SchDoc`, `.PcbDoc`) and custom libraries.
* `/Docs`: Full schematic exported in PDF format.
* `/Fabrication`: Production-ready Gerber archive, BOM, and Pick-and-Place (CPL) files.
