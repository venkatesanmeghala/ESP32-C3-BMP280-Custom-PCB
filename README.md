ESP32-C3 & Bosch BMP280 Environmental Monitoring Custom PCB

A compact, 2-layer custom Printed Circuit Board (PCB) designed in KiCad for real-time ambient temperature, barometric pressure, and threshold-alert monitoring using the ESP32-C3-DevKitM-1 and Bosch BMP280 sensor.

Hardware Architecture & Key Features

• Microcontroller: ESP32-C3-DevKitM-1 (3.3V logic level)
• Environmental Sensor: Bosch BMP280 Digital Barometric Pressure & Temperature Sensor (8-pin LGA, I2C slave address 0x76 via SDO tied to GND)
• I2C Bus Conditioning: Dedicated 4.7kΩ pull-up resistors on SDA (IO4) and SCL (IO5) supporting both the BMP280 sensor and an external 0.96" OLED display header (J1)
• Power Integrity: Dual 100nF decoupling capacitors placed close to BMP280 VDD and VDDIO pins to filter supply ripple (<50mVpp per Bosch datasheet guidelines)
• User Interface & Alerts: Onboard piezo buzzer (IO6), status/alert LED with 220Ω current-limiting resistor (IO7), and hardware threshold push-button (IO8)

PCB Layout Specifications

• Board Type: 2-Layer FR-4 (F.Cu Signal/Power Routing, B.Cu Solid GND Copper Pour)
• Grounding Strategy: Continuous bottom-layer ground plane with thermal relief pads and stitching vias for low-impedance return paths
• Sensor Placement: Positioned away from primary heat sources with an unobstructed top vent hole for accurate thermal and barometric readings

Repository Contents

• ESP32_BMP280_PCB.kicad_pro / .kicad_sch / .kicad_pcb — Complete KiCad schematic and PCB layout source files
• schematic.pdf — Printable circuit schematic diagram
• gerbers.zip — Fabrication-ready Gerber and Excellon drill files
• pcb_3d_view.png — 3D ray-traced PCB render

How to Open

1. Clone or download this repository.
2. Open ESP32_BMP280_PCB.kicad_pro using KiCad 8.0 or newer.
3. View the circuit in the Schematic Editor or inspect the 2-layer routing and 3D model (Alt + 3) in the PCB Editor.
