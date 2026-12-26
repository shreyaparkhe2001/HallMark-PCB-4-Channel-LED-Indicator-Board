Hallmark PCB — 4-Channel LED Indicator Board

A 4-channel LED indicator PCB designed in KiCad by Hallmark PCB. The board interfaces a 5-pin input header (4 independent signal lines + 1 common ground) with four current-limiting resistors and four indicator LEDs.

Circuit Overview

• Input Connector (J1): 5-pin vertical through-hole header (Conn_01x05_Pin) providing 4 signal inputs and 1 common ground (GND).
• Current-Limiting Resistors (R1 – R4): Four axial through-hole resistors connected in series with each LED channel.
• Indicator LEDs (D1 – D4): Four 3.0mm through-hole LEDs sharing a common cathode return path to GND.

Bill of Materials (BOM) & Footprints

• J1 (Qty: 1): 5-Pin Header (Conn_01x05_Pin) — Footprint: Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical
• R1 – R4 (Qty: 4): Axial Resistor — Footprint: Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal
• D1 – D4 (Qty: 4): 3mm Through-Hole LED — Footprint: LED_THT:LED_D3.0mm

Pinout (J1)

• Pin 1 (Signal 1): R1 → D1 → GND
• Pin 2 (Signal 2): R2 → D2 → GND
• Pin 3 (Signal 3): R3 → D3 → GND
• Pin 4 (Signal 4): R4 → D4 → GND
• Pin 5 (GND): Common Cathode (D1–D4)

Getting Started

1. Clone this repository:bash
2. Open the .kicad_pro file in KiCad (v6 or later).
3. Set the required resistor values for your target operating voltage before running Electrical Rules Check (ERC) and exporting Gerber/drill files.
Designed by Hallmark PCB
