# AGENTS.md — Bluetooth HART Communicator

## 1. Project objective

Develop a compact, autonomous, battery-powered wireless HART communicator for industrial transmitters.

The device connects to HART field instruments through a single pair of test leads and communicates with an Android application over Bluetooth Low Energy (BLE).

The project must prioritize:
1. Electrical safety and reliable communication.
2. Compact dimensions.
3. Low power consumption.
4. Affordable and readily available components.
5. Ease of assembly, repair and future modification.

All project documentation and explanations must be written in Russian. Component identifiers, signal names and technical terminology may remain in English.

## 2. Strict project scope

This is an HART-only device.

Do NOT add:
- RS-485
- RS-232
- Modbus
- CAN
- OBD
- Other communication protocols
- Independent measurement sensors

Do not expand the project into a multiprotocol instrument.

## 3. Hardware architecture

### 3.1 HART interface

The device must support three physical operating modes using the same two-wire connector and test leads.

A mechanical three-position switch is required:

SER — PAR — PWR

**PAR — parallel connection**
- High-impedance connection to an operating 4–20 mA loop.
- No additional 250 Ohm resistor in the DC path.
- Internal 24 V supply physically disabled.
- Receive and transmit HART FSK signals.

**SER — series connection**
- Device is inserted into a prepared break in the current loop.
- Built-in 250 Ohm resistor is inserted in series.
- Internal 24 V supply disabled.
- Consider passive current-loop continuity and behavior when the device is switched off.

**PWR — independent transmitter power**
- Internal approximately 24 V DC supply.
- Built-in 250 Ohm series resistance.
- Power a disconnected two-wire HART transmitter.
- Hardware current limitation and short-circuit protection.
- Enable output only after external-voltage checks and explicit user confirmation.

The mechanical switch must use break-before-make contacts.

The exact switching topology, contact count and behavior in every switch position must be engineered and documented before PCB design.

Do not assume PAR is a complete electrical isolation state.

### 3.2 HART modem

Primary candidate: Analog Devices AD5700-1.

Investigate:
- Official datasheet and reference designs.
- UART interface and logic levels.
- TXD, RXD, RTS and carrier-detect behavior.
- External clock requirements.
- Analog receive and transmit coupling circuits.
- Loop impedance and HART signal amplitude.
- Suitable protection and filtering.

A commercially available AD5700-1 module has been identified, but its complete schematic and analog coupling implementation must be verified.

Do not assume the module is a complete field-loop interface.

### 3.3 Microcontroller and BLE

Primary candidate: ESP32-C3 SuperMini.

Responsibilities:
- Control AD5700-1.
- Manage UART transmission and reception.
- Handle half-duplex turnaround and timing.
- Manage BLE GATT communication.
- Transfer raw HART messages between the modem and Android.
- Monitor voltage, switch positions and device status.
- Report hardware faults.

The Android application should implement the main HART protocol logic, command interpretation, device profiles and polling scenarios.

Do not implement a complete duplicate HART application stack in the microcontroller without a documented technical reason.

Timing-critical physical communication must not depend on Android or BLE scheduling.

Wi-Fi is not required and should remain disabled.

### 3.4 Power system

Battery chemistry and configuration are not finalized.

Investigate a high-capacity single-cell-voltage architecture (1S), including a possible 1S2P configuration using matched cells.

Do not finalize battery capacity or cell count without a power budget.

Requirements:
- Rechargeable battery.
- USB-C charging.
- Battery protection.
- Stable digital and analog power rails.
- Dedicated boost converter for approximately 24 V transmitter power.
- Low standby consumption.

A mechanical master power switch must physically disconnect the main electronics from the battery in OFF mode.

Charging should be possible through a separate switch position or equivalent isolated charging arrangement.

Do not rely on MCU deep sleep as a substitute for physical power disconnection.

Candidate boost converter: MT3608, for laboratory evaluation only. Its final suitability must be demonstrated through electrical and HART noise testing.

