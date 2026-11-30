# Front node 2027 — revision C

Revised from the supplied Front_Node_revB.zip on 2026-11-30. This revision aligns the suspension inputs with UCDFS/Circuits2027 Comms_pinouts_LB U3, commit c162d6966dd7f69076f8665ea1c142f975af0dd8.

## Changes

- Left suspension moves from Teensy pin 17 to pin 20.
- Right suspension moves from pin 20 to pin 21.
- APPS1 supply monitoring moves from pin 21 to unused pin 17.
- Schematic labels, explanatory notes and PCB pad nets/routing agree with the new map.
- J2 ground pad 3 uses a solid zone connection, fixing the insufficient bottom-layer thermal connection.
- The two suspension reroutes use short In2.Cu sections and two through vias. In1.Cu remains the continuous ground-reference layer. In2.Cu is now ground fill with these signal traces, not an exclusively ground layer.
- Updated board revision silkscreen, schematic PDF, pin-map CSV and check reports.

The current Louis sheet already uses wheel speed on 2/3 and I2C on 18/19; the rev B README's historical comparison was stale. No repository files have been pushed or modified remotely.

## Teensy digital pin numbers (not footprint pad numbers)

| Pin | Function |
|---|---|
| 0 / 1 | CAN receive / transmit; FlexCAN CAN2 controller, vehicle bus labelled CAN1 |
| 2 / 3 | Front left / right wheel speed, inverted outputs |
| 4 | MPU interrupt |
| 14 / A0 | APPS1 |
| 15 / A1 | APPS2 |
| 16 / A2 | Front brake-pressure tap |
| 17 / A3 | APPS1 supply monitor |
| 18 / 19 | MPU SDA / SCL, Wire |
| 20 / A6 | Left suspension |
| 21 / A7 | Right suspension |
| 22 / A8 | APPS2 supply monitor |
| 23 / A9 | Brake sensor ground-reference measurement |

Brake pressure, MPU interrupt and supply/ground monitoring occupy pins unassigned in Louis's reference sheet. Steering angle is absent from this board.

## Power and inputs

12 V LV enters J1 through protection and filtering. PS1 (TEC 2-2411WI) supplies local 5 V to the Teensy through D3 and to the CAN transceiver. U4/U5/U6 track this reference to provide separate APPS1/APPS2/suspension supplies. Wheel sensors receive the protected 12 V rail; Q1/Q2 shift their PNP signals to 3.3 V logic. Their outputs are inverted.

APPS and suspension dividers remain 22 kOhm / 39 kOhm with 100 nF filtering and BAT54S clamps. CAN uses TCAN1044AV-Q1. Close both JP1 and JP2 only when this node is at a bus end. L1 remains DNP with R35/R36 fitted; R32/R33 remain DNP assuming the selected GY-521 has the documented I2C pullups.

## Required brake harness assembly — not optional

The BSPD continues to power the pressure sensor. J9 has only signal and sensor-ground sense connections, and no sensor supply output.

1. At the BSPD signal splice, fit RH1 = 100 kOhm, 1%, in series with the new branch to J9 pin 1.
2. At the sensor-ground splice, fit RH2 = 100 kOhm, 1%, in series with the new sense branch to J9 pin 2.
3. Seal both resistors at the splice with adhesive-lined heat-shrink. Do not place them at the far end of an unprotected branch wire.
4. RH1/RH2 and documentation connector SP1 are excluded from the PCB. Do not bypass either resistor.

Signal path: BSPD signal -> RH1 100k -> J9.1 -> R18 10k -> ADC; R19 200k connects ADC to board ground. The nominal ratio is 200/310 = 0.64516: 5 V gives 3.226 V, and 4.5 V gives 2.903 V. The normal load is about 14.5 microamps at 4.5 V. High impedance reduces loading; it does not establish zero influence or rules compliance by itself.

Ground sense: sensor ground -> RH2 100k -> J9.2 -> R20 10k -> ADC bias network R21/R22 (100k each). Firmware must calibrate and account for this offset.

## Verification

KiCad 10.0.6, with the repository's team libraries:

- ERC: 0 errors, 6 warnings (legacy symbol/library differences).
- DRC: 0 errors, 91 warnings, 0 unconnected pads. All 91 warnings are footprint/library mismatches against the installed KiCad version. They are reported, not suppressed.
- All 299 PCB pads checked against a fresh schematic netlist, treating explicit no-connect pins as unconnected: match.
- The only pad-net changes from rev B are U1 physical pads 24, 27 and 28 (digital pins 17, 20 and 21).
- All 15 sensor/CAN/monitor signal assignments checked. Reports and verification.txt are included.

