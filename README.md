# GhostMesh Node Macropad

A custom 4-key macropad built for the Hack Club Hackpad mission. Designed as a control panel for the GhostMesh offline BLE mesh messaging project.

## Features
- 4x tactile buttons (connect, disconnect, ping, emergency broadcast)
- 3x status LEDs (red = disconnected, yellow = searching, green = connected)
- 0.91" OLED display for showing connected devices
- Seeed Studio XIAO RP2040 as the MCU
- KMK firmware (CircuitPython)

## Screenshots
<img width="1920" height="1080" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/f95e726b-f522-4bdd-ad7e-957ceeedf539" />
<img width="1920" height="1080" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/52660d50-3530-45e0-a900-25c2371aa0aa" />

### Schematic
<img width="1920" height="1080" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/fb3630db-1344-4f59-bb6b-e6f253c6d7dd" />


### PCB
<img width="1920" height="1080" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/cf916361-a845-4096-84df-5d4b5867ccae" />


### Case
<img width="1920" height="1080" alt="Screenshot (6)" src="https://github.com/user-attachments/assets/f975b3ee-345d-4a0f-a6f7-0f969edd6898" />


## BOM (Bill of Materials)

| Part | Quantity | Notes |
|------|----------|-------|
| Seeed Studio XIAO RP2040 | 1 | Main MCU |
| 6mm Tactile Push Button | 4 | SW1-SW4 |
| 1N4148 Diode | 4 | D1-D4, for key matrix |
| 5mm LED Red | 1 | D5, signal indicator |
| 5mm LED Yellow | 1 | D6, signal indicator |
| 5mm LED Green | 1 | D7, signal indicator |
| SSD1306 0.91" OLED (4-pin) | 1 | J1, device display |
| PCB | 1 | JLCPCB |
| 3D Printed Case | 1 | Printing Legion |
|Soldering Iron | 1 | A Cheap One also works|
|Soldering wire | 2 | same notes|

## Firmware
Uses KMK firmware (CircuitPython). Flash by holding BOOT button on XIAO while plugging USB, then drag and drop `main.py`.

