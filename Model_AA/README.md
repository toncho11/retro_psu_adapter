# Target

Model AA is primary designed for the DEC Vax station 3100 M38, but can be used for other computers that require a specific power good (DCOK) delay, protection and diagnostic. Diagnostic is via messages on the serial port from the Arduino.

# Adapter Description

The adapter monitors the ATX PSU's Power Good (PG) signal and the +5 V rail near the VAX motherboard connector (**5V TAP**). Once both signals remain stable for a specified period (e.g., 1 second), the adapter asserts DCOK, allowing the VAX to leave reset and start booting. Pull-down resistors prevent floating signals and unintended operation. Diagnostic messages are printed to the Arduino Serial Monitor every 250 ms when SERIAL_DEBUG is enabled (9600 baud).

**5 inputs:**
- ATX +5VSB (powers the Arduino)
- ATX GND
- ATX PG (PWR_OK)
- VAX motherboard +5V TAP (the other end must be near the VAX motherboard)

**1 output:**
- **DCOK:** Signals the VAX to leave reset and begin booting.

**Protection provided by the adapter:**
- A falling PWR_OK signal immediately forces DCOK LOW via interrupt.
- During operation, the valid 5V TAP range is **4.80–5.25 V**. If the voltage falls outside this range, DCOK goes LOW.
- **WARNING:** Disabling DCOK does **not** disconnect or shut down the main power rails!
- After a fault, the controller waits 1 second before repeating startup qualification.

**Status LEDs:**
- **Green:** Indicates the DCOK status. Not controlled by the Arduino, but by a DCOK high signal.
- **Red:** Indicates a power fault or interruption. It remains ON for up to 5 seconds, even if the fault was brief, giving you time to notice the problem.
- A new red warning occurs only after successful recovery followed by another fault.

The current adapter cannot distinguish an intentional PSU shutdown from a power fault; both may trigger the red LED.

# How to build