These checks establish design-file consistency, not physical board or vehicle validation. This package contains no firmware changes or bench-test results. Firmware must use this pin map and FlexCAN CAN2, handle inverted wheel-speed signals, and implement the project's monitoring, timeout and watchdog requirements. Brake-tap behaviour with faults and with the front node unpowered still needs testing against the actual BSPD/sensor and applicable rules.

## Assembly and release review

- Keep this Front_Node folder beside the supplied Kicad_Libraries folder; relative library paths depend on that arrangement. The PCB is saved in KiCad 10 format.
- Connector footprints remain the rev B Micro-Fit placeholders: check exact parts, mating harness pin order, latches and enclosure clearance before manufacture.
- Solder the Teensy on header pins on both sides, with no socket. Do not mount it flat against unused underside-pad holes. Check USB access.
- Stake PS1, C1 and the MPU module; verify module orientation and clearance. Conformal coat except connectors, USB, test points and solder jumpers.
- Review the inherited CAN routing and physical layout before ordering. The original layout was autorouted; this revision corrects the specified pin map and thermal connection.
- No fabrication outputs from rev B should be used for this revision. Generate fabrication files from the revised PCB after release review.

## BOM

| Refs | Qty | Value | Footprint / notes |
|---|---|---|---|
| C1 | 1 | 47 ÂµF 50 V hybrid polymer, AEC-Q200 | CP_Elec_8x10 |
| C2, C9 | 2 | 4.7 ÂµF 50 V X7R | 1210 |
| C3, C5 | 2 | 10 ÂµF 16 V X7R | 0805 |
| C4, C6, C8, C10, C12, C14, C16, C23, C25, C30, C31, C33 | 12 | 100 nF 50 V X7R | 0805 |
| C18, C20 | 2 | 10 nF C0G | 0805 |
| C32 | 1 | 4.7 nF C0G | 0805 |
| C41, C42 | 2 | 1 nF C0G | 0805 |
| C50, C52, C54 | 3 | 1 ÂµF 50 V X7R | 1206 |
| C51, C53, C55 | 3 | 2.2 ÂµF 50 V X7R | 1206 |
| D1 | 1 | SS34 | SMA |
| D2 | 1 | SMBJ18CA | SMB |
| D3 | 1 | B5819W | SOD-123 |
| D4 | 1 | LED green | 0805 |
| D5 | 1 | NUP2105L | SOT-23 |
| D10â€“D17 | 8 | BAT54S | SOT-23 |
| D21, D22 | 2 | 1N4148W | SOD-123 |
| F1 | 1 | PTC 0.5 A hold | 1812 |
| F2 | 1 | PTC 0.2 A hold | 1206 |
| FB1 | 1 | Ferrite 600 Î© @ 100 MHz, â‰¥1 A, DCR â‰¤0.2 Î© | 0805 |
| H1â€“H4 | 4 | M3 mounting hole (non-plated) | â€” |
| J1, J9 | 2 | 2-pin | Micro-Fit 3.0 vertical (placeholder) |
| J2â€“J8, J10 | 8 | 3-pin | Micro-Fit 3.0 vertical (placeholder) |
| JP1, JP2 | 2 | solder jumper, open | â€” |
| L1 | 1 | Coilcraft 1812CAN-513 (DNP) | 1812CAN |
| PS1 | 1 | Traco TEC 2-2411WI | SIP-8 (team footprint) |
| Q1, Q2 | 2 | MMBT3904 | SOT-23 |
| R1 | 1 | 2k2 | 0805 |
| R10, R12, R14, R16, R23, R25, R46, R51 | 8 | 22k 1 % | 0805 |
| R11, R13, R15, R17, R24, R26 | 6 | 39k 1 % | 0805 |
| R18, R20, R47, R52 | 4 | 10k 1 % | 0805 |
| R19 | 1 | 200k 1 % | 0805 |
| R21, R22 | 2 | 100k 1 % | 0805 |
| R30, R35, R36 | 3 | 0R | 0805 |
| R31, R34 | 2 | 60R4 1 % | 0805 |
| R32, R33 | 2 | 4k7 (DNP) | 0805 |
| R45, R48, R50, R53 | 4 | 4k7 | 0805 |
| TP1â€“TP8 | 8 | test loop | THT |
| U1 | 1 | Teensy 4.0 | team footprint, soldered direct |
| U2 | 1 | TCAN1044AV-Q1 | SOIC-8 |
| U3 | 1 | GY-521 MPU-6050 module | team footprint |
| U4, U5, U6 | 3 | TPS7B4250-Q1 (DBV) | SOT-23-5 |
| **Harness** RH1, RH2 | 2 | 100k 1 % axial, sealed in-line at the splice | not on PCB |