### 3.5 Electrical protection

Hardware protection is mandatory.

Investigate:
- Input overvoltage.
- Reverse polarity.
- Transient suppression.
- Output current limiting.
- Short-circuit protection.
- Protection against external voltage entering the internal 24 V supply.
- Battery overcharge and overdischarge.
- Reverse powering through USB or signal connections.

Protection must not depend exclusively on firmware.

The device is not Ex-certified and is not intended for hazardous areas or Ex-i circuits.

Initial prototypes must be tested on isolated laboratory setups.

## 4. Component sourcing

Primary purchasing source: AliExpress.

Secondary source: Chip-and-Dip.

Prefer widely available components and modules.

For every selected component document:
- Manufacturer.
- Exact part number.
- Datasheet URL.
- Package and footprint.
- Supply voltage.
- Pinout.
- Electrical limits.
- Availability and alternative parts.

Do not select components based only on marketplace descriptions or seller photographs.

Do not claim authenticity or verified stock without evidence.

## 5. Design workflow

Work incrementally. Do not generate a complete final circuit from unverified assumptions.

Required stages:

1. Requirements and unresolved-decision register.
2. Component and datasheet verification.
3. Functional block diagrams.
4. Power architecture.
5. HART analog interface.
6. SER/PAR/PWR switching.
7. Protection circuits.
8. ESP32-C3 and BLE.
9. Integrated schematic.
10. ERC verification.
11. SPICE simulations.
12. PCB layout.
13. DRC verification.
14. Manufacturing documentation.

Each major stage requires a review report before proceeding.

When an important design decision is unresolved, document alternatives and ask the project owner rather than silently choosing one.

## 6. Simulation and verification

Use KiCad and ngspice.

Required automated checks:
- KiCad ERC.
- KiCad PCB DRC.
- Netlist export.
- SPICE simulations where suitable models exist.
- Python scripts for calculations and test automation.

Potential simulation targets:
- 24 V converter behavior.
- Startup and load transients.
- Output current limiting.
- Filter response.
- HART coupling network.
- Input protection behavior.

Never claim a simulation was performed without an actual simulator run and report.

Never invent SPICE models or simulation results.

ERC and DRC passing does not prove electrical safety or functional correctness.

Physical testing is mandatory before manufacturing or connecting the device to field equipment.

## 7. PCB requirements

Prioritize compactness without sacrificing reliability.

Pay particular attention to:
- Separation of switching power circuitry and sensitive HART analog circuitry.
- HART signal routing.
- Grounding and return-current paths.
- Power trace width and thermal limits.
- Protection component placement.
- Connector mechanical strength.
- Battery connections.
- Test points and debugging access.

Do not use automatic routing as a substitute for engineering review.

## 8. Deliverables

Maintain the following project structure:

- hardware/kicad/ — native KiCad project.
- hardware/simulations/ — SPICE models and test circuits.
- hardware/models/ — verified component models.
- hardware/datasheets/ — component documentation and source links.
- hardware/reports/ — ERC, DRC and simulation reports.
- docs/ — specifications, architecture and decisions.
- scripts/ — automated checks and calculations.

Final deliverables:
- Editable KiCad schematic.
- Editable PCB.
- BOM with exact part numbers.
- Gerber and drill files.
- PDF schematic.
- Simulation files and reports.
- ERC and DRC reports.
- Assembly documentation.

## 9. Engineering discipline

- Never invent component pinouts.
- Always use manufacturer datasheets as the primary source.
- Distinguish verified facts from assumptions.
- Record unresolved decisions.
- Document every important topology change.
- Keep project files reproducible.
- Use version control for every meaningful design milestone.
- Do not overwrite the only working design version.
- Explain technical decisions in Russian.

The project owner makes final decisions about electrical architecture and component selection.

Do not claim the device is safe for industrial field deployment merely because automated checks pass.
