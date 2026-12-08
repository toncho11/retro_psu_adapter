# Bill of materials (BOM)

| Name | Value | Comment |
|---|---|---|
| U1 | Arduino Nano v3.x | Arduino Nano V3.0 compatible board (ATmega328P, 5 V, 16 MHz). Standard 30-pin Nano form factor. Clones with CH340/CH341 USB interface are supported. You might need to select "Arduino Nano → ATmega328P (Old Bootloader)" when uploading firmware.  |
| Q1 | 2N3904 | NPN transistor, DCOK control |
| Q2 | 2N7000 | N-channel MOSFET, green LED control |
| R3, R15 | 1 kΩ | Resistors (2 pcs) |
| R4 | 22 kΩ | Resistor |
| R5 | 47 kΩ, 1% | +5 V TAP voltage divider |
| R6 | 10 kΩ, 1% | +5 V TAP voltage divider |
| R8 | 100 kΩ | Resistor |
| R11 | 10 kΩ | DCOK pull-up resistor |
| R13 | 100 Ω | Resistor |
| R14 | 2.2 kΩ | Resistor |
| C1 | 100 nF ceramic (optional) | Ceramic capacitor |
| D1 | Green LED | 3 mm, through-hole |
| D2 | Red LED | 3 mm, through-hole |
| J1 | ATX_PSU (optional) | 3-pin, 2.54 mm header |
| J2 | MOTHERBOARD (optional) | 2-pin, 2.54 mm header |
| 14-pin male connector | Molex 39-01-3143 | Male Mini-Fit Jr. connector, 4.2 mm pitch, 14 positions.  **WARNING:** Use genuine copper wires of **18 AWG or thicker (lower AWG number)** for high-current PSU connections, provided they meet the required current ratings. Undersized wires may overheat, melt their insulation, cause short circuits, and cause fire or serious equipment damage. Ensure that connectors and terminals are also rated for the expected current. The following [Molex 39-01-3143 cable assembly](https://fr.aliexpress.com/item/1005007722534291.html) is **NOT verified**, even though the seller specifies 18 AWG wires. Its conductor quality, terminal ratings, and overall suitability have not been confirmed. **Use at your own risk.** Purchasing from a reputable, authorized supplier is strongly recommended.|