* check [Disclaimer](https://github.com/toncho11/retro_psu_adapter/blob/main/DISCLAIMER.txt) first
* check the [VAX 3100 M38 PSU doc](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/vax_3100_M38_doc.md) to understand what voltages and max current you need
* find a compatible ATX power supply. A list is available [here](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/compatible_psu.md). Only the Antec model has been tested, and full compatibility cannot be guaranteed.
* Check [warnings section](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/README.md#warnings-and-important-notes) for personal and hardware safety and other important notes!!!
* Attach a dedicated PE (Protected Earth) cable between the PSU's approved grounding point and the VAX metal chassis. ⚠️ Verify that the PE connection is secure and electrically continuous. Check [document](https://www.hqdoc.com/storage/file/20261026/404d1fa5716ef5234597e7b342ca8736.pdf?#page=160). The idea is that the cable must be thick enough to withstand fault current without overheating, have very low electrical resistance (including at the connections) and be mechanically secure so it cannot disconnect accidentally. ⚠️ WARNING: Never use solder alone for a Protective Earth (PE) connection. During an electrical fault, high current may overheat and melt the solder, potentially disconnecting the protective earth and creating an electric shock hazard. Use mechanically secured, properly crimped connections instead. Paint or other surface coatings may prevent proper electrical contact, compromising the protective earth (PE) connection.
   * Remove any other connection to the computer (both the 14 pins connector and the 4 pins molex power connector) except the PE. Measure connectivity between the case of the computer and the ground pin at the back of the ATX PSU. They must be connected by the PE. The idea is to make sure you are measuring the PE and not the ground lines from the 14 pin connector for example.
* Order [Electronics-Salon D-1188 24/20-Pin ATX DC Power Supply ATX splitter](https://www.amazon.com/clp/B01NBU2C64). Other splitters might be cheaper, but this one seems to have tick enough tracks that can sustain hight current. Although no independent long-term reliability testing or verified high-current stress testing is available! Ordering to Europe is expensive.
* Connect the D1188 to the 14-pin male connector using its cables. Do not plug it into the computer yet. 
* Order [BOM](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/kicad/BOM.md)
* Print PCB.
* Solder the electronic components
* Compile and install firmware on the Arduino Nano
* check the [wiring overview](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/kicad/model_aa_wiring_overview.kicad_sch) (requires kicad)
* wire the male 14 pin connector (provided with cables) to the D1188. Check pins [VAX 3100 M38 PSU doc](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/vax_3100_M38_doc.md). **⚠️ WARNING:** Use genuine copper wires of **18 AWG or thicker (lower AWG number)** for the high-current PSU connections, provided they meet the required current ratings. Undersized wires may overheat, melt their insulation, cause short circuits, and result in fire or serious equipment damage. Ensure connectors and terminals are also rated for the expected current.
* Wiring the adapter:
  * Connect the GND, +5VSB, Power good (side ATX) of the ATX adapter to the ATX power supply through the D1188.
  * Connect the DCOK of ATX adapter (side motherboard) to the VAX DCOK through the 14 male connector. Check exact pin [VAX 3100 M38 PSU doc](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/vax_3100_M38_doc.md).
  * Tap into the +5V line near the motherboard connector using a tick enough wire. This can be done by carefully stripping approximately 1 cm of insulation from the +5V wire running from the D1188 to the motherboard and soldering a thin sensing wire to it. Connect the other end of the TAP wire to the Model AA adapter (motherboard side) labeled 5V TAP. This allows Model_AA to measure the voltage close to the motherboard. Finally, ensure the soldered connection is properly insulated to prevent short circuits. 

* Fasten both the PSU adapter and the D118 to a plastic case to prevent short circuits and for your own safety.
* Calibrating the +5V TAP - Measure the +5V TAP voltage near the motherboard connector with a multimeter. Open the Arduino Serial Monitor at **9600 baud** and note the reported `ADC` value. Calculate the new calibration factor using **SCALE = measured voltage / ADC value**. For example, if the multimeter reads 5.02 V and ADC = 835, then SCALE = 5.02 / 835 = 0.006012. Replace `0.006001` with the new value in `const float SCALE = 0.006001;`, upload the firmware again, and verify the reading.
* Have the ATX adapter inspected and validated by a qualified electrical engineer. Test the Model_AA adapter before connecting it to the motherboard. For example, disconnect the ATX Power Good (PWR_OK) signal and verify that DCOK goes LOW: the green LED should turn off, and the DCOK output should measure approximately 0 V.

# Warnings and important notes 

These are important warnings regarding hardware safety, personal safety, and software. Please also note that no amount of warnings can replace the expertise of a qualified professional. Written instructions, in English or any other language, may be ambiguous or subject to misinterpretation.

* WARNING: External ATX PSU may your leave chassis (you computer's case) unearthed! You are probably using an external ATX PSU that it is not touching the computer's case. An internal PSU is grounded and it touches the case. This grounds the case as well. An external PSU changes that. The case might still be grounded through the motherboard's several ground lines, but a proper Protective Earth (PE) line is still needed between the case and the ATX PSU!
* WARNING: The bottom part of both the D1188 and the Model AA are not electrically isolated. If your place them directly on the metal surface in you computer's case then then the high current rails from the D1188 will short circuit. Always put isolation under both cards - D1188 and an ATX adapter (or any PCB card). A 3D case maybe provided in the future for both cards.
* WARNING: External PSU may compromise internal computer cooling! In Vax 3100 M38 the fans of the PSU are responsible for cooling both the PSU and motherboard, HDDs, etc. Removing the old internal PSU removes this cooling mechanism. Not having an internal PSU means less heat is produced inside the case, but (some) cooling of the motherboard is still needed.
* WARNING: Arduino Nano can be powered on input pin +5VSB through the ATX PSU or through its USB port. Make sure you are not using both. This means that you might want to wait before soldering permanently the +5VSB line from the ATX to the Model AA adapter.
* WARNING: The Arduino firmware uses ATmega328P-specific low-level registers and interrupts (PINB, PORTB, PCINT0_vect) in order to provide a very fast cutt off in case of a problem. It may not work on other Arduino variants without modification. Verify compatibility and DCOK behavior before real use.
* VERIFY: The Arduino will read ATX's POWER GOOD (PG) as HIGH if PG > 3.0V. Verify that your PG > 3.0V.

