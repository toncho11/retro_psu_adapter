# Target

Model AA is primary designed for the DEC Vax station 3100 M38, but can be used for other computers that require a specific power good (DCOK) delay, protection and diagnostic. Diagnostic is via messages on the serial port from the Arduino.

<img src="images/20261108_111525.jpg" alt="Model AA" width="500"> 

**WARNING: This photo is for illustrative purposes only. Do not assume that the arrangements shown (this or any photo) represent safe or recommended installation practices!** For example, the Protective Earth (PE) connection between the computer case and the PSU is not shown in this photo!
More images are available at: <a href="https://github.com/toncho11/retro_psu_adapter/tree/main/Model_AA/images">Images</a>

# Adapter Description

The adapter monitors the ATX PSU's Power Good (PG) signal and the +5 V rail near the VAX motherboard connector (**5V TAP**). Once both signals remain stable for a specified period (e.g., 1 second), the adapter asserts DCOK, allowing the VAX to leave reset and start booting. Pull-down resistors prevent floating signals and unintended operation. Diagnostic messages are printed to the Arduino Serial Monitor every 250 ms when SERIAL_DEBUG is enabled (9600 baud).

**5 inputs:**
- ATX +5VSB (powers the Arduino)
- ATX GND
- ATX PG (PWR_OK)
- VAX motherboard GND
- VAX motherboard +5V TAP (the other end must be near the VAX motherboard)

**1 output:**
- **DCOK:** Signals the VAX to leave reset and begin booting.

**Protection:**
- During operation, the valid 5V TAP range is **4.80–5.25 V**.
- A falling PWR_OK signal immediately forces DCOK LOW via interrupt.
- A 5V TAP outside the valid voltage range also forces DCOK LOW. **WARNING: It does not disconnect or shut down the main power rails!**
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
* Print PCB.
* Order [BOM](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/kicad/BOM.md)
* Order [DS1188 ATX splitter](https://www.amazon.com/clp/B01NBU2C64). Other splitters might be cheaper, but this one is the only one that seems to have really tick tracks that can sustain hight current. Ordering to Europe is expensive.
* Solder the electronic components
* Check [warnings section](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/README.md#warnings-and-important-notes) for personal and hardware safety and other important notes!!!
* Compile and install firmware on the Arduino Nano
* check the [wiring overview](https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/kicad/model_aa_wiring_overview.kicad_sch) (requires kicad)
* wire the male 14 pin connector (provided with cables) to the DS1188. Check pins [VAX 3100 M38 PSU doc](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/vax_3100_M38_doc.md). **⚠️ WARNING:** Use genuine copper wires of **18 AWG or thicker (lower AWG number)** for the high-current PSU connections, provided they meet the required current ratings. Undersized wires may overheat, melt their insulation, cause short circuits, and result in fire or serious equipment damage. Ensure connectors and terminals are also rated for the expected current.
* Wiring the adapter:
  * Connect the GND, +5VSB, Power good (side ATX) of the ATX adapter to the ATX power supply through the DS188.
  * Connect the DCOK of ATX adapter (side motherboard) to the VAX DCOK through the 14 male connector. Check exact pin [VAX 3100 M38 PSU doc](https://github.com/toncho11/retro_psu_adapter/blob/main/docs/vax_3100_m38/vax_3100_M38_doc.md).
  * Tap into the +5V line near the motherboard connector using a tick enough wire. This can be done by carefully stripping approximately 1 cm of insulation from the +5V wire running from the DS1188 to the motherboard and soldering a thin sensing wire to it. Connect the other end of the TAP wire to the Model AA adapter (motherboard side) labeled 5V TAP. This allows Model_AA to measure the voltage close to the motherboard. Finally, ensure the soldered connection is properly insulated to prevent short circuits. 
  * Perform the same procedure as for the TAP 5V, but for the GND line. The other end of the TAP GND line goes into GND hole of the ATX adapter motherboard side. Tapping into the 5V and GND lines can be tricky. If needed, ask a qualified specialist for assistance.
<img src="images/20261108_111047.jpg" alt="Model AA" width="200">

* Calibrating the +5V TAP - Measure the +5V TAP voltage near the motherboard connector with a multimeter. Open the Arduino Serial Monitor at **9600 baud** and note the reported `ADC` value. Calculate the new calibration factor using **SCALE = measured voltage / ADC value**. For example, if the multimeter reads 5.02 V and ADC = 835, then SCALE = 5.02 / 835 = 0.006012. Replace `0.006001` with the new value in `const float SCALE = 0.006001;`, upload the firmware again, and verify the reading.
* Have the ATX adapter inspected and validated by a qualified electrical engineer. Test the Model_AA adapter before connecting it to the motherboard. For example, disconnect the ATX Power Good (PWR_OK) signal and verify that DCOK goes LOW: the green LED should turn off, and the DCOK output should measure approximately 0 V.

# Warnings and important notes 

These are important warnings regarding hardware safety, personal safety, and software. Please also note that no amount of warnings can replace the expertise of a qualified professional. Written instructions, in English or any other language, may be ambiguous or subject to misinterpretation.

* WARNING: External ATX PSU may leave chassis (you computer's case) unearthed! You are probably using an external ATX PSU that it is not touching the computer's case. An internal PSU is grounded and it touches the case. This grounds the case as well. An external PSU changes that. The case might still be grounded through the motherboard's several ground lines, but a proper Protective Earth (PE) line is still needed between the case and the ATX PSU!
* WARNING: The bottom part of both the DS1188 and the Model AA are not electrically isolated. If your place them directly on the metal surface in you computer's case then then the high current rails from the DS188 will short circuit. Always put isolation under both cards - DS1188 and an ATX adapter (or any PCB card). A 3D case maybe provided in the future for both cards.
* WARNING: A short circuit on the 5V TAP line and a ground can be very dangerous. The holes on the adapter for these lines are very close. You might either solder them together by error or simply touch them using loose wires. Your ATX protection will probably not trigger because it will be within the limits of the PSU power supply's overcurrent protection. The PSU will think you are simply consuming a lot of power. But cables will start melting, exposing these cables to touch other surfaces and creating even bigger problem after a few seconds.
* WARNING: External PSU may compromise internal computer cooling! In Vax 3100 M38 the fans of the PSU are responsible for cooling both the PSU and motherboard, HDDs, etc. Removing the old internal PSU removes this cooling mechanism. Not having an internal PSU means less heat is produced inside the case, but (some) cooling of the motherboard is still needed.
* WARNING: Arduino Nano can be powered on input pin +5VSB through the ATX PSU or through its USB port. Make sure you are not using both. This means that you might want to wait before soldering permanently the +5VSB line from the ATX to the Model AA adapter.
* WARNING: The Arduino firmware uses ATmega328P-specific low-level registers and interrupts (PINB, PORTB, PCINT0_vect) in order to provide a very fast cutt off in case of a problem. It may not work on other Arduino variants without modification. Verify compatibility and DCOK behavior before real use.
* VERIFY: The Arduino will read ATX's POWER GOOD (PG) as HIGH if PG > 3.0V. Verify that your PG > 3.0V.

