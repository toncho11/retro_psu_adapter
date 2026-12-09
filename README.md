# What is it?
An ATX power adapter for retro computers that focuses on the POWER GOOD (PG) signal (also called DCOK), light voltage protection and diagnostic for old computers such as DEC VAX 3100 M38 and SGI Indy. This project can be used if your original power supply unit (PSU) has failed or you prefer not to use it. The design is experimental and not safety-certified. [Read the Disclaimer](https://github.com/toncho11/retro_psu_adapter#disclaimer) below and the [LICENSE](https://github.com/toncho11/retro_psu_adapter/blob/main/LICENSE). The assembly and installation of these ATX adapters should only be performed by qualified electrical or electronics professionals. This is a hobbyist, open source, non commercial project in early prototype stage. It is a community project that aims at preserving old computers. The adapters attempt to replicate the behavior of the original hardware using modern components, so inaccuracies and compatibility issues are possible.

<img src="https://github.com/toncho11/retro_psu_adapter/blob/main/Model_AA/images/early_prototype_model_aa.png" alt="PSU Adapter" width="500">
An early Model AA prototype.

# License

Hardware designs are released under the CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0).

Arduino firmware is released under the MIT License.

# Models
| Model | Status | Description |
|---|---|---|
| [Model_AA](https://github.com/toncho11/retro_psu_adapter/tree/main/Model_AA) | First prototype design available. Can contain faults. So far, it works, but both the hardware design and the software still need further testing and feedback. | Handles PG and delays. Provides light voltage protection and diagnostic. Does not handle the high current rails of the ATX PSU (except for 5V TAP), this is done by the ATX splitter D1188. Its primary goal is to allow the VAX 3100 M38 to boot reliably. The -9V are not supported, but also not needed for booting. It seems the -9V are only for networking. It is recommended to put and fasten both the Model AA and the D1188 in a plastic case to prevent short circuits and for your own safety.|
| Model_BB | Planned | Keeps Model_AA functionality. Could be designed to handle the high current rails from the ATX PSU, or reserve space for attaching the D1188 ATX splitter. Adds fan connectors. Should disable PSU if a fan has stopped for more than 1 minute. Could support both VAX and Indy using the correct firmware (TBD). Add support for optional -9V?|
| Model_CC | Planned | Based on Model_BB, with additional SGI Indy-specific features, including speaker support and front-panel indicator LEDs. SGI Indy requires cooling by fans. |

# Disclaimer

**⚠️ WARNING: ELECTRICAL SHOCK, FIRE, AND EQUIPMENT DAMAGE HAZARD**

This project is provided **"AS IS", without any warranty or guarantee of safety, reliability, or fitness for a particular purpose.** To the extent permitted by applicable law, the author and individual contributors disclaim liability for personal injury, death, property damage, or equipment damage resulting from the assembly, modification, installation, or use of these PSU adapters.

**You build and use these adapters entirely at your own risk!** These adapters are experimental hardware intended for users with appropriate electronics knowledge and experience. They are **NOT certified safety devices** and must **NOT** be assumed to provide protection against electrical shock, fire, or equipment damage.

Electricity is dangerous and must never be taken lightly. Incorrect wiring, inadequate grounding, short circuits, or improper handling can cause serious injury, electric shock, fire, or permanent damage to your computer and its components.

Always observe the following safety precautions:

- **Never leave exposed or dangling wires.** Ensure all connections are properly insulated and secured.
- **Never touch a PCB or exposed electrical contacts while the system is powered on.**
- **Always disconnect the power supply from the mains before installing, modifying, or inspecting the adapter.** Allow time for internal capacitors to discharge.
- **Ensure the PSU is properly grounded** through its protective earth connection.
- **Ensure the computer's metal chassis is properly connected to protective earth.**
- **Verify all connections, pinouts, polarities, and voltage levels before powering on the computer.**
- **Never bypass protective grounding or other safety mechanisms.**

**A particularly dangerous situation can occur when an exposed conductive surface becomes energized due to a fault.** You may initially feel nothing if there is no effective current path through your body. However, touching another conductive or grounded surface with your hand, leg, or another part of your body can complete that path, allowing potentially lethal current to flow. **The absence of an electric shock does not mean a surface is safe to touch!**

No amount of warnings can replace the expertise of a qualified professional. Written instructions, in English or any other language, may be ambiguous or subject to misinterpretation!

**If you are unsure about any aspect of electrical safety, do not proceed without assistance from a qualified professional!**
