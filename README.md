# 12V-to-5V DC-DC Buck Converter (LTspice)

## Overview
Design and SPICE transient simulation of a 100 kHz, 12V-to-5V, 1A Continuous Conduction Mode (CCM) DC-DC buck converter. The model includes realistic parasitic resistances (inductor DCR, capacitor ESR, switch on-resistance, and Schottky diode forward drop) to evaluate steady-state regulation and output voltage ripple.

## Design Specifications
| Parameter | Target Value |
| :--- | :--- |
| Input Voltage (`Vin`) | 12 V DC |
| Output Voltage (`Vout`) | 5 V DC |
| Load Current (`Iout`) | 1 A (`Rload = 5 Ω`) |
| Switching Frequency (`fsw`) | 100 kHz (`T = 10 µs`) |
| Inductance (`L1`) | 100 µH (`DCR = 50 mΩ`) |
| Output Capacitance (`C1`) | 100 µF (`ESR = 20 mΩ`) |
| Inductor Ripple Current (`ΔIL`) | ~0.31 A (31% of full load, CCM) |
| Output Voltage Ripple (`ΔVout`) | ~10 mV peak-to-peak (< 0.2%) |

## Repository Structure
- `sim/buck_converter.cir` — Executable SPICE netlist with parasitic modeling and `.meas` directives

## How to Run (LTspice)
1. Open `sim/buck_converter.cir` directly in **LTspice**.
2. Click **Run** to execute the 5 ms transient simulation.
3. Plot `V(out)` to inspect startup settling and steady-state output ripple, and `I(L1)` to verify Continuous Conduction Mode (CCM).
4. Press `Ctrl + L` to view the SPICE Error Log containing the automated `.meas` results (`Vout_avg`, `Vout_ripple`, `Iload_avg`).
## Simulation Results
![Buck Converter Waveform](images/waveform.png)
